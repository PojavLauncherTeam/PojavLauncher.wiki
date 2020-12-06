## Install Forge
Forge up to 1.13.2 is working correctly since commit [`a33dcfa`](https://github.com/PojavLauncherTeam/PojavLauncher/commit/a33dcfaf9f02f02c23bc3496c90375ea2e2427b6) which did a lot of changes around `inheritsFrom` behavior, meaning an unreleased build.

### Notes
- Forge 1.13.2+ can only be installed use [Forge Headless installer](https://github.com/xfl03/ForgeInstallerHeadless).
- Enable hidden folders in your file manager before go to setup.
- Links are embedded on the light blue text.
- You need a GitHub account to download dev builds, otherwise it will become error 404.

### Preparing and setup
- Update to the Forge working dev build: [here](https://github.com/PojavLauncherTeam/PojavLauncher/suites/1576829137/artifacts/28490907).
- Now, open the launcher, navigate to Options -> Launch mod installer.
- Pick the downloaded Forge installer.
- Once install done, it will show `Install successful` message.
- Back to version selector, swipe all the way down to the bottom, and Forge will be there.
- Select and try launch. For the first time, Forge will be crashed.
- Edit `/sdcard/games/.minecraft/config/splash.properties`, find for `enabled=true` change `true` to `false`.
- Finally, launch again.

### Known issues
- Some Forge versions (1.7.10) could not be launch, but install copy from PC could fix.
- Window size is incorrect leads to wrong mouse position. Use [this build](https://github.com/PojavLauncherTeam/PojavLauncher/actions/runs/404004054) to fix.