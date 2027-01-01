<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<div align="center">

# Native macOS on OnePlus Pad Pro / OnePlus Pad 2

Bare-metal native macOS 27.3 on **OnePlus Pad Pro (`OPD2404`)** and **OnePlus Pad 2 (`OPD2403`)** (Snapdragon 8 Gen 3 / `SM8650`), running with native 16 KiB CPU pages and zero-Vulkan Adreno 750 `Metal 3` hardware acceleration, featuring a 144 Hz wide-gamut internal display, USB-C 4K dual-screen DisplayPort output, 67W SUPERVOOC fast charging, magnetic dual-mode keyboard, and pressure-sensitive active stylus.

Not a virtual machine, remote desktop, or emulator: the macOS XNU kernel runs directly on the tablet hardware.

![release](https://img.shields.io/github/v/release/xin1104/oneplus-pad-pro-macos?include_prereleases&label=release&color=orange) ![macOS](https://img.shields.io/badge/macOS-27.3%20(26C62)-lightgrey) [![license](https://img.shields.io/badge/license-BSD--2--Clause--Patent-blue)](LICENSES/) [![QQ Group](https://img.shields.io/badge/QQ%20Group-904586236-12B7F5?logo=tencentqq&logoColor=white)](#community--feedback)

[简体中文](README.md) | **English**

[Highlights](#highlights) · [Hardware Support](#hardware-support) · [Measured Benchmarks](#measured-benchmarks) · [Installation](#installation) · [FAQ](docs/FAQ.en.md) · [Changelog](CHANGELOG.md) · [How It Works](#how-it-works) · [Community & Feedback](#community--feedback) · [Credits](#credits) · [License](#license)

<br />

<img src="docs/images/macos-desktop-preview.jpg" alt="Native macOS 27.3 desktop running on OnePlus Pad Pro" width="820" />

</div>

> **Preview Release**: Partition resizing and low-level bootloader modifications carry a risk of data loss. Back up all tablet data before proceeding and read the [Disclaimer](#disclaimer) at the bottom of this document.

The hardware variant fully verified end-to-end on real silicon is the **OnePlus Pad Pro China Edition (`OPD2404`, 16 GB + 512 GB, Snapdragon 8 Gen 3 / `SM8650`)**. Other `OPD2404` configurations (**8 GB / 12 GB / 16 GB** and third-party **24 GB** upgraded RAM; **128 GB / 256 GB / 512 GB** and **1 TB** upgraded storage) as well as the global **OnePlus Pad 2 (`OPD2403`)** share the same mainboard and are wired into hardware project-ID, dynamic partitioning, and runtime memory/GPU pool tiering; for SKUs not yet individually verified by maintainers, run a read-only device inspection (`inspect`) before flashing.

## Highlights

- **Bare-Metal Native 16 KiB Pages**: The XNU kernel drives hardware directly with native 16 KiB CPU pages and no virtualization layer. All 8 CPU cores (6 performance + 2 efficiency) are active, while keeping Apple's stock System / Preboot / Cryptex volumes unmodified in userspace.
- **Zero-Vulkan Native Metal 3 Acceleration**: Built on upstream `NativeMetal` (parallel shader compilation and Mesa `ir3` optimizations) for a pure native Adreno 750 graphics pipeline (reported by macOS as `Metal 3`), supporting zero-error `UBWC 4.0` compressed hardware scanout, Apple's Metal Performance HUD (`MTL_HUD_ENABLED=1`), and 3D hardware rendering.
- **144 Hz Hardware Night Shift Panel & USB-C 4K Dual Display**: The 12.1-inch 3K (`3000×2120`) internal panel supports seven native refresh rates (30 / 48 / 50 / 60 / 90 / 120 / 144 Hz), hardware Night Shift warm color temperature, unscaled hardware layer flips, and native backlight control; USB-C DisplayPort AltMode supports external monitors up to 4K with DP audio.
- **Complete Input, Half-Screen Touch Keyboard & Menu Bar Control Center**: Supports multitouch, Virtual Trackpad mode, active stylus with pressure/tilt and magnetic wireless charging, and the official magnetic keyboard (~1 s Pogo/Bluetooth switching, 5-finger trackpad, typing palm rejection). Includes a toggleable half-screen touch keyboard and system on-screen keyboard with reboot persistence (`pad-osk`), a menu bar control center (`PadCompanion`), and 4-way auto-rotation (`pad-rotated`).
- **67W Fast Charging, Media & Apple Ecosystem**: Supports 67W SUPERVOOC fast charging with charge-limit protection, 6-speaker rotation-aware audio and onboard dual mics, 4K hardware video decode and H.264/HEVC encode, front and rear cameras (rear autofocus), native `en0` Wi-Fi and Bluetooth audio, SMB sharing, and Apple Account sign-in for App Store, basic iCloud sync, and Apple Music.
- **Direct UFS 4.0 Dual-Boot, Guided Installer & Live Updates**: Direct UFS 4.0 with Multi-Circular Queue (MCQ) and Inline Crypto Engine (ICE) coexists with stock Android. Supports lossless online F2FS shrinking, Windows/macOS/Linux guided USB bootstrap, direct in-macOS live updates with one-click Reinstall Latest, bidirectional rollback, and one-click stock Android restore.

## Hardware Support

✅ Supported　🟡 Partial / In Progress　❌ Not Supported

### System & Performance

| Status | Feature | Notes |
| :---: | --- | --- |
| ✅ | Operating System | macOS 27.3 (`26C62`), native 16 KiB pages, boots straight to desktop; runs arm64 and ad-hoc signed apps, supports local password changes and SMB file sharing |
| ✅ | CPU & Memory | All 8 cores online with 4-domain CPU / L3 / DDR / LLCC dynamic frequency scaling and bandwidth voting; ~14.33 GiB usable RAM on 16 GB models |
| ✅ | Storage | Direct UFS 4.0 (MCQ multi-queue + ICE inline crypto), advertised as an internal fixed disk; APFS data persists across reboots |
| ✅ | Apple Account & Services | Software keybag supports Apple Account sign-in (via password + trusted-device or SMS verification code), App Store (native `arm64` and Universal Mac apps), basic iCloud sync, push notifications, and Apple Music (including DRM streaming); Passkey prompts, iPhone/iPad-only apps, and Advanced Data Protection (requires Apple Secure Enclave) are not supported |
| ✅ | Dual-Boot & Brick Protection | Coexists with stock Android; includes `Stage 0` Volume-Down passthrough to Android, 3K bilingual UEFI boot menu (Volume/Power/external keyboard navigation), `EFI/PREV/` automatic rollback guard, one-command bidirectional updater rollback (`--rollback`), active-slot boot-success persistence, and one-click Android / Boot Menu / Fastboot switching from `PadCompanion` |
| ✅ | Install, Upgrade & Restore | Host-assisted USB bootstrap (Windows/macOS/Linux without requiring a Linux host) supporting dual-boot and pure-macOS single-OS maximized layouts, lossless online F2FS shrinking to preserve stock Android data, USB cache push, and clean macOS reinstall while preserving Android data; after installation, supports direct in-macOS live lossless updates and one-click Reinstall Latest (`--reinstall`, automatic backup to `EFI/PREV/`), automatic A/B slot tracking, unmerged OTA snapshot safety blocking, and one-click stock Android restore |
| ❌ | macOS OTA, FileVault, x86 Apps | Apple online system updates (invalid update badge suppressed by default), FileVault full-disk encryption, and Rosetta x86 translation are not supported |

### Display & Input

| Status | Feature | Notes |
| :---: | --- | --- |
| ✅ | Internal Display & GPU | Adreno 750 zero-Vulkan `NativeMetal` (`Metal 3`), `3000×2120` with 30–144 Hz (7 refresh steps), 5 Retina HiDPI scaling modes (150% / 175% / 200% / 225% / 250%, default 200%), 30 Hz idle refresh drop & 120 Hz stylus anti-drop mode, hardware Night Shift color temperature (2700–6500K via macOS Night Shift and menu bar presets), 8-bit SDR output, unscaled hardware layer flips, and `UBWC 4.0` compressed scanout |
| ✅ | External Display | USB-C DisplayPort AltMode dual-screen output (up to 4K), 8-bit SDR, link-loss retraining, resolution switching, and DP audio output |
| ✅ | Backlight & Hall Cover | Native Control Center & shortcut 11-bit backlight control; Hall magnetic cover sleep and wake |
| ✅ | Touch & Active Stylus | Multitouch and active stylus (pressure, tilt, side button) with magnetic wireless charging, lid-closed touch wake blocking, tap-to-wake toggle, and Virtual Trackpad mode (native multitouch gestures with automatic tap-to-click setup, toggled from the menu bar) |
| ✅ | Official Keyboard & Trackpad | Automatic ~1 s switching between wired Pogo pins and Bluetooth, wake re-handshake, native 5-finger trackpad gestures, dual-mode typing palm rejection (3 menu bar presets), Mac modifier remapping, `Search/Fn + ~` `Esc` shortcut, and accessory battery and charging-state reporting |
| ✅ | On-Screen Keyboard & Menu Bar | Event-driven on-screen keyboard (`pad-osk`) covering LoginWindow, Lock Screen, and Aqua desktop; defaults to a dockable/floating half-screen touch keyboard on desktop with an independent menu bar toggle to switch back to the system virtual keyboard, remembering mode, layout, position, and visibility across reboots and auto-hiding when a physical keyboard connects; `PadCompanion` menu bar control center provides battery/power/charging-protocol/CPU frequency & temperature/GPU temperature/stylus battery/RAM/refresh-rate telemetry, Power Mode (Eco/Balanced/Boost), Battery Charge Limit, Auto Sleep (Off by default; 10s/30s/60s), Touch Mode (Direct/Trackpad), Palm Reject (Off/Standard/Strong), Tap screen to wake, Keep Awake, auto-rotate lock, Night Shift presets, rear torch brightness control, independent mouse/trackpad scroll reversal, OSK & half-screen keyboard toggles, shutdown/reboot window-reopen preference, silent startup update-check toggle, one-click read-only diagnostics export, live updates & Reinstall Latest (with optional Ed25519 manifest signature verification), and dual-boot switching |
| 🟡 | Auto-Brightness & Auto-Rotate | Ambient light sensor wired to system backlight control; 4-way auto-rotation daemon (`pad-rotated`) synchronizes touch/stylus coordinates, forces landscape when the wired magnetic keyboard attaches, and supports one-click rotation lock from the menu bar; calibration across lighting/device scenarios is ongoing |

### Networking & Peripherals

| Status | Feature | Notes |
| :---: | --- | --- |
| ✅ | Wi-Fi | WCN7850 native `en0` supporting 2.4 GHz / 5 GHz (Open / WPA2 / WPA3-SAE), native macOS menu bar & Control Center switching, installer Wi-Fi keychain handoff, clean deep-sleep power-down, and wake reconnect |
| ✅ | Bluetooth | Native Bluetooth stack supports Classic/BLE pairing, dual-mode magnetic keyboard switching, and native Bluetooth headset audio (A2DP / HFP) |
| ✅ | USB-C Peripherals | USB-C host power tree, OTG / DRP host mode, 5 V VBUS sourcing, and standard USB keyboards, mice, audio interfaces, storage, and docks |
| ✅ | Haptics | Onboard linear resonant actuator (haptics) driver integrated |
| 🟡 | AirDrop | Native AWDL AirDrop supports opt-in enablement and initial adaptation, pending full real-device verification |

### Power

| Status | Feature | Notes |
| :---: | --- | --- |
| ✅ | Thermals & Sleep | 44 on-chip thermal sensors exposed to macOS; CPU PSCI C4 deep idle and platform deep sleep (`s2idle`) with reliable wake |
| ✅ | Battery & Charging | 67W SUPERVOOC fast charging, standard 9 V PD / QC charging, full-battery / high-load bypass power, battery over-temperature protection, and 60%–100% battery charge-limit protection (with 80% / 90% / 100% quick presets in `PadCompanion` and 3% hysteresis) |
| ✅ | Low Power & Critical Shutdown Guard | `pad-powerd` supports Eco/Balanced/Boost power and thermal profiles with automatic fallback under heavy heat, monitors macOS Low Power Mode to cap Adreno 750 GPU performance cleanly (preserving dynamic refresh rate) and restores on exit, and runs a screen-off auto deep-sleep guard (yielding to sleep assertions, external displays, active USB devices, and running OTA updates); at critical battery (`<= 3%`) under sustained discharge, it flushes filesystem caches and triggers protective sleep to prevent APFS corruption |

### Audio & Camera

| Status | Feature | Notes |
| :---: | --- | --- |
| 🟡 | Speakers & Audio Input | 6-speaker 48 kHz native output (with 4-way 0°/90°/180°/270° rotation-aware stereo channel remapping, low/mid-volume loudness compensation, and volume/mute persistence across reboots), onboard dual-mic capture, DisplayPort external audio, and USB audio interfaces work; physical USB-C analog headset listening remains pending verification |
| ✅ | Hardware Video Decode & Encode | Hardware decode for H.264 and HEVC (including 4K 10-bit) and hardware encode for H.264 / HEVC via VideoToolbox |
| 🟡 | Cameras & Rear Torch | Front and rear cameras exposed via UVC with rear autofocus; 4-channel rear flash supported via `PadCompanion` slider and `pad-torch` CLI with automatic sleep shutoff; stock Photo Booth still crashes due to filter plugin differences |

## Measured Benchmarks

Measured on real silicon (**OnePlus Pad Pro `OPD2404`**, 16 GB + 512 GB, macOS 27.3 `26C62`, 144 Hz, upstream `v519` graphics/kernel baseline) with 173k `UBWC` hardware checks at zero errors, zero GPU faults, and zero WindowServer errors (full details in [GPU Acceptance Criteria](docs/gpu-acceptance-criteria.md)):

| Benchmark | Measured Result |
| --- | --- |
| Cyberpunk 2077 Built-in Benchmark (`1024×724` FSR2) | Avg `42.08 FPS` (Peak `59.55 FPS`), native Metal HUD supported |
| 3DMark (Steel Nomad Light / Wild Life Extreme) | Sustained warm `11.61 FPS` / `20.80 FPS` (Cold peak `12.47` / `26.63 FPS`) |
| Safari / WebKit Benchmarks | Speedometer 3.1 `18.7`; MotionMark 1.3 `1,817.20 @ 60fps` |
| Geekbench 6.7.1 & 7-Zip 26.06 | Metal GPU `8/8` & CPU `32/32` passed; 7-Zip ~`6,583–6,730 MIPS` (1T), ~`34,926–38,267 MIPS` (8T) |
| Local LLM (`llama.cpp` Qwen2.5-1.5B Q4_K_M) | Metal (`14.99–15.39 t/s` pp512) and multi-threaded CPU run cleanly with zero errors |

## Installation

If you use an AI coding assistant, you can send it the following prompt (see [AI Agent Install Contract](docs/AGENT-INSTALL.md)):

```text
Please read https://raw.githubusercontent.com/xin1104/oneplus-pad-pro-macos/main/docs/AGENT-INSTALL.md in full first, then follow its safety rules to help me inspect my device, preview the plan, and run the installation.
```

### Prerequisites

- **OnePlus Pad Pro (`OPD2404`)** 128 GB / 256 GB / 512 GB (or third-party 1 TB upgraded, minimum 100 GiB usable storage; **8 GB / 12 GB / 16 GB** or **24 GB** upgraded RAM) with an unlocked bootloader; global **OnePlus Pad 2 (`OPD2403`)** has experimental recognition with automatic model and project-ID verification in the installer
- A host computer (Windows, macOS, or Linux — no Linux host required) with Google Platform-Tools (`fastboot` / `adb`), **Python 3.11+**, and a reliable USB-C cable
- Internet access: the bootstrap script downloads ~13 GiB of official macOS system files on demand from Apple's servers plus ~140 MiB of board drivers from the GitHub Release matching this repository's `VERSION` file (pass `--version` to select a different release), and installed macOS systems support direct in-place online updates
- Charger: flashing is blocked below **30%** battery when unplugged (or below **15%** when plugged in); see [docs/INSTALL.en.md](docs/INSTALL.en.md) for full details

### Installation Steps: Host-Assisted USB Bootstrap (Lossless Android F2FS Shrink / USB Push)

Keep the tablet booted into **Android (unlocked screen)** with USB debugging enabled (preserving encrypted Android data via online shrink requires Magisk / KernelSU / APatch root):

```powershell
# Windows (no Linux needed; requires Python 3.11+ and `python -m pip install cryptography zstandard`)
.\install-windows.bat

# Read-only dry-run preview (no reboot, no flash writes; automatically reuses system proxy if configured)
pwsh -File scripts\win_install.ps1 -Action install -DryRun
```

```sh
# macOS / Linux unified CLI (also supports --action upgrade and --action restore)
python3 scripts/pad_install.py bootstrap --action install --mode host-usb --dry-run
python3 scripts/pad_install.py bootstrap --action install --mode host-usb
```

> After installation, future kernel, driver, and userspace updates **do not require re-running the installer or rebooting back to Android** — check and apply live lossless updates directly from the `PadCompanion` menu bar app in macOS.

### First Boot in macOS: Default Account, Switching Back to Android & Live Updates

#### 1. Default Admin Account & Lock Screen Password

- **Default admin username**: `pad`
- **Default password**: `oneplus`
- **Auto-login & sleep lock screen**: Fresh installs enable **auto-login straight to the desktop** by default (or use the custom account you configured during setup). If the tablet sleeps and shows a lock screen password prompt upon wake, enter `oneplus` (or your custom password); without a physical keyboard, the system on-screen keyboard appears automatically on the lock screen. Change the password in Terminal via `passwd` (or **System Settings → Users & Groups**) and adjust wake-lock timeout under **System Settings → Lock Screen** as needed.

#### 2. How to Reboot from macOS Back to Android

- **Option 1 (Menu bar one-click, recommended)**: Click the **`PadCompanion`** icon in the top-right macOS menu bar → choose **Android** at the bottom (or **Boot Menu** / **Fastboot**) and confirm (the confirmation dialog also offers a "Reopen windows when logging back in" toggle, disabled by default and remembered across sessions).
- **Option 2 (System restart / CLI)**: Click ` → Restart…` (or run `sudo /private/var/ngpu/bin/boot-switch next android`), then select **`Android`** in the 3K boot menu with Volume keys and press Power.
- **Option 3 (When locked without a keyboard or unresponsive)**: **Hold the physical Power button for 8–10 seconds** to force a reboot; once the 3K boot menu appears, select **`Android`** with the Volume keys and confirm with the Power button.
- **Option 4 (Hardware-priority passthrough)**: **Hold the physical Volume Down button** while powering on or rebooting; `Stage 0` bypasses UEFI and macOS and boots straight into stock Android.

#### 3. Upgrading Without Switching Back to Android

Updating the kernel, drivers, and userspace components **does not require booting back into Android**; every upgrade automatically backs up the previous working boot slot to `EFI/PREV/` and preserves all macOS and Android user data:

- **One-click in-macOS live upgrade (no computer needed, recommended)**: While online, click `PadCompanion` in the menu bar → **Check Updates** → upgrade directly when a new release is available (supports stable/preview channels and an optional toggle to disable silent startup update checks); when already on the latest version, **Reinstall Latest** clears the cached archive and downloads a fresh full overwrite. It automatically bootstraps the signed Python runtime on demand, prelinks locally, backs up `EFI/PREV/`, preserves all personal data, and takes effect after restart.
- **Direct push from a computer to running macOS**: Enable **Remote Login** in macOS (**System Settings → General → Sharing**), then run on your computer:
  ```sh
  # macOS / Linux (on Windows: pwsh -File scripts\win_install.ps1 -Action upgrade -MacosHost <TABLET_IP>)
  python3 scripts/pad_install.py push-macos --host <TABLET_LAN_IP> --reboot
  ```

### Further Documentation & Building from Source

- **Installation, Downgrade Prep, Dual-Boot & Restore**: [docs/INSTALL.en.md](docs/INSTALL.en.md) ([简体中文](docs/INSTALL.md))
- **FAQ & Troubleshooting**: [docs/FAQ.en.md](docs/FAQ.en.md) ([简体中文](docs/FAQ.md))
- **AI Agent Install / Upgrade / Restore Contract**: [docs/AGENT-INSTALL.md](docs/AGENT-INSTALL.md)
- **Changelog**: [CHANGELOG.md](CHANGELOG.md)
- **Cross-Compilation Toolchain & Signing**: [toolchain/README.md](toolchain/README.md)
- **USB Deployment, Logs & Recovery**: [docs/usb-and-device-debugging.md](docs/usb-and-device-debugging.md)
- **Wireless Debugging & Remote Switching**: [docs/wireless-debugging.md](docs/wireless-debugging.md)
- **Internal Display & Graphics Stack Notes**: [docs/caihong-dpu.md](docs/caihong-dpu.md)

Building the native 16 KiB `arm64e` kernel and verifying an offline release directory on a Linux host:

```sh
# Read-only device inspection and stock OTA anti-rollback (ARB) baseline preflight
python3 scripts/pad_install.py inspect
python3 scripts/pad_install.py baseline-check --ota <payload.bin-or-img-dir>

# Cross-compile native 16 KiB kernel and run offline compliance verification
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

## How It Works

```text
OnePlus Pad Pro / Pad 2 (OPD2404 / OPD2403 · Snapdragon 8 Gen 3)
│  Stock XBL → ABL (unlocked, follows active A/B slot, persists boot-success after verification)
│
└─▶ Stage 0 Dual-Boot Pre-Loader (in active boot partition, embeds stock Android boot image)
     ├─▶ Hold Volume Down / Select Android in Menu Bar ──▶ Lossless boot to stock Android
     └─▶ Default Boot / Volume Up for Boot Menu ──▶ Board UEFI (caihongPkg + EFI/PREV rollback guard) → DarwinBoot
          └─▶ Loads UFS unixnu-boot payload (prelinked kernel, per-device DTB, trustcache, NativeMetal bundle)
               └─▶ XNU (native 16 KiB arm64e) + Apple stock kexts + OPD2404 board drivers
                    └─▶ Mounts direct UFS APFS (unixnu-root + unixnu-data) → macOS 27.3 Desktop
```

### Repository Layout

| Layer | Paths | Responsibility |
| --- | --- | --- |
| Board Config & Records | `board.toml`, `feeds.toml`, `porting.toml`, `configs/`, `dts/` | Device configuration, upstream feed locks, kernel configs, and board device trees |
| Boot, Installer & Userspace | `boot/`, `firmware/`, `installer/`, `userland/` | `Stage 0` booter, Project Mu UEFI, dual-boot transaction engine, and macOS companion daemons/apps |
| Kernel Drivers & Patches | `package/`, `patches/`, `drivers/` | SM8650 / OPD2404 kernel drivers, XNU & Mesa patch series, and native audio/graphics components |
| Toolchain & Host Scripts | `toolchain/`, `scripts/`, `tools/`, `tests/` | Isolated Linux arm64e toolchain, kernel prelinking, release packaging, and full test suite |
| Docs & Compliance | `docs/`, `LICENSES/`, `NOTICE`, `CONTRIBUTING.md`, `SECURITY.md` | Guides, acceptance criteria, third-party attributions, contribution rules, and security policy |

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing and [SECURITY.md](SECURITY.md) for security boundaries and vulnerability reporting.

## Community & Feedback

Feel free to report bugs or share logs via [GitHub Issues](https://github.com/xin1104/oneplus-pad-pro-macos/issues), or join the QQ group for feedback and community discussion:

- **QQ Group**: `904586236`

<p>
  <img src="docs/images/qq-group-qr.jpg" alt="OnePlus Pad Pro macOS QQ Group (904586236)" width="240" />
</p>

## Credits

This project builds directly upon the work of open-source contributors:

- [**breezeczz/UniXNU-caihong**](https://github.com/breezeczz/UniXNU-caihong): Early open-source foundation for native 16 KiB macOS 27.3, Adreno 750 `NativeMetal`, DPU 10.0, USB-C DisplayPort, and core hardware drivers on `OPD2404`;
- [**UniXNU**](https://github.com/UniXNU/UniXNU) & [**NativeMetal**](https://github.com/UniXNU/NativeMetal): Cross-device framework, XNU patches, DarwinBoot, and zero-Vulkan Metal compiler stack;
- [**yzddmr6/onepluspad-2pro-macos**](https://github.com/yzddmr6/onepluspad-2pro-macos): Engineering documentation conventions, OnePlus tablet peripheral references, and dual-boot installer design inspiration;
- [**limingerf/UniXNU-tb710fu**](https://github.com/limingerf/UniXNU-tb710fu), [**Axiang-dev/UniXNU-caihong**](https://github.com/Axiang-dev/UniXNU-caihong), and [**Project-Silicium/Mu-Silicium**](https://github.com/Project-Silicium/Mu-Silicium).

Full third-party attributions and license notices are recorded in [NOTICE](NOTICE).

## License

Original code and board integration are licensed under `BSD-2-Clause-Patent`; XNU kernel patches under `APSL-2.0`; Linux-derived Qualcomm video driver portions under `GPL-2.0-only`; selected graphics/platform helpers under `MIT`. Refer to the SPDX header in each file, full license texts in [LICENSES/](LICENSES/), and the attribution list in [NOTICE](NOTICE).

This repository distributes source code and build scripts only and contains no Apple system files. Any final images containing Apple files or linked outputs are strictly for local personal use on your own hardware and must not be redistributed.

## Disclaimer

<details>
<summary>Please read carefully before downloading, building, installing, or using this project</summary>

- This project is an open-source technical preview provided "AS IS", without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, and non-infringement.
- Unlocking the bootloader, modifying partition tables, and flashing third-party bootloaders carry inherent risks including permanent data loss, bricking, or voided warranty. You assume full responsibility and must maintain complete backups beforehand.
- This project is not affiliated with, endorsed by, or sponsored by Apple Inc., Qualcomm, or OnePlus. macOS is a registered trademark of Apple Inc. System files obtained directly from Apple are subject to Apple's software license agreements.

</details>
