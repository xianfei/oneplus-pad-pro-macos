<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# AI 助手安装、升级与恢复执行契约

本页写给协助用户在一加平板 Pro `OPD2404` 或海外版 `OPD2403` 上执行体检、安装、无损升级、救援导出或恢复原厂 Android 的 AI 助手。它只规定安全红线与决策顺序；详细原理与排障说明见 [安装指南](INSTALL.md) 与 [常见问题](FAQ.md)。

---

## 一、核心安全红线，严禁违反

1. **先只读预览，再征得明确同意后写入**：
   - 执行 `install` 安装、`upgrade` 升级与 `restore` 恢复并在正式写入前，**必须**先运行带 `--dry-run` 或 `-DryRun` 的只读预览，将目标机型、当前 A/B 活动槽、是否保留原厂 Android 数据、分区分配大小与风险提示等关键计划信息展示给用户，收到用户明确同意后才能去掉预览参数执行。
2. **绝不手工破坏底层分区与原厂启动链**：
   - 分区调整、引导写入与恢复必须且只能通过仓库脚本 `scripts/pad_install.py` 或 `scripts/win_install.ps1` 及平板端内存安装器完成。
   - **严禁**手工运行 `fastboot erase boot_a`、`fastboot erase boot_b`、`sgdisk` 或手工改写分区表：擦除原厂 `boot` 槽会破坏 AVB 校验尾与原厂三元组，导致后续安装和恢复卡死。
3. **区分 Bootloader Fastboot 与 Fastbootd**：
   - 仅在原生 Bootloader Fastboot 即 `is-userspace: no` 状态下执行 `fastboot boot`；若检测到 `is-userspace: yes`，先执行 `fastboot reboot bootloader`。
4. **严格尊重 A/B 活动槽与 OTA 快照拦截**：
   - 本项目自动识别并跟随当前活动槽 `a` 或 `b`，**严禁**强行用 `--set-active` 盲切槽位。
   - 若工具检测到 Android 存在未合并的 OTA 快照，必须立即停止写入并请用户先正常重启进 Android 等待更新合并完成。
5. **严禁分发本地组装产物与私密配置**：
   - 包含 Apple 系统文件、单机身份或无线凭据的本地缓存、镜像与导出产物仅限用户本机使用，严禁上传或分享；不要提交或泄露 `device.json`、`local.toml` 等个人配置。

---

## 二、第 0 步：动手前必须向用户逐项确认

在运行任何带写入动作的命令前，先向用户核实以下信息：

1. **目标操作**：
   - **保留原厂 Android 数据安装双系统**：通过 F2FS 在线无损缩容腾出空间；
   - **清空数据全新安装**；
   - **无损升级 `upgrade`**：更新引导、内核、驱动与用户态服务，保留 macOS 用户数据与原厂 Android；
   - **导出救援包 `export-undo`**：导出已备份的原厂分区表与活动槽引导；
   - **恢复原厂 Android `restore`**：卸载双系统并完整恢复原厂分区表和引导。
2. **平板型号与配置**：国行一加平板 Pro `OPD2404` 或海外版 OnePlus Pad 2 `OPD2403`，以及具体的内存与闪存容量，例如 16 GB + 512 GB。
3. **当前 Android 系统与解锁状态**：是否已解锁 Bootloader；当前为 ColorOS 15 / 16 还是第三方 ROM；是否已开启 USB 调试及是否具备 Magisk、KernelSU 或 APatch Root 权限。
4. **联网与代理方式**：
   - 当前统一采用 **电脑端 `host-usb` 线刷模式**：由电脑直连，或按需复用系统代理及通过 `-Proxy` 指定代理缓存镜像，再经 USB 推送给平板组装。
5. **空间与数据备份确认**：确认用户已对平板内重要照片、聊天记录与文档做好外部备份；涉及清空数据时必须获得明确书面同意。

---

## 三、第 1 步：只读环境检查与设备体检

首先核对仓库版本与主机工具是否就绪，并执行只读设备体检；此步骤不会向平板写入任何数据：

```powershell
# 查看当前仓库版本与工作区状态
Get-Content VERSION
python scripts/pad_install.py inspect
```

若用户在 Linux / macOS 主机运行：

```sh
cat VERSION
python3 scripts/pad_install.py inspect
```

### 常见体检结果判读

