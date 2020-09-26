## Testing V3
V3 is now ready for testing! You need some components to get 1.13+ including 1.16.3 start

**Warning**:
- Only select x86 Java Runtime if your device use Intel or AMD CPU.
- For ARM64 (aarch64) device, use Java Runtime ARMv7 (aarch32) instead. Read [Limitations (1st)](#Limitations) for more info.
### Preparing
- Check your device architecture is ARMv7 (aarch32), ~~ARM64 (aarch64)~~ or x86 to select correct Java Runtime.
- Download Java Runtime: [for ARMv7 (aarch32)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing/jre9-arm32-20200919.tar.xz), [~~for ARM64 (aarch64)~~](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing3/jre9-aarch64-20200920.tar.xz), [for x86](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing4/jre-x86-20200921.tar.xz).
- Download [lwjgl3.zip](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing5/lwjgl3.zip), then extract to `/sdcard/games/.minecraft/lwjgl3` directory, create if not exists.

### Setup and launch
- Download and install working [PojavLauncher v3](https://github.com/PojavLauncherTeam/PojavLauncher/releases/tag/v3.2.0-testing5).
- Open PojavLauncher, for the first time, it will require to install Java Runtime.
- Pick the downloaded Java Runtime.
- Select Minecraft 1.13 or higher then launch!

### Limitations
- Playing use version with ARM64 (aarch64) will cause a crash `glCheckFramebufferStatus returned unknown status: 0`
- Java Runtime for x86 64-bit is not available yet.
- ~~Audio (OpenAL) may be broken in some devices.~~ works fine now
- Minecraft 1.12 and below is not supported yet.
- Mouse input is currently buggy in-game.
- Startup time might be long, up to 5 minutes for 1.16.2.
- More...