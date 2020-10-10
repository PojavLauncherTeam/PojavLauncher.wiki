# Warning
**This page isn't finished yet, may contains incorrect instruction or dead links. This page will be copied to [Testing v3](https://github.com/PojavLauncherTeam/PojavLauncher/wiki/Testing_v3) page**.

## Testing V3
V3 is now ready for testing! You need some components to get Minecraft start.

### Warning
- Only select x86/64 Java Runtime if your device use Intel or AMD CPU.

### Preparing
- Check your device architecture is ARMv7 (arm/aarch32), ARM64 (aarch64), x86 (i*86) or x86_64 (amd64) to select correct Java Runtime.
- Download Java Runtime: [for ARMv7 (aarch32)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-arm-20200929.tar.xz), [for ARM64 (aarch64)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-arm64-20200929.tar.xz), [for x86](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-x86-20200929.tar.xz), [for x86_64](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-x86_64-20200929.tar.xz).
- Download [lwjgl3-lwjgl2bridge.zip](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing7/lwjgl3-lwjgl2bridge.zip), then extract .jar files inside to `/sdcard/games/.minecraft/lwjgl3` directory, create if not exists.

### Setup and launch
- Download and install working [PojavLauncher v3](https://github.com/PojavLauncherTeam/PojavLauncher/releases/tag/v3.2.0-testing7).
- Open PojavLauncher, for the first time, it will require to install Java Runtime.
- Pick the downloaded Java Runtime.
- Select Minecraft 1.7 or higher then launch!

### Limitations
- ~~Audio (OpenAL) may be broken in some devices.~~ works fine now
- Minecraft 1.6.x and below is not supported yet.
- Mouse input may be buggy.
- Startup time might be long, up to 5 minutes for 1.16.3.
- More...