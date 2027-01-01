<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# Installation, Downgrade Prep, Dual-Boot Switching & Recovery

[简体中文](INSTALL.md) | **English**

This guide covers device preflight checks, stock firmware alignment and Anti-Rollback ARB safety, dual-boot installation, data-preserving upgrades, OS switching, and brick-protection recovery on **OnePlus Pad Pro `OPD2404`** and **OnePlus Pad 2 `OPD2403`**. For troubleshooting and daily usage questions, see [FAQ.en.md](FAQ.en.md).

> **Risk Notice**: Unlocking the bootloader, cross-major-version downgrades, erase-mode installation, and restoring stock Android erase personal data. First-time host-assisted installation defaults to **lossless online F2FS shrinking** to preserve stock Android data, but you must still back up all important files to a computer or cloud before modifying partitions or bootloaders.

## Reading Paths: Regular Users vs. Developers

Choose the path that matches your goal so you do not have to read low-level build steps unless needed:

| Audience | Recommended Sections | Goal |
| --- | --- | --- |
| **Regular Users — Simple Guided Flashing** | [1. Device & Host Requirements](#1-device--host-requirements) → [2. Unlock & Baseline Checks](#2-stock-baseline-unlocking--safe-downgrade) → [3. One-Click Install, Upgrade & Restore](#3-one-click-install-upgrade--restore) → [5. Dual-Boot Switching](#5-dual-boot-switching--uefi-boot-menu) → [7. Brick Protection & Stock Restore](#7-three-layer-brick-protection--restore-to-stock) | Flash over USB with `install-windows.bat` / `pad_install.py bootstrap`, update in-place from macOS, switch between macOS & Android, or restore safely |
| **Developers & Maintainers — Manual / Source Build** | [4. Advanced Manual Recovery Transaction Mode](#4-advanced-manual-installation-local-images--recovery-mode) → [6. Manual Data-Preserving Update](#6-manual-data-preserving-update) → [8. Maintainer Packaging & Source Builds](#8-maintainer-prebuilt-packaging--installerimg-builds) | Cross-compile the native 16 KiB kernel on Linux, run manual GPT/Recovery transactions, audit zero-Apple compliance, and build `installer.img` |

---

## 1. Device & Host Requirements

### Tablet Requirements

| Item | Requirement |
| --- | --- |
| Model | **OnePlus Pad Pro China Edition `OPD2404` / Snapdragon 8 Gen 3 `SM8650`** is fully verified end-to-end on real silicon; global **OnePlus Pad 2 `OPD2403`** shares the same mainboard and is wired into hardware project-ID and RAM preflight checks as a community/experimental target — run `inspect` first before flashing |
| RAM | **8 GB / 12 GB / 16 GB**, plus third-party **24 GB** hardware-upgraded boards; XNU compressor pool and Adreno 750 slab pool scale dynamically from usable RAM |
| Storage | **128 GB / 256 GB / 512 GB**, plus third-party **1 TB** upgraded UFS 4.0; minimum 100 GiB total usable storage |
| Bootloader | Unlocked, with `fastboot getvar unlocked` reporting `yes` |
| Active A/B Slot | Automatically detected and tracked; **either Slot A or Slot B** works, with no unmerged Android OTA dynamic snapshots allowed |
| Stock OS Baseline | **OxygenOS / ColorOS 16 on Android 16 with GKI v4 boot image** recommended; compatible with Android 15 ColorOS / OxygenOS 15; **ColorOS 17 / Android 17 `OPD2404_17.0.0.x` stock bootloader is not currently supported for direct `fastboot boot` installation** |
| Battery | At least **30%** when unplugged, or **15%** when plugged into a charger |

The reference unit verified end-to-end by maintainers is `OPD2404` 16 GB + 512 GB with a CSOT `NT36532` panel, 6× `AW882xx` amps, and `SC820CS`/`SC1320CS` cameras. On `OPD2403` and other storage SKUs, drivers match hardware dynamically by project ID and safely skip unconfirmed supply-chain variants; never flash touch firmware or calibration blobs from other devices.

### Host Computer Requirements

- **Host-Assisted USB Bootstrap — currently supported flashing method**: Windows 10/11, macOS, or Linux + Python 3.11+ + Google Platform-Tools `adb` and `fastboot`. Install Python dependencies with `python -m pip install cryptography zstandard`; on Python 3.14+ or with system `zstd`, only `cryptography` is required. Windows 10/11 uses its built-in `usbser.sys` driver natively — no Linux, WSL2, or third-party serial drivers required.
- Use a reliable USB-C cable plugged directly into a native host USB port and avoid unpowered hubs.

---

## 2. Stock Baseline, Unlocking & Safe Downgrade

Before making any changes, run a read-only device inspection:

```sh
python3 scripts/pad_install.py inspect
```

### 1. Unlocking the Bootloader

- Enable Developer Options, toggle **OEM Unlocking** and **USB Debugging**, reboot to bootloader with `adb reboot bootloader`, and run `fastboot flashing unlock`, then confirm on the tablet screen with Volume/Power keys.
- On restricted ColorOS 16+ China builds where `fastboot flashing unlock` is blocked, submit an unlock request via the official OnePlus Deep Testing app first.

### 2. Automatic A/B Slot Tracking & OTA Snapshot Guard

- The installer automatically detects whether your tablet is currently booted on **Slot A** or **Slot B**, backs up that slot's `init_boot`, `vendor_boot`, and `boot` partitions, and binds future upgrades and stock restores to the same slot.
- **Never run `fastboot --set-active=a/b` manually** before or after installation.
- **Unmerged OTA Snapshot Blocking**: If Android just applied an OTA update and dynamic partition snapshots have not finished merging, the installer blocks writes safely. Boot normally into Android and let the merge complete first.

### 3. Anti-Rollback ARB Safety & Calibration Partition Red Lines

Snapdragon 8 Gen 3 enforces hardware Anti-Rollback ARB:

1. Prefer official OnePlus downgrade/full OTA packages when aligning stock firmware.
   - **ColorOS 17 / Android 17 `OPD2404_17.0.0.x` stock bootloader limitation**: The stock `abl` disables traditional Bootloader USB Fastboot enumeration and automatically reboots back to Android after roughly 25 seconds, while userspace `fastbootd` does not support `fastboot boot installer.img`. Roll back to ColorOS 16 first using the official OnePlus downgrade tool or a model-matched official ColorOS 16 downgrade full package. **Never flash an older `abl.img` alone**, as doing so can trigger Snapdragon 8 Gen 3 hardware Anti-Rollback ARB lockout.
2. On an unlocked bootloader before manual Fastboot flashing, run a read-only ARB check:
   ```sh
   python3 scripts/pad_install.py baseline-check --ota /path/to/ota-package-or-payload.bin
   ```
   Proceed only when the result is `READY`; stop immediately on `BLOCKED_ARB_RISK`.
3. **Never erase or overwrite per-device calibration partitions**: `persist`, `modemst1`, `modemst2`, `fsg`, `fsc`, `oplusstanvbk`, `oplusreserve*`, `cdt`, `ddr`, `secdata`, `frp`, and `devinfo`.
4. **Never modify `xbl`, `abl`, `tz`, `hyp`, `aop`, `devcfg`, `uefi`, and never run `fastboot erase boot_a`**. Keeping these intact guarantees you can always reach stock `bootloader fastboot` by holding **Power + Volume Down for ~10 seconds**.

### 4. Disable Android Auto-Updates After Dual-Boot Setup

Disable automatic OTA download and overnight installation in Android Settings so stock updates do not overwrite your active slot's Stage 0 boot hook.

---

## 3. One-Click Install, Upgrade & Restore

### 1. Zero-Apple Distribution & On-Demand Assembly

1. **No Apple Files Distributed**: This repository and its GitHub Releases contain only open-source bootloaders, unlinked native 16 KiB kernel components, and board drivers, enforced by [scripts/pad_prebuilt.py](../scripts/pad_prebuilt.py).
2. **Direct Apple CDN Fetch**: The installer fetches only the required members from Apple's official `UniversalMac_27.3_26C62_Restore.ipsw` via HTTP Range requests with per-file `SHA-256` verification, or accepts a local `-Ipsw` file in host mode.
3. **On-Device RAM Assembly**: The host bootstrap script automatically invokes `fastboot boot installer.img` to launch a minimal ARM64 Linux installer purely in RAM and pushes required files over USB, keeping the disk read-only until confirmed. Kernel prelinking, per-device serial/MAC derivation, read-only stock firmware extraction, and APFS initialization happen locally on the tablet.

### 2. Host-Assisted USB Flashing: Install, Upgrade & Restore

Keep the tablet booted in **Android** with the screen unlocked and USB debugging on; Magisk, KernelSU, or APatch root is required to preserve encrypted Android data via online F2FS shrink:

```powershell
# Windows interactive launcher
.\install-windows.bat

# Windows CLI dry-run, then execute
pwsh -File scripts\win_install.ps1 -Action install -DryRun
pwsh -File scripts\win_install.ps1 -Action install

# Erase Android userdata and repartition explicitly (when not keeping Android data)
pwsh -File scripts\win_install.ps1 -Action install -EraseAndroidData -AndroidGib 128

# Data-preserving upgrade or stock Android restore
pwsh -File scripts\win_install.ps1 -Action upgrade
pwsh -File scripts\win_install.ps1 -Action restore
```
```sh
# macOS / Linux unified CLI
python3 scripts/pad_install.py bootstrap --action install --mode host-usb --dry-run
python3 scripts/pad_install.py bootstrap --action install --mode host-usb
python3 scripts/pad_install.py bootstrap --action upgrade
python3 scripts/pad_install.py bootstrap --action restore
```

> After installation, routine kernel/driver/userspace updates can be checked and applied directly in-place from **PadCompanion** → **Check Updates** in the macOS menu bar without switching back to Android, including one-click **Reinstall Latest** when already up to date.

### 3. First Boot & Default Account

The initial macOS admin account defaults to username `pad` and password `oneplus` with auto-login enabled, customizable via installer CLI flags. Bare tablets without a physical keyboard automatically launch the native `pad-osk` on-screen keyboard across LoginWindow, Lock Screen, and Aqua desktop.

---

## 4. Advanced Manual Installation: Local Images / Recovery Mode

> **Developer / Advanced Path**: Skip this section if you use the host-assisted USB installer above.

All manual commands in [scripts/pad_install.py](../scripts/pad_install.py) default to **read-only preview**; append `--execute` only after verifying partition ranges.

### Partition Layout

All partitions prior to `userdata` remain byte-for-byte untouched. Four 8 MiB-aligned macOS partitions are created after `userdata`:

| Partition | Purpose | 512 GB / 1 TB Default | 256 GB Default | 128 GB Default |
| --- | --- | --- | --- | --- |
| `userdata` | Stock Android userdata | 128 GiB, min 24 GiB | 64 GiB, min 24 GiB | 32 GiB, min 24 GiB |
| `unixnu-boot` | 1 GiB FAT32 ESP for kernel, DTB, drivers, and `EFI/PREV/` fallback | 1 GiB | 1 GiB | 1 GiB |
| `macos_nvram` | 8 MiB dual-copy boot-guard & RTC calibration partition | 8 MiB | 8 MiB | 8 MiB |
| `unixnu-root` | macOS 27.3 System volume container | 17 GiB | 17 GiB | 17 GiB |
| `unixnu-data` | Writable macOS APFS Data volume, min 32 GiB | ~311 GiB, or ~790+ GiB on 1 TB | ~135 GiB | ~48–53 GiB |

### Boot Modes & Recovery Transaction Command

- `--boot-mode stage0`, default: Hooks `Stage 0` + board UEFI onto the active slot's `boot` partition after verifying a temporary `fastboot boot` test.
- `--boot-mode tethered`: Leaves stock `boot_a`/`boot_b` untouched; boots macOS only via USB tethered launch.

```sh
# Preview first, then append --execute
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

If an upgrade rollback is interrupted in RAM and the screen reports an active rollback lock, **keep the tablet powered on** and export the in-memory recovery snapshot over USB:

```sh
python3 scripts/pad_install.py export-undo --serial <DEVICE_SERIAL> out/upgrade-recovery
```

---

## 5. Dual-Boot Switching & UEFI Boot Menu

Daily OS switching uses PMK8550 PMIC SDAM2 one-shot flags without rewriting `boot_a`/`boot_b` for zero flash wear. The 3K bilingual UEFI menu is navigated with **Volume keys / Power button or an attached keyboard**; the `NT36532` touch IC has no onboard flash and requires firmware upload after OS boot, so full multitouch activates once booted into macOS.

| Hardware Key Combo | Behavior |
| --- | --- |
| Normal power-on | Boots macOS by default |
| Hold **Volume Down** on boot | `Stage 0` bypasses UEFI and boots **stock Android directly** |
| Hold **Volume Up** on boot | Forces the 3K bilingual UEFI boot menu |
| Hold **Power + Volume Down** for ~10 s | Enters stock `bootloader fastboot` |

- **Inside macOS**: Click the **`PadCompanion`** menu bar icon to view live telemetry including battery, power, 67W SUPERVOOC / PD / QC charging protocol, CPU frequency & smoothed core temperature, GPU temperature, stylus battery, and refresh rate; control rear torch brightness and Night Shift; toggle Keep Awake, auto-rotate, Touch Keyboard, and independent scroll direction; run live updates or **Reinstall Latest**; or click **Android**, **Boot Menu**, or **Fastboot** at the bottom to switch OS cleanly.
- **CLI switching**: Run `sudo boot-switch next android` on macOS, `sh pad-boot-switch.sh next macos` on rooted Android, or `python3 scripts/pad_install.py switch macos` over host USB.

---

## 6. Manual Data-Preserving Update

> **Developer / Advanced Path**: Regular users can simply update in-place from `PadCompanion` in macOS or run `-Action upgrade`.

```sh
python3 scripts/pad_install.py update \
  --work out/install-my-pad \
  --esp-image <new-boot.fat> \
  --execute
```

Before writing, the updater backs up the working payload to `EFI/PREV/` on `unixnu-boot` and resets the `macos_nvram` attempt counter.

For computer-free maintenance preflight and one-shot maintenance handoff verification, use [scripts/pad_maint_prepare.py](../scripts/pad_maint_prepare.py):

```sh
python3 scripts/pad_maint_prepare.py --verify-manifest <EFI/MAINT-dir>
python3 scripts/pad_maint_prepare.py --verify-release <release-dir> --current-version <current-ver>
python3 scripts/pad_maint_prepare.py --arm-handoff <EFI/MAINT-dir> --action upgrade
```

---

## 7. Three-Layer Brick Protection & Restore to Stock

- **Automatic Rollback Guard**: After **2 consecutive failed boots** to the macOS desktop, UEFI automatically falls back to `EFI/PREV/`. After 2 more failures, UEFI pauses on the bilingual menu instead of boot-looping.
- **Instant Android Escape Hatch**: Hold **Volume Down** during power-on to bypass UEFI straight into stock Android.
- **Fastboot `????????????` / `no link` after Android `adb reboot bootloader`**: Warm rebooting from Android into stock ABL Fastboot can leave the USB controller unreset. Prefer clicking the **Fastboot** button at the bottom of the macOS `PadCompanion` panel, or fully power off from Android and cold-boot into Fastboot via **Volume Down + Power**; replug to a native USB port or force-power off if already stuck.
- **Qualcomm `900E` Soft Reset**: If a kernel panic drops to `900E` with no ADB/Fastboot, connect USB and run `python3 scripts/pad_sahara_recover.py`.
- **Full Stock Android Restore**: Use `pwsh -File scripts\win_install.ps1 -Action restore`, `python3 scripts/pad_install.py bootstrap --action restore`, or manual Recovery mode:
  ```sh
  python3 scripts/pad_install.py restore-android \
    --work out/restore-run \
    --backup out/install-my-pad/backup \
    --erase-userdata \
    --execute
  ```

---

## 8. Maintainer Prebuilt Packaging & `installer.img` Builds

> **Developer / Maintainer Path**: Runs on Linux hosts with zero-Apple compliance enforcement.

- **ARM64 RAM Installer Rootfs**: [pins/installer-rootfs.lock.toml](../pins/installer-rootfs.lock.toml) + [tools/build_installer_rootfs.py](../tools/build_installer_rootfs.py) unpack locked Ubuntu 24.04 ARM64 packages rootlessly, cross-compile static ARM64 UI/switching binaries, and run ELF dependency gates.
- **Release Packaging & Audit**: [scripts/build_pad_release.py](../scripts/build_pad_release.py) packages `Stage 0`, UEFI, unlinked native 16 KiB kernel, signed userland components including `coverd`, `boot-switch`, `PadCompanion`, `pad-osk`, `pad-wifi-service`, `pad-powerd`, `pad-torch`, and `pad-rotated`, and `installer.img` into `out/release/v<VERSION>/` with `PREBUILT-SHA256SUMS` and zero-Apple verification.
