# local_manifests

Local manifest for building **PixelOS** (Android 17) for the **Xiaomi 12S Pro (unicorn)**.

## What's inside

`unicorn.xml` syncs:

- **Kernel 5.10:** kernel, devicetrees, modules and build (`LineageOS`, branch `lineage-24.0`)
- **Device / vendor:** `sm8450-common` and `unicorn` (`LineageOS`, `TheMuppets` branch `lineage-24.0`)
- **Hardware/xiaomi:** (`LineageOS`, branch `lineage-24.0`)
- **Hardware/dolby:** (`LunarisAOSP`, branch `16`) (HIDL)

## Usage

Run everything from the root of your PixelOS source, synced from the [PixelOS manifest](https://github.com