| 体检输出 | 判断 | 建议动作 |
| --- | --- | --- |
| 识别为 `OPD2404` / `OPD2403`，Bootloader 已解锁，活动槽明确，无未合并 OTA 快照 | 满足前置条件 | 进入第 2 步预览 |
| Windows 下提示找不到设备 | 缺少 Google WinUSB 驱动或未授权 USB 调试 | 请用户检查设备管理器绑定 Android WinUSB 驱动并确认平板弹窗授权 |
| 处于 `fastbootd`，且 `is-userspace: yes` | 处于用户态 Fastboot | 切换至 Bootloader Fastboot 后重新体检 |
| 处于 ColorOS 17 即 Android 17 且无法稳定停留 Bootloader Fastboot | 原厂 `abl` 已关闭传统 USB Fastboot 枚举 | 须先通过官方降级工具或全量降级包回退至 ColorOS 16，严禁单刷旧版 `abl.img` |
| `fastboot devices` 显示 `????????????` 或报 `no link` | Android 暖复位进 Fastboot 后 USB 链路异常 | 优先从 macOS `PadCompanion` 底部点 **Fastboot** 进入，或在 Android 下彻底关机后按 **音量下 + 电源键** 冷启动进入 |
| 检测到未合并的 Android OTA 快照 | 分区正处于动态更新过渡态 | 立即中止，请用户先重启进 Android 完成系统更新合并 |
| Bootloader 未解锁 | 无法临时引导内存安装器 | 请用户先完成官方允许的 Bootloader 解锁并备份数据 |

如涉及降级或核对原厂 OTA 防回滚基线，可额外执行只读基线检查：

```sh
python3 scripts/pad_install.py baseline-check --ota <payload.bin-or-img-dir>
```

---

## 四、第 2 步：预览与执行

> **网络说明**：Apple 官方服务器国内直连即可满速，安装器默认全程直连，**不强制要求配置代理**；仅当用户网络直连 GitHub Releases 超时受阻且本机备有代理时，才按需附加 `-Proxy` / `--proxy`。

### 方式 A：Windows 主机一键引导，支持保留原有 Android 数据在线无损缩容与电脑网络 USB 推送

```powershell
# 1. 只读预览（默认直连或自动读取系统代理，host-usb 模式）
powershell -ExecutionPolicy Bypass -File scripts\win_install.ps1 -Action install -DryRun

# 2. 向用户展示预览要点并获得同意后，去掉 -DryRun 执行
powershell -ExecutionPolicy Bypass -File scripts\win_install.ps1 -Action install
```

### 方式 B：Linux / macOS / Windows 跨平台统一命令行

```sh
# 安装预览与执行
python3 scripts/pad_install.py bootstrap --action install --mode host-usb --dry-run
python3 scripts/pad_install.py bootstrap --action install --mode host-usb

# 无损升级（保留 macOS Data 卷与原厂 Android）
python3 scripts/pad_install.py bootstrap --action upgrade --mode host-usb --dry-run
python3 scripts/pad_install.py bootstrap --action upgrade --mode host-usb

# 恢复原厂 Android（卸载双系统并还原原厂分区表与引导）
python3 scripts/pad_install.py bootstrap --action restore --dry-run
python3 scripts/pad_install.py bootstrap --action restore
```

---

## 五、第 3 步：异常中断与收尾核对

- **安装中途断线或断电**：切勿手动格式化或清空分区。请保持设备当前状态，参照 [INSTALL.md](INSTALL.md) 中的 `recover-gpt` 或 `export-undo` 流程进行只读核对与安全恢复。
- **无法进入 macOS 时快速回到 Android**：开机长按 **音量下键** 可通过 `Stage 0` 直接跳过 UEFI 启动原厂 Android。
- **首次进入 macOS 后的基础核对**：
  1. 无外接键盘时确认屏幕软键盘 `pad-osk` 在登录框正常弹出；
  2. 通过右上角状态栏图标 `PadCompanion` 查看电量、功率、温度、含「重刷最新版」在内的在线更新功能与底部双系统切换按钮，并按需测试 Wi-Fi 与自动旋屏自检命令 `/private/var/ngpu/bin/pad-rotated --probe`；
  3. 建议在确认双系统运行稳定后，择机导出并留存一份 `export-undo` 救援备份包。
