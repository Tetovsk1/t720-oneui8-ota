# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261229.4-t720-oneui8-r3.4**

- **Full ZIP (one file, manual install):** https://gofile.io/d/Pbk2yLHL
  - File: `2_OneUI8_SM-T720_20261229.4_r3.4_t720_wifi.zip`
  - Size: `2989720529` bytes
  - SHA-256: `8073fcf11e1bd6b6e2c30df5aa215e84ce1de9192fbb2be00a56d15694f701be`
  - MD5: `7715bb35326945d9aa4a856f894973ab`
- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.4
- XDA thread: https://xdaforums.com/t/rom-sm-t720-one-ui-8-wi-fi-one-ui-8-port-for-galaxy-tab-s5e.4815374/

This repository contains the signed OTA channel for the **One UI 8 (Android 16)** SM-T720 port.
It is a separate channel from the One UI 7 repository (`Tetovsk1/t720-ota`) and is signed with
its own dedicated ECDSA P-256 key embedded in the ROM.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)

For manual installation, download the **full ZIP above** and flash it in TWRP. The split files
attached to GitHub Releases are used only by the in-ROM OTA updater; do not download or join
them manually.

## Manual installation

1. Download the full ZIP from Gofile and verify its SHA-256.
2. Copy it to the device and boot into TWRP.
3. Flash the full ZIP and reboot (first boot may take 5-10 minutes).
4. Devices on r3.3 receive r3.4 over the air. Devices on r3, r3.1 or r3.2 must flash the full r3.4 ZIP once (dirty flash keeps data). Coming from stock or One UI 7 requires Wipe > Format Data first.

## OTA updates

From r3.4 onward, automatic updates only download and prepare the package and post an
"Update ready to install" notification; they never reboot automatically. Installation always
requires user confirmation and shows a "Preparing update..." screen with a Cancel option
before rebooting to recovery.

The ROM verifies `ota/stable.sig` with the public key embedded in the ROM, downloads the
release parts, checks their SHA-256 and the full ZIP SHA-256, then installs through TWRP.

Note for devices on r3.3: the old OTA service may download, install and reboot automatically
one last time for the r3.3 -> r3.4 update. The new confirmation/notification behavior is active
from r3.4 onward.

## r3.4 highlights

- Fixed OTA download progress and ETA for packages larger than 2 GiB (smooth progress instead of jumping to 99% / 1s).
- Manual installation shows "Preparing update..." with Cancel; automatic updates only prepare and notify.
- Updated T720OTA to v2.1-oneui8 (correct size display, actionable ready notification, preparation screen).
- Enlarged the status bar Wi-Fi icon by ~30% via product RRO overlay.
- Keeps all r3.3/r3.2/r3.1/r3/r2/r1 fixes.

## Previous releases

- r3.3 (`20261229.3-t720-oneui8-r3.3`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.3
- r3.2 (`20261229.2-t720-oneui8-r3.2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.2
- r3.1 (`20261229.1-t720-oneui8-r3.1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.1
- r3 (`20261228.2-t720-oneui8-r3`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3
- r2 (`20261228.1-t720-oneui8-r2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- r1 (`20261227.1-t720-oneui8-r1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
