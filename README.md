# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261229.2-t720-oneui8-r3.2**

This repository contains the signed OTA channel for the **One UI 8 (Android 16)** SM-T720 port.
It is a separate channel from the One UI 7 repository (`Tetovsk1/t720-ota`) and is signed with
its own dedicated ECDSA P-256 key embedded in the ROM.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)
- [Releases](https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.2) - full update ZIP split into parts under 2 GB

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.

## r3.2 files

- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.2
- Full ZIP: `2_OneUI8_SM-T720_20261229.2_r3.2_t720_wifi.zip`
- Build: `20261229.2-t720-oneui8-r3.2`
- Size: `2978223503` bytes
- SHA-256: `4812c986175dd6ba22f167e8fc3f43d5734d4db3dc2387e5a13f8b1dc97dbdfc`
- MD5: `9732e9b103e0836545c8adb33c7d1aed`
- Release parts:
  - `.zip.001` (1,500,000,000 bytes) — SHA-256 `a915c2b0e9e3376f2983e5a3d334423c2bbaf3dd0fae6c152a26da924c32b167`
  - `.zip.002` (1,478,223,503 bytes) — SHA-256 `429baf23768ad26b169861c6de86e2c27ab63d8379bea6c18e0a539e011df7f9`
- Join parts: `cat 2_OneUI8_SM-T720_20261229.2_r3.2_t720_wifi.zip.00* > 2_OneUI8_SM-T720_20261229.2_r3.2_t720_wifi.zip`
  (or extract with 7-Zip on Windows), then verify the SHA-256.

## r3.2 highlights

- Fixed OTA installation under SELinux Enforcing: battery check reads sysfs, recovery script write is verified and reboot-to-recovery permission is granted; manual Install clears stale failed/attempted state.
- Keeps all r3.1/r3/r2/r1 fixes (SELinux Enforcing, side fingerprint, Wi-Fi, signed OTA,
  debloat/deknox, OMR/metadata, Play-signed Open Camera).

## Upgrade notes

- Devices on r3 or r3.1 must flash the full r3.2 ZIP once. Their old OTA service cannot complete an install due to the permissions bug fixed in r3.2.
- From r3.2 onward, OTA updates work normally; future releases will be offered over the air.
- Dirty flash from r3/r3.1 to r3.2 keeps user data. Coming from stock/One UI 7 requires Wipe > Format Data first.

## Previous releases

- r3.1 (`20261229.1-t720-oneui8-r3.1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.1
- r3 (`20261228.2-t720-oneui8-r3`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3
- r2 (`20261228.1-t720-oneui8-r2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- r1 (`20261227.1-t720-oneui8-r1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
