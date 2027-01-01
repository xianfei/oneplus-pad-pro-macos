<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# Frequently Asked Questions & Troubleshooting

[简体中文](FAQ.md) | **English**

This guide answers common questions for **OnePlus Pad Pro `OPD2404`** and global **OnePlus Pad 2 `OPD2403`** during pre-flash checks, dual-boot installation, daily macOS usage, and stock Android recovery. For full step-by-step instructions, see the [English Installation Guide](INSTALL.en.md) or [简体中文](INSTALL.md).

## Quick Navigation by Audience

- **Regular Users — Everyday Setup & Usage**: [1. Compatibility & Pre-Flash](#1-compatibility--pre-flash) · [2. Partitioning & Installation](#2-partitioning--installation) · [3. First Boot & Daily macOS Usage](#3-first-boot--daily-macos-usage) · [4. Dual-Boot Switching, Upgrades & Restore](#4-dual-boot-switching-upgrades--restore)
- **Developers & Advanced Troubleshooting**: [Read-Only Inspection & ARB Baseline Check](INSTALL.en.md#2-stock-baseline-unlocking--safe-downgrade) · [Manual Recovery Transactions & `export-undo`](INSTALL.en.md#4-advanced-manual-installation-local-images--recovery-mode) · [USB Debugging & Logs](usb-and-device-debugging.md) · [Wireless Debugging](wireless-debugging.md)

---

## 1. Compatibility & Pre-Flash

### 1. Which models and RAM configurations are supported? Will serial numbers collide?
- End-to-end silicon verification is completed on **OnePlus Pad Pro China Edition `OPD2404`, 16 GB + 512 GB, Snapdragon 8 Gen 3**. Other 8 GB / 12 GB / 16 GB RAM configurations and global **OnePlus Pad 2 `OPD2403`** are checked automatically by model code and hardware project ID during preflight.
- All personal serial numbers, MAC addresses, and private hardware identifiers are stripped from the repository. The installer derives a unique per-device ADT identity locally on your tablet so devices never collide.

### 2. Can I install from OxygenOS / ColorOS 15, 16, or a custom ROM?
- Preflight checks rely on the hardware project ID, unlocked bootloader status, and stock boot image compatibility rather than locking to one minor build string.
- Host-side `inspect` reads Android system properties over ADB, detects Magisk / KernelSU / APatch `su` paths automatically, and reports connection mode, device model/serial, RAM/storage capacity, active slot, and bootloader unlock state; when Android Root is available or in Fastboot mode, it also reports partition layout and boot guard status. If a custom ROM masks system properties, the on-tablet RAM installer preflight falls back to `/sys/firmware/fdt` to read the real hardware project ID.
- Always run a read-only check first without writing anything to the device, and run `baseline-check` if you also want to verify the stock baseline and ARB downgrade safety:
  ```sh
  python3 scripts/pad_install.py inspect
  python3 scripts/pad_install.py baseline-check
  ```

### 3. What does "unmerged Android OTA snapshot" or A/B slot tracking mean?
- OnePlus Pad Pro / Pad 2 uses seamless A/B slots, `boot_a` and `boot_b`. The installer automatically tracks whichever slot is active instead of assuming Slot A.
- If Android recently installed an OTA update whose dynamic partition snapshots have not finished merging, modifying partitions risks breaking Android. Boot back into Android, wait for the merge to finish, and re-run `inspect`.

### 4. Windows `adb` or `fastboot` cannot detect the tablet, or shows `????????????` / `no link`
- Enable **USB Debugging** in Developer Options and accept the RSA authorization prompt.
- In Windows Device Manager, if an `Android` or `ADB Interface` device shows a warning icon in Fastboot mode, install the Microsoft-signed **Google Android USB Driver** for WinUSB and select **Android Bootloader Interface** manually.
- If entering Fastboot via `adb reboot bootloader` from Android leaves `fastboot devices` stuck at `???????????? fastboot` or causes `Write to device failed (no link)`, the stock ABL USB controller did not reset cleanly on the warm-reboot path:
  - Prefer restarting into Fastboot from the **Fastboot** button at the bottom of the macOS `PadCompanion` menu bar panel;
  - When in Android, power off completely first, then cold-boot into Fastboot by holding **Volume Down + Power**;
  - If already stuck on the broken Fastboot screen, replug the USB-C cable or switch to a native motherboard USB port, or hold Power to force shut down and cold-boot into Fastboot.
- Plug directly into a native host USB port with a reliable cable instead of an unpowered hub.

### 5. Why does my tablet fail to stay in Fastboot on ColorOS 17 / Android 17 `OPD2404_17.0.0.x`?
- The ColorOS 17 stock bootloader `abl` disables traditional Bootloader USB Fastboot enumeration and automatically reboots back to Android after roughly 25 seconds. Userspace `fastbootd` does not support `fastboot boot installer.img`.
- Roll back to ColorOS 16 first using the official OnePlus downgrade tool or a model-matched official ColorOS 16 downgrade full package before installing.
- **Never flash an older `abl.img` by itself**, as that risks triggering Snapdragon 8 Gen 3 hardware Anti-Rollback ARB lockout.

---

## 2. Partitioning & Installation

### 1. How much free space is needed to keep existing Android data?
- Host-assisted installation uses **online lossless F2FS shrinking** to carve space from the end of `userdata` without formatting.
- If free space is insufficient for macOS volumes, the installer notifies you safely instead of forcing a broken partition layout. Always keep external backups of irreplaceable photos and files before repartitioning.
- ColorOS rounds decimal storage tiers upward in Settings; for example, allocating `128 GiB`, roughly 137.4 GB, reports as the `256 GB` tier. If you want ColorOS Settings to stay in the `128 GB` tier, choose `110–118 GiB` for Android.

### 2. Does Host-Assisted USB Bootstrap via `install-windows.bat` or `host-usb` preserve Android data? Do I need a proxy?
- **Host-Assisted Bootstrap via `install-windows.bat` or `pad_install.py bootstrap`**: Currently the single supported flashing method. It preserves existing Android data by default via online F2FS shrink when Magisk, KernelSU, or APatch root is available in booted Android, and lets your computer cache & push downloads over USB; if you prefer a fresh layout without keeping Android data, pass `-EraseAndroidData` or `--erase-userdata`.
- **Proxy**: Not required in general. Direct download from Apple's official CDN works out of the box; only set a proxy if your network has trouble reaching GitHub Releases for the ~140 MiB board archive.

### 3. Will a power loss or USB disconnect mid-flash brick the tablet?
- The installer uses a transactional state machine, dual GPT backups, and pre-commit verification. If interrupted mid-transaction, reconnecting via the host installer or running `recover-gpt` detects the pending state and guides safe recovery rather than blindly overwriting partitions.
- Holding **Volume Down** during power-on triggers `Stage 0` direct passthrough to stock Android, and UEFI includes an `EFI/PREV/` automatic rollback slot.

---

## 3. First Boot & Daily macOS Usage

### 1. I have no physical keyboard. How do I log in and type?
- The built-in **`pad-osk`** daemon monitors LoginWindow, Lock Screen, and Aqua desktop:
  - Automatically shows the system Accessibility Keyboard on LoginWindow and Lock Screen, and enables the half-screen Touch Keyboard by default on the unlocked desktop when no physical keyboard is connected;
  - Hides automatically when the magnetic keyboard, Bluetooth keyboard, or USB keyboard attaches, while accurately filtering stylus/digitizer HID interfaces so attaching a stylus never suppresses the on-screen keyboard;
  - Supports two modes with full reboot persistence: **Touch Keyboard** is enabled by default, auto-showing on text focus and remembering docked/floating layout, landscape style, floating position, and manual pinned visibility; or toggle it off in `PadCompanion` to switch back to the compact macOS system virtual keyboard, where the desktop open/closed preference persists across reboots while LoginWindow and Lock Screen always keep it available.

### 2. How does Wi-Fi work across menus and sleep?
- WCN7850 is exposed as native `en0`, supporting 2.4 GHz / 5 GHz Wi-Fi with Open, WPA2, and WPA3-SAE directly from the macOS menu bar and Control Center.
- Wi-Fi credentials entered in the installer are handed off securely to the macOS Keychain on first desktop boot and wiped from plaintext; deep sleep cleanly powers down Wi-Fi and reconnects on wake.

### 3. What does the `PadCompanion` menu bar icon provide?
Click the tablet icon in the top-right menu bar:
- **Live Hardware Telemetry**: Battery %, real-time charge/discharge watts, charging protocol & bypass/thermal-hold state covering 67W SUPERVOOC, USB-C PD 9V, QC 9V, and USB Wall plus persisted "Last Charge" protocol & peak wattage after unplugging, battery temperature, CPU usage & live frequency/boost state, smoothed CPU core average temperature with hotspot details available under expanded hardware stats, GPU temperature, magnetic stylus battery, RAM usage, and panel refresh rate, with an optional live power/CPU readout in the menu bar.
- **Quick Controls**:
  - **Keep Awake**: Prevent display idle sleep;
  - **Auto-Rotate Screen**: Lock/unlock 4-way auto-rotation immediately;
  - **Rear Torch**: Graphical toggle and multi-level brightness submenu across 25% / 50% / 75% / 100% / Off, backed by `pad-torch` with guided administrator authorization;
  - **On-Screen Keyboard & Touch Keyboard**: Manually toggle visibility or enable/disable the half-screen **Touch Keyboard**; turning it off switches to the system virtual keyboard and hides the Docked/Floating selector while persisting your state across reboots;
  - **Mac Keyboard Layout & Stylus Anti-Drop / Idle Refresh at 30 Hz / 120 Hz**: Toggle keyboard modifier layout and adaptive refresh floor, gracefully disabled with a hint on older kernels;
  - **Battery Charge Limit**: Set 80% / 90% / 100% charge-cap presets with live charge policy & peak wattage status;
  - **Night Shift**: Hardware warm color backed by the DSPP color matrix, switching between Off / 4800K / 3800K / 3000K presets;
  - **Power Mode**: Switch directly between Eco, Balanced, and Boost performance and thermal tuning tiers without password prompts; automatically steps down from Boost under heavy thermal pressure while preserving hardware ceilings;
  - **Auto Sleep**: Off by default, with 10s / 30s / 60s opt-in timers; automatically enters deep sleep after screen-off when no sleep assertions, external displays including HPD handshake, active USB host devices, or running online updates are present;
  - **Touch Mode**: Switch between Direct touchscreen input and virtual Trackpad mode with native multitouch gestures and automatic macOS tap-to-click setup;
  - **Palm Reject**: Choose Off, Standard, or Strong to tune accidental trackpad palm rejection while typing on the wired Pogo or Bluetooth official magnetic keyboard without blocking shortcuts or clicks;
  - **Tap screen to wake**: Toggle touch-to-wake while the screen is off; closing the magnetic cover always blocks touch input and accidental wakes;
  - **Independent Reverse Mouse / Trackpad Scroll**: Control mouse and trackpad scroll direction separately, with step-by-step Accessibility permission instructions if not yet granted.
- **Diagnostics, Maintenance & Updates**: One-click **Export Hardware Diagnostics** for read-only telemetry including charge policy, Night Shift, and reboot-persistent crashlog summary `hw.opd2404_crashlog_status` with zero credentials, or run the sudo-free `pad-diag.sh --json` CLI; **Check for Updates & Live Upgrade** tracks official stable releases by default with optional preview channel and startup silent-check toggle, and offers **Reinstall Latest** to clear cached archives for a fresh full overwrite when already on the latest version; also includes one-click rollback and maintenance preflight tools.
- **Dual-Boot Switching & Shutdown Options**: One-click bottom buttons to reboot into **Android**, **Boot Menu**, or **Fastboot**, with a remembered "Reopen windows when logging back in" checkbox in shutdown/switch confirmation dialogs that defaults to off.

### 4. How do auto-rotation `pad-rotated`, rear torch `pad-torch`, and Low Power Mode `pad-powerd` behave?
- **Auto-Rotation & Display Scaling**: Rotates smoothly across 0° / 90° / 180° / 270° with touch/stylus coordinate sync and 4-way 6-speaker stereo channel remapping. The 12.1-inch 3K panel advertises `Display P3` wide color gamut, 5 Retina HiDPI scaling modes at 150% / 175% / 200% / 225% / 250% with 200% default, 30 Hz idle refresh drop, and 120 Hz stylus anti-drop mode. Attaching the official magnetic keyboard via Pogo pins locks 0° landscape; detaching to Bluetooth mode restores free rotation after a 1.5 s debounce. On older kernels lacking touch-rotation sync, it stays in safe read-only mode. Check with `/private/var/ngpu/bin/pad-rotated --probe`.
- **Rear Torch CLI**: Read status without sudo via `/private/var/ngpu/bin/pad-torch status`, or control with `sudo /private/var/ngpu/bin/pad-torch on 60 30` and `off`. Closing the lid or entering sleep shuts the torch off automatically.
- **Low Power Mode, Typing Palm Rejection & Critical Guard**: Enabling macOS Low Power Mode caps Adreno 750 GPU performance tier cleanly while preserving dynamic refresh rate; official magnetic keyboard typing automatically suppresses accidental trackpad contacts for 300 ms across both wired Pogo and Bluetooth modes without blocking shortcuts, ongoing drags, or physical clicks; at `<= 3%` sustained net discharge, `pad-powerd` flushes filesystem caches and triggers protective sleep to prevent APFS corruption.

### 5. Apple Account, App Store, Apple Music, and Runtime Troubleshooting
- **Account sign-in**: Sign in with your Apple Account password plus a 6-digit trusted-device or SMS verification code. Because the tablet does not include an Apple Secure Enclave, Passkey prompts and Advanced Data Protection are not supported.
- **App Store app availability**: Cross-region search and installation are supported for native `arm64` and Universal Mac apps. iPhone/iPad-only apps and Intel-only `x86_64` apps are not shown or cannot run due to platform and architecture limits.
- **Apple Music streaming**: Online playback requires Google Chrome installed at `/Applications/Google Chrome.app`. Open Chrome manually once after installation to clear Gatekeeper quarantine, or run `xattr -dr com.apple.quarantine "/Applications/Google Chrome.app"`.
- **Browser / Electron hover flicker**: If you encounter hover flicker in Edge, Chrome, or Electron apps, you can toggle full single-layer composition at runtime without rebooting:
  ```sh
  sudo sysctl -w hw.opd2404_dpu_two_layer=0
  # Re-enable multi-layer direct scanout:
  sudo sysctl -w hw.opd2404_dpu_two_layer=1
  ```
- **Sync agent crash logs when signed out of iCloud**: Without an active Apple Account, macOS user agents such as `SafariBookmarksSyncAgent` and `AuthenticationServicesAgent` may periodically log restarts. This is harmless; if you do not use iCloud sync, you can pause those user agents reversibly with `launchctl` and re-enable them anytime.

---

## 4. Dual-Boot Switching, Upgrades & Restore

### 1. How do I switch between macOS and Android?
1. **From macOS**: Click `PadCompanion` in the menu bar → click **Android**, **Boot Menu**, or **Fastboot** at the bottom.
2. **From rooted Android**: Run `sh userland/boot-switch/android/pad-boot-switch.sh next macos`.
3. **Hardware keys on boot**: Hold **Volume Down** to boot stock Android directly via `Stage 0`; hold **Volume Up** to enter the 3K bilingual UEFI boot menu.

### 2. Do upgrades erase my macOS or Android data? Are pure-macOS or macOS-only reinstall options supported?
- **No**. Upgrading via `PadCompanion`'s in-macOS live updater, `scripts/pad_install.py bootstrap --action upgrade`, or `scripts\win_install.ps1 -Action upgrade` updates only the bootloader, kernel, drivers, and companion services while preserving both macOS and Android user data.
- The installer also supports a **pure-macOS single-OS maximized layout** via `--pure-macos` / `-PureMacos` for fresh installs, and a **clean macOS reinstall while preserving Android data** maintenance option via `--action reinstall` / `-Action reinstall` on existing dual-boot devices.

### 3. How do I completely restore stock Android? What is `export-undo` for?
- **Stock backup locations by installation mode**:
  - **`host-usb` default USB host-assisted install**: During initial installation, stock GPT and active-slot boot backups are saved **in both locations** — exported over USB and verified on your computer under `.cache/pad-installer/recovery/<session-id>/`, and written to the tablet's `unixnu-boot` partition under `EFI/CAIHONG/backup/`.
  - **`tablet-wifi` Wi-Fi handoff to tablet**: Stock backups are always written to `EFI/CAIHONG/backup/` on the tablet. A computer-side copy under `.cache/pad-installer/recovery/<session-id>/` is created only when starting from booted Android with Root access so the host can read stock partitions beforehand; if started directly from Fastboot or without Android Root, only the tablet-side `EFI/CAIHONG/backup/` copy is created and the tool warns you to keep an independent backup.
  - **`tablet-wizard` on-tablet 3K touch wizard**: Stock backups are likewise stored in `EFI/CAIHONG/backup/` on the tablet; a computer-side `.cache/pad-installer/recovery/<session-id>/` copy is created only when Android online preflight has Root access.
- **`export-undo` verification vs. lifting reboot protection**: The `export-undo` subcommand exports and verifies retained in-RAM pre-upgrade rollback images over USB if an upgrade transaction fails and activates reboot protection. **Passing export verification does not automatically clear reboot protection**: the tablet lifts the reboot block and returns `verified` only when no boot-LUN hold or pending install state remains and the internal flash read-only lock is confirmed; if a hold or unconfirmed read-only state persists, the tablet returns `verified-hold`, keeping reboot protection active — keep power and USB connected and do not reboot until disk and partition state are verified.
- To uninstall dual-boot and restore stock Android partitions and bootloader, run the one-click restore flow starting with a dry-run preview:
```sh
python3 scripts/pad_install.py bootstrap --action restore --dry-run
python3 scripts/pad_install.py bootstrap --action restore
```
