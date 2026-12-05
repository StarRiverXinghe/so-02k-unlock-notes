# docomo Xperia XZ1 Compact（SO-02K）解锁刷机实录
## —— qUnlock 停服之后的 Xperable 路线

> 2026-12 实测通过。日版 docomo 机型，`Bootloader unlock allowed: No`，无解锁码可用。
> 全程在 Windows 下完成，最终解锁 BL + 刷入 LineageOS 21 + Magisk root。
> 本文重点不是流水账，而是这套方案里真正难搞的部分：**一堆互相咬合的版本约束，以及它们如何决定你的机器该走哪条组合**。

---

## 0. 写在前面：定位、归属与风险

**关于本文的定位**

- **这不是刷机教程，只是刷机心得。** 它是一份个人成功记录 + 思路整理，不是保姆级操作指南。驱动安装、FTF 解包、adb 基础操作等前置技能本文一概不展开，默认读者已有索尼刷机经验。想跟着做的话，请先读本文第 3 节搞清楚"你的机器属于哪种组合"，再对照各项目原文档操作。
- **漏洞不是本文作者发现的。** 本文所依赖的两个漏洞——CVE-2019-2215（内核漏洞，bindershell/renoshell 临时 root）与 CVE-2021-1931（Sony ABL fastboot 漏洞，xperable）——均由 **j4nn** 发现并实现工具化。xperable 对日版机型可用的思路、O_77 XFL 的要求、降级跳板的流程，均来自 j4nn 的项目文档与日本用户 zenzaburoh 的公开实操记录。**本文只做了三件事：把分散的信息整合起来、针对 Windows 环境补齐细节、留下一份可复核的成功记录。** 所有功劳归于原作者。

**风险提示（老生常谈，但每一条都可能让你变砖或丢数据）**

1. **数据全丢**：降级 Oreo 会清空数据，解锁 bootloader 也会清空数据。开始前完整备份，包括短信、验证器、APN 参数。
2. **硬砖风险**：本文流程包含 `dd` 写 XFL 分区和刷写 bootloader，这两步是整个流程里风险最高的操作。写错分区、刷写中断、断电，都可能导致无法开机，且**软件层面无法恢复**（只能 EDL/测试点，普通用户基本等于送修）。
3. **USB 接口**：直插台式机**主板后置 USB 口**，不要用前面板接口、USB hub、延长线。供电不稳是刷写失败的常见原因。
4. **线材质量**：劣质或老化的数据线会造成传输中断。xperable 阶段对 USB 传输时序敏感，一根可靠的线值得专门去买。笔记本用户注意接通外接电源。
5. **电量**：开始前电量 > 50%，建议 > 80%。中途没电 = 高危。
6. **别让电脑中途睡过去**：刷写过程中关闭系统休眠/睡眠，关闭 Windows 自动更新，关闭杀毒软件对 adb/fastboot 的干扰，不要在刷写时操作手机和电脑。
7. **驱动**：fastboot / Flashmode 驱动不正常会浪费大量时间排查。本文环境用了 Flashtool 驱动 + Zadig 给 fastboot 装 WinUSB。驱动装不好请先解决驱动再往下走。
8. **解锁的副作用要有预期**：解锁后每次开机显示解锁警告；索尼 DRM 功能（如部分认证）可能受影响；刷 Android 14 后 NFC 不可用；银行类 App 可能因完整性检测拒绝运行。
9. **版本错配会直接失败**：bindershell 跑在不支持的固件版本上会崩溃或重启（见第 3 节）。失败不等于砖，但反复失败会消耗你的耐心——先核对版本再动手。
10. **免责**：本文记录的是 2026-12 一台 SO-02K 上的实际结果。工具、固件、系统版本随时间变化，照抄导致的一切后果自负。

---

## TL;DR

