---
name: media-organizer
description: 管理家庭影音流水线：PT 下载、经阿里云盘转待看并取回本地、TrueNAS 整理归档。Use when 用户要管理 PT 下载任务、把影视转为待看、上传或取回阿里云盘、归档已看影视（归档前先提醒确认）、或清理已归档副本。
---

# Media Organizer

## 环境

主机与账号见 `~/.ssh/config`，设备与站点命名以 `~/.dsh/network/devices.md` 为准。不要在 skill 或脚本中写死密码。

- **SandY**（`192.168.50.0/24`）：`sandy-nas-fnos` 跑 Transmission、保存待看备份；`sandy-nas-truenas` 保存归档，仅经 CIFS 访问。
- **租房**（`192.168.5.0/24`）：`sony-memini-fnos` 接收待看；`vaio-deskstation-2024` 是当前 Mac 执行端。

| 用途 | 执行主机 | 路径 |
|---|---|---|
| 下载与永久做种源 | `sandy-nas-fnos` | `/vol2/1000/Downloads` |
| SandY 待看备份 | `sandy-nas-fnos` | `/vol2/1000/Backup/Film and TV (aDrive)` |
| 租房本地待看 | `sony-memini-fnos` | `/vol1/1000/Backup/Film and TV (aDrive)` |
| 租房下载临时目录 | `sony-memini-fnos` | `/vol1/1000/Temp` |
| TrueNAS 归档目标（CIFS） | `sandy-nas-fnos` | `/vol02/1000-0-8eb8a616/Film and TV` |

`/vol02/1002-0-ba62e9a2`（FAT 共享根）也指向同一个 TrueNAS 归档目录，不是另一份副本。

### 工具与账号

- **Transmission**：`http://192.168.50.87:9091/transmission/rpc`，用户 `One_SONY`。密码从 `TR_PASS` 或 macOS 钥匙串 `transmission-rpc` 读取。
- **阿里云盘**：两台飞牛均已安装 `aliyunpan`，账号 `One_SONY`。二进制 `/usr/local/bin/aliyunpan`，`/usr/bin/aliyunpan` 为软链；配置在 `~/.config/aliyunpan/aliyunpan_config.json`（权限 600）。
- 云盘操作统一 SSH 到 NAS 执行 `aliyunpan`，使用**备份盘**，根目录为 `/Film and TV (aDrive)`；不操作资源库。运行前确认当前网盘，必要时用 `aliyunpan drive` 切换。
- `aliyunpan download` 落盘到 `<savedir>/<账号uid>/`；当前 uid 为 `0ffece242926461289eb6640d49f6fdc`。

```bash
# 云盘配额与待看清单
ssh -o BatchMode=yes sandy-nas-fnos 'aliyunpan quota'
ssh -o BatchMode=yes sandy-nas-fnos 'aliyunpan ls "/Film and TV (aDrive)"'
```

### 执行约定

- NAS 操作走 `ssh -o BatchMode=yes <别名>`；路径含空格和括号，必须正确引用。
- **待看只经阿里云盘中转**。SandY → 租房直传会因家宽上传量过大触发运营商风控，不用跨站 rsync 代替中转。
- `Downloads` 与 Transmission 任务永久保留：不删、不移、不改名。从下载目录转出时只复制，归档清理不碰做种源。
- 删除前列出目标路径与计划，先预演并取得用户确认；目标必须存在，保留副本的普通文件总字节与文件数必须一致。删除命令须检查 `$NAME` 非空，并核对完整目标路径。
- 大文件传输前查本地剩余空间和云盘配额。拷贝与校验一律 `setsid nohup` 挂后台并写日志，前台只负责启动、读进度、判定结果。
- **归档校验用 md5（内容级）**，字节数与文件数只作快速预检，不作为最终依据。
- **出结果再删，绝不边传边删**：后台任务 `EXIT=0` 且 md5 清单一致之前，不删任何源端或中间副本。
- **夜间备份窗口 00:00–04:00 必须避让**：FnOS「备份」任务 `aDrive_to_fnOS` 每天 00:00 启动、最长跑 4 小时，会把云盘内容拉进租房待看目录；撞上它可能被判定「目标写入失败」并**删掉已落地的文件**。写待看目录或改动云盘内容的动作，一律先按「转待看工作流 · 与夜间自动备份任务的排队约束」判定。
- **备份任务只有用户能在 GUI 里关**：agent 只负责提醒和等待，不自行修改该任务的配置。
- 不改 `devices.md`、Transmission 或飞牛配置。

## 下载工作流

