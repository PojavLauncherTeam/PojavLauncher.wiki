## Instruction installing V3
V3 is released! You need some components to get Minecraft start.

### Notes
- Enable hidden folders in your file manager before go to setup.
- Links are embedded on the light blue text.
- Only select x86/64 Java Runtime if your device use Intel or AMD CPU.
- **Some** 64-bit devices still run on 32-bit mode (except devices with higher than 4GB RAM). So only use JRE architecture that is provided in JRE installer prompt, otherwise a dialog about incompatible architecture will 
appear when launch.

### Preparing and setup
- Download and install working [PojavLauncher v3 (current: v3.2.0)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/tag/v3.2.0-release).
- Open it, then it will display a prompt with compatible architecture name, one of ARMv7 (arm/aarch32), ARMv8 (arm64/aarch64), x86 (i*86) or x86_64 (amd64).
- Remember the architecture name, then download compatible Java Runtime: [for ARMv7 (aarch32)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-arm-20200929.tar.xz), [for ARMv8 (arm64/aarch64)](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-arm64-20200929.tar.xz), [for x86](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-x86-20200929.tar.xz), [for x86_64](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-testing6/jre9-x86_64-20200929.tar.xz).
- Download [lwjgl3-lwjgl2bridge.zip](https://github.com/PojavLauncherTeam/PojavLauncher/releases/download/v3.2.0-release/lwjgl3-lwjgl2bridge.zip), then **extract** .jar files inside to `/sdcard/games/.minecraft/lwjgl3` directory, (some people just copied the file to lwjgl3 directory, that would not work, `/sdcard` is internal storage of device).

### Setup and launch
- Launch and play experience will be same as v2.

### Limitations
- ~~Audio (OpenAL) may be broken in some devices.~~ works fine now.
- Minecraft 1.5.x and below is not supported yet.
- Minecraft 1.6.x would work but you won't be able to select world or server.
- Some 1.7 versions would have problems with starting up.
- ~~Mouse input may be buggy~~ works fine now.
- Startup time might be long, up to 5 minutes for 1.16.3.
- More...