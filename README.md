# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261227.1-t720-oneui8-r1**

This repository contains the signed OTA channel for the **One UI 8 (Android 16)** SM-T720 port.
It is a separate channel from the One UI 7 repository (`Tetovsk1/t720-ota`) and is signed with
its own dedicated ECDSA P-256 key embedded in the ROM.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)
- [Releases](https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1) - full update ZIP split into parts under 2 GB

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.

## r1 files

- Full ZIP: `2_OneUI8_SM-T720_20261227.1_r1_t720_wifi.zip`
- Size: `2980335534` bytes
- SHA-256: `e48dd1d6ee040dbec3a7f287c053cef4a001e8ae8e972200ab9fd57588b3ce8a`
- Release parts: `.zip.001` (1,500,000,000 bytes) + `.zip.002` (1,480,335,534 bytes)
- Join parts: `cat 2_OneUI8_SM-T720_20261227.1_r1_t720_wifi.zip.00* > 2_OneUI8_SM-T720_20261227.1_r1_t720_wifi.zip`
  (or extract with 7-Zip on Windows), then verify the SHA-256.
