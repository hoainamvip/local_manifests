# local_manifests

Local manifest for building **AxionOS** (Android 16) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn.xml` syncs:

- **Kernel 5.10:** kernel, devicetrees and modules (`hoainamvip`, branch `lineage-23.2`)
- **KernelSU-Next + SuSFS:** based on `pershoot` (`hoainamvip`, branch `unicorn-5.10-susfs`)
- **Device / vendor:** `sm8450-common` and `unicorn` (`hoainamvip`, branch `lineage-23.2`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-23.2`)
- **Hardware/dolby:** LunarisDolby from `LunarisAOSP` (`hoainamvip`, branch `lineage-23.2`)
- **MiuiCamera:** device and vendor (`hoainamvip`, branch `lineage-23.2`)

## Usage

Run everything from the root of your AxionOS source, synced from the [AxionAOSP manifest](https://github.com/AxionAOSP/android) (branch `lineage-23.2`).

**1. Init the AxionOS source (skip if already done)**
```bash
repo init -u [https://github.com/AxionAOSP/android.git](https://github.com/AxionAOSP/android.git) -b lineage-23.2 --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
git clone -b axion-16 [https://github.com/hoainamvip/local_manifests](https://github.com/hoainamvip/local_manifests) .repo/local_manifests
```

**3. Sync the source**
```bash
repo sync -c --no-tags --force-sync -j$(nproc --all)
```

**4. Set up the build environment**
```bash
source build/envsetup.sh
```

**5. Generate private keys (run once)**
```bash
gk -s
```

**6. Pick the device**
```bash
axion unicorn user gms
```

**7. Build**
```bash
ax -br -j$(nproc --all)
```

## Credits

- [AxionAOSP](https://github.com/AxionAOSP)
- [TheMuppets](https://github.com/TheMuppets)
- [LineageOS](https://github.com/LineageOS)
- [LunarisAOSP](https://github.com/Lunaris-AOSP)
- [KernelSU-Next](https://github.com/pershoot/KernelSU-Next)
