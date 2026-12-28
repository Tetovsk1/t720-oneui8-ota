# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261228.2-t720-oneui8-r3**

This repository contains the signed OTA channel for the **One UI 8 (Android 16)** SM-T720 port.
It is a separate channel from the One UI 7 repository (`Tetovsk1/t720-ota`) and is signed with
its own dedicated ECDSA P-256 key embedded in the ROM.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)
- [Releases](https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3) - full update ZIP split into parts under 2 GB

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.

## r3 files

- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3
- Full ZIP: `2_OneUI8_SM-T720_20261228.2_r3_t720_wifi.zip`
- Build: `20261228.2-t720-oneui8-r3`
- Size: `2978220199` bytes
- SHA-256: `dc63773f0b65c1ea61f07fd830db7b1b78d437a6bba2f11ef107b8221797a5f4`
- Release parts:
  - `.zip.001` (1,500,000,000 bytes) — SHA-256 `2d5299548e9bafa2c5ca22145775063815a38f42c41d1fbc53237f037881b068`
  - `.zip.002` (1,478,220,199 bytes) — SHA-256 `e419352429bb7d8179088ed0f695d6be385520d06f14a49cdffd3130d0beff27`
- Join parts: `cat 2_OneUI8_SM-T720_20261228.2_r3_t720_wifi.zip.00* > 2_OneUI8_SM-T720_20261228.2_r3_t720_wifi.zip`
  (or extract with 7-Zip on Windows), then verify the SHA-256.

## r3 highlights

- Fixed Quick Settings/notification transparency (blur flags restored while keeping
  Launcher LowEnd profile and disabling unused AI Agent flag).
- Software performance tuning: zram lzo -> lz4 at early init; corrected invalid
  swappiness init value (160 -> 60; runtime already 60).
- Stock CPU/GPU clocks, stock kernel and thermal limits; OC investigation found
  504 MHz GPU unstable at all voltage corners and CPU OSM LUT protected by TZ/XPU.
- Keeps all r2/r1 fixes (SELinux Enforcing, side fingerprint, Wi-Fi, signed OTA,
  debloat/deknox, OMR/metadata, Play-signed Open Camera).

## Previous releases

- r2 (`20261228.1-t720-oneui8-r2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- r1 (`20261227.1-t720-oneui8-r1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
- Dirty flash from r2 to r3 keeps user data. Coming from stock/One UI 7 requires Wipe > Format Data first.
