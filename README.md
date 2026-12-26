# local_manifests

Local manifest for building **PixelOS** (Android 17 QPR2, Kernel 6.6) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn_6.6.xml` syncs:

- **Kernel 6.6:** kernel, devicetrees, modules, and build (`hoainamvip`, branch `lineage-24.0-6.6`)
- **Device / vendor:** `sm8450-common` and `unicorn` (`hoainamvip`, branch `lineage-24.0-6.6`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-24.0`)
- **QCOM CAF 6.6 HALs:** `audio/pal` (`cnb-q2-caf-sm8450-6.6`), `audio/primary-hal` (`lineage-24.0-6.6`), and `display/hal` (`lineage-24.0-caf-sm8450-6.6`) (`hoainamvip`)
- **Hardware/dolby:** AIDL Dolby Atmos with stock `unicorn` tuning (`hoainamvip`, branch `cnb-q2`)
- **MiuiCamera:** device and vendor with Git LFS (`hoainamvip`, branch `lineage-24.0`)

## Usage

Run everything from the root of your PixelOS source, synced from the [PixelOS manifest](https://github.com/PixelOS-AOSP/android_manifest) (branch `seventeen-qpr2`).

**1. Init the PixelOS source (skip if already done)**
```bash
repo init -u [https://github.com/PixelOS-AOSP/android_manifest.git](https://github.com/PixelOS-AOSP/android_manifest.git) -b seventeen-qpr2 --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
git clone -b unicorn-6.6 [https://github.com/hoainamvip/local_manifests.git](https://github.com/hoainamvip/local_manifests.git) .repo/local_manifests
```

**3. Sync the source**
```bash
repo sync -c --no-tags --force-sync -j$(nproc --all)
```

**4. Set up the build environment**
```bash
source build/envsetup.sh
```

**5. Pick the device**
```bash
breakfast unicorn user
```

**6. Build**
```bash
m pixelos
```

> **Note:** `custom_unicorn.mk` includes `-include vendor/lineage-priv/keys/keys.mk`. Place your signing keys in `vendor/lineage-priv/keys` before building if you want signed `release-keys` builds.

## Credits

- [PixelOS-AOSP](https://github.com/PixelOS-AOSP)
- [Evolution-X](https://github.com/Evolution-X) / [Evolution-X-Devices](https://github.com/Evolution-X-Devices)
- [TheMuppets](https://github.com/TheMuppets)
- [LineageOS](https://github.com/LineageOS)