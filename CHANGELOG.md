# Changelog

## v2.0
- Merged camera-safe MiuiCore, HyperOS Gallery 4.3.1.15, and Android 17 fixed MiMediaEditor 2.3.0.9.1 into a single flashable module so Gallery never disappears after module updates.
- Added interactive volume-key installer during flashing:
  - Choose between full MiuiCore + HyperOS Gallery + Media Editor or MiuiCore only.
  - Choose between De-Googled Gallery or Stock Gallery with Google Photos integration.
- Added standalone `MiuiGallery_4.3.1.15_GooglePhotos.apk` addon to Releases for users who want to switch back to Google Photos integration anytime.

## v1.3.1 (`MiuiCore v7.0-socrates-1.2`)
- **Root Manager Action Button (`action.sh`):** Tapping the **Action** button in Magisk / KernelSU Next / APatch now opens the GitHub repository directly in your browser.
- **OTA Module Updates (`updateJson`):** Full in-app update & changelog support for Magisk / KernelSU Next / APatch.

## v1.3 (`MiuiCore v7.0-socrates-1.1`)
- Added **De-Googled HyperOS Gallery (`4.3.1.15`)** smali patch (`patches/0001-disable-google-photos-sync-and-banners.patch`) disabling Google Photos backup banners, connect dialogs, and background sync hooks.
- Added **MiMediaEditor (`2.3.0.9.1`)** Android 17 `ResourcesManager` smali fix (`patches/0002-fix-mediaeditor-android17-resourcesmanager.patch`).
- Added `updateJson` OTA module update support for Magisk / KernelSU Next / APatch.

## v1.1 (`MiuiCore Fix`)
- Disabled `resetprop --delete ro.product.mod_device` in `service.sh` to preserve `socrates_global` + `V816/816` for full-resolution MIVI2 capture in HyperOS Camera.

## v1.0 (`MiuiCore Fix`)
- Stripped legacy Adreno 640 `/vendor/lib64/` OpenCL libs (`libllvm-qcom.so`, `libbccQTI.so`, `librs_adreno_sha1.so`) that crashed all camera apps.
- Disabled `ro.miui.ui.version.code=14` in `service.sh` and removed legacy `MiuiBooster.jar` / `miui-framework.jar` to prevent HyperOS Camera CTA black screen while keeping `micloud-sdk`, `com.miui.core`, `com.miui.system`, and `libmiuinative.so`.
