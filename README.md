# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261229.2-t720-oneui8-r3.2**

- **Full ZIP (one file, manual install):** https://gofile.io/d/dlm8Fg6n
  - File: `2_OneUI8_SM-T720_20261229.2_r3.2_t720_wifi.zip`
  - Size: `2978223503` bytes
  - SHA-256: `4812c986175dd6ba22f167e8fc3f43d5734d4db3dc2387e5a13f8b1dc97dbdfc`
  - MD5: `9732e9b103e0836545c8adb33c7d1aed`
- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.2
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
4. Devices on r3 or r3.1 should flash the full r3.2 ZIP once (dirty flash keeps data). Coming from stock or One UI 7 requires Wipe > Format Data first.

## OTA updates

From r3.2 onward, updates are offered over the air through **Settings > Software update**.
The ROM verifies `ota/stable.sig` with the public key embedded in the ROM, downloads the
release parts, checks their SHA-256 and the full ZIP SHA-256, then installs through TWRP.

## r3.2 highlights

- Fixed OTA installation under SELinux Enforcing: battery check reads sysfs, recovery script write is verified and reboot-to-recovery permission is granted; manual Install clears stale failed/attempted state.
- Keeps all r3.1/r3/r2/r1 fixes (SELinux Enforcing, side fingerprint, Wi-Fi, signed OTA,
  debloat/deknox, OMR/metadata, Play-signed Open Camera).

## Previous releases

- r3.1 (`20261229.1-t720-oneui8-r3.1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.1
- r3 (`20261228.2-t720-oneui8-r3`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3
- r2 (`20261228.1-t720-oneui8-r2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- r1 (`20261227.1-t720-oneui8-r1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
