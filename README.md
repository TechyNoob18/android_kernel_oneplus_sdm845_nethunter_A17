# Android 17 Kali NetHunter Kernel for OnePlus 6 / 6T (enchilada / fajita)

**Kernel:** `4.19.325-NetHunter`
**ROM:** LineageOS 24 (Android 17)
**Author:** TechyNoob (`TechyNoob18`)
**Devices:** OnePlus 6 (enchilada) / OnePlus 6T (fajita) — SDM845

---


## Target ROM Compatibility
- **Target ROM:** [Unofficial LineageOS 24 (Android 17) for OnePlus 6T (`fajita`) / OnePlus 6 (`enchilada`)](https://xdaforums.com/t/rom-unofficial-fajita-17-lineageos-24.4765366/)
- **Why This Kernel Exists:** Official Kali NetHunter kernels currently target **LineageOS 22.2 (Android 15)**; this `4.19.325-NetHunter` kernel brings full NetHunter, HID, and USB Wi-Fi monitor/injection support to **Unofficial LineageOS 24 (Android 17)**.

## Features

- **`SYSVIPC`**, **`USER_NS`**, **`POSIX_MQUEUE`** — container and namespace support
- **WireGuard** — modern VPN tunnel
- **USB Gadget HID** + `/system/xbin/hid-keyboard` — HID keyboard injection support
- **Bluetooth HCI USB/UART** — Bluetooth controller support
- **CAN-bus** — Controller Area Network support
- **Built-in (`=y`) USB Wi-Fi drivers** with monitor mode and packet injection
- **Bundled `/system/etc/firmware/` blobs** for all supported adapters

## Supported USB Wi-Fi Chipsets

| Driver | Chipset / Adapter | Monitor Mode | Packet Injection |
|--------|------------------|--------------|------------------|
| `rtl8xxxu` | RTL8188EU / RTL8723B (TP-Link TL-WN725N, TL-WN722N v2/v3) | ✅ | ✅ |
| `88XXau` | RTL8812AU / RTL8811AU | ✅ | ✅ |
| `rtl8187` | RTL8187L | ✅ | ✅ |
| `rtl8192cu` | RTL8192CU | ✅ | ✅ |
| `ath9k_htc` | Atheros AR9271 / AR7010 | ✅ | ✅ |
| `carl9170` | Atheros AR9170 USB | ✅ | ✅ |
| `ar5523` | Atheros AR5523 | ✅ | ✅ |
| `rt2800usb` | Ralink RT2870 / RT3070 / RT3572 / RT5370 / RT5572 | ✅ | ✅ |
| `rt73usb` | Ralink RT2571 / RT2671 | ✅ | ✅ |
| `rt2500usb` | Ralink RT2500USB | ✅ | ✅ |
| `mt7601u` | MediaTek MT7601U | ✅ | ✅ |
| `mt76x0u` | MediaTek MT7610U | ✅ | ✅ |
| `mt76x2u` | MediaTek MT7662U | ✅ | ✅ |
| `zd1211rw` | ZyDAS ZD1211 / ZD1211B | ✅ | ✅ |

All firmware blobs are bundled at `/system/etc/firmware/` inside the flashable zip.

> **Note:** Not every issue is claimed fixed. This is an ongoing release — see the Bug Reporting section below.

---

## Installation Guide

### Requirements

- OnePlus 6 (enchilada) or OnePlus 6T (fajita)
- LineageOS 24 (Android 17) installed
- Custom recovery: OrangeFox, TWRP, or Lineage Recovery
- Magisk (recommended for root and module support)

### Flashing Steps

1. Download `NetHunter-Kernel-OnePlus6-6T-LOS24-v2.0.zip` from the [Releases](https://github.com/TechyNoob18/android_kernel_oneplus_sdm845_nethunter_A17/releases) page.
2. Reboot to recovery: `adb reboot recovery`
3. In recovery, select **Install** → choose the zip file → swipe to flash.
4. Reboot system.

### Magisk Modules Installed Automatically

The zip includes AnyKernel3 which installs two Magisk modules on devices with `/data/adb/modules`:

- **`nethunter-kernel`** — Wireless firmware blobs, `hid-keyboard` binary, and kernel assets.
- **`nethunter_usb_wifi`** — USB Wi-Fi auto-bring-up watcher. Watches `/sys/class/net/wlan1` and brings it UP on USB plug-in so OneShot WPS and wifite work without manual `ip link set` commands.

### Magisk Root Preservation

This kernel zip does **not** overwrite the Magisk ramdisk overlay. If you are already rooted with Magisk, root is preserved after flashing.

---

## Bug Reporting

Found an issue? Please file a bug report using the repository's [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.md).

When reporting, please include:

- **Device model:** `OnePlus 6` (enchilada) or `OnePlus 6T` (fajita)
- **ROM build date:** From LineageOS 24 settings
- **`uname -a`** output
- **USB Adapter VID:PID:** From `lsusb`
- **Wireless interfaces:** From `iw dev`
- **`dmesg` logs** relevant to the issue (filter by driver name, e.g. `rtl8xxxu`, `ath9k_htc`, `rt2800usb`, etc.)

Do not report issues unrelated to this kernel build (e.g., ROM bugs, hardware failures).

---

## Credits

- **EdwinMoq** (`https://github.com/EdwinMoq/android_kernel_oneplus_sdm845`) — Base LineageOS 24 (`4.19`) SDM845 kernel source
- **Kali NetHunter Team** (`https://gitlab.com/kalilinux/nethunter`) — Official NetHunter `4.9` (`nethunter-lineage-22.2`) wireless/HID/CAN patches, firmware blobs, and `hid-keyboard`
- **osm0sis** (`https://github.com/osm0sis/AnyKernel3`) — AnyKernel3 zip installer framework
- **aircrack-ng / kimocoder** (`https://github.com/aircrack-ng/rtl8812au`) — `rtl8812au` (`88XXau`) wireless driver

---

**License:** GNU General Public License v2.0
