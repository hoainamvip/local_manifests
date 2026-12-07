# local_manifests

Local manifest for building **PixelOS** (Android 17) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn.xml` syncs:

- **Kernel 5.10:** kernel, devicetrees and modules (`hoainamvip`, branch `lineage-24.0`)
- **KernelSU-Next + SuSFS:** (`hoainamvip`, branch `unicorn-5.10-susfs`)
- **Device / vendor:** `sm8450-common` and `unicorn` (`hoainamvip`, branch `lineage-24.0`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-24.0`)
- **Hardware/dolby:** (`hoainamvip`, branch `lineage-24.0`)
- **MiuiCamera:** device and vendor (`hoainamvip`, branch `lineage-24.0`, Git LFS)

## Usage

Run everything from the root of your PixelOS source, synced from the [PixelOS manifest](https://github.com/PixelOS-AOSP/android_manifest) (branch `seventeen`).

**1. Init the PixelOS source (skip if already done)**
```bash
repo init -u [https://github.com/PixelOS-AOSP/android_manifest](https://github.com/PixelOS-AOSP/android_manifest) -b seventeen --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
git clone -b pixelos-a17 [https://github.com/hoainamvip/local_manifests](https://github.com/hoainamvip/local_manifests) .repo/local_manifests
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

## Updating

**1. Pull the latest manifest**
```bash
git -C .repo/local_manifests pull
```

**2. Sync again**
```bash
repo sync -c --no-tags --force-sync -j$(nproc --all)
```

## Notes

- Do not declare the same project paths in another local manifest.
- Dolby: make sure the device tree inherits `hardware/dolby/dolby.mk` and that `DEVICE_MANIFEST_FILE` and `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE` only use `+=`.

## Credits

- [PixelOS-AOSP](https://github.com/PixelOS-AOSP)
- [TheMuppets](https://github.com/TheMuppets)
- [LineageOS](https://github.com/LineageOS)
- [LunarisAOSP](https://github.com/Lunaris-AOSP)