- qUnlock 服务器已停服（2026-11 确认），日版索尼"花钱解锁"的老路没了。
- 目前公开可用、可自行操作的路线基本只有 **xperable**（j4nn 实现，CVE-2021-1931），它对日版 "unlock not allowed" 机型直接有效，且**不擦除 Sony DRM key**（比官方解锁码路线强）。
- 但 xperable 有两个硬前提：**bootloader 必须是 `LA2_0_P_114`**、**XFL 分区必须是老版本 `O_77`**。绝大多数机器出厂都不满足。
- 凑齐这两个前提需要 root 权限去刷底层分区，而锁机状态下唯一的 root 途径是 **bindershell**（同样是 j4nn 的工具，CVE-2019-2215），它又只支持一批**写死在偏移表里的 Oreo 固件版本**。
- 于是整个方案变成三环嵌套的版本匹配问题。**你的机器起点不同，需要的固件组合就不同**——网上教程"照抄必失败"的根源就在这里。
- 本机（SO-02K）验证过的完整组合见第 3.4 节，可直接对照；其他机型请先读第 3 节对号入座。

---

## 1. 背景：老路是怎么断的

日版 docomo 索尼机（SO-01K / SO-02K / SO-04J / SOV36 等）的特点：

- 官方服务菜单显示 `Bootloader unlock allowed: No`，索尼官网解锁页也不收录这些型号；
- 历史上最常见的途径是第三方 qUnlock 服务（服务器端利用索尼接口）；
- 该服务已停服，2026-11 实测确认无法再购买/使用。

替代路线即 xperable。它利用 CVE-2021-1931（Sony 定制 ABL 中 fastboot `download:` 命令的缓冲区溢出），在 bootloader 阶段拿到任意代码执行，直接执行 `oem unlock`——不需要索尼服务器，不需要解锁码。

**xperable 的额外好处**（j4nn 项目文档所述）：

- 解锁/回锁**不擦除 Sony DRM 设备密钥**；
- 回锁后可回到原厂状态（前提是 `persist` 分区没被刷坏）；
- 锁定状态下还能 `fastboot boot` 未签名的内核（可引导自签名 recovery，甚至锁定状态跑自制 ROM）。

---

## 2. 技术骨架：两个漏洞串成三个环节

```
锁机状态
   │
   ▼ ① bindershell（CVE-2019-2215，内核漏洞）
   │    条件：必须是它偏移表里写死的 Oreo 固件版本
   │    产出：临时 root shell
   │
   ▼ ② 在临时 root 下刷两个底层分区
   │    a) 用 newflasher 只刷最新 Pie 固件的 boot 目录 → ABL 变成 P_114
   │    b) dd 老版 xfl-o77.mbn → XFL 分区变成 O_77
   │
   ▼ ③ xperable（CVE-2021-1931，ABL fastboot 漏洞）
   │    条件：ABL = P_114 且 XFL = O_77
   │    产出：oem unlock，BL 解锁
   │
   ▼ ④ 正常刷第三方 ROM / Magisk
```

每一环都有自己的版本白名单，**任何一环版本不对，整条链就断**。这就是"排列组合"的实质。

---

## 3. 版本排列组合（核心章节）

### 3.1 xperable 的两个硬约束

**约束一：ABL 必须是 `LA2_0_P_114`**（Yoshino 平台：XZ Premium / XZ1 / XZ1 Compact）

xperable 的 exploit payload 是针对 P_114 的 LinuxLoader UEFI 模块做的内存布局计算。其他 ABL 版本（如本机出厂的 P_110）偏移完全对不上，工具直接不认。Tama 平台（XZ2/XZ3）对应目标是 `LA2_0_P_118`。

**约束二：XFL 必须是老版本 `LA1_1_O_77`**

这是最反直觉的一条。XFL 是索尼 Flashmode（绿灯）用的类 Linux 内核镜像，平时根本不参与 fastboot 启动。但索尼的 ABL 会校验 XFL 完整性，并因此影响 bootloader 的内存布局。**新版本 XFL 体积更大，把溢出用的 USB buffer 和 ABL 代码区之间的距离撑开了，溢出打不进代码区**——所以必须把 XFL 分区手动降回 O_77。而这个分区没有常规刷写入口，只能 root 后 `dd`。

> 顺带说明：Oreo 固件自带的 XFL 是 O_82，也不行。O_77 的 `xfl-o77.mbn` 要按 xperable 项目文档单独构建或获取。

### 3.2 bindershell 的版本白名单

bindershell（j4nn 的 renoshell 项目，CVE-2019-2215 实现）把内核符号偏移按 build 硬编码。**差一个版本号就崩溃/重启**。默认编译进二进制的支持列表（摘自其源码 `jni/offsets.c`）：

