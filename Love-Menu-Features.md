Open the menu with **F7**. Sections are listed on the left. Type in the
**Search settings** box at the top to jump to any setting.

Most switches have a **+ Key** button next to them: click it, then press a
key to toggle that feature without opening the menu. Backspace clears the
key, Esc cancels. A short message in the corner confirms each change.

The first time the menu runs, a short **welcome tour** shows you around. Replay
it any time with **Credits → Welcome tour**.

The menu remembers where you left it on screen and which page was open.

Free Camera was removed in 1.1.1 (the game has its own), and the Chat section
in 1.1.0.

## Home

- **Update notice** when a newer Love Menu is on GitHub, with a Download
  button. The menu checks once per session.
- **Quick toggles:** Fly, Movement speed, Knockback immunity.
- **System:** FPS and RAM graphs, frame time, VRAM, managed heap and game
  uptime.

## Movement

| Feature | What it does |
|---|---|
| Fly | Space to rise, Left Ctrl to sink, WASD to move. No collisions while flying: you pass through walls and floors, and land on the first solid surface below when you turn it off. Speed slider and **Unstick me** (pops you up 3 m). |
| Movement speed | Multiplies normal walk speed, 1x to 4x. |
| Knockback immunity | **Experimental.** Holds your position against shoves while you press no movement keys. Does not yet stop snowball and ball hits reliably. |
| Lock body rotation | Stops right-click camera drag from also turning your avatar. |

## Camera

- **Field of view:** 50 to 110. **Reset** hands the camera back to the
  game's default (65).
- **Zoom-out limit:** how far the scroll wheel pulls the camera back, 10 to
  70 m. This is the game's own setting, and the game saves it.
- **Screenshot mode** (default key **F9**): hides the HUD, chat, name tags,
  this menu and the overlay, using the game's own Hide UI. Optionally hides
  your avatar too. Press F9 or F7 to bring everything back.

## Teleports

- **Find objects:** search the current room by name and press **Go** to
  jump to a result. Quick searches for key, letter, potion and pet. **Exact
  names only** off also matches names that contain the word.
- **Waypoints:** type a name and **Save here**, then **Go** to return.
  Waypoints are kept when you reset settings.
- **Teleport to a friend:** press **Refresh** to list friends in the room.

## Performance

- **Memory:** game RAM against your PC's total, and **Free memory now**
  (a short freeze, about 0.3 s). Unity only unloads unused assets when the
  scene changes, so RAM climbs in busy hubs.
- **Auto-free when RAM is high:** at most once every 90 s, above a
  threshold you choose.
- **Hide player wings:** the cheapest win in a crowded room. Turning it off
  brings them back.
- **Graphics:** texture resolution (biggest RAM and VRAM saving), shadow
  distance and model detail, plus **Reset to game defaults**.

## Crashes

- **Freeze watchdog:** if the game stops responding for 10 s, a `.dmp` crash
  dump is saved to `BepInEx\CrashDumps\`. **Open dumps folder** opens it.
- **Detailed logging:** off by default. Turn it on when reporting a bug: it
  writes extra detail (windows, popups, knockback, body rotation) to the log.
- **Fixed crashes:** crash causes found and fixed in the menu, such as the
  console click freeze (see [[Troubleshooting|Love-Menu-Troubleshooting]]).
- **Experimental workarounds:** off by default. Turn one off again if it
  causes problems.

## Settings

- **Keys:** open menu, fly up, fly down. Click a key, then press the new one.
- **Hide promo popups:** closes sale popups for 45 s after you spawn. Shop
  and help still open.
- **Appearance:** accent colour, background opacity, and **Auto size**,
  which scales the menu to your screen (1080p, 1440p, 4K). Turn it off to
  set the size yourself, 75% to 250%.
- **Mini overlay:** a small FPS, RAM and active-features readout in the
  corner you pick. It stays on screen with the menu closed.
- **Reset all settings:** click twice to confirm. Waypoints are kept.

Settings, including performance and graphics choices, are saved to
`BepInEx\config\local.flymod.cfg` automatically every couple of seconds.
Graphics settings you never changed are left to the game.

While you type in the menu's search box or a waypoint name, the game ignores
your movement keys.
