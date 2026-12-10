---
name: gphotos-unrestricted-backup
description: 把 Google 相册（com.google.android.apps.photos）的自动备份改成"无限制"模式：不限 Wi-Fi、不限充电、不限漫游、日流量上限拉满，并把卡在备份队列里的顽固媒体（needs_resolver=1 / upload_attempt_count 高中毒）从队列中移除。适用于用户说"相册后台不备份""只有打开前台才动""备份进度不动""把相册设置成无限制"。含 ColorOS/OPPO/realme 机型下 root 操作相册私有数据的两条必踩坑（mount namespace 隔离、WAL 覆盖），以及一条重要负面结论：microG/ReVanced GMS 环境下上传引擎可能整体不可用，改这些设置也救不回来。
---

# Google 相册「无限制备份」配置

## 适用场景

用户要求：
- 相册后台不备份，只有打开前台才动
- 备份进度条不动
- 把相册设成"无限制"（不限 Wi-Fi / 不限充电 / 不限漫游 / 不限流量）
- 换手机后要能一键复现同一套配置

机型背景：realme RMX5200 / ColorOS / Android 16，root 可用（KernelSU）。
其他机型路径基本通用，但 namespace 那一步因 ROM 而异。

---

## 一、核心结论（先看这段，避免白干）

### ✅ 真正能改到的

相册的备份策略存在 App 私有 prefs 里，**root 可以直改，改完重启相册即生效**：

文件：`/data/data/com.google.android.apps.photos/shared_prefs/photos.backup.backup_prefs.xml`

| 键 | 目标值 | 含义 |
|---|---|---|
| `use_unrestricted_data` | **true** | 核心开关：允许不受限数据下备份（UI 里"无限制使用数据"） |
| `has_unrestricted_data_options` | **true** | 启用无限制数据选项 |
| `backup_prefs_use_data_for_photos` | true | 照片走移动流量也备份 |
| `backup_prefs_use_data_for_videos` | true | 视频走移动流量也备份 |
| `backup_prefs_backup_only_when_charging` | **false** | 不挑充电 |
| `backup_prefs_backup_when_roaming` | true | 漫游也备份 |
| `backup_prefs_daily_data_cap` | **9223372036854775807** | 日流量上限 = Long.MAX = 无限制 |
| `backup_prefs_toggle_source` | 1 | 备份总开关=开 |

实测（2026-12-10）：改前 `use_unrestricted_data=false` / `has_unrestricted_data_options=false`，改后两者均为 `true`，重启相册后值保持不被覆盖。

### ❌ 试过但无效的（别再重复踩）

| 做法 | 结果 |
|---|---|
| `settings put global app_standby_enabled 0` | **无效**。ColorOS 的后台管控走自己的 `mUxState` 状态机，不读这个 AOSP 开关。改完 bucket 仍是 5、cgroup 仍是 `/background` |
| `am set-standby-bucket PKG active` | **静默失败**。ColorOS 砍了该接口，bucket 不受影响 |
| `cmd usagestats set-app-standby-bucket` | **命令不存在**（该服务只提供 `clear-last-used-timestamps` 和 `delete-package-data`） |
| `cmd jobscheduler run -f PKG 1029` | job 显示 `Running job [FORCED]`，但**传 0 字节**。job 起来后自己判定无事可做就退出 |
| 把进程 cgroup 提到 `/top-app` + `oom_score_adj=-1000` | 提权成功，但**对上传速率无改善**（实测提权前后都约 0 流量）。提权只解决"被 lmkd 杀掉"，不解决"引擎不工作" |
| 改 `app_standby_enabled` 后重启相册 | 新进程仍进 `/background`，无效 |

### ⚠️ 重要负面结论

**microG / ReVanced GMS 环境下，相册上传引擎可能整体不工作。**

判别方法：
```bash
dumpsys account | grep -A2 "type=com.google"
```
若显示 `ComponentInfo{app.revanced.android.gms/.../GoogleLoginService}`，
说明 GMS 是 ReVanced 的 microG 分支。它能提供账号登录，但**通常拿不到
`photos.googleapis.com` 上传所需的 OAuth 凭据**，导致上传永远失败。

