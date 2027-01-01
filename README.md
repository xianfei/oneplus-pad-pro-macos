<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<div align="center">

# 一加平板 Pro 运行原生 macOS

一加平板 Pro `OPD2404` 搭载骁龙 8 Gen 3 处理器，现可裸机原生运行 macOS 27.3，采用原生 16 KiB 内存页与零 Vulkan Adreno 750 `Metal 3` 硬件加速，支持 144 Hz 广色域内屏、USB-C 外接 4K 双屏显示、67W SUPERVOOC 闪充、磁吸双模键盘与压感手写笔。

不是虚拟机、远程桌面或模拟器：macOS 的 XNU 内核直接运行在平板硬件之上。

![release](https://img.shields.io/github/v/release/xin1104/oneplus-pad-pro-macos?include_prereleases&label=release&color=orange) ![macOS](https://img.shields.io/badge/macOS-27.3%20(26C62)-lightgrey) [![license](https://img.shields.io/badge/license-BSD--2--Clause--Patent-blue)](LICENSES/) [![QQ 交流群](https://img.shields.io/badge/QQ%20群-904586236-12B7F5?logo=tencentqq&logoColor=white)](#交流与反馈)

**简体中文** | [English](README.en.md)

[亮点](#亮点) · [支持状态](#支持状态) · [实机性能参考](#实机性能参考) · [安装](#安装) · [常见问题](docs/FAQ.md) · [更新记录](CHANGELOG.md) · [工作原理](#工作原理) · [交流与反馈](#交流与反馈) · [致谢](#致谢) · [许可](#许可)

<br />

<img src="docs/images/macos-desktop-preview.jpg" alt="一加平板 Pro 原生运行 macOS 27.3 实机桌面" width="820" />

</div>

> **预览版**：涉及分区调整与底层引导操作存在数据丢失风险，操作前请务必全量备份平板数据，并阅读文末[免责声明](#免责声明)。

当前已完成实机全链路验证的机型为 **一加平板 Pro 国行版 `OPD2404`**，硬件规格为 16 GB + 512 GB、骁龙 8 Gen 3 `SM8650` 平台；同型号 **8 GB / 12 GB / 16 GB 及第三方 24 GB 扩容版内存**、**128 GB / 256 GB / 512 GB 及 1 TB 扩容版存储** 以及海外同板 **OnePlus Pad 2 `OPD2403`** 均已接入硬件项目号、动态分区与运行时显存和压缩池自适应分级，尚未经维护者逐台实机验证的配置请在操作前先做只读体检。

## 亮点

- **原生 16 KiB 内存页裸机运行**：XNU 内核以原生 16 KiB CPU 页直接驱动硬件，不经过虚拟化层；6 颗性能核与 2 颗能效核共八颗 CPU 核心全部启用，保留 Apple 原装 System / Preboot / Cryptex 卷零用户态修改。
- **零 Vulkan 原生 Metal 3 图形加速**：基于上游 `NativeMetal` 结合并行着色器编译与 Mesa `ir3` 优化，构建纯原生 Adreno 750 图形管线并由系统识别为 `Metal 3`，支持全程零错误 `UBWC 4.0` 硬件压缩直扫、通过 `MTL_HUD_ENABLED=1` 开启 Apple Metal 性能浮层以及 3D 硬件渲染。
- **144 Hz 硬件夜览内屏与 USB-C 4K 双屏**：12.1 英寸 `3000×2120` 3K 内屏支持 30 / 48 / 50 / 60 / 90 / 120 / 144 Hz 七档原生刷新率、硬件级夜览暖色温、非缩放硬件图层翻转与原生亮度调节；支持经 USB-C DisplayPort AltMode 输出最高 4K 外接显示器与外接音频。
- **完整键鼠笔、半屏触控键盘与状态栏控制中心**：支持多点触控、虚拟触控板模式、压感与倾斜主动手写笔及磁吸无线充电；官方磁吸键盘支持有线 Pogo 与蓝牙约 1 秒双模切换、五指触控板与打字防误触；裸机提供可开关且跨重启记忆设置的半屏触控键盘与系统软键盘 `pad-osk`、状态栏控制面板 `PadCompanion` 与四向自动旋屏服务 `pad-rotated`。
- **67W 超级闪充、影音与完整系统生态**：支持 67W SUPERVOOC 超级闪充与电池养护上限、6 扬声器旋屏动态声道外放与内置双麦、4K 视频硬解与 H.264/HEVC 硬编、前后双摄且后摄支持自动对焦、原生 `en0` Wi-Fi 与蓝牙音频、SMB 共享，可登录 Apple 账户使用 App Store、iCloud 与 Apple Music。
- **直连 UFS 4.0 双系统共存、一键装机与在线更新**：启用 UFS 4.0 多队列并发读写与内联加密加速，支持保留原厂 Android 数据的 F2FS 在线无损缩容、Windows/macOS/Linux 免 Linux 主机一键引导、macOS 内免退回 Android 直接在线升级与「重刷最新版」、双向安全回滚及一键恢复原厂 Android。

## 支持状态

✅ 支持　🟡 部分支持　❌ 暂不支持

### 系统与性能

| 状态 | 功能 | 说明 |
| :---: | --- | --- |
| ✅ | 系统 | macOS 27.3 `26C62`，原生 16 KiB 页，开机直达桌面；支持运行 arm64 应用、ad-hoc 签名应用、本地账户改密与 SMB 网络共享 |
| ✅ | 处理器与内存 | 八核全开，支持 4 域 CPU / L3 / DDR / LLCC 动态调频与带宽投票；16 GB 机型可用物理内存约 14.33 GiB |
| ✅ | 存储 | 直连 UFS 4.0，支持 MCQ 多队列与 ICE 硬件加密，向系统明确宣告为内置固定磁盘；APFS 数据在重启后持久化保留 |
| ✅ | Apple 账户与服务 | 软件密钥袋支持通过密码加受信任设备或短信验证码登录 Apple 账户，支持在 App Store 下载原生 `arm64` 及通用架构 Mac 应用，可用基础 iCloud 同步、推送与含加密流播放的 Apple Music；不支持 Passkey 通行密钥弹窗、仅限 iPhone/iPad 的移动应用及依赖 Apple 安全芯片的高级数据保护 |
| ✅ | 多系统切换与防变砖 | 支持与原厂 Android 双系统共存，提供 `Stage 0` 音量下直通 Android、支持音量键、电源键与外接键盘选卡的 UEFI 3K 双语大卡片启动菜单、`EFI/PREV/` 自动回退守卫、在线更新器 `--rollback` 一键双向安全回滚、活动引导槽启动成功持久化标记，以及 macOS 右上角状态栏 `PadCompanion` 底部一键切换 Android、启动菜单或 Fastboot |
| ✅ | 装机、升级与恢复 | 提供电脑端免 Linux 一键引导安装，支持双系统与“纯 macOS 单系统空间最大化”布局、保留原厂 Android 数据的 F2FS 在线无损缩容、USB 缓存推送，以及已装双系统下“保留 Android 数据仅干净重装 macOS”维护模式；安装完成后可在 macOS 内直接在线无损更新，或通过 `--reinstall` 执行「重刷最新版」并自动备份旧版至 `EFI/PREV/`，同时具备 A/B 活动槽自动跟随、未合并 OTA 快照安全拦截及一键恢复原厂 Android |
| ❌ | 系统 OTA、FileVault、x86 应用 | 暂不支持苹果系统在线更新、全盘加密与 Rosetta x86 转译，且已默认屏蔽无效的系统更新通知红点 |

### 显示与输入

| 状态 | 功能 | 说明 |
| :---: | --- | --- |
| ✅ | 内屏与图形 | Adreno 750 零 Vulkan `NativeMetal` 提供 `Metal 3` 硬件加速，3000×2120 分辨率支持 30~144 Hz 七档刷新率，提供 150%、175%、200%、225%、250% 五档 Retina HiDPI 缩放且默认 200%，支持静止空闲 30 Hz 自适应降频与提笔自动降 120 Hz 防断触、2700–6500K 硬件级夜览暖色温并兼容系统夜览与状态栏快捷切换，同时具备 8 位 SDR 输出、非缩放硬件图层翻转与 `UBWC 4.0` 压缩扫描 |
| ✅ | 外接显示器 | 支持 USB-C DisplayPort AltMode 最高 4K 双屏输出、8 位 SDR 模式、断链重训练、分辨率切换与 DP 外接音频 |
| ✅ | 亮度与合盖 | 原生控制中心与快捷键 11-bit 背光调节；支持霍尔磁吸皮套合盖熄屏与开盖唤醒 |
| ✅ | 触控屏与手写笔 | 支持多点触控与具备压感、倾斜识别及侧键的主动手写笔，涵盖手写笔磁吸无线充电、合盖禁触控误唤醒与息屏点触亮屏开关；内置纯平板虚拟触控板模式，支持原生多点手势与轻点点击自适应并可在状态栏一键切换 |
| ✅ | 官方键盘与触控板 | 支持有线 Pogo 触点与无线蓝牙双模约 1 秒自动切换、唤醒重握手、五指原生触控板手势、可在状态栏三档免密调节的双模打字防误触、Mac 键位归位、`Search/Fn + ~` 快捷 `Esc` 映射及配件电量与充电状态上报 |
| ✅ | 屏幕软键盘与顶栏控制 | 提供事件驱动自动屏幕软键盘 `pad-osk`，覆盖登录界面、锁屏与桌面会话；桌面默认提供可停靠或悬浮的半屏触控键盘，支持在状态栏独立开关切换回系统虚拟键盘，并跨重启记住形态、布局、位置与开关偏好，连接实体键盘时自动隐藏；右上角状态栏控制面板 `PadCompanion` 集成电量、充放电功率与快充协议、CPU 频率与温度、GPU 温度、手写笔电量、内存与刷新率实时概览，提供节能、均衡与性能三档性能模式、电池养护上限、默认关闭且可设为 10 秒、30 秒或 60 秒的息屏自动深睡、直触与触控板模式切换、关、标准与加强三档打字防误触、息屏点触亮屏、保持唤醒、自动旋屏锁、夜览暖色温、后置手电筒亮度、鼠标与触控板独立反转滚动、软键盘与半屏键盘开关、关机与切换系统窗口恢复选项、启动静默更新检查开关、一键导出只读诊断报告、支持可选 Ed25519 验签的在线更新与「重刷最新版」以及双系统一键切换 |
| 🟡 | 自动亮度与四向自动旋屏 | 内核已将环境光传感器接入系统背光调节链路；提供四向自动旋屏服务 `pad-rotated`，支持触控和手写笔坐标自动旋转同步、有线磁吸键盘吸合强制横屏与状态栏一键锁定旋屏；不同光照与实机场景持续校准中 |

### 网络与外设

| 状态 | 功能 | 说明 |
| :---: | --- | --- |
| ✅ | Wi-Fi | WCN7850 原生 `en0` 支持 2.4 GHz 与 5 GHz 频段的 Open、WPA2 和 WPA3-SAE 联网、macOS 顶栏菜单与控制中心图形化自由开关切网、装机 Wi-Fi 自动移交系统钥匙串，以及深度睡眠优雅下电与唤醒自动重连 |
| ✅ | 蓝牙 | 原生蓝牙栈支持经典蓝牙、低功耗蓝牙配对、官方键盘双模切换与支持 A2DP 和 HFP 的蓝牙耳机音频 |
| ✅ | USB-C 外设 | 支持 USB-C 双口主机电源树、OTG / DRP 主机模式、5 V 对外供电及常规 USB 键鼠、声卡、存储与扩展坞枚举 |
| ✅ | 震动反馈 | 板载线性马达驱动已接入 |
| 🟡 | AirDrop | 原生 AWDL 隔空投送支持按需启用并已初步适配，仍待实机完整验证 |

### 电源

| 状态 | 功能 | 说明 |
| :---: | --- | --- |
| ✅ | 温控与休眠 | 44 路片上温控传感器接入系统；支持处理器 PSCI C4 深度空闲节能与平台级 `s2idle` 深度睡眠稳定唤醒 |
| ✅ | 电池与充电 | 支持 67W SUPERVOOC 超级闪充、普通 9 V PD / QC 充电、满电与高负载充电旁路、电池高温保护，以及 60%–100% 电池养护上限保护，可在状态栏一键切换 80%、90% 或 100% 并带有 3% 滞回保护 |
| ✅ | 低电量联动与掉电保护 | 由电源守护进程 `pad-powerd` 提供节能、均衡与性能三档动态调频及高温自动回退，自动监听系统“低电量模式”无损联动 Adreno 750 GPU 性能档位同时保留动态刷新率，并在退出时精准还原；内置默认关闭的息屏自动深睡守护，自动避让防休眠断言、外接显示器与握手期、活跃 USB 外设与在线更新写盘；电量低至 `<= 3%` 且连续放电确认时提前同步文件系统缓存并触发保护性睡眠，防止 APFS 卷硬掉电损坏 |

### 影音

| 状态 | 功能 | 说明 |
| :---: | --- | --- |
| 🟡 | 扬声器与音频输入 | 6 扬声器 48 kHz 原生外放，支持 0°/90°/180°/270° 四向旋屏动态声道重映射、中低音量响度曲线补偿及音量与静音状态持久化；板载内置双麦克风采集、DisplayPort 外接音频输出与 USB 外接声卡可用；USB-C 模拟耳机实机听音仍待验证 |
| ✅ | 视频硬解与硬编 | 支持 H.264 与含 4K 10-bit 在内的 HEVC 硬件解码，并通过 VideoToolbox 提供 H.264 与 HEVC 硬件编码 |
| 🟡 | 相机与手电筒 | 前后双摄像头已接入系统 UVC 且后摄支持自动对焦；支持 4 通道后置闪光灯，提供状态栏滑动调节与 `pad-torch` 命令行手电筒亮度、定时控制及系统休眠自动熄灯保护；自带 Photo Booth 因滤镜编译插件差异仍会闪退 |

## 实机性能参考

以下为基于上游 `v519` 图形与内核基线在一加平板 Pro `OPD2404` 16 GB + 512 GB 机型上运行 macOS 27.3 `26C62` 144 Hz 模式的实机验收表现；全程 17.3 万次 `UBWC` 硬件检查零错误、零 GPU 故障、零 WindowServer 报错，完整细则见 [GPU 与性能验收标准](docs/gpu-acceptance-criteria.md)：

| 实测项 | 实机参考结果 |
| --- | --- |
| 《赛博朋克 2077》内置基准，`1024×724` FSR2 | 平均 `42.08 FPS`，峰值 `59.55 FPS`，支持原生 Metal HUD |
| 3DMark Steel Nomad Light / Wild Life Extreme | 连续热态 `11.61 FPS` / `20.80 FPS`，冷机峰值 `12.47` / `26.63 FPS` |
| Safari / WebKit 浏览器基准 | Speedometer 3.1 `18.7`；MotionMark 1.3 `1,817.20 @ 60fps` |
| Geekbench 6.7.1 & 7-Zip 26.06 | Metal GPU `8/8`、CPU `32/32` 全项通过；7-Zip 单核约 `6,583 ~ 6,730 MIPS`，8 核约 `34,926 ~ 38,267 MIPS` |
| 本地大模型推理 `llama.cpp` Qwen2.5-1.5B Q4_K_M | Metal 推理 `14.99 ~ 15.39 t/s` pp512，与 CPU 多线程均零报错稳定运行 |

## 安装

如果你习惯使用 AI 编程助手，可以直接把下面这行发给它，详情见 [AI 助手安装、升级与恢复契约](docs/AGENT-INSTALL.md)：

```text
请先完整阅读 https://raw.githubusercontent.com/xin1104/oneplus-pad-pro-macos/main/docs/AGENT-INSTALL.md ，再按其中安全规则协助我检查设备、预览计划并执行操作。
```

### 准备

- **一加平板 Pro 国行版 `OPD2404`**，支持 128 GB / 256 GB / 512 GB 及第三方 1 TB 扩容版且总可用存储不低于 100 GiB，内存覆盖 **8 GB / 12 GB / 16 GB** 及第三方 **24 GB** 扩容版，并已解锁 Bootloader；海外版 **OnePlus Pad 2 `OPD2403`** 为社区实验性识别，安装器会自动校验机型与项目号
- 一台运行 Windows、macOS 或 Linux 的电脑，无需专门准备 Linux 主机，装有 Google Platform-Tools 的 `fastboot` 与 `adb` 以及 **Python 3.11+**，另配一根稳定的 USB-C 数据线
- 可以正常上网的网络环境：引导脚本将按需拉取约 13 GiB 的 Apple 官方系统文件，国内 CDN 直连即可满速，同时拉取与当前仓库 `VERSION` 对应的约 140 MiB Release 板级驱动归档；如需指定其他版本可传入 `--version`，且 macOS 安装完成后支持直接在线更新
- 充电器：电量低于 **30%** 且未接充电器时拒绝写入，接充电器时不得低于 **15%**，完整要求见[安装指南](docs/INSTALL.md)

### 安装步骤：电脑端一键引导，保留原有 Android 数据无损缩容与 USB 推送

平板保持 **Android 开机解锁状态** 并开启 USB 调试，如需保留加密数据进行在线缩容则需先具备 Magisk / KernelSU / APatch Root 授权，然后连接电脑执行：

```powershell
# Windows 免 Linux（需 Python 3.11+，首次运行前执行一次 python -m pip install cryptography zstandard）
.\install-windows.bat

# 只读预览安装计划（不重启、不写盘；未配置代理时默认直连，有系统代理时自动复用）
pwsh -File scripts\win_install.ps1 -Action install -DryRun
```

```sh
# macOS / Linux 统一入口（同样支持无损升级 --action upgrade 与恢复原厂 --action restore）
python3 scripts/pad_install.py bootstrap --action install --mode host-usb --dry-run
python3 scripts/pad_install.py bootstrap --action install --mode host-usb
```

> 安装完成后，后续新版内核、驱动与用户态组件**无需重新走装机流程，也无需退回 Android**，可直接在 macOS 内通过状态栏控制面板 `PadCompanion` 一键检查并在线无损更新。

### 首次进入 macOS：默认账户密码、切回 Android 与在线升级

#### 1. 默认管理员账户与待机锁屏说明

- **默认管理员用户名**：`pad`
- **默认登录与管理员授权密码**：`oneplus`
- **自动登录与待机锁屏**：首次装机默认开启**开机自动登录直达桌面**；若在装机交互菜单或命令行中自定义了用户名和密码，请以自定义信息为准。当平板长时间闲置熄屏进入待机锁屏页并出现“输入密码”框时，输入 `oneplus` 或你的自定义密码即可解锁；未接外接键盘时锁屏页会自动弹出系统屏幕键盘。建议首次进入桌面后在“终端”执行 `passwd`，或前往“系统设置 → 用户与群组”修改个人密码，也可在“系统设置 → 锁定屏幕”按需调整唤醒输入密码的等待时间。

#### 2. 从 macOS 重启切回 Android 的方法

- **方法一，桌面一键切换，推荐**：点击 macOS 桌面右上角状态栏的 **控制面板图标 `PadCompanion`**，点击底部 **“Android”**，也可直切 **“启动菜单”** 或 **“Fastboot”**，确认后即可优雅重启切回原厂 Android；确认弹窗内可按需勾选「再次登录时重新打开窗口」，默认关闭并记忆偏好。
- **方法二，重启选单或命令行**：点击左上角 ` → 重新启动…`，或在终端执行 `sudo /private/var/ngpu/bin/boot-switch next android`，开机进入 3K 双系统启动菜单后用音量键选中 **`Android`** 并按电源键确认。
- **方法三，锁屏无键盘或系统无响应时强制切回**：**长按物理电源键约 8～10 秒**强制重启；重新亮屏进入 3K 双系统启动菜单后，按 **音量键** 切换至 **`Android`**，再按 **电源键** 确认。
- **方法四，硬件级最高优先级直通**：关机或重启黑屏瞬间**持续按住物理“音量下键”**，`Stage 0` 将直接跳过 UEFI 与 macOS，直启原厂 Android。

#### 3. 免退回 Android 的无损升级方式

后续升级新版内核、驱动与用户态组件**无需退回 Android**，全程自动将旧版正常引导备份至 `EFI/PREV/` 并保留全部 macOS / Android 个人数据：

- **平板 macOS 内直接在线更新，免电脑、推荐**：支持直接从 GitHub 在线检查并拉取更新，提供正式版与预览版通道，并可在控制面板中按需关闭启动静默检查。联网状态下点击右上角状态栏 `PadCompanion` → **“检查更新”**，发现新版本后即可一键在线升级；当前已是最新版本时也支持**「重刷最新版」**，一键清理缓存后完整重下覆盖。全程自动缓存官方签名 Python 运行时、本地预链接组装并备份 `EFI/PREV/`，保留全部个人数据，重启即生效。
- **电脑端直接向运行中的 macOS 平板推送更新**：在 macOS“系统设置 → 通用 → 共享”打开“远程登录”后，电脑直接运行：
  ```sh
  # macOS / Linux（Windows 可使用 pwsh -File scripts\win_install.ps1 -Action upgrade -MacosHost <平板IP>）
  python3 scripts/pad_install.py push-macos --host <平板局域网IP> --reboot
  ```

### 进阶指南与从源码构建

多系统切换、高版本 ColorOS 安全降级防回滚预检、保留数据无损升级、一键恢复原厂 Android 与底层构建细节请查阅：

- **安装、降级准备、多系统切换与恢复指南**：[docs/INSTALL.md](docs/INSTALL.md)
- **常见问题与排障指南**：[docs/FAQ.md](docs/FAQ.md)
- **AI 助手安装、升级与恢复契约**：[docs/AGENT-INSTALL.md](docs/AGENT-INSTALL.md)
- **版本更新记录**：[CHANGELOG.md](CHANGELOG.md)
- **交叉编译工具链与签名工具**：[toolchain/README.md](toolchain/README.md)
- **USB 有线部署、日志采集与恢复**：[docs/usb-and-device-debugging.md](docs/usb-and-device-debugging.md)
- **无线调试与远程切换**：[docs/wireless-debugging.md](docs/wireless-debugging.md)
- **内屏显示与图形栈记录**：[docs/caihong-dpu.md](docs/caihong-dpu.md)

在 Linux 主机上从源码完整交叉编译原生 16 KiB `arm64e` 内核与审计发布目录：

```sh
# 连机只读体检与原厂 OTA 防回滚（ARB）基线预检
python3 scripts/pad_install.py inspect
python3 scripts/pad_install.py baseline-check --ota <payload.bin-or-img-dir>

# 编译原生 16 KiB 内核与离线合规校验
UNIXNU_TOOLCHAIN=.cache/pad-toolchain python3 scripts/build_pad_storage_kernel.py \
  --direct-ufs --edge-scheduler --gop-display --dpu-commit-active \
  --backlight-pm --dpu-fence-gate --a750-graphics \
  --a750-upstream sources/UniXNU/drivers/Adreno740 \
  --a750-cp-timestamps --wifi-stack --bluetooth --iris33
python3 scripts/build_pad_release.py --help
python3 scripts/pad_prebuilt.py verify <release-dir>
python3 scripts/upstream_pins.py check-lock
python3 tools/build_installer_rootfs.py --check-lock
```

## 工作原理

```text
一加平板 Pro（OPD2404 / OPD2403 · 骁龙 8 Gen 3）
│  原厂引导程序 XBL → ABL（已解锁，跟随 A 或 B 槽，通过双表验证后标记启动成功）
│
└─▶ Stage 0 前置双系统引导（驻留活动槽 boot 分区，完整内嵌原厂 Android 内核镜像）
     ├─▶ 按住音量下 / 状态栏选择 Android ──▶ 零损耗直启原厂 Android
     └─▶ 默认启动 / 音量上进入启动菜单 ──▶ 板级 UEFI（caihongPkg + EFI/PREV 回退守卫）→ DarwinBoot
          └─▶ 读取 UFS unixnu-boot 载荷（预链接内核、每机设备树、信任缓存、NativeMetal 驱动包）
               └─▶ XNU（原生 16 KiB 页 arm64e）+ Apple 保留内核扩展 + OPD2404 板级驱动
                    └─▶ 挂载直连 UFS APFS（unixnu-root + unixnu-data）→ macOS 27.3 桌面
```

### 仓库分层与目录说明

| 层级 | 路径 | 职责 |
| --- | --- | --- |
| 板级配置与记录 | `board.toml`、`feeds.toml`、`porting.toml`、`configs/`、`dts/` | 设备配置、上游源锁定、内核配置与板级设备树 |
| 引导与安装环境 | `boot/`、`firmware/`、`installer/`、`userland/` | `Stage 0` 引导器、Project Mu UEFI、双系统安装事务引擎与 macOS 伴侣服务 |
| 内核驱动与补丁 | `package/`、`patches/`、`drivers/` | SM8650 / OPD2404 内核驱动、XNU 与 Mesa 补丁序列及原生音频/图形组件 |
| 工具链与主机脚本 | `toolchain/`、`scripts/`、`tools/`、`tests/` | 隔离版 Linux arm64e 编译器、内核预链接、构建打包与全量测试套件 |
| 文档与合规 | `docs/`、`LICENSES/`、`NOTICE`、`CONTRIBUTING.md`、`SECURITY.md` | 安装与调试手册、验收标准、开源归属、贡献规范与安全说明 |

参与贡献请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)；安全边界与漏洞报告请见 [SECURITY.md](SECURITY.md)。

## 交流与反馈

欢迎通过 [GitHub Issues](https://github.com/xin1104/oneplus-pad-pro-macos/issues) 提交缺陷报告与日志，也可以加入 QQ 交流群反馈使用体验、交流适配进展：

- **QQ 交流群**：`904586236`

<p>
  <img src="docs/images/qq-group-qr.jpg" alt="一加平板 Pro macOS QQ 交流群 904586236" width="240" />
</p>

## 致谢

本项目站在开源社区多位开发者的成果之上，特此致谢：

- [**breezeczz/UniXNU-caihong**](https://github.com/breezeczz/UniXNU-caihong)：提供早期开源阶段的一加平板 Pro `OPD2404` 原生 16 KiB 页 macOS 27.3、Adreno 750 `NativeMetal`、DPU 10.0、USB-C 外接显示与全套核心硬件驱动底座；
- [**UniXNU**](https://github.com/UniXNU/UniXNU) 与 [**NativeMetal**](https://github.com/UniXNU/NativeMetal)：提供跨设备通用框架、XNU 补丁、DarwinBoot 与零 Vulkan Metal 编译器栈；
- [**yzddmr6/onepluspad-2pro-macos**](https://github.com/yzddmr6/onepluspad-2pro-macos)：提供成熟的工程文档范式、一加平板外设参考及多系统一键安装器设计参照；
- [**limingerf/UniXNU-tb710fu**](https://github.com/limingerf/UniXNU-tb710fu)、[**Axiang-dev/UniXNU-caihong**](https://github.com/Axiang-dev/UniXNU-caihong) 与 [**Project-Silicium/Mu-Silicium**](https://github.com/Project-Silicium/Mu-Silicium)。

完整第三方源码归属与版本记录见 [NOTICE](NOTICE)。

## 许可

本项目原创代码与板级整合采用 `BSD-2-Clause-Patent` 许可；XNU 相关内核补丁采用 `APSL-2.0`；源自 Linux 内核的部分高通视频驱动代码采用 `GPL-2.0-only`；部分图形与平台辅助代码采用 `MIT`。以各源码文件的 SPDX 标识为准，全部协议全文见 [LICENSES/](LICENSES/)，详细清单见 [NOTICE](NOTICE)。

本仓库仅分发源码与构建脚本，不包含也不分发任何 Apple 系统文件；包含 Apple 文件或混合链接后的最终镜像产物仅限用户在本地为自有设备构建使用，严禁二次分发。

## 免责声明

<details>
<summary>下载、构建、安装或使用本项目前，请仔细阅读以下条款，点击展开</summary>

- 本项目属于开源技术探索与预览版本，按“现状”提供，不附带任何明示或默示担保，包括但不限于适销性、特定用途适用性及不侵权担保。
- 解锁 Bootloader、调整分区表与刷入第三方引导均存在风险，可能导致个人数据全部丢失、设备无法开机、失去官方保修或其他损失，操作前请自行做好完整备份并独立承担风险。
- 本项目与 Apple、Qualcomm 及 OnePlus 均无任何关联，亦未获得其官方认可或授权。macOS 是 Apple Inc. 的注册商标。用户自行从 Apple 获取并使用的系统文件须遵守 Apple 相关软件许可协议。

</details>