| 机型 | 固件版本 | 备注 |
|---|---|---|
| G8441（XZ1 Compact 全球版） | `47.1.A.8.49` | |
| G8441 | `47.1.A.16.20` | |
| G8341（XZ1） | `47.1.A.16.20` | |
| G8342（XZ1 双卡） | `47.1.A.16.20` | |
| G8141 / G8142（XZ Premium） | `47.1.A.16.20` | |
| G8343（XZ1 加拿大 Freedom） | `47.1.A.12.150` / `.205` | |
| **SO-01K（docomo XZ1）** | `47.1.F.1.105` | 日版 |
| **SO-02K（docomo XZ1 Compact）** | `47.1.F.1.105` | 日版，本文机型 |
| SOV36（au XZ1） | `47.1.C.9.106` | 日版 |
| SO-04J（docomo XZ Premium） | `47.1.F.1.105` | 日版 |

其源码里还有一个 `INCLUDE_MOST_LIKELY_NOT_WORKING_TARGETS` 编译块，包含 `G8441_47.1.A.2.324`、`G8341_47.1.A.2.324`、`G8342_47.1.A.2.281`、`G8141/G8142_47.1.A.3.254`——**作者自己标注"大概率不可用"**，网上有些教程把它们当成可用版本，照抄会失败。

### 3.3 判断你的机器该走哪条组合

决策顺序（每一步都有明确判据）：

```
① 机型和平台是什么？
   Yoshino（XZ Premium/XZ1/XZ1C，MSM8998）→ xperable target P_114
   Tama（XZ2/XZ3）                        → xperable target P_118（国际版可能需先降 bootloader 到 52.0.A.8.50）

② 当前固件是否在 bindershell 支持表里？
   是 → 直接拿临时 root，省去降级
   否 → 必须降级到表内版本（会清数据，先备份）

③ 刷最新官方固件的 boot 目录，把 ABL 升到目标版本（P_114 / P_118）
   （Tama 国际版例外：反而是降到 52.0.A.8.50 的 boot 目录）

④ dd 写入 O_77 XFL（Yoshino 必须；Tama 按其文档要求执行）

⑤ fastboot 跑 xperable → oem unlock
```

关键认知：**bindershell 支持的"降级目标版本"和 xperable 要求的"ABL 目标版本"是两件独立的事**。前者是 Oreo 时代的内核 build，后者是 Pie 时代的 bootloader。所以"降级 Oreo"和"升级 ABL 到 P_114"并不矛盾——先降 Oreo 拿 root，再单独刷 Pie 固件的 boot 目录升 ABL，两步各自独立完成。

### 3.4 本机（SO-02K）的完整组合

| 环节 | 本机选择 | 为什么 |
|---|---|---|
| 降级目标 | Oreo `SO-02K_47.1.F.1.105` | bindershell 偏移表里 SO-02K 只有这一个版本 |
| 临时 root | j4nn bindershell（CVE-2019-2215） | 锁机状态唯一 root 途径 |
| ABL 目标 | `LA2_0_P_114`（取自最新 Pie `47.2.B.5.38` 固件的 boot 目录） | xperable 只认 P_114；本机出厂 P_110 |
| XFL 目标 | `O_77`（xperable 配套 blobs 中的 `xfl-o77.mbn`） | 新 XFL 撑大内存距离，溢出失败 |
| 解锁工具 | xperable 1.1 | |
| 目标 ROM | LineageOS 21 microG（`lilac`） | docomo 硬件完整支持要到 A15；A14 需接受 NFC 不可用 |
| Root | Magisk 31.1 修补 boot.img | |

### 3.5 SO-02K 起始状态自查表

> **重要声明：下表只有本机实际走通的这条链（Pie `47.2.B.3.31` → Oreo `47.1.F.1.105` → P_114 → O_77）是实测；其他起始组合均为根据固件包和工具文档扩展推算，不保证正确。本表不是教程，照表操作导致的一切后果自负。**

