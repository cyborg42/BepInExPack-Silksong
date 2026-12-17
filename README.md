![BepInEx logo](https://avatars2.githubusercontent.com/u/39589027?s=256)

# BepInExPack-Silksong

This is the version of BepInEx specifically tailored for Hollow Knight: Silksong.

The pack combines the Windows x64, Linux x64 and macOS Universal builds of
[BepInEx 5.4.23.6](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6). On Apple Silicon,
the launcher prefers native arm64. Intel Macs use x86_64.

BepInEx is a general purpose framework for Unity modding.
BepInEx includes tools and libraries to

* load custom code (hereafter *plugins*) into the game on launch;
* patch in-game methods, classes and even entire assemblies without touching original game files;
* configure plugins and log game to desired outputs like console or file;
* manage plugin dependencies.

BepInEx is currently [one of the most popular modding tools for Unity on GitHub](https://github.com/topics/modding?o=desc&s=stars).

## This pack's contents

This pack includes a preconfigured `BepInEx.cfg` file with our recommended default configuration. Plugin developers
may also want to set Logging.Console.Enabled to true.

It also includes a launcher script (run_bepinex.sh) with executable name set for both Linux and Mac, along with
the necessary native code for those platforms in addition to Windows.

A pre-configured steam_appid.txt is provided so that Steam users do not need to launch the game via steam.

## Installation (mod manager)

This is the recommended way to install BepInEx on the game.

1. Download and install [Thunderstore Mod Manager](https://www.overwolf.com/app/Thunderstore-Thunderstore_Mod_Manager) or another compatible mod manager
2. Click the **Install with Mod Manager** button on the website page
3. Run the game via the mod manager

## Installation (manual)

If you are installing this manually, do the following

1. Extract the archive into a folder. **Do not extract into the game folder.**
2. Move the contents of `BepInExPack` folder into the game folder (where the game executable is located).
3. On macOS, set **Steam → Properties → General → Launch Options** to `/bin/sh ./run_bepinex.sh %command%`.
   Remove any previous `arch -x86_64` prefix. The launcher chooses the architecture.
4. Start the game and check `BepInEx/LogOutput.log` for `Chainloader startup complete`.
   On Apple Silicon, the `System platform` line should include `ARM`.

If a mod requires an Intel-only native library, set `archpreference="x86_64"` in
`run_bepinex.sh` to run under Rosetta 2. Restore `archpreference="arm64,x86_64"` to prefer native execution again.

## Useful links

* [BepInEx: writing basic plugin walkthrough](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html)
* [BepInEx: useful plugins for modding](https://docs.bepinex.dev/articles/dev_guide/dev_tools.html)
* [BepInEx: patching game methods at runtime](https://docs.bepinex.dev/articles/dev_guide/runtime_patching.html)

## Issues, questions, etc.

At this moment, you can use the following channels to ask for help:
* [Hollow Knight/Silksong Modding Discord](https://discord.gg/VDsg3HmWuB)

Because we use a customized version of BepInEx, please do not go directly to the BepInEx discord as they may not be able to
provide support.