这种环境下，上面所有 prefs 改动都只是"把开关打开"，实际上传依然不动。
**根治需要换官方 GMS，属于系统级改动，不在本 skill 范围。**

---

## 二、ColorOS / OPPO / realme 的 root 操作两个坑

相册的数据目录被 mount namespace 隔离，**从普通 root shell 里 `ls /data/data/com.google.android.apps.photos` 会返回 No such file or directory**，但它是真实存在的。

### 坑 1：必须借 namespace

```bash
# 找相册进程
PID=$(for p in /proc/[0-9]*; do
  pid=${p#/proc/}
  cl=$(tr '\0' '\n' < "$p/cmdline" 2>/dev/null | head -1)
  [ "$cl" = "com.google.android.apps.photos" ] && echo $pid && break
done)

# 进它的 namespace（不要用 -t 1，那个可能不带这个挂载）
nsenter -t $PID -m -- ls /data/data/com.google.android.apps.photos/shared_prefs/
```

**关键点**：
- `nsenter` 的 `-m` 必须紧跟在 target 后，写成 `nsenter -t $PID -m -- cmd`
- **不要**写成 `nsenter -m -t $PID`，会报 `invalid number '-m'`
- 相册进程被系统随时重启，PID 会变，**每次操作前重新取 PID**
- 若相册已 `force-stop` 且没有同 namespace 的进程，`nsenter -t 1 -m` 通常也能访问（实测本机可行）

### 坑 2：WAL 覆盖

相册数据库是 WAL 模式，改完主库文件后如果 `-wal` / `-shm` 还在，**旧 WAL 会回放覆盖你的修改**。

正确顺序：
```bash
# 1. 停相册
am force-stop com.google.android.apps.photos
sleep 3
# 2. 确认进程真的没了
for p in /proc/[0-9]*; do
  pid=${p#/proc/}
  cl=$(tr '\0' '\n' < "$p/cmdline" 2>/dev/null | head -1)
  [ "$cl" = "com.google.android.apps.photos" ] && echo "仍在 $pid"
done
# 3. 复制出来改
nsenter -t 1 -m -- cp /data/data/com.google.android.apps.photos/databases/gphotos0.db /data/local/tmp/gphotos0.db
# 4. 放回去
nsenter -t 1 -m -- cp /data/local/tmp/gphotos0_fixed.db /data/data/com.google.android.apps.photos/databases/gphotos0.db
# 5. 删 WAL/SHM（关键！否则改动被覆盖）
nsenter -t 1 -m -- rm -f /data/data/com.google.android.apps.photos/databases/gphotos0.db-wal \
                          /data/data/com.google.android.apps.photos/databases/gphotos0.db-shm
# 6. 权限
nsenter -t 1 -m -- chown u0_a416:u0_a416 /data/data/com.google.android.apps.photos/databases/gphotos0.db
nsenter -t 1 -m -- chmod 660 /data/data/com.google.android.apps.photos/databases/gphotos0.db
```

`u0_a416` 是相册的 uid 用户名，**换机后要用实际值**：
```bash
dumpsys package com.google.android.apps.photos | grep -m1 userId
```
（uid=10416 → 用户名 `u0_a416`，规则：`u0_a` + uid 减去 10000）

---

## 三、完整操作步骤

### Step 0：取证（改之前先存证）

```bash
# 相册版本
dumpsys package com.google.android.apps.photos | grep -m1 versionName

# 账号类型（判断是不是 microG）
dumpsys account | grep -A2 "type=com.google"

# 当前 prefs 原值
PID=$(for p in /proc/[0-9]*; do pid=${p#/proc/}; cl=$(tr '\0' '\n' < "$p/cmdline" 2>/dev/null|head -1); [ "$cl" = "com.google.android.apps.photos" ] && echo $pid && break; done)
nsenter -t $PID -m -- cat /data/data/com.google.android.apps.photos/shared_prefs/photos.backup.backup_prefs.xml > /data/local/tmp/photos_backup_prefs.orig.xml

# 备份整个数据库
nsenter -t $PID -m -- cp /data/data/com.google.android.apps.photos/databases/gphotos0.db /data/local/tmp/gphotos0_before_fix.db
```

### Step 1：改备份策略为无限制

