# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261229.1-t720-oneui8-r3.1**

This repository contains the signed OTA channel for the **One UI 8 (Android 16)** SM-T720 port.
It is a separate channel from the One UI 7 repository (`Tetovsk1/t720-ota`) and is signed with
its own dedicated ECDSA P-256 key embedded in the ROM.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)
- [Releases](https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.1) - full update ZIP split into parts under 2 GB

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.

## r3.1 files

- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3.1
- Full ZIP: `2_OneUI8_SM-T720_20261229.1_r3.1_t720_wifi.zip`
- Build: `20261229.1-t720-oneui8-r3.1`
- Size: `2978224283` bytes
- SHA-256: `75cedf72f5846397a707f02b7783dfd8a29ee9c8e710eea563e02a792ec53c46`
- MD5: `395834151f29309e3a1ad04a76d1bff0`
- Release parts:
  - `.zip.001` (1,500,000,000 bytes) — SHA-256 `f0ca8dc8484000de86d6d15720d7b4d17aa5f89a092218dcf16c303a27daa39d`
  - `.zip.002` (1,478,224,283 bytes) — SHA-256 `c2c1f82748a275725410b6e38ff294abd9b4c4a1a94d831db57ce62638bc21be`
- Join parts: `cat 2_OneUI8_SM-T720_20261229.1_r3.1_t720_wifi.zip.00* > 2_OneUI8_SM-T720_20261229.1_r3.1_t720_wifi.zip`
  (or extract with 7-Zip on Windows), then verify the SHA-256.

## r3.1 highlights

- Removed the Galaxy AI settings entry (AI components are not included).
- Reduced background process limit and removed leftover diagnostic logging components.
- Keeps all r3/r2/r1 fixes (SELinux Enforcing, side fingerprint, Wi-Fi, signed OTA,
  debloat/deknox, OMR/metadata, Play-signed Open Camera).

## Previous releases

- r3 (`20261228.2-t720-oneui8-r3`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r3
- r2 (`20261228.1-t720-oneui8-r2`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- r1 (`20261227.1-t720-oneui8-r1`): https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
- r3.1 is offered over the air to devices on r3. Devices on r2 or older should flash the full r3.1 ZIP.
- Dirty flash from r3 to r3.1 keeps user data. Coming from stock/One UI 7 requires Wipe > Format Data first.
