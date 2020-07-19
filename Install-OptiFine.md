## Install OptiFine

⚠ OptiFine might not works on some device and cause error.

Before doing steps below, make sure you have installed the latest v2 release for the feature working properly.

### Step-by-step
- Download OptiFine Installer at [OptiFine.net/downloads](https://optifine.net/downloads).
- Create [/sdcard/games/minecraft/launcher_profiles.json](https://github.com/khanhduytran0/PojavLauncher/blob/master/launcher_profiles.json).
- Open PojavLauncher, select account.
- Press **Options** button at the bottom left side.
- Press **Install OptiFine** option. This will open another dialog for selecting the installer.
- Pick the downloaded OptiFine Installer. Wait until a **Success** message appear.
### Since OptiFine MC 1.9, a file called `launchwrapper-of-2.1.jar` cause error unable to launch. Simply fix by [follow the video](https://m.youtube.com/watch?v=eIawM9UmQ88&list=PLPh5XtVV87oZYkAgl1nF_cIpb_cA0lp1p&t=274s) or do actions as below:
- Open file `/sdcard/games/minecraft/libraries/optifine/OptiFine/{version_of_optifine}/OptiFine{version_of_optifine}.jar`
- Extract a file called `launchwrapper-of-2.1.jar` to path `/sdcard/games/minecraft/libraries/optifine/launchwrapper-of/2.1/`.

- If something went wrong, make sure `launcher_profiles.json` is created before create an issue.