**方法 A（推荐，用 sed 原地改，不停进程也能生效，重启后读新值）**：

```bash
PID=$(for p in /proc/[0-9]*; do pid=${p#/proc/}; cl=$(tr '\0' '\n' < "$p/cmdline" 2>/dev/null|head -1); [ "$cl" = "com.google.android.apps.photos" ] && echo $pid && break; done)
F=/data/data/com.google.android.apps.photos/shared_prefs/photos.backup.backup_prefs.xml

nsenter -t $PID -m -- sed -i 's|name="use_unrestricted_data" value="false"|name="use_unrestricted_data" value="true"|' $F
nsenter -t $PID -m -- sed -i 's|name="has_unrestricted_data_options" value="false"|name="has_unrestricted_data_options" value="true"|' $F

# 读回验证
nsenter -t $PID -m -- grep -E "use_unrestricted_data|has_unrestricted_data_options" $F

# 重启相册让新值生效
am force-stop com.google.android.apps.photos
sleep 3
am start -n com.google.android.apps.photos/.home.HomeActivity
```

**若键不存在，手动插入**（在 `<map>` 标签后加）：
```bash
nsenter -t $PID -m -- sed -i 's|<map>|<map>\n    <boolean name="use_unrestricted_data" value="true" />\n    <boolean name="has_unrestricted_data_options" value="true" />|' $F
```

### Step 2：检查并清理卡死的备份队列

相册的备份队列在 `gphotos0.db` 里（约 142 MB），关键表：

| 表 | 作用 |
|---|---|
| `backup_item_status` | 每个媒体的备份状态。`state=1`完成 / `2`待传 / `3`永久失败 |
| `backup_queue` | 待传队列 |
| `backup_progress` | 断点续传 token（含 resumeUrl） |
| `local_media` | 本地媒体元数据（含 filepath、size_bytes） |

**查看积压**：
```bash
# 复制出来查（不要直接查线上库，会锁）
nsenter -t 1 -m -- cp /data/data/com.google.android.apps.photos/databases/gphotos0.db /data/local/tmp/g.db

# 按状态统计
sqlite3 /data/local/tmp/g.db "SELECT state, COUNT(*) FROM backup_item_status GROUP BY state;"

# 待传项详情（哪个文件、多大、试了几次）
sqlite3 -header -column /data/local/tmp/g.db "
SELECT m.filename, m.size_bytes/1024/1024 AS MB, m.mime_type,
       s.upload_attempt_count AS tries, s.needs_resolver, s.next_attempt_timestamp
FROM backup_item_status s JOIN local_media m ON m.dedup_key = s.dedup_key
WHERE s.state = 2 ORDER BY s.upload_attempt_count DESC LIMIT 40;"
```

**判定顽固项**：
- `upload_attempt_count` ≥ 10 且 `state=2` → 反复失败
- `needs_resolver = 1` → 相册解析不了这个文件的元数据（常见于 XiaomiGlass 等特殊来源视频）

**移除顽固项**（让它跳过，避免堵队列）：
```bash
# 把该条标为永久失败（reason=4 是相册自身用的"永久失败"码）
sqlite3 /data/local/tmp/g.db "
UPDATE backup_item_status
SET state=3, permanent_failure_reason=4, needs_resolver=0
WHERE dedup_key='<换成目标 dedup_key>';"

# 完整性检查（若报 FTS4 索引损坏，重建即可，与备份无关）
sqlite3 /data/local/tmp/g.db "PRAGMA integrity_check;"
# 报 malformed inverted index for FTS4 → 执行：
sqlite3 /data/local/tmp/g.db "INSERT INTO search_clusters_fts4(search_clusters_fts4) VALUES('rebuild');"
```

然后按"坑 2"的顺序把库放回去（**务必删 WAL**）。

### Step 3：验证

**不要看进度条**（几千张照片时进度条几乎不动）。用 UID 级流量计数验证：

```bash
# 权威口径：netstats 按 uid（不要用 /proc/$PID/net/dev，那是全机流量且会重复计 VPN）
get_tx() {
  dumpsys netstats detail 2>/dev/null \
    | grep -A2 "uid=10416 set=DEFAULT tag=0x0" \
    | grep -oE "tb=[0-9]+" | head -1 | cut -d= -f2
}

T1=$(get_tx); sleep 60; T2=$(get_tx)
echo "60秒增量 = $((T2-T1)) 字节"
```

> **踩过的坑**：`/proc/$PID/net/dev` 是**网络命名空间级**统计，不是单 App 的；
> 而且把所有接口（含 `tun0` VPN）累加会**重复计算**，VPN 流量等于物理网卡流量的镜像。
> 用它算速率会得出虚高或负数的荒谬结果（实测见过 -44078 KB/分的负数）。
> **必须用 `dumpsys netstats` 按 uid 查。**

判断标准：
- 增量 > 100 KB/分 → 引擎在工作
- 增量 ≈ 0 → 引擎没在工作，看第四节"负面结论"

---

## 四、如果没有官方 GMS，还能做什么

如果确认是 microG 环境（上传引擎不动），可选方向：

1. **把相册的备份关掉，改用其他备份方式**（Google Drive 不依赖 Photos API，microG 下可能可用）
2. **手动导出**：把 DCIM 下的照片用文件管理/数据线拷到电脑或网盘
3. **换官方 GMS**（需重刷系统框架，不在本 skill 范围）

**不要做**：反复强制催 job、反复提权——实测这些都不解决引擎不工作的问题。

---

## 五、完整还原命令

```bash
# 还原 prefs（用原始备份覆盖）
PID=$(for p in /proc/[0-9]*; do pid=${p#/proc/}; cl=$(tr '\0' '\n' < "$p/cmdline" 2>/dev/null|head -1); [ "$cl" = "com.google.android.apps.photos" ] && echo $pid && break; done)
am force-stop com.google.android.apps.photos
sleep 3
nsenter -t 1 -m -- cp /data/local/tmp/photos_backup_prefs.orig.xml \
  /data/data/com.google.android.apps.photos/shared_prefs/photos.backup.backup_prefs.xml

# 还原数据库（会丢失改动期间的增量状态）
nsenter -t 1 -m -- cp /data/local/tmp/gphotos0_before_fix.db \
  /data/data/com.google.android.apps.photos/databases/gphotos0.db
nsenter -t 1 -m -- rm -f /data/data/com.google.android.apps.photos/databases/gphotos0.db-wal \
                          /data/data/com.google.android.apps.photos/databases/gphotos0.db-shm
nsenter -t 1 -m -- chown <u0_aXXX>:<u0_aXXX> /data/data/com.google.android.apps.photos/databases/gphotos0.db

# 还原 app_standby（若之前改过，本 skill 结论是它无效，建议还原成 1）
settings put global app_standby_enabled 1
```

---

## 六、实测记录（2026-12-10，realme RMX5200 / Android 16 / 相册 8.2.1.1030128190）

- 相册 uid = 10416
- 改前：`use_unrestricted_data=false`、`has_unrestricted_data_options=false`
- 改后：两者均为 `true`，重启后保持
- `backup_item_status` 分布：state=1 有 6186 条（完成）、state=2 有 38 条（待传）、state=3 有 2 条（永久失败）
- 38 条待传合计仅约 560 MB，其中单个 415 MB 视频（`VID_20261113233052.mp4`，XiaomiGlass，`needs_resolver=1`，试了 26 次）为最大阻塞
- 移除该视频后队列降为 37 条，但**上传仍未恢复**
- 累计 UID 上传量 2.36 GB（此前断续传过），`backupComplete` 时间戳停在 2026-03-04 未更新
- 账号为 `app.revanced.android.gms`（microG），判定上传引擎不可用

---

## 七、换手机复现清单

1. 确认 root 可用、相册已安装并登录同一账号
2. 取相册 uid：`dumpsys package com.google.android.apps.photos | grep -m1 userId`
3. 取相册进程 PID，确认 namespace 可进入
4. 备份 prefs 与 gphotos0.db
5. 改 8 个 prefs 键（见第一节表格）
6. 重启相册、读回验证
7. 查队列积压，必要时移除顽固项
8. 用 `netstats` 按 uid 测 60 秒流量判断是否真在传
9. 若账号是 microG → 直接告知用户"配置已就绪但上传引擎不可用"，不要反复试无效手段
