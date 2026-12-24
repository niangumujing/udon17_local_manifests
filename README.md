# udon17_local_manifests

Local manifest for **OnePlus Ace 2 / 11R (`udon` / `PHK110` / `CPH2487`)** on **Android 17 (`LineageOS 24.0`)**.

## Included Forked Repositories (`branch: udon-a17`)

- `niangumujing/android_device_oneplus_udon`
- `niangumujing/android_device_oneplus_sm8450-common`
- `niangumujing/proprietary_vendor_oneplus_sm8450-common`
- `niangumujing/android_hardware_oplus`
- `niangumujing/android_kernel_oneplus_sm8450`
- `niangumujing/android_kernel_oneplus_sm8450-modules`
- `niangumujing/android_build_soong`

## Usage

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/niangumujing/udon17_local_manifests.git .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags
source build/envsetup.sh
breakfast udon userdebug
m -j16 bacon
```