| # | 起始状态 | ABL | XFL | bindershell | 还需做什么 | 验证状态 |
|---|---|---|---|---|---|---|
| 1 | Pie `47.2.B.3.31`（本机出厂） | P_110 | 非 O_77 | 不可用（Pie 内核） | 全量降级 Oreo `47.1.F.1.105` → #2 | 本机链路 |
| 2 | Oreo `47.1.F.1.105`（刚降级） | O_82 | 非 O_77（文档记为 O_82） | 可用 | root → 刷 Pie boot 目录到 P_114 → 重新 root → dd O_77 → xperable | 本机链路 |
| 3 | Oreo `47.1.F.1.105` + P_114 | P_114 | 非 O_77 | 可用 | root → dd O_77 → xperable | 本机链路 |
| 4 | Oreo `47.1.F.1.105` + P_114 + O_77 | P_114 | O_77 | 可用但不需要 | 直接 xperable | 本机链路 |
| 5 | Pie `47.2.B.5.38` | P_114 | 非 O_77 | 不可用 | 全量降级 Oreo 105 → #2 | 推算 |
| 6 | 其他 Oreo 版本（非 105） | 任意 | 任意 | 不可用 | 全量刷 Oreo 105 → #2 | 推算 |
| 7 | 任意系统 + P_114 + O_77 | P_114 | O_77 | 不需要 | 直接 xperable | 推算（仅 Oreo 105 实测） |
| 8 | 已解锁 BL | 任意 | 任意 | — | 跳过 xperable，直接刷 recovery/ROM | 推算 |

**读表注意**

- **验证状态**：`本机链路` 表示这台机器实际经过的状态；`推算` 表示没有实机验证，只按固件包和工具文档推导。
- **XFL 无法直接读**：普通 fastboot 下没有可靠命令读 XFL 版本，只能依据最后一次刷写记录；不确定就按“非 O_77”处理，重新 dd。
- **FTF 里没有独立的 XFL 文件**：因此“Oreo 包 XFL = O_82”无法从包内容直接核对，表中统一写“非 O_77”，只判断是不是 O_77。
- **全量 FTF 会重置 ABL**；XFL 是否随包回退无法从文件列表确认，保守按“需要重新 dd”处理。
- **行 5 的 P_114** 已从 `47.2.B.5.38` 的 `boot_delivery.xml` 核对，但它仍然需要 root 才能 dd O_77，所以不能直接跑 xperable。
- **行 2/3 的“重新 root”**：刷 bootloader 后设备会重启，临时 root 失效，需要重跑 bindershell。

**自查方法**

- 系统版本：`getprop ro.build.display.id`
- ABL：关机 → 音量上插 USB（蓝灯）→ `fastboot getvar version-bootloader`
- 解锁状态：服务菜单 `*#*#7378423#*#*` → Service info → Configuration
- XFL：无法直接读，按最后一次刷写记录判断

> **再次声明：只有本机这条链是实测；表中其他组合、以及表里没列出的组合，都不保证成功。刷机有风险，尤其涉及 `dd` 写 XFL 和刷 bootloader，请自行评估。**

---

## 4. SO-02K 实测流程（Windows，命令级）

> 环境假设：adb/fastboot 已就绪；FTF 固件已解出可用形式（FTF 本质是 ZIP）。**降级和刷 ABL 都会清数据，先备份。**

### 阶段 0：准备

- 电量 > 50%，数据线直插后置 USB 口
- fastboot 驱动：若插蓝灯模式电脑不识别（`VID_0FCE&PID_0DDE`），用 Zadig 装 WinUSB
- Flashmode 驱动（`VID_0FCE&PID_B00B`）需正常

### 阶段 1：降级 Oreo 47.1.F.1.105

1. 关机，按住**音量下**插 USB → 绿灯（Flashmode）
2. 在含完整 Oreo 固件的目录运行：

```
newflasher.exe
```

交互提示（newflasher v61）：`Press any key` 回车；GordonGate 驱动询问选 `n`；保留 userdata 选 `n`（反正后面要清）；TA dump 选 `n`（首次可 `y` 备份）；reboot mode 选 `p`（刷完关机）。
`update.xml not exist` 之类的警告可忽略。

3. 完成后开机，进开发者选项开 USB 调试。

### 阶段 2：bindershell 临时 root

```
adb push bindershell /data/local/tmp
adb shell
cd /data/local/tmp
chmod 755 ./bindershell
./bindershell
```

成功标志：

```
got root, start shell...
#
```

注意：机器重启后 root 即失效（这是正常的，exploit 是内存级的）。**阶段 4 写 XFL 前需要重新 root，重跑一遍即可。**

