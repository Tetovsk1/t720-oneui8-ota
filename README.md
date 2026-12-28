# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 8

Current public build: **20261228.1-t720-oneui8-r2**

This repository contains the signed OTA channel for the **One UI 8 (Android 16)** SM-T720 port.
It is a separate channel from the One UI 7 repository (`Tetovsk1/t720-ota`) and is signed with
its own dedicated ECDSA P-256 key embedded in the ROM.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)
- [Releases](https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2) - full update ZIP split into parts under 2 GB

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.

## r2 files

- Release: https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r2
- Full ZIP: `2_OneUI8_SM-T720_20261228.1_r2_t720_wifi.zip`
- Build: `20261228.1-t720-oneui8-r2`
- Size: `2978237236` bytes
- SHA-256: `c1e0ef00ac183330f9c024204bdf723dc1133f2c87216265619791c10fd2b57b`
- Release parts:
  - `.zip.001` (1,500,000,000 bytes) — SHA-256 `a95c069f7df13cd6725383786a273120fa24cbee38a8fa649193cccfb42d23b7`
  - `.zip.002` (1,478,237,236 bytes) — SHA-256 `280c6202ea0b1b340dac93f0e9b24df0f72cd303eae11645890327cadf314513`
- Join parts: `cat 2_OneUI8_SM-T720_20261228.1_r2_t720_wifi.zip.00* > 2_OneUI8_SM-T720_20261228.1_r2_t720_wifi.zip`
  (or extract with 7-Zip on Windows), then verify the SHA-256.

## r2 highlights

- Restored Galaxy Store, Sound quality and effects (Dolby Atmos, Equaliser,
  Loudness normalisation, Adapt sound, UHQ upscaler) and Separate app sound.
- Real-time network speed in the status bar.
- Removed Motion smoothness, Aspect ratio, Camera cutout and Face recognition options.
- Side button > Double press restored without the broken Samsung Camera entry.
- Edge panels sizing/proportions fixed in portrait and landscape.
- Official Play Store-signed Open Camera 1.57.1 (versionCode 98), updateable through Google Play.
- Keeps all r1 fixes (SELinux Enforcing, side fingerprint sensor, Wi-Fi, separate signed OTA).

## Previous release

- r1 (`20261227.1-t720-oneui8-r1`) remains available at
  https://github.com/Tetovsk1/t720-oneui8-ota/releases/tag/r1
- Dirty flash from r1 to r2 keeps user data.
