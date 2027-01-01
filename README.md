# local_manifests

Local manifest for building **PixelOS** (Android 17) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn_pixelos_17.xml` syncs:

- **Kernel 5.10:** kernel (`lineage-24.0-ksun-susfs`); devicetrees and modules (`lineage-24.0`) (`hoainamvip`)
- **KernelSU-Next + SuSFS:** based on `pershoot` (`hoainamvip`, branch `unicorn-5.10-susfs`)
- **Device / vendor:** `sm8450-common` and `unicorn` (`hoainamvip`, branch `lineage-24.0`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-24.0`)
- **Hardware/dolby:** LunarisDolby from `LunarisAOSP` (`hoainamvip`, branch `lineage-24.0`)
- **MiuiCamera:** device and vendor (`hoainamvip`, branch `lineage-24.0`)

## Usage

Run everything from the root of your PixelOS source, synced from the [PixelOS manifest](https://github.com/PixelOS-AOSP/android_manifest) (branch `seventeen-qpr2`).

**1. Init the PixelOS source (skip if already done)**
```bash
repo init -u [https://github.com/PixelOS-AOSP/android_manifest.git](https://github.com/PixelOS-AOSP/android_manifest.git) -b seventeen-qpr2 --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
git clone -b pixelos-17-ksun-susfs https://github.com/hoainamvip/local_manifests .repo/local_manifests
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

## Credits

- [PixelOS-AOSP](https://github.com/PixelOS-AOSP)
- [TheMuppets](https://github.com/TheMuppets)
- [LineageOS](https://github.com/LineageOS)
- [LunarisAOSP](https://github.com/Lunaris-AOSP)
- [KernelSU-Next](https://github.com/pershoot/KernelSU-Next)
