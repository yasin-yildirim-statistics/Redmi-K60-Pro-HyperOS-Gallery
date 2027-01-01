# Unofficial HyperOS Gallery & HyperCore Fix for Redmi K60 Pro

Unofficial Magisk, KernelSU, KernelSU Next, and APatch modules bringing camera-safe HyperCore, HyperOS Gallery 4.3.1.15, and Android 17 fixed MiMediaEditor 2.3.0.9.1 to Redmi K60 Pro on Android 17 AOSP ROMs such as LineageOS 24 and crDroid 17.

> **Note:** Only tested with the De-Googled HyperOS Gallery build.

## Release Packages
Pick the package that fits your setup from **Releases**:

1. **`HyperCore_Fix_v2.0.zip`** — Standalone camera-safe HyperCore framework fix without Gallery.
2. **`HyperCore_DeGoogled_Gallery_v2.0.zip`** — HyperCore Fix + De-Googled HyperOS Gallery 4.3.1.15 (Google Photos banners and sync prompts removed) + Android 17 fixed Media Editor 2.3.0.9.1.
3. **`HyperCore_Stock_Gallery_v2.0.zip`** — HyperCore Fix + Stock HyperOS Gallery 4.3.1.15 with Google Photos integration + Android 17 fixed Media Editor 2.3.0.9.1.

## Key Fixes Included
- **Camera-safe HyperCore:** Strips legacy Adreno 640 vendor OpenCL libraries and CTA prop conflicts so HyperOS Camera, GCam, and Stock Camera all work at full resolution alongside HyperOS Gallery.
- **Android 17 Media Editor fix:** Patches the `ResourcesManager` reflection crash in `MiMediaEditor` so photo editing works on Android 17.
- **OTA updates & Action button:** Supports in-app updates via `updateJson` and opens this repository from the root manager Action button.

## Installation
1. Download one of the 3 zips from **Releases**.
2. Flash it in Magisk, KernelSU, KernelSU Next, or APatch.
3. Reboot.

## Related Redmi K60 Pro Projects
- **All Redmi K60 Pro (`socrates`) Mods Hub:** [Ryuketh-Redmi-K60-Pro-Mods](https://github.com/yasin-yildirim-statistics/Ryuketh-Redmi-K60-Pro-Mods)
- **Unofficial HyperOS 3 Camera Port:** [Redmi-K60-Pro-Hyperos-Camera](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera)
- **Google Camera BSG MGC 9.6 Config:** [Redmi-K60-Pro-GCam-Config](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config)
