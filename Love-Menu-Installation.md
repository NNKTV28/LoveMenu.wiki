## Requirements

- Windows, Lovecraft installed through Steam
- [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) (x64, the
  `BepInEx_win_x64_5.x.x.zip` build). BepInEx 6 is not supported.

## Steps

1. **Install BepInEx 5.** Extract the zip into the game folder, the one that
   contains `Curio.exe`. For a default Steam library that is:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\LoveCraft\Application
   ```
   After extracting, you should see `BepInEx\`, `winhttp.dll` and
   `doorstop_config.ini` next to `Curio.exe`.
2. **Start the game once from Steam**, wait for the main menu, then close it.
   This lets BepInEx create its folders.
3. **Download `LoveMenu-<version>.exe`** from
   [Releases](https://github.com/NNKTV28/LoveMenu/releases). Put it in any
   folder you like, for example `Documents\LoveMenu`. It writes a `Logs\`
   folder next to itself.
4. **Run `LoveMenu-<version>.exe`.** It finds the game, installs the plugin, and
   starts the game through Steam.
5. In game, press **F7**.

From now on, always start the game with `LoveMenu-<version>.exe` when you want the
menu. Start it from Steam when you don't.

## Updating

Download the new exe and run it. It replaces the plugin in
`BepInEx\plugins\` automatically. You can delete the old exe.

## Uninstalling

- Menu only: delete `BepInEx\plugins\FlyMod.dll` and
  `BepInEx\config\local.flymod.cfg`.
- BepInEx too: also delete `BepInEx\`, `winhttp.dll`,
  `doorstop_config.ini` and `.doorstop_version` from the game folder.
