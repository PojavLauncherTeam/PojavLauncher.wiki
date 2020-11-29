**Warning**: this page is incomplete, instruction may be incorrect and may be changed in the future.

## Install Forge
Forge up to 1.13.2 is working correctly since commit [`a33dcfa`](https://github.com/PojavLauncherTeam/PojavLauncher/commit/a33dcfaf9f02f02c23bc3496c90375ea2e2427b6) which did a lot of changes around `inheritsFrom` behavior, meaning an unreleased build.

### Notes
- Forge 1.13.2+ can only be installed use [Forge Headless installer](https://github.com/PojavLauncherTeam/PojavLauncher/suites/1576829137/artifacts/28490907).
- Enable hidden folders in your file manager before go to setup.
- Links are embedded on the light blue text.
- You need a GitHub account to download dev builds, otherwise it will become error 404.

### Preparing and setup
- Update to the Forge working dev build: [here](https://github.com/PojavLauncherTeam/PojavLauncher/suites/1507701199/artifacts/26428494).
- Now, open the launcher, navigate to Options -> Launch mod installer.
- Pick the downloaded Forge installer.
- Once install done, it will show `Install successful` message.
- Back to version selector, swipe all the way down to the bottom, and Forge will be there.
- Select and try launch. For the first time, Forge will be crashed.
- Edit `/sdcard/games/.minecraft/config/splash.properties`, find for `enabled=true` change `true` to `false`.
- Finally, launch again.