人工部分：浏览器里用 PTPP 搜种、挑上传数/体积/编码合适的资源，拿到磁力链接或种子文件。
自动化部分：提交 → 跟踪 → 完成汇报。

```bash
# 提交（磁力或 .torrent 均可）
python3 scripts/transmission.py add "magnet:?xt=urn:btih:..."
python3 scripts/transmission.py add /path/to/file.torrent --dir "/vol2/1000/Downloads"

# 查看全部任务（进度/速度/ETA/状态）
python3 scripts/transmission.py list

# 只看某个任务
python3 scripts/transmission.py info <id>
```

密码来源优先级：`TR_PASS` 环境变量 → macOS 钥匙串（`security find-generic-password -s transmission-rpc -w`）。

汇报格式：`名称 | 进度% | 速度 | 剩余时间 | 状态`；完成后给出实际落地路径（`downloadDir + name`），供下一步使用。

任务完成后不要 `remove`，也不要在 `Downloads` 里做任何删除或移动。下一步只是把它复制出去。

## 转待看工作流

完整流程：SandY 下载源 → SandY 待看备份 → 阿里云盘 → 租房本地待看。**取回租房并校验通过才算完成待看**。

以下变量在执行端定义；`sum` 校验函数见「完成标准」。

```bash
NAME="Some.Show.S01.1080p"
SRC="/vol2/1000/Downloads/$NAME"
BAK="/vol2/1000/Backup/Film and TV (aDrive)/$NAME"
CLOUD="/Film and TV (aDrive)/$NAME"
TMP="/vol1/1000/Temp"
DST="/vol1/1000/Backup/Film and TV (aDrive)"
```

### 1. 预检与 SandY 本地备份

确认 Transmission 已完成、源文件存在，检查云盘同名条目和租房空间。租房可用空间须大于待取回大小 × 1.1，且预计落盘后仍剩余 >100G；不足时先报告，让用户决定清理哪些旧片。

```bash
ssh -o BatchMode=yes sandy-nas-fnos "aliyunpan ls \"$CLOUD\""
ssh -o BatchMode=yes sony-memini-fnos 'df -h /vol1'
ssh -o BatchMode=yes sandy-nas-fnos "rsync -rlt --no-perms --no-owner --no-group --info=progress2 \"$SRC\" \"/vol2/1000/Backup/Film and TV (aDrive)/\""
```

核对源与备份的普通文件总字节和文件数。云端已有同名内容且校验一致时跳过上传；不一致先报告，不覆盖；仅在明确不存在时新建上传，查询失败不能当成不存在。

### 2. 上传并校验云盘

```bash
ssh -o BatchMode=yes sandy-nas-fnos "aliyunpan upload \"$BAK\" \"/Film and TV (aDrive)\""
ssh -o BatchMode=yes sandy-nas-fnos "aliyunpan ls \"$CLOUD\""
```

以 `aliyunpan` 输出核对云端与 SandY 备份的普通文件总字节和文件数；有子目录时核对全部文件。秒传或实传以日志为准，上传成功后仍须完成上述核对。

### 3. 取回租房并落盘

```bash
ssh -o BatchMode=yes sony-memini-fnos "aliyunpan config set -savedir \"$TMP\" && aliyunpan download \"$CLOUD\""
# 下载成功并确认目标无冲突后，将账号 uid 目录里的条目移到待看目录
ssh -o BatchMode=yes sony-memini-fnos "mv \"$TMP/0ffece242926461289eb6640d49f6fdc/$NAME\" \"$DST/\""
```

核对租房本地与云盘的普通文件总字节和文件数，确认剩余空间仍 >100G，再汇报本地待看路径。只有云端副本或临时下载完成，都不能算转待看完成。

### 4. 与夜间自动备份任务的排队约束

FnOS「备份」应用里有一个任务 `aDrive_to_fnOS`：**每天 00:00 启动，最长跑 4 小时，04:00 截止**（本地时区 Asia/Shanghai）。它把阿里云盘 `/Film and TV (aDrive)` 的内容拉进租房待看目录 `/vol1/1000/Backup/Film and TV (aDrive)`，超时未完成即记为「下载失败」。

和它撞上的后果不是简单失败，而是**文件被清掉**：2026-11-03 04:01，该任务对已存在的 `VisionQuest.S01E01…mkv` 报「目标写入失败」，随后文件消失（同期 `/vol1` 可用空间 +4.4G）。所以窗口内不能让别的写入插进来。

