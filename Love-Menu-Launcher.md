`LoveMenu-1.0.exe` is the whole install: the plugin DLL is embedded inside it.
Each time you run it, it does these steps in order:

1. **Finds the game.** It checks, in order:
   - a path saved earlier in `LoveMenu.gamedir.txt` next to the exe
   - every Steam library listed in `steamapps\libraryfolders.vdf`, using the
     game's `appmanifest_2692440.acf`
   - if both fail, it asks you to paste the folder that contains `Curio.exe`,
     and saves your answer
2. **Checks BepInEx 5** is installed (`BepInEx\core\BepInEx.dll`).
3. **Archives logs.** Unity keeps only the current and previous
   `Player.log`. The launcher copies both into `Logs\` with a timestamp, so
   older sessions are not lost.
4. **Closes the game** if it is running, and waits for it to exit fully.
   Relaunching too soon makes Steam fail silently.
5. **Installs the plugin** to `BepInEx\plugins\FlyMod.dll`, only if the file
   differs from the embedded one.
6. **Writes a launch marker**, `BepInEx\LoveMenu.launch`.
7. **Starts the game through Steam** (`steam://run/2692440`).
8. **Shows the live BepInEx log** in its window, coloured by severity, and
   appends it to `Logs\bepinex_history.log`.

Keep the launcher window open while you play if you want the log. Closing it
does not close the game.

## The launch marker

The plugin looks for `BepInEx\LoveMenu.launch` when the game starts:

- present and less than 5 minutes old: the menu activates
- missing or older: the menu stays inactive for this session

The plugin deletes the file either way, so the next plain Steam launch starts
the game without the menu.

## Files the launcher creates

| File | Where | Purpose |
|---|---|---|
| `Logs\` | next to the exe | archived Unity logs and BepInEx history |
| `LoveMenu.gamedir.txt` | next to the exe | game path, only if you typed it in |
| `BepInEx\plugins\FlyMod.dll` | game folder | the plugin |
| `BepInEx\LoveMenu.launch` | game folder | one-shot marker, deleted by the plugin |
