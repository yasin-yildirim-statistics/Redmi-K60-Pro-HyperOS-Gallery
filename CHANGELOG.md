# Changelog

## v2.1
- Added touchscreen **KernelSU / KernelSU Next / APatch WebUI** (`webroot/index.html`) to switch between **HyperCore Fix Only**, **De-Googled Gallery**, and **Stock Gallery** with one tap and trigger an in-app OTA update immediately.

## v2.0
- Renamed MiuiCore Fix to HyperCore Fix and split releases into 3 clean flashable packages:
  - `HyperCore_Fix_v2.0.zip` — HyperCore Fix only
  - `HyperCore_DeGoogled_Gallery_v2.0.zip` — HyperCore Fix + De-Googled HyperOS Gallery 4.3.1.15 + Android 17 Media Editor
  - `HyperCore_Stock_Gallery_v2.0.zip` — HyperCore Fix + Stock HyperOS Gallery 4.3.1.15 with Google Photos + Android 17 Media Editor
- Bundled Gallery and Media Editor as system apps so they stay installed across module updates.
- Only tested with De-Googled HyperOS Gallery.

## v1.3.1
- Added root manager Action button opening the GitHub repository.
- Added OTA `updateJson` support.

## v1.3
- Added De-Googled HyperOS Gallery 4.3.1.15 smali patch disabling Google Photos banners and sync hooks.
- Added Android 17 `ResourcesManager` smali fix for MiMediaEditor 2.3.0.9.1.

## v1.1
- Preserved `ro.product.mod_device` for full-resolution MIVI2 camera capture.

## v1.0
- Stripped legacy Adreno 640 vendor OpenCL libraries and CTA prop conflicts for camera coexistence.