**适用动作**：会写入待看目录或改动云盘内容的步骤——上传到云盘（可能让备份任务抓到半成品）、从云盘取回租房（直接写目标目录）、以及归档时删除云盘副本（风险低一些，但会让任务报错）。只读操作（`aliyunpan ls`、`quota`、`sum`）不受限制。

**判定流程**：

1. **估时长**：有任务在跑就用 `du -B1` 对目标相隔 15 秒采样两次，`剩余字节 ÷ 速率 = ETA`；没有在跑的任务时用历史实测值——上传约 700 KB/s，下载约 250–1500 KB/s。
2. **判断是否跨窗**：当前时间记作 `T`，看 `T + ETA` 是否越过下一个 `00:00`。
   - 不跨 → 直接开工。
   - 跨了但 `ETA ≤ 19.5h` → 推迟到 `04:00` 之后再启动，保证在下一个 `00:00` 前结束。
   - `ETA > 19.5h` → 怎么排都躲不开，走第 3 步。
3. **躲不开时先问用户**，不自行开工，也不去改任务配置。话术：

   > ⚠️ 本次传输约 **X GB**，按当前 **Y MB/s** 需要 **Z 小时**，必然跨过 00:00–04:00 的自动备份窗口（`aDrive_to_fnOS`），有被判定「目标写入失败」并删除的风险。
   > 请在「备份」应用里把这个任务**先关掉**，或者回一句「可以接受 / 已关闭」，我再开始。
   > 传完我会提醒你把它重新打开。

4. **00:00–04:00 之间不要主动发起新传输**；已经在跑的如果会跨窗，先报给用户决定继续还是暂停。
5. **落地后复查**：文件进入待看后记下目录 `mtime`（`ls -ld`）；跨过当天 `04:00` 再查一次文件是否还在、字节是否未变。发现被清掉，立即记录时间点并报告，不要默默重下。

第 1–2 步可以写成一个 `eta_overlaps_nightly_window()` 的小函数复用，但规则必须留在正文，不能只指向脚本。

## 后台任务与内容校验

大文件（单部影片、整季）的拷贝与校验一律挂后台、写日志；前台只负责启动、读进度、判定结果。

### 后台执行（setsid + nohup）

分两步，避免引号与路径空格的问题：先把命令写成远端脚本，再用 `setsid nohup` 拉起。

```bash
# 1) 写脚本：变量在本地展开，路径带空格也不会散
ssh -o BatchMode=yes sandy-nas-fnos 'cat > /tmp/mo-archive.sh' <<EOF
rsync -rlt --no-perms --no-owner --no-group --info=progress2 "$SRC" "$DST/"
rc=\$?
echo "EXIT=\$rc"
exit \$rc
EOF

# 2) 挂后台并写日志，返回 log 路径与 pid（断开 SSH 不影响任务）
ssh -o BatchMode=yes sandy-nas-fnos 'mkdir -p ~/.media-organizer/logs; LOG=~/.media-organizer/logs/archive-$(date +%Y%m%d-%H%M%S).log; setsid nohup bash /tmp/mo-archive.sh >"$LOG" 2>&1 </dev/null & echo "log=$LOG pid=$!"'

# 3) 看进度
ssh -o BatchMode=yes sandy-nas-fnos 'tail -3 ~/.media-organizer/logs/archive-*.log'
```

日志目录在各 NAS 的 `~/.media-organizer/logs/`。脚本末尾必须写 `rc=$?; echo "EXIT=$rc"`，否则失败无法判定。

### md5 内容校验（归档标准）

字节数和文件数只做预检，归档以 md5 清单为准：

```bash
md5man() {   # 远端目录 → md5 清单（相对路径 + md5，按路径排序）
  local host="$1" path="$2" q
  q=$(printf '%q' "$path")
  ssh -o BatchMode=yes "$host" "cd $q && find . -type f -print0 | sort -z | xargs -0 md5sum"
}

md5man sandy-nas-fnos "$SRC" /tmp/src.md5
md5man sandy-nas-fnos "$DST/$NAME" /tmp/dst.md5
diff /tmp/src.md5 /tmp/dst.md5 && echo "MD5 一致"
```

- 清单是相对路径，两边目录结构必须一致；`diff` 无输出才算一致。
- 大目录（>20GB）的 md5 同样放后台（本地后台任务，或用上面的远端脚本写法），完成后 `diff`。
- 归档必须 md5 一致；待看流程的本地拷贝时间允许时也建议加验。

### 删除纪律

出结果再删，绝不边传边删。删除任一副本前，四项缺一不可：

