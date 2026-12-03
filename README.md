DeviceInfo Hatsune Miku Edition
An Android app that shows detailed information about your phone and lets you test its hardware.
Requires Android 5.0 (API 21) or newer. Written in Java.
> \\\\\\\*\\\\\\\*Status:\\\\\\\*\\\\\\\* work in progress. Not yet tested on a device.
Features
Tab	What it includes
Overview	Manufacturer, model, device name, Android version and API level
Processor	SoC or hardware name, platform, board, available cores, supported ABIs, live clock speeds, CPU details
System & root	Root detection (indicative only), Android version, API level, security patch (Android 6.0+), build number, kernel, virtual machine, bootloader, uptime, phone details
Temperatures	Battery temperature and available system thermal sensors
Battery	Level, charging status, power source, health, temperature, voltage, current, remaining charge, technology, design capacity
Display	Resolution, DPI, estimated screen size, refresh rate, supported modes (Android 6.0+), HDR (7.0+), wide color gamut (8.0+), color test, gradients
GPU	Renderer, vendor, OpenGL details, max texture size, extensions, GPU test with FPS counter
Internet	Connection type, Wi-Fi link speed and signal, local IPv4, latency, download and upload speed test
RAM	Total, used and available memory, low memory status, details, speed test
ROM	Partition size, used and free space, SD card (if present), internal storage read/write test
Cameras	Sensor and photo resolution, sensor size, focal lengths, aperture, flash
Sensors	Sensor list, specifications and live readings
Tests	Colors and dead pixels, gradients, touch, multi-touch, GPU, vibration, speaker, microphone, flashlight (Android 6.0+), volume buttons
Design
Material Design in the style of Android 5–8
Swipeable category tabs at the top
Light and dark mode (settings are behind the gear icon)
Hatsune Miku in the bottom-right corner (hidden during the color test)
App icon with Miku and a semi-transparent classic-style phone
Building the APK
GitHub Actions
Upload the project to your repository, including the hidden `.github` folder.
Open Actions, select the Zbuduj APK (Build APK) workflow and click Run workflow.
Download the `DeviceInfo-apk` artifact and unzip it.
Install the APK on your phone (allow installation from unknown sources).
Android Studio
Open the project folder with File > Open.
Wait for the Gradle sync to finish.
Select Build > Build APK(s). Output: `app/build/outputs/apk/debug/app-debug.apk`
These steps produce a debug build.
Limitations
Some readings (CPU temperatures, clock speeds, battery data) depend on the manufacturer and Android version.
Root can be hidden from apps, so "not detected" is not a guarantee.
The internet speed test uses `speed.cloudflare.com` and may use hundreds of MB on a fast connection. It may fail to connect on very old phones.
Memory and storage speed results are approximate.
Credits
Owner: Airo
Hatsune Miku is a character by Crypton Future Media, INC. (piapro.net)
The Miku artwork is signed Tamago. Rights to the artwork belong to its author.
This is an unofficial fan project, not affiliated with or endorsed by Crypton Future Media.