### 阶段 3：刷 P_114 bootloader（只刷 boot 目录）

1. 关机 → 绿灯 Flashmode
2. 准备目录（**boot 目录里的 `.ta` 文件必须保留，否则 bootloader 不会被写入**）：

```
pie-boot\
├─ newflasher.exe
└─ boot\
   ├─ boot_delivery.xml
   ├─ bootloader_X_BOOT_MSM8998_LA2_0_P_114_*.sin（三个）
   └─ Lilac_Docomo_XBootConfig_MiscTA.ta
```

3. 运行 `newflasher.exe`，完成后开机。
4. 验证：`fastboot getvar version-bootloader` 应显示 `LA2.0_P_114`。

### 阶段 4：dd 写入 O_77 XFL

1. 开机状态（重新过一遍阶段 2 拿 root），push 镜像：

```
adb push xfl-o77.mbn /sdcard
```

2. 在 bindershell 的 `#` 下：

```
dd if=/sdcard/xfl-o77.mbn of=/dev/block/bootdevice/by-name/xfl
sync
```

实测 dd 正常输出 `28462 blocks`，随后内核 panic 重启——**这是 exploit 副作用，写入已完成，属预期现象，不必惊慌**。

### 阶段 5：xperable 解锁

1. 关机 → 按住**音量上**插 USB → 蓝灯（Fastboot）
2. 先确认版本：

```
xperable.exe -B -U -4
```

期望输出第一行：

```
version-bootloader: 1306-5035_X_Boot_MSM8998_LA2.0_P_114
```

成功标志：

```
[+] Got LinuxLoader base addr ...
[+] LinuxLoader @ ... patched successfully ...
```

> **Windows 实测关键点**：Linux 下直接 `-4` 即可；Windows 下会报 `Error submitting URB: No such device`，必须加分块参数：
>
> ```
> xperable.exe -B -U -4 -b 0x100000 -t 30000
> ```
>
> 本机靠这个参数一次通过。

如果始终不出 `patched successfully`，按 xperable 自带文档的校准流程调 `-s`：

```
xperable.exe -v -V -B -U -s 0xf30080 -2
```

- `test2 not hit` → 增大 `-s`（如 `0xf60080`）重试
- `test2 succeeded: distance = 0xXXXXXX` → 用 `-s <distance+0x29d0> -4` 重跑
- 挂起无响应：长按电源+音量上 10 秒关机，重进 Fastboot（`xperable.exe -c reboot-bootloader -1` 可自动回）

3. 解锁：

```
xperable.exe -c "oem unlock Y" -1 -c reboot -1
```

### 阶段 6：刷 LineageOS 21

解锁后，本机实际走的是 TWRP 3.7.0_9-0（lilac 版）sideload：

```
fastboot flash recovery twrp-3.7.0_9-0-lilac.img
fastboot reboot recovery
# 进 TWRP 后：Advanced → ADB Sideload
adb sideload lineage-21.0-20261119-microG-lilac.zip
```

> 也可以按 LineageOS 官方文档走 boot-as-recovery（先刷 boot.img 后进 LOS recovery sideload）；本机实测走通的是 TWRP 这条路。

> 实测主机端 adb 在 46% 报 `adb: failed to read command: No error`，**但设备端实际安装成功**。以设备屏幕和能否进系统为准，别急着判定失败。

### Root（可选）

```
# 手机上用 Magisk App 对 LOS 的 boot.img 做"选择并修补"
fastboot flash boot magisk_patched-xxxxx.img
```

注意两点：
- Magisk 31.x 起，`adb shell su` 需要先在 App 的"超级用户"页把 **Shell** 加进授权列表，否则报 `su: request rejected`；
- 系统更新后要用新 boot.img 重新修补。

---

## 5. 实测坑表

