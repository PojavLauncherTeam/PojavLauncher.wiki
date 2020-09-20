## Testing V3
V3 is now ready for testing! You need some components to get 1.16.2 start
### Preparing
- Check your device architecture is ARMv7 (aarch32) or ARM64 (aarch64) to select correct Java Runtime. [For ARMv7 (aarch32)(https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing/jre9-arm32-20200919.tar.xz), [For ARM64 (aarch64)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing3/jre9-aarch64-20200920.tar.xz).
- Download [Java Runtime jre9.tar.xz](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing/jre9-arm32-20200919.tar.xz).
- Download LWJGL3.zip (in the release above), then extract to `/sdcard/games/.minecraft/lwjgl3` directory.
### Setup and launch
- Download and install working [PojavLauncher v3](https://github.com/PojavLauncherTeam/PojavLauncher/releases/tag/v3.2.0-testing3).
- Open PojavLauncher, for the first time, it will require to install Java Runtime.
- Pick the downloaded Java Runtime.
- Select Minecraft 1.13 or higher then launch!

### Limitations
- x86 and x86_64 (AMD64) is not supported yet.
- Audio (OpenAL) is broken.
- Minecraft 1.12 and below is not supported yet.
- Mouse input is still buggy.
- Startup time might be long, up to 5 minutes for 1.16.2.
- More...