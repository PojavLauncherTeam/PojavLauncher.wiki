
## Install Fabric
Fabric is working since commit [`a33dcfa`](https://github.com/PojavLauncherTeam/PojavLauncher/commit/a33dcfaf9f02f02c23bc3496c90375ea2e2427b6) which did a lot of changes around `inheritsFrom` behavior, meaning an unreleased build.

### Notes
- Enable hidden folders in your file manager before go to setup.
- Links are embedded on the light blue text.
- You need a GitHub account to download dev builds, otherwise it will become error 404.

### Preparing and setup
- Download Fabric installer [here](https://fabricmc.net/use) then pick `Download universal .jar`.
- Update to the Fabric working dev build: [here](https://github.com/PojavLauncherTeam/PojavLauncher/suites/1576829137/artifacts/28490907).

### Install and launch
- Now, open the launcher, navigate to Options -> Launch mod installer.
- Pick the downloaded Fabric Installer.
- Enter Minecraft version, press OK, then it will show `exited with code 0`, check /sdcard/games/.minecraft/latestlog.txt if it contains similar content as below, go next.
```
S/jrelog  (20248): Loading Fabric Installer: [Fabric installer version]
S/jrelog  (20248): Using latest loader version
S/jrelog  (20248): Installing [Minecraft version] with fabric [Loader version]
S/jrelog  (20248): Done
S/jrelog  (20248): Creating profile
Java Exit code: 0
```
- Back to version selector, swipe all the way down to the bottom, and Fabric will be there.
- Select and try launch.