1. 后台任务日志最后一行是 `EXIT=0`；
2. md5 清单 `diff` 为空；
3. 文件数一致；
4. 目标路径存在且已打印核对（`$NAME` 非空）。

## 整理归档工作流

顺序固定：SandY 待看备份搬到 TrueNAS → 校验 → 删阿里云盘副本 → 删租房副本。前一步验证通过才做下一步。

### 1. 归档前提醒并确认

动文件前，发给用户并等待明确确认：

- 主标识截图是否已全部完成？截图由用户自己做，agent 不抽帧。
- 本次条目清单：名称、大小、当前位置及将删除的副本路径。
- 计划执行上述四步；`Downloads` 原件和 Transmission 任务继续保留做种。

未确认前只做查询和预演，不执行写操作。

### 2. SandY 待看备份 → TrueNAS

跨文件系统先拷后删，不直接移动；拷贝和 md5 校验都挂后台，出结果再删。

```bash
NAME="Some.Show.S01.1080p"
SRC="/vol2/1000/Backup/Film and TV (aDrive)/$NAME"
DST="/vol02/1000-0-8eb8a616/Film and TV"
CLOUD="/Film and TV (aDrive)/$NAME"
```

**1) 预演**：只列差异，不写盘。输出应为空，或只剩目录级 `.d..t`：

```bash
ssh -o BatchMode=yes sandy-nas-fnos "rsync -rltn --no-perms --no-owner --no-group --itemize-changes \"$SRC/\" \"$DST/$NAME/\""
```

**2) 后台拷贝**：

```bash
ssh -o BatchMode=yes sandy-nas-fnos 'cat > /tmp/mo-archive.sh' <<EOF
rsync -rlt --no-perms --no-owner --no-group --info=progress2 "$SRC" "$DST/"
rc=\$?
echo "EXIT=\$rc"
exit \$rc
EOF

ssh -o BatchMode=yes sandy-nas-fnos 'mkdir -p ~/.media-organizer/logs; LOG=~/.media-organizer/logs/archive-$(date +%Y%m%d-%H%M%S).log; setsid nohup bash /tmp/mo-archive.sh >"$LOG" 2>&1 </dev/null & echo "log=$LOG pid=$!"'
```

**3) 等 `EXIT=0` 后做 md5 内容校验**（不是只比字节数）：

```bash
md5man sandy-nas-fnos "$SRC" /tmp/src.md5
md5man sandy-nas-fnos "$DST/$NAME" /tmp/dst.md5
diff /tmp/src.md5 /tmp/dst.md5 && echo "MD5 一致"
```

**4) 四项全过才删 SandY 待看备份**：后台 `EXIT=0`、`diff` 为空、文件数一致、目标路径已打印核对。

```bash
[ -n "$NAME" ] || exit 1
ssh -o BatchMode=yes sandy-nas-fnos "ls -ld \"$SRC\""
ssh -o BatchMode=yes sandy-nas-fnos "rm -rf \"$SRC\""
```

md5 不一致或 `EXIT` 非 0 时，停在这一步：保留三份副本，报告差异，不重删也不边拷边删。

### 3. 删除阿里云盘副本

```bash
[ -n "$NAME" ] || exit 1
ssh -o BatchMode=yes sandy-nas-fnos "aliyunpan rm \"$CLOUD\""
ssh -o BatchMode=yes sandy-nas-fnos "aliyunpan ls \"$CLOUD\""
```

以 API 明确返回目标不存在为准；有残留或查询报错就暂停，不继续删除租房副本。处于 `00:00–04:00` 时先按转待看的排队约束处理，不要执行删除。

### 4. 删除租房副本

删除前先打印目标并让用户确认路径，再执行删除；完成后确认目标不存在。

```bash
[ -n "$NAME" ] || exit 1
ssh -o BatchMode=yes sony-memini-fnos "ls -ld \"/vol1/1000/Backup/Film and TV (aDrive)/$NAME\""
ssh -o BatchMode=yes sony-memini-fnos "rm -rf \"/vol1/1000/Backup/Film and TV (aDrive)/$NAME\""
```

## 故障与边界

