# local_manifests

Local manifest for building **Evolution X** (Android 17 QPR2 `cnb-q2`, Kernel 6.6) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn_6.6_evox.xml` syncs:

- **Kernel 6.6:** kernel, devicetrees, modules, and build (`hoainamvip`, branch `lineage-24.0-6.6`)
- **Device / vendor:** `unicorn` (`hoainamvip`, branch `evox-6.6`), `sm8450-common` and vendor trees (`hoainamvip`, branch `lineage-24.0-6.6`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-24.0`)
- **QCOM CAF 6.6 HALs:** `audio/pal` (`cnb-q2-caf-sm8450-6.6`), `audio/primary-hal` (`lineage-24.0-6.6`), and `display/hal` (`lineage-24.0-caf-sm8450-6.6`) (`hoainamvip`)
- **Hardware/dolby:** AIDL Dolby Atmos with stock `unicorn` tuning (`hoainamvip`, branch `cnb-q2`)
- **MiuiCamera:** device and vendor with Git LFS (`hoainamvip`, branch `lineage-24.0`)

## Usage

Run everything from the root of your Evolution X source, synced from the [Evolution X manifest](https://github.com/Evolution-X/manifest) (branch `cnb-q2`).

**1. Init the Evolution X source (skip if already done)**
```bash
repo init -u [https://github.com/Evolution-X/manifest.git](https://github.com/Evolution-X/manifest.git) -b cnb-q2 --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
git clone -b unicorn-6.6-evox [https://github.com/hoainamvip/local_manifests.git](https://github.com/hoainamvip/local_manifests.git) .repo/local_manifests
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
m evolution
```

> **Note:** `lineage_unicorn.mk` includes `-include vendor/lineage-priv/keys/keys.mk`. Place your signing keys in `vendor/lineage-priv/keys` before building if you want signed `release-keys` builds.

## Credits

- [Evolution-X](https://github.com/Evolution-X) / [Evolution-X-Devices](https://github.com/Evolution-X-Devices)
- [TheMuppets](https://github.com/TheMuppets)
- [LineageOS](https://github.com/LineageOS)