# local_manifests

Local manifest for building **Lunaris AOSP** (Android 16) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn_lunaris_16.xml` syncs:

- **Kernel 5.10:** kernel (`lineage-23.2-ksun-susfs`); devicetrees and modules (`lineage-23.2`) (`hoainamvip`)
- **KernelSU-Next + SuSFS:** based on `pershoot` (`hoainamvip`, branch `unicorn-5.10-susfs`)
- **Device / vendor:** `device/xiaomi/unicorn` (`lunaris-16`); `sm8450-common` and `vendor/xiaomi/unicorn` (`lineage-23.2`) (`hoainamvip`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-23.2`)
- **Hardware/dolby:** LunarisDolby from `LunarisAOSP` (`hoainamvip`, branch `lineage-23.2`)
- **MiuiCamera:** vendor only (`hoainamvip`, branch `lineage-23.2`, Git LFS)

## Usage

Run everything from the root of your Lunaris AOSP source, synced from the [Lunaris-AOSP manifest](https://github.com/Lunaris-AOSP/android) (branch `16.2`).

**1. Init the Lunaris AOSP source (skip if already done)**
```bash
repo init -u https://github.com/Lunaris-AOSP/android -b 16.2 --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
git clone -b lunaris-16-ksun-susfs https://github.com/hoainamvip/local_manifests .repo/local_manifests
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
lunch lineage_unicorn-bp4a-user
```

**6. Build**
```bash
m bacon
```

## Credits

- [LunarisAOSP](https://github.com/Lunaris-AOSP)
- [TheMuppets](https://github.com/TheMuppets)
- [LineageOS](https://github.com/LineageOS)
- [KernelSU-Next](https://github.com/pershoot/KernelSU-Next)