| 现象 | 原因 | 处理 |
|---|---|---|
| fastboot/xperable 报 `Error submitting URB: No such device` | Windows 下 USB 单次传输过大 | 加 `-b 0x100000 -t 30000` |
| bindershell 跑错版本直接崩溃/重启 | 偏移按 build 写死 | 严格对表选固件，差一个小版本号都不行 |
| dd XFL 后 `Kernel panic` 重启 | exploit 副作用 | 看到 blocks 输出即已写入完成，继续 |
| 解锁后开机闪两把锁、循环重启 | 解锁改变加密状态，旧系统解不了 `/data` | 正常现象，直接刷 LOS 并格式化 data |
| sideload 46% 报 `failed to read command` | 主机端读响应失败，设备端可能已装完 | 以设备实际状态为准 |
| 刷机后 `adb devices` 显示 `offline` | 授权状态卡住 | 撤销 USB 调试授权，重新允许 |
| newflasher 提示 `update.xml not exist` | 固件目录本来就没有 | 忽略 |
| Magisk 31 拒绝 `adb shell su`（`request rejected`） | 新版默认不授权 Shell | 超级用户页 → 加号 → 勾选 Shell |
| 阶段 3 忘留 `.ta` 文件 → bootloader 没刷进去 | newflasher 依赖 XBootConfig MiscTA | 检查 boot 目录完整性 |

---

## 6. 风险与救砖边界

| 操作 | 风险级别 | 说明 |
|---|---|---|
| newflasher 刷官方 FTF（完整或 boot 目录） | 低 | 官方签名包，失败可重刷 |
| dd XFL / 写 bootloader | **最高** | 写错或断电可能硬砖，只能 EDL/测试点 |
| xperable | 中高 | 中断可能砖，保证供电和线材 |
| 刷第三方 ROM | 低 | 官方 FTF 可随时救回 |

**救砖底线**：只要还能进绿灯 Flashmode，就能用官方 FTF 通过 newflasher 救回。连 Flashmode 都进不去才是真砖。

**留后路**：xperable 支持回锁，且不擦 DRM key。但注意：回锁不会恢复已丢失的 DRM 功能；`persist` 分区一旦刷过"空"内容，硬件证明（attestation）也回不来。

---

## 7. 参考与致谢

> 本文全部技术基础来自以下项目与记录，正文为阅读体验不插链接，统一列于此。**再次致谢 j4nn（两个漏洞的发现与工具实现）与 zenzaburoh（日文实操记录）**，没有他们的公开工作，本机不可能解锁。

**漏洞与工具（GitHub）**

- xperable（CVE-2021-1931，j4nn）：`https://github.com/j4nn/xperable`
- renoshell / bindershell（CVE-2019-2215，j4nn）：`https://github.com/j4nn/renoshell/tree/CVE-2019-2215`
  - bindershell 支持版本表（源码）：`https://github.com/j4nn/renoshell/blob/CVE-2019-2215/jni/offsets.c`

**XDA 原帖**

- xperable（XZ1C / XZ1 / XZP，CVE-2021-1931）：`https://xdaforums.com/t/xz1c-xz1-xzp-xperable-xperia-abl-fastboot-exploit-cve-2021-1931.4771931/`
- bindershell 临时 root（含 Magisk setup，CVE-2019-2215）：`https://xdaforums.com/t/xz1c-xz1-xzp-temp-root-exploit-via-cve-2019-2215-including-magisk-setup-locked-bl.4046641/`
- Newflasher（Xperia 命令行线刷工具）：`https://xdaforums.com/t/tool-newflasher-xperia-command-line-flasher.3619426/`

**其他社区**

- 4PDA 索尼刷机主题（俄文，资料丰富）：`https://4pda.to/forum/index.php?showtopic=847241&st=7880`
- 日文实操记录（本文流程的重要参照，zenzaburoh）：
  - 主流程：`https://zenzaburoh.hatenablog.com/entry/2026/05/29/010109`
  - boot_delivery / `.ta` 文件说明：`https://zenzaburoh.hatenablog.com/entry/2026/06/08/093054`

**固件与 ROM**

- Xperia 固件存档（archive.org）：`https://archive.org/download/xperia-firmware/`
- LineageOS for microG（lilac 官方构建）：`https://download.lineage.microg.org/lilac/`
- LineageOS 官方（lilac 设备页）：`https://wiki.lineageos.org/devices/lilac/`
- TWRP（lilac）：`https://dl.twrp.me/lilac/`
- Magisk（topjohnwu）：`https://github.com/topjohnwu/Magisk`

---

## 8. 文件哈希自查表

> 哈希仅对应下表列出的**确切版本**。换版本、换镜像后请重新计算核对，不要拿这张表去校验别的文件。

**校验命令**

