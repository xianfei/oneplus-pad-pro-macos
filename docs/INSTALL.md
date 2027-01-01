<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# 安装、降级准备、多系统切换与恢复

**简体中文** | [English](INSTALL.en.md)

本指南说明如何在一加平板 Pro `OPD2404` 及实验性识别的海外同板 `OPD2403` 上完成环境预检、原厂固件基线对齐与安全降级、双系统安装、保留数据无损升级、系统切换以及防变砖恢复。

> **风险提示**：解锁 Bootloader、跨大版本降级、手动选择清空模式安装以及一键恢复原厂 Android 都会清空个人数据；首次双系统安装默认启用**保留原有 Android 数据的 F2FS 无损缩容**，但在调整分区表与底层引导前仍请务必将重要数据备份到电脑或云端。

## 阅读路线分层：普通玩家极简刷机 vs 开发者底层编译

请按自身目标直接跳转，普通玩家无需阅读底层编译与手动 Recovery 事务细节：

| 读者角色 | 推荐阅读章节 | 目标与典型操作 |
| --- | --- | --- |
| **普通玩家：极简刷机与日常使用** | [一、设备与环境要求](#一设备与环境要求) → [二、基线解锁与降级](#二原厂系统基线解锁与安全降级路线) → [三、电脑端一键引导安装、升级与恢复](#三电脑端一键引导安装升级与恢复) → [五、多系统切换](#五多系统切换与-uefi-双语大卡片启动菜单) → [七、防变砖与一键恢复](#七三层防变砖机制与一键恢复原厂-android) | 使用 `install-windows.bat` 或 `pad_install.py bootstrap` 完成支持保留原厂 Android 数据的电脑端线刷安装、无损升级与恢复原厂，安装完成后支持在 macOS 内直接在线更新，日常通过状态栏 `PadCompanion` 切系统 |
| **开发者与维护者：底层编译与手动事务** | [四、高级手动安装](#四高级手动安装本地镜像--recovery-事务模式) → [六、手动无损升级](#六保留数据无损升级) → [八、预编译包与 `installer.img` 构建](#八维护者预编译包与-installerimg-自动化构建) | 在 Linux 主机交叉编译原生 16 KiB 内核、执行本地 Recovery 事务命令、通过 `export-undo` 导出中断应急包及零 Apple 合规打包 |

---

## 一、设备与环境要求

### 平板条件

| 项目 | 要求 |
| --- | --- |
| 机型 | 一加平板 Pro 国行版 `OPD2404` / 骁龙 8 Gen 3 已实机验证；海外同板 OnePlus Pad 2 `OPD2403` 已接入型号识别，尚未经维护者实机验证 |
| 内存 | **8 GB / 12 GB / 16 GB** 及第三方 **24 GB** 硬件扩容版；XNU 内存压缩池与 Adreno 750 显存池按物理可用内存自动分级 |
| 存储 | **128 GB / 256 GB / 512 GB** 及第三方 **1 TB** 扩容版 UFS 4.0，要求总可用空间不低于 100 GiB |
| Bootloader | 已解锁，`fastboot getvar unlocked` 显示 `yes` |
| 活动槽位 | 自动识别并跟随当前活动槽位，**A 槽或 B 槽均可**，且要求无未合并完成的系统 OTA 动态快照 |
| 原厂系统基线 | 推荐使用 **ColorOS 16 / Android 16，GKI v4 引导镜像**，兼容 ColorOS 15 / Android 15；**暂不支持在 ColorOS 17 / Android 17 `OPD2404_17.0.0.x` 原厂引导加载程序下直接引导安装** |
| 电量 | 未接充电器时电量不低于 **30%**；连接充电器时不低于 **15%** |

当前已完成实机全链路验证的配置为国行 `OPD2404` 16 GB + 512 GB，配备华星光电 `NT36532` 内屏、六路 `AW882xx` 音频功放及前后 `SC820CS` / `SC1320CS` 摄像头模组。`OPD2403` 与同型号其他存储容量按板级项目号动态识别，若遇到不同供应链批次的屏幕曲线、功放或相机模组，驱动将安全跳过未确认配置，请勿混刷其他机型的触控固件或私自替换校准参数。

### 主机条件

- **电脑端一键引导，当前支持的线刷方式**：Windows 10 / 11、macOS 或 Linux 主机，搭配 Python 3.11+ 与 Google Platform-Tools 中的 `adb`、`fastboot`。Python 依赖执行 `python -m pip install cryptography zstandard`，Python 3.14+ 或系统已装 `zstd` 时仅需 `cryptography`；Platform-Tools 可加入系统 `PATH` 或直接解压到仓库 `.cache\platform-tools\`。Windows 10 / 11 内置 `usbser.sys` 原生识别平板内存安装环境 USB 串口，无需安装 Linux、WSL2 或第三方串口驱动。
- 一根稳定的 USB-C 数据线，直接连接主机原生 USB 口，避免经由供电不稳的扩展坞刷写。

---

## 二、原厂系统基线、解锁与安全降级路线

不同出厂批次或升级历史的一加平板 Pro 可能处于不同 ColorOS 版本和槽位。开始装机前，先连接电脑运行一次只读体检：

```sh
python3 scripts/pad_install.py inspect
```

### 1. 解锁 Bootloader

- **ColorOS 14.1 / 15 早期未受限版本**：在“设置 → 关于本机 → 版本信息”连续点击版本号开启开发者选项，打开“OEM 解锁”与“USB 调试”，连接电脑执行 `adb reboot bootloader`，进入 Fastboot 后运行 `fastboot flashing unlock`，在平板屏幕上用音量键选定解锁并按电源键确认。
- **ColorOS 16 及后续受限版本**：若直接 `fastboot flashing unlock` 被拒绝，需先通过一加官方“深度测试”应用提交解锁申请；审核通过后，在应用内点击进入 Fastboot，再执行 `fastboot flashing unlock`。

### 2. A/B 活动槽自动跟随与 OTA 快照安全检查

安装器已支持**自动识别并跟随平板当前的活动槽位，A 槽或 B 槽均可**：

- 处于 **A 槽** 时，自动备份原厂 `init_boot_a`、`vendor_boot_a`、`boot_a` 并挂接 `boot_a`；处于 **B 槽** 时，自动备份原厂 `init_boot_b`、`vendor_boot_b`、`boot_b` 并挂接 `boot_b`，并在备份清单中绑定原安装槽位。后续无损升级与一键恢复原厂 Android 均会核对并严格作用于原绑定槽位，防止跨槽混写；
- **严禁在装机前后执行 `fastboot --set-active=a/b` 强行切槽**：该命令不会同步切换动态分区与校验分区；
- **未合并 OTA 快照安全拦截**：如果平板刚完成一次 Android OTA 更新切到新槽位、后台动态分区快照尚未合并完成，安装器会直接只读拦截并提示先正常开机进入 Android 桌面等待合并完成再操作。

### 3. 高版本受限系统的三级安全降级路线与防 ARB 熔断

高通骁龙 8 Gen 3 平台启用了硬件级防回滚机制 Anti-Rollback，简称 ARB。如果盲目用旧版 ColorOS 14.1 底包强刷已经升级到高安全补丁版本的平板，可能因底层回滚计数不匹配触发高通硬件锁死。请严格按以下优先级操作：

1. **首选：使用官方降级助手或机型专用降级全量包**
   - 无论 Bootloader 是否解锁，优先通过一加官方 ColorOS 升级/降级助手，或在开发者选项开启后使用官方发布的 `OPD2404` 专用降级全量包回退到 **ColorOS 16 稳定版**。官方降级包经过同代或递增防回滚签名，不会触发 ARB 熔断。
   - **ColorOS 17 / Android 17 `OPD2404_17.0.0.x` 原厂引导限制**：该版本原厂 `abl` 已关闭传统 Bootloader USB Fastboot 枚举，进入约 25 秒后会自动重启回 Android，而用户态 `fastbootd` 不支持 `fastboot boot installer.img` 临时内存引导。请务必先通过一加官方降级工具或机型匹配的官方 ColorOS 16 降级全量包回退至 ColorOS 16 后再执行安装；**严禁单刷旧版 `abl.img`**，以免触发骁龙 8 Gen 3 硬件 ARB 防回滚锁死。
2. **次选，仅限已解锁 BL：先运行防回滚预检，再通过 Fastboot / Fastbootd 平刷对齐**
   - 下载对应机型官方全量包并解包出镜像目录，或直接指定 `payload.bin`，先执行只读预检：
     ```sh
     python3 scripts/pad_install.py baseline-check --ota /path/to/coloros-package-or-payload.bin
     ```
   - 预检会解析包内引导头、安全补丁日期与 AVB 回滚索引，并与连机平板实时比对：
     - 返回 `READY` 时才允许继续按标准 `bootloader fastboot` 与 `fastbootd` 顺序刷入当前活动槽；
     - 返回 `BLOCKED_ARB_RISK` 时存在跨回滚索引降级风险，**必须停止线刷**，改回第 1 条官方降级包方案。
   - **单机校准分区保护红线**：任何手动或脚本线刷都**严禁擦写** `persist`、`modemst1`、`modemst2`、`fsg`、`fsc`、`oplusstanvbk`、`oplusreserve*`、`cdt`、`ddr`、`secdata`、`frp`、`devinfo` 等单机射频与传感器校准分区。
3. **底层引导保护铁律**
   - 本项目全程只读提取底层固件，**绝不修改 `xbl`、`abl`、`tz`、`hyp`、`aop`、`devcfg`、`uefi`**；
   - **严禁执行 `fastboot erase boot_a`**：原厂 ABL 在 `boot_a` 缺失 AVB 尾部时会拒绝 `fastboot boot` 临时引导。只要遵守以上两条，平板在任何状态下长按 **电源键 + 音量下键约 10 秒** 均可直接进入 `bootloader fastboot`。

### 4. 双系统装好后关闭 Android 自动更新

装好双系统后，请在 ColorOS 系统的软件更新设置中关闭“自动下载”和“夜间自动安装”。系统 OTA 会改写 A/B 动态分区并可能覆盖 `boot_a`，导致双系统引导失效。

---

## 三、电脑端一键引导安装、升级与恢复

无需安装 Linux 主机或第三方 APFS 驱动，当前通过 [install-windows.bat](../install-windows.bat)、[scripts/win_install.ps1](../scripts/win_install.ps1) 以及跨平台脚本 [scripts/pad_install.py](../scripts/pad_install.py) 提供的 **电脑端一键线刷引导** 完成安装、无损升级与恢复；安装完成后日常升级可直接通过 macOS 状态栏在线无损更新。

### 1. 工作原理与网络说明

1. **零 Apple 文件分发**：仓库与预编译发布包只包含开源的板级引导、未预链接原生 16 KiB 内核与开源驱动组件，通过 [scripts/pad_prebuilt.py](../scripts/pad_prebuilt.py) 强制拦截任何 Apple 文件、已链接内核集合或单机私有配置。
2. **按需拉取苹果官方原版系统**：安装器通过 HTTP Range 仅从苹果官方 CDN 拉取 `UniversalMac_27.3_26C62_Restore.ipsw` 中实际需要的成员并逐项校验 `SHA-256`，无需手动下载完整 16 GB 压缩包；电脑端模式也支持通过 `-Ipsw` 指定本地已有 `.ipsw` 文件。
3. **关于网络连接与代理**：苹果官方固件服务器在国内拥有 CDN 节点，**家庭宽带直连即可满速下载，不强制要求准备代理**。仅当所处网络直连 GitHub Releases 下载约 140 MiB 的板级驱动归档超时缓慢时，才需按需开启电脑系统代理或通过 `-Proxy` 指定代理；未配置代理时全程默认直连。
4. **平板内存环境本机组装**：电脑端引导脚本会自动通过 `fastboot boot installer.img` 将精简 ARM64 Linux 内存安装环境纯内存启动到平板并经 USB 推送所需文件，未确认写入前磁盘始终处于硬件只读锁定状态；所有内核预链接、单机序列号/MAC 派生、原厂私有固件只读提取与 APFS 数据卷初始化均在平板端自动完成，大型系统镜像直接流式写入目标分区窗口，避免占用平板内存。

### 2. 电脑端线刷流程与数据保留规则

请务必确保电脑端脚本与云端 Release 发布包版本配套一致：

- **保留原有 Android 数据，默认方案**：保持平板处于 **Android 开机解锁且已通过 Magisk / KernelSU / APatch 获取 Root** 的状态连接电脑运行引导脚本。脚本会先校验电量、活动槽、OTA 快照状态、设备树与必需固件，将原厂分区表与引导三件套备份至电脑，再在 Android 内安全执行 F2FS 在线无损缩容并经 **电脑端缓存与 USB 推送 `host-usb` 模式** 推送至平板完成组装。
- **清空 Android 数据重分盘**：若不需保留原有 Android 数据或未获取 Root，可在命令行附加 `-EraseAndroidData`，跨平台脚本对应 `--erase-userdata`，重新分配分区容量。
- 无论选择保留还是清空数据，调整分区表均存在断电或意外中断风险，**动手前请务必将重要个人文件备份至电脑或云端**。

### 3. 电脑端常用命令与首次启动默认配置

默认创建 macOS 管理员账户，用户名 `pad`、密码 `oneplus`，支持命令行参数自定义并默认开启自动登录；同时自动跳过首次开机设置助理、预置简体中文界面、北京时间与简体中文拼音输入法，并在登录界面与桌面会话默认启用自动屏幕软键盘 `pad-osk`。

电脑端 Windows 引导脚本常用命令示例：

```powershell
# 1. 双击或命令行启动中文交互菜单（默认保留原厂 Android 数据，直连或自动复用系统代理）
.\install-windows.bat

# 2. 命令行先执行只读预览，确认无误后去掉 -DryRun 正式执行（直连 GitHub 受阻时可按需加 -Proxy http://127.0.0.1:7897）
pwsh -File scripts\win_install.ps1 -Action install -DryRun
pwsh -File scripts\win_install.ps1 -Action install

# 3. 自定义初始 macOS 管理员账户，或关闭自动登录改为登录界面软键盘输入密码
pwsh -File scripts\win_install.ps1 -Action install -AccountUser pad -AccountPassword "你的密码"

# 4. 显式清空 Android 数据并指定分配给 Android 的容量（单位 GiB）
pwsh -File scripts\win_install.ps1 -Action install -EraseAndroidData -AndroidGib 128
```

macOS / Linux 跨平台引导脚本常用命令示例：

```sh
python3 scripts/pad_install.py bootstrap --action install --mode host-usb --dry-run
python3 scripts/pad_install.py bootstrap --action install --mode host-usb
```

### 4. 无损升级与一键恢复原厂 Android

- **macOS 内直接在线更新，免电脑推荐**：安装完成后，联网状态下点击右上角状态栏 `PadCompanion` → **“检查更新”** 即可一键在线升级，当前已是最新版本时亦支持**「重刷最新版」**，自动备份旧版至 `EFI/PREV/` 并保留全部个人数据；也可在 macOS 打开“远程登录”后由电脑执行 `python3 scripts/pad_install.py push-macos --host <平板局域网IP> --reboot` 推送更新。
- **免电脑维护包预检与单次交接 CLI**，对应脚本 [scripts/pad_maint_prepare.py](../scripts/pad_maint_prepare.py)：支持对启动分区 `EFI/MAINT` 中的维护镜像与桌面端下载的新版本发布包执行离线完整性及防降级校验，并写入带 CRC32 的单次重启维护交接请求：
  ```sh
  python3 scripts/pad_maint_prepare.py --verify-manifest <EFI/MAINT目录>
  python3 scripts/pad_maint_prepare.py --verify-release <发布包目录> --current-version <当前版本>
  python3 scripts/pad_maint_prepare.py --arm-handoff <EFI/MAINT目录> --action upgrade
  ```
- **Windows / 电脑端一键升级与恢复**：
  ```powershell
  # 保留 macOS 与 Android 个人数据无损升级
  pwsh -File scripts\win_install.ps1 -Action upgrade

  # 一键恢复原厂 Android 分区表与引导（会先提示核对并清空双系统用户数据）
  pwsh -File scripts\win_install.ps1 -Action restore
  ```

---

## 四、高级手动安装：本地镜像 / Recovery 事务模式

统一安装入口为 [scripts/pad_install.py](../scripts/pad_install.py)。若你已在 Linux 主机本地交叉编译出完整镜像，可继续使用预览优先的手动事务命令。所有写入命令默认仅执行**只读预览**，不会向平板写入任何字节；确认分区表与计划无误后，再附加 `--execute` 执行。

### 1. 两种分区方案与容量分配

安装器会保留 `userdata` 之前的全部原厂系统与校准分区逐字节不变，按分区名动态定位 `userdata`，国行标准原厂布局通常为第 14 号分区即 `N=14`，并在其后以 8 MiB 对齐依次创建 4 个 macOS 分区：

| 序号，以 `N=14` 为例 | 分区名 | 用途 | 512 GB / 1 TB 默认分配 | 256 GB 默认分配 | 128 GB 默认分配 |
| :---: | --- | --- | --- | --- | --- |
| `N` / 14 | `userdata` | 原厂 Android 用户数据 | 128 GiB，可 `--android-gib` 自定义，最低 24 GiB | 64 GiB，最低 24 GiB | 32 GiB，最低 24 GiB |
| `N+1` / 15 | `unixnu-boot` | 1 GiB FAT32 启动分区，存放内核、设备树、驱动与 `EFI/PREV/` 回退备份 | 1 GiB | 1 GiB | 1 GiB |
| `N+2` / 16 | `macos_nvram` | 8 MiB 启动守卫双槽计数与实时时钟校准分区 | 8 MiB | 8 MiB | 8 MiB |
| `N+3` / 17 | `unixnu-root` | macOS 27.3 系统卷容器 | 17 GiB | 17 GiB | 17 GiB |
| `N+4` / 18 | `unixnu-data` | macOS 可写 APFS 用户数据分区，最低 32 GiB | 约 311 GiB，1 TB 机型约 790+ GiB | 约 135 GiB | 约 48~53 GiB |

> 已有旧版无 `macos_nvram` 的三分区平板仍可正常启动与识别，无需强制重分区。

### 2. 两种引导模式

- **`--boot-mode stage0`，默认常驻双系统引导**：在不破坏原厂 Android 内核的前提下，用 [tools/boot_hook.py](../tools/boot_hook.py) 将 `Stage 0` 预引导程序与板级 UEFI 挂接到当前活动槽的 `boot_a` 或 `boot_b` 引导分区，完整继承原厂 `os_version` 与 `security_patch` AVB 尾部。安装器会先通过 `fastboot boot` 临时试启动并确认 macOS 正常到达桌面后，最后一步才将挂接后的镜像写入活动槽引导分区并整分区校验 `SHA-256`。
- **`--boot-mode tethered`，零改写引导分区托管模式**：完全不改动原厂 `boot_a` / `boot_b`；平板日常重启默认直接进入原厂 Android，需要进入 macOS 时通过电脑 USB 临时引导或单次恢复通道启动。

### 3. 执行安装命令

先进入当前活动槽位 A 槽或 B 槽已解锁的 Root Recovery，需选用支持 F2FS 在线缩容的 OrangeFox 或 TWRP，连接 USB 运行只读预览：

```sh
# 预览：清空 Android 数据模式（也可将 --erase-userdata 换为 --keep-android-data --f2fs-shrink <工具路径> 保留 Android 数据）
python3 scripts/pad_install.py install \
  --work out/install-my-pad \
  --erase-userdata \
  --boot-mode stage0 \
  --root-image <unixnu-root.img> \
  --data-image <unixnu-data.apfs> \
  --esp-image <boot.fat> \
  --stage0 <stage0.bin> \
  --uefi <Mu-caihong.img>
```

核对预览打印的新旧分区范围无误后，追加 `--execute` 开始写入：

```sh
python3 scripts/pad_install.py install \
  --work out/install-my-pad \
  --erase-userdata \
  --boot-mode stage0 \
  --root-image <unixnu-root.img> \
  --data-image <unixnu-data.apfs> \
  --esp-image <boot.fat> \
  --stage0 <stage0.bin> \
  --uefi <Mu-caihong.img> \
  --execute
```

### 4. 中途断电、拔线后的事务保护与应急导出

安装、升级与恢复全程受事务状态机、主备 GPT 双表校验及原厂备份检查点保护：

- **电脑端自动留存原厂恢复包**：使用电脑在线预缩容或 `host-usb` 模式时，每次写盘前都会在 `.cache/pad-installer/recovery/<事务编号>/` 下独立保存原厂主备 GPT、当前活动槽的 `boot`、`init_boot`、`vendor_boot` 引导三件套与 `manifest.json` 校验清单。请妥善保存该本地备份目录，切勿上传至公开仓库。
- **主备分区表提交中途断电自愈**：
  - 全新安装与恢复原厂在切换主备 GPT 前，均会先将包含目标摘要与原厂备份的检查点写入启动分区 `EFI/CAIHONG/backup/` 并完成回读校验；
  - 若恰好在备表已更新、主表尚未提交的极短窗口内遭遇断电，请在同槽位 Root Recovery 下先只读预览 `python scripts/pad_install.py recover-gpt --serial <设备序列号> --backup <本次USB备份目录>`，核对全部摘要吻合后再附加 `--execute` 补齐提交。
  - 若出现主备表冲突、未知 OTA 快照或锁盘异常，安装器会主动阻断写入以防扩大损坏，此时切勿强行执行切槽命令。
- **无损升级中断后的内存备份应急导出 `export-undo`**：
  - 升级改写引导与启动槽位前，内存安装器会先校验既有 17 GiB 系统根卷完整性，并在内存中完整暂存旧版 ESP、启动计数区与原活动槽 `boot` 镜像；普通写入错误会自动逆序回滚并回读确认。
  - 若回滚中途遇到硬件异常或屏幕提示“升级回滚未完成 / 引导盘事务挂起”，安装器会自动锁定防休眠与防超时重启。此时**请保持平板供电、切勿长按电源键断电强制重启**，接上电脑 USB 导出内存中的完整升级前镜像：
    ```sh
    python3 scripts/pad_install.py export-undo --serial <设备序列号> out/upgrade-recovery
    ```
  - 电脑逐一保存并校验 `previous-esp.fat`、`previous-guard.img`、`previous-boot.img`、`install-state.json` 与 `undo-index.json`，双方确认完整落盘后才会解除内存保护锁。

---

## 五、多系统切换与 UEFI 双语大卡片启动菜单

在 `Stage 0` 双系统模式下，日常切换系统完全通过 PMK8550 PMIC SDAM2 跨复位标志位传递一次性请求，**不擦写 `boot_a` 或 `recovery_a`**，零闪存损耗。

UEFI 启动菜单已集成 3K 高分屏暗色极简双语大卡片图形界面，支持 `macOS` 含回退槽提示、`Android`、`进入 Fastboot`、`关机` 与中英文实时切换，日常可通过**平板音量键切换、电源键确认，或直接用磁吸/USB 键盘操作**。

> **关于 UEFI 阶段触控的硬件说明**：一加平板 Pro 采用的联咏 `NT36532` 触控芯片属于无内置闪存架构，上电在 UEFI 引导阶段芯片内部不含固件，必须由系统经高通 SPI 总线灌入约 200 KB 触控固件后才能上报坐标；因此 UEFI 短暂选单阶段采用实体按键或键盘操作，同时已预留标准 EFI 触控接口，进入 macOS 桌面后则完整支持全屏多点触控。

### 1. 开机物理按键直选

| 开机操作 | 行为 |
| --- | --- |
| 直接开机不按键 | 按默认流程进入 macOS |
| 按住 **音量下键** 开机 | `Stage 0` 绕过 UEFI 与 macOS，**直接启动原厂 Android 内核**，这是最高优先级硬件救生通道 |
| 按住 **音量上键** 开机 | 强制进入 UEFI 启动菜单 |
| 长按 **电源键 + 音量下键** 约 10 秒 | 进入原厂 `bootloader fastboot` |
| 关机插线充电 / 进 Recovery | `Stage 0` 自动识别充电与恢复模式并直通原厂 Android |

### 2. 在 macOS 内切换系统

- **无实体键盘自动屏幕软键盘**：系统后台常驻事件驱动代理 `pad-osk`，同时覆盖登录界面、锁屏密码框与 macOS 桌面。默认开启 **半屏触控键盘**，点输入框自动弹出、失焦收起，跨重启记忆形态、横屏布局风格、悬浮坐标与手动常显状态；也可在右上角控制面板关闭「半屏触控键盘」切换为系统虚拟键盘，桌面开关状态跨重启记忆，锁屏与登录界面始终强制可用以防无法输入密码。一旦吸上官方磁吸键盘或连上外接物理键盘，软键盘会自动隐藏，也可随时点击状态栏图标中的 **软键盘** 磁贴手动显隐。
- **状态栏一键切换，推荐方式**：登录 macOS 桌面后，屏幕右上角菜单栏会自动常驻 **`PadCompanion` 状态栏控制面板图标**。点击图标可查看当前电量、功率与温度等实时状态，直接点击底部的 **Android**、**启动菜单** 或 **Fastboot** 按钮，二次确认后由系统优雅重启切换，弹窗可按需勾选「再次登录时重新打开窗口」且默认关闭并记忆偏好，无需打开终端或输入密码。
- **命令行方式**：

```sh
# 一次性重启进入原厂 Android（加 --no-reboot 仅写入标记不立即重启）
sudo boot-switch next android

# 查看当前一次性目标与启动守卫计数
boot-switch status
```

### 3. 在 Root 权限 Android 或主机端切换系统

```sh
# 在平板 Android Root Shell 中切回 macOS
sh pad-boot-switch.sh next macos

# 或从电脑通过 USB 一键切换
python3 scripts/pad_install.py switch macos
```


## 六、保留数据无损升级

升级新版本内核、驱动或 `NativeMetal` 图形栈时，完全不触碰 `userdata`、`unixnu-root` 与 `unixnu-data` 中的个人文件：

```sh
# 1. 先只读预览
python3 scripts/pad_install.py update \
  --work out/install-my-pad \
  --esp-image <new-boot.fat>

# 2. 确认无误后执行（如需同步升级当前活动槽引导，追加 --update-boot --stage0 <stage0.bin> --uefi <Mu-caihong.img>）
python3 scripts/pad_install.py update \
  --work out/install-my-pad \
  --esp-image <new-boot.fat> \
  --execute
```

平板升级时保留本次读取的完整旧 ESP，写入前与盘上内容再次比对。写入或回读报错时，若 GPT 未变且设备仍可写，会尝试回滚并验证旧卷。这份临时副本只在当前内存环境有效，无法承受升级写入途中整机断电。电脑端独立备份仍须保留。

升级前安装器会自动将当前正常的启动载荷备份到 `unixnu-boot` 的 `EFI/PREV/` 目录，并清零 `macos_nvram` 尝试计数；若同步更新 `boot_a` 过程中回读校验失败，会自动回滚旧 `boot_a`。

---

## 七、三层防变砖机制与一键恢复原厂 Android

### 双槽自动回退策略

每次从 UEFI 移交启动 macOS 时，固件会在 `macos_nvram` 双副本守卫分区递增尝试计数；macOS 成功启动至桌面后，后台健康检查服务会自动将计数清零：

- 连续 **2 次** 未能正常抵达桌面时，UEFI 自动将加载路径切换至 `EFI/PREV/` 中的上一正常版本，并在菜单提示已启用回退槽；
- 若回退槽也连续 **2 次** 失败，即累计 4 次或无回退槽时累计 2 次，UEFI 自动暂停倒计时并停留在双语启动菜单，避免无限重启耗尽电量，可直接切换回 Android 或进入 Fastboot。

### 异常自救速查

| 遇到的问题 | 背后保护机制与恢复操作 |
| --- | --- |
| 新版 macOS 卡死或崩溃无法进入桌面 | 硬件看门狗自动复位；连续 2 次未能进入桌面清零 `macos_nvram` 计数时，自动回退 `EFI/PREV/` 上一版载荷，仍失败则暂停 macOS 自动启动避免死循环 |
| 无法进入 UEFI 或 macOS 启动异常 | 强制关机后 **按住音量下键开机**，由 `Stage 0` 直接跳回原厂 Android |
| 从 Android 执行 `adb reboot bootloader` 进 Fastboot 后 `fastboot devices` 显示 `????????????` 或命令报 `no link` | 属 Android 暖复位后原厂 ABL USB 控制器未彻底复位导致的链路异常。优先在 macOS 菜单栏控制面板底部点击 **Fastboot** 按钮重启进入；若当前在 Android，请先彻底关机再长按 **音量下键 + 电源键** 冷启动进入；已卡在异常 Fastboot 时可先尝试重插数据线或换主板原生 USB 口，不行则强关机后冷启动进入 |
| 内核崩溃黑屏且无 ADB / Fastboot，进入高通 `900E` 模式 | 连接电脑运行 `python3 scripts/pad_sahara_recover.py` 一键软复位 |
| 需要彻底回到安装前的纯净状态 | 长按 **电源键 + 音量下键** 进 `bootloader fastboot`，或进入原备份对应的 A / B 活动槽位 Root Recovery 运行下方的恢复命令 |

### 一键恢复原厂 Android

默认预览和执行都会比对原厂 GPT、当前活动槽的三个引导分区及版本信息。已挂接的 boot 先在内存中还原再比较。引导内容、版本或分区起点不符时应停止操作，核对 OTA 历史和备份来源。手动恢复的 `--allow-mismatched-baseline` 会跳过三个引导分区与备份的内容及版本配套检查，仅适用于已独立确认兼容性的人工恢复。这个参数不会放宽 GPT、槽位、序列号和备份自身的校验。

请保留首次安装生成的 `--work/backup/` 目录，或从 `unixnu-boot` 的 `EFI/CAIHONG/backup/` 提取。进入原安装槽位 A 槽或 B 槽的 Root Recovery 后先预览再执行：

```sh
# 1. 只读预览（核对备份序列号、磁盘 GUID 与 SHA-256）
python3 scripts/pad_install.py restore-android \
  --work out/restore-run \
  --backup out/install-my-pad/backup

# 2. 确认清空全部数据并恢复原厂分区表与引导
python3 scripts/pad_install.py restore-android \
  --work out/restore-run \
  --backup out/install-my-pad/backup \
  --erase-userdata \
  --execute
```

上述电脑端命令先按备份清单记录的原安装槽位刷回并校验对应的原厂 `init_boot`、`vendor_boot` 与 `boot` 分区，再还原安装前主备 GPT，最后擦除 `userdata` 与 `metadata`。完成后重启即可回到原厂 Android 开机向导，Bootloader 保持解锁状态。

---

## 八、维护者预编译包与 `installer.img` 自动化构建

面向维护者或自行在 Linux 上构建发布资产的用户，仓库提供两套均执行零 Apple 合规检查的可复现打包工具：

- **ARM64 内存安装器根文件系统构建**：使用 [pins/installer-rootfs.lock.toml](../pins/installer-rootfs.lock.toml) 与 [tools/build_installer_rootfs.py](../tools/build_installer_rootfs.py) 无 root 权限解包锁定版 Ubuntu 24.04 ARM64 软件包、交叉编译静态 ARM64 安装向导前端与切换工具，并在打包前执行纯 Python ELF 依赖完整性门禁；
- **一键发布目录打包与合规审计**：使用 [scripts/build_pad_release.py](../scripts/build_pad_release.py) 将 `Stage 0`、UEFI、未预链接原生 16 KiB 内核与预链接套件、包括 `coverd`、`boot-switch`、`PadCompanion`、`pad-osk`、`pad-wifi-service`、`pad-powerd`、`pad-torch`、`pad-rotated` 在内的全部用户态签名组件及 `installer.img` 打包为标准 `out/release/v<VERSION>/` 目录并通过 `PREBUILT-SHA256SUMS` 与零 Apple 审计。