- **云盘挂载点不可信**：rclone/WebDAV 有目录缓存和读取错误；上传、下载、删除及存在性判断全部使用 NAS 上的 `aliyunpan`，不用挂载点。
- **云盘查询失败**：先用 `aliyunpan quota` 检查登录态，再核对当前网盘与路径。不能把命令失败或无输出当成已删除。
- **秒传与速度**：云端没有自己的副本也可能秒传，以日志为准；未命中时受上行或接口限速影响，大文件可能耗时很长，不承诺历史实测速度。
- **校验误差**：不用 `du -sb`，它包含跨文件系统不一致的目录大小；只统计普通文件。CIFS 拷贝用 `rsync -rlt --no-perms --no-owner --no-group`，不用 `-a`，不比较权限或属主。
- **md5 不一致**：说明内容损坏或没拷全。保留全部副本，整目录重拷后重新比对；连续两次不一致就停手报告，不逐文件猜着补。
- **待看文件莫名消失**：先查备份任务 `aDrive_to_fnOS` 是否在 `00:00–04:00` 跑过（对照 `/vol1` 可用空间跳变），记录时间点后报告，不要默默重下。
- **磁盘不足**：先报告空间，让用户决定清理哪些副本；不静默删除，不清理做种源。
- **TrueNAS SSH 不通**：文件操作从 SandY 飞牛走现有 CIFS 挂载，不尝试开启 SSH。
- **跨站 SSH 超时 / 连不上**：先报告，再重试一次。仍不通时先怀疑本机 Tailscale 隧道掉了，而不是 NAS 停机——重启本机 Tailscale 再试一次，多数情况下能恢复（用户经验）：

  ```bash
  # 不需要密码：重启 Tailscale.app
  osascript -e 'quit app "Tailscale"'; sleep 3; open -a Tailscale
  sleep 10
  tailscale status | head -5     # 正常会列出 sandy-nas-fnos；显示 "Tailscale is stopped." 说明没起来
  ```

  也可用 CLI（要输密码）：`sudo tailscale down && sudo tailscale up`。重启会短暂断开本机全部 Tailscale 连接；如果你正通过 Tailscale 远程操作这台 Mac，先确认不会中断会话。重启并重试一次后仍不通，就停下来报告。

## 影视库“添加时间”排序

- **飞牛影视**：按“添加日期”排序读取媒体库记录的 `create_time`（扫描入库时间）。删库重建会重新扫描并生成新记录，顺序未必与归档或文件/文件夹时间一致；单独修改文件或文件夹时间，无法修改影视库添加日期。
- **Infuse（WebDAV 连 TrueNAS）**：排序已知线索：“最近添加”与文件夹 `mtime`顺序一致，与视频文件 `mtime`、文件夹创建时间不一致。
- **排查约定**：
  1. 先确认设备、媒体库、排序方式及实际连接协议。
  2. 对照库内相对顺序，检查视频文件与对应文件夹的创建时间、修改时间。
  3. 区分文件系统时间、协议返回时间与应用自身入库记录。
  4. 调整时间前先记录原值；修改后确认应用已重新读取/刷新资料库，再向用户确认实际排序变化。

## 完成标准

| 工作流 | 完成条件 |
|---|---|
| 下载 | Transmission 任务 100%，汇报实际落地路径；原件与任务保留做种。 |
| 转待看 | SandY 备份、云盘、租房本地三处的普通文件总字节与文件数一致；租房文件已进入待看目录，剩余空间 >100G。 |
| 整理归档 | TrueNAS 目标与源的 md5 清单逐行一致、文件数一致，拷贝任务 `EXIT=0`；删除后 SandY 待看备份、云盘、租房副本均确认不存在；做种原件与任务保持原样。 |

传输窗口检查（逐条确认）：

- [ ] 传输前已判断是否跨 `00:00–04:00`；跨窗且躲不开时，已让用户确认关闭 `aDrive_to_fnOS`
- [ ] 文件落地后（尤其跨过 `04:00` 后）已复查仍在、字节未变；若被清理已记录时间点并报告
- [ ] 归档拷贝以后台任务执行并确认日志 `EXIT=0`；md5 清单 `diff` 为空后才删源，未边传边删

本地与 CIFS 校验：先确认路径存在且可读，再统计**普通文件总字节和文件数**作为快速预检；归档必须以 md5 清单逐行比对。命令失败或空输出不能作为一致的证据。云端通过 `aliyunpan` 核对全部文件，不使用挂载点。

```bash
# 在执行端定义，供 SSH 查询 NAS 路径使用
sum() {
  local host="$1" path="$2" q
  q=$(printf '%q' "$path")
  ssh -o BatchMode=yes "$host" "find $q -type f -printf '%s\n' | awk '{s+=\$1} END{printf \"%.0f\n\", s}'"
}

# 普通文件总字节与文件数
sum sandy-nas-fnos "$SRC"
ssh -o BatchMode=yes sandy-nas-fnos "find \"$SRC\" -type f | wc -l"
```
