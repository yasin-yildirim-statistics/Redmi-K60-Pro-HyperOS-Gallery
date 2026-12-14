# HyperOS Gallery & MiuiCore for Redmi K60 Pro

All-in-one Magisk, KernelSU, KernelSU Next, and APatch module bringing HyperOS Gallery 4.3.1.15, MiMediaEditor 2.3.0.9.1, and camera-safe MiuiCore to Redmi K60 Pro on Android 17 AOSP ROMs like LineageOS 24 and crDroid 17.

## What is included
- **Camera-safe MiuiCore:** Strips legacy Adreno 640 vendor OpenCL libraries and CTA prop conflicts so HyperOS Camera, GCam, and Stock Camera all work at full resolution alongside HyperOS Gallery.
- **Interactive installer:** Use the volume keys while flashing to pick:
  1. **Full bundle** (MiuiCore + HyperOS Gallery + Media Editor) or **MiuiCore only**
  2. **De-Googled Gallery** (no Google Photos banners or sync prompts) or **Stock Gallery** with Google Photos integration
- **Android 17 Media Editor fix:** Patches `ResourcesManager` reflection crash in `MiMediaEditor` so photo editing works cleanly on Android 17.
- **OTA updates & Action button:** Supports in-app updates via `updateJson` and opens this repository from the root manager Action button.

## Installation
1. Download `Socrates_HyperOS_Gallery_v2.0.zip` from **Releases** (or update directly from KernelSU Next / Magisk).
2. Flash the zip and follow the on-screen volume key prompts.
3. Reboot.

> Want Google Photos integration later without reflashing? Download the standalone `MiuiGallery_4.3.1.15_GooglePhotos.apk` addon from **Releases**.

## Related Redmi K60 Pro Projects
- **HyperOS 3 Camera Port:** [Redmi-K60-Pro-Hyperos-Camera](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera)
- **Google Camera BSG MGC 9.6 Config:** [Redmi-K60-Pro-GCam-Config](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config)