Windows（CMD）：

```
certutil -hashfile 文件名 SHA256
```

Windows（PowerShell）：

```
Get-FileHash -Algorithm SHA256 文件名
```

Linux / macOS：

```
sha256sum 文件名
# 官方 .sha256sum 文件可直接校验
sha256sum -c lineage-21.0-20261119-microG-lilac.zip.sha256sum
```

**SHA256 表**

| 文件 | 版本 / 用途（大小） | 来源 | SHA256 | 核对状态 |
|---|---|---|---|---|
| `SO-02K_47.1.F.1.105_1311-8845_R14B.ftf` | Oreo 降级包（2.57 GB） | archive.org | `5e3b0bbd2f4651793deb3c3b9f28653be90617eb70605c6532cfdb7dc9992840` | 本机计算 |
| `SO-02K_47.2.B.5.38_1311-8845_R11C.ftf` | Pie，提供 P_114（2.73 GB） | archive.org | `57339f62aead1cf5b6cc69b003893ed9fc87e98e2b7b44f694d4321f4e22e01e` | 本机计算 |
| `lineage-21.0-20261119-microG-lilac.zip` | LOS 21 microG ROM（1.02 GB） | download.lineage.microg.org | `42c86458c616539212b1c3e7b760c740b1765721da3794c98b7e2de864ac19ce` | 官方核对 ✓ |
| `lineage-21.0-20261119-microG-lilac-boot.img` | LOS boot / Magisk 修补用（17.5 MB） | download.lineage.microg.org | `2ad7e3c0c5b017425c2a5472f60378b019b950ba8664807bed9bbe99717e273f` | 官方核对 ✓ |
| `lineage-21.0-20261119-microG-lilac-recovery.img` | LOS recovery（27.9 MB） | download.lineage.microg.org | `97e3041bd9ba3e05c809f92ff505718a3af98f1625016cf2fa08f8b8d0259a96` | 官方核对 ✓ |
| `twrp-3.7.0_9-0-lilac.img` | TWRP 3.7.0_9（33.6 MB） | dl.twrp.me | `b1a3793f1a004a696c7a0c05617e71e9573cc555ccb27d04f15b8e121aac7ec7` | 官方核对 ✓ |
| `xperable-1.1.zip` | 解锁工具（2.05 MB） | GitHub j4nn/xperable | `ad17cc26425b5b730ab04e59bbbcaff8d912e58aebb8693bbaa1fa3c50787f38` | 本机计算 |
| `xperable-blobs-xz1.zip` | LinuxLoader / xfl-o77（11.9 MB） | GitHub j4nn | `7b1b03a81e1639c8571e883518250e5bb414cf6f05e5e9798928fa15ac5bfee2` | 本机计算 |
| `bindershell-v2.zip` | 临时 root（8.3 KB） | GitHub j4nn/renoshell | `4855c6e2967397bc57ec76037a1839c821ee8b2244bbbe8f0a5f85d68c6445b0` | 本机计算 |
| `newflasher_v61.zip` | 线刷工具（3.73 MB） | XDA | `85e45ace06f91d5ccf3528be4df43632d894bcbe9284135b1e976006aa60f674` | 本机计算 |
| `Magisk-v31.1.apk` | Root（10.2 MB） | GitHub topjohnwu/Magisk | `89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7` | 本机计算 |

**核对状态说明**

- **官方核对 ✓**：与官方发布的 `.sha256sum` / `.sha256` 文件逐字比对一致（LOS 三件、TWRP）。
- **本机计算**：仅记录本机下载文件的哈希，未取得对应官方校验文件。它可用于确认你手上的文件与本文记录的是同一份（前提是你信任本文记录），不能单独证明文件来源可信。
- FTF 的 archive.org 条目页面提供 MD5/SHA1 元数据，但 archive.org 未提供独立的 SHA256 文件，因此表中为“本机计算”。
- GitHub 资产（xperable、blobs、bindershell、Magisk）与 XDA 的 newflasher 均未发布独立 SHA256 文件，表中为“本机计算”。

---

*本文为 2026-12 SO-02K（docomo XZ1 Compact）实测心得，不是教程。工具与固件版本会随时间变化，动手前请以各项目仓库当前文档为准。刷底层分区有硬砖风险，量力而行，照抄后果自负。*
