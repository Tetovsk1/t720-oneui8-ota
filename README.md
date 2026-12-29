# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261229.3-t720-oneui8-r3.3**

- **Full ZIP (one file, manual install):** https://gofile.io/d/MxQ4Gjtt
  - File: `2_OneUI8_SM-T720_20261229.3_r3.3_t720_wifi.zip`
  - Size: `2989687578` bytes
  - SHA-256: `21b4f20aadc9d1f164135637a7d1d7c95a579552313f93ca70708325942231be`
  - MD5: `0ae320978dc153ed4f9b7ec552e9da59`
- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.3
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
4. Devices on r3.2 receive r3.3 over the air. Devices on r3 or r3.1 must flash the full r3.3 ZIP once (dirty flash keeps data). Coming from stock or One UI 7 requires Wipe > Format Data first.

## OTA updates

From r3.2 onward, updates are offered over the air through **Settings > Software update**.
The ROM verifies `ota/stable.sig` with the public key embedded in the ROM, downloads the
release parts, checks their SHA-256 and the full ZIP SHA-256, then installs through TWRP.

## r3.3 highlights

- Restored bootloader CSC sales code initialization (ro.csc.sales_code), fixing Gaming Hub network error 101.
- Restored Samsung Photo Editor (PhotoEditor_AIFull) from the X900 base.
- Keeps all r3.2/r3.1/r3/r2/r1 fixes (including OTA installation under SELinux Enforcing, SELinux Enforcing, side fingerprint, Wi-Fi, signed OTA, debloat/deknox, OMR/metadata, Play-signed Open Camera).

## Previous releases

- r3.2 (`20261229.2-t720-oneui8-r3.2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.2
- r3.1 (`20261229.1-t720-oneui8-r3.1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.1
- r3 (`20261228.2-t720-oneui8-r3`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3
- r2 (`20261228.1-t720-oneui8-r2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- r1 (`20261227.1-t720-oneui8-r1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
