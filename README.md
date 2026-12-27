# DeviceInfo Hatsune Miku Edition

An Android app that shows detailed information about your phone and lets you test its hardware.
Requires **Android 4.0 (API 14)** or newer. Written in Java.

## Features

| Tab | What it includes |
|---|---|
| **Overview** | Maker logo banner, manufacturer, model, device name, codename, processor, Android version |
| **Processor** | Chip banner, SoC name and chip code, cores, ABIs, live clock speeds, CPU details, **CPU test** (separate single-core and multi-core benchmarks) |
| **System & root** | Android version banner, root detection (indicative only), API level, security patch, build number, kernel, virtual machine, bootloader, uptime |
| **Temperatures** | Battery temperature and available system thermal sensors |
| **Battery** | Level, charging status, power source, health, temperature, voltage, current, remaining charge, technology, design capacity, **battery capacity test** (real capacity and health estimate) |
| **Display** | Resolution, DPI, estimated screen size, refresh rate, supported modes, HDR, wide color gamut, colors |
| **GPU** | Renderer, vendor, OpenGL details, max texture size, extensions, GPU test with FPS counter |
| **Internet** | Connection type, Wi-Fi link speed and signal, local IPv4, latency, download and upload speed test |
| **RAM** | Total, used and available memory, low memory status, details, speed test |
| **ROM** | Partition size, used and free space, SD card, internal storage read/write test |
| **Cameras** | Sensor and photo resolution, sensor size, focal lengths, aperture, flash |
| **Sensors** | Sensor list, specifications and live readings |
| **Tests** | Colors and dead pixels, gradients, touch, multi-touch, shake test, proximity and light test, plug test (charger, USB, headphones), motion graph (live X/Y/Z lines), vibration, speakers (top, bottom, both), microphone, flashlight, volume buttons |

Also: 5 home screen widgets (Battery and Device with Miku; Memory, Status and Mini battery without).

## Design

- Material Design in the style of Android 5-8 (Holo base theme on Android 4)
- Swipeable category tabs at the top
- Light mode with a pink accent, dark mode with a cyan accent (settings are behind the gear icon)
- CPU-Z style banners with real logos of the phone maker, the processor and the Android version
- Hatsune Miku in the bottom-right corner
- App icon with Miku and a semi-transparent classic-style phone, square icon on Android 4-7

## Logos

Logos are picked up automatically from `app/src/main/res/drawable-nodpi/`:

| File | Used for |
|---|---|
| `logo_<brand>.png` | phone maker, e.g. `logo_sony.png` (lowercase brand name) |
| `logo_android_<version>.png` | Android version, e.g. `logo_android_9.png`; a per-minor file such as `logo_android_8_1.png` is used before `logo_android_8.png` |
| `logo_chip_<vendor>.png` | processor vendor, e.g. `logo_chip_snapdragon.png` |

Included: Android 4.0 to 17, and chip logos for Snapdragon, Exynos, MediaTek, Kirin, Tensor, Unisoc, Spreadtrum, Intel, NVIDIA, NovaThor, Texas Instruments, Marvell, Broadcom, LG Nuclun and ARM Cortex.
If a logo file is missing, the app tries to download it from the links in `app/src/main/assets/logos.txt`, and otherwise shows a simple drawn placeholder.
Device and chip names come from system properties and the tables `devices.txt` and `socs.txt` in `app/src/main/assets/` - add your own lines there.

Logos are trademarks of their owners. Check their brand rules before publishing the app.

## Limitations

- Some readings (CPU temperatures, clock speeds, battery data) depend on the manufacturer and Android version.
- Root can be hidden from apps, so "not detected" is not a guarantee.
- The battery capacity test needs Android 5+ and a phone that reports its charge counter.
- The internet speed test uses `speed.cloudflare.com` and may use hundreds of MB on a fast connection. It may fail on very old phones (Android 4).
- Memory, storage and CPU test results are approximate and only comparable between phones running this app.

## Credits

- Owner: **Airo**
- Hatsune Miku is a character by **Crypton Future Media, INC.** ([piapro.net](https://piapro.net/intl/en_for_creators.html))
- The Miku artwork is signed **Tamago**. Rights to the artwork belong to its author.

This is an unofficial fan project, not affiliated with or endorsed by Crypton Future Media.
