Open the menu with **F7**. Sections are listed on the left.

## Home

Live dashboard: FPS and RAM graphs (last 30 s), frame time, VRAM, managed
heap and game uptime.

## Movement

| Feature | What it does |
|---|---|
| Fly | Space to rise, Left Ctrl to sink, WASD to move. Keys are rebindable. |
| Lock Body Rotation | Stops right-click camera drag from also turning your avatar. |
| Free Camera | Detaches the camera. Your avatar stays where it is. |
| Movement Speed | Multiplies normal walk speed. |
| Knockback Immunity | Reverts sudden shoves, such as snowball hits. |

## Teleports

- **Find objects**: search the current room for objects by name (bottles,
  letters, anything) and teleport to them.
- **Teleport to Friend**: lists friends currently visible in the room.

## Chat

- **Chat History**: messages seen this session, grouped by sender.
- **Auto-Ignore by Keyword**: sends the game's own Block/Ignore request when a message
  contains one of your trigger words.

## Performance

- **Free memory**: Unity only unloads unused assets when the scene changes, so
  RAM climbs in busy hubs. This runs the engine's own unload pass on demand.
  It costs a short freeze (about 0.3 s).
- **Auto-free when RAM is high**: runs the same pass automatically, at most
  once every 90 s, above a threshold you choose.
- **Hide Player Wings**: wing attachments are heavy meshes worn by many
  players. Hiding them is the cheapest win in a crowded room. Toggle off to
  restore them.
- **Texture Resolution**: lowers texture quality. This is the biggest single
  RAM/VRAM saving.

## Crashes

- **Diagnostics**: if the main thread stops responding for 10 s, writes a
  `.dmp` crash dump to `BepInEx\CrashDumps\`. Hangs otherwise leave no trace.
- **Confirmed fixes**: crash causes that were found and fixed in the menu.
- **Experimental workarounds**: off by default. Turn one off again if it
  causes unexpected behaviour.

## Settings

- **Hide Promo Popups**: closes the sale and promotion popups for the first
  45 s after spawning. Shop and help still open normally.
- Theme, transparency and key bindings. Click a binding, then press the new
  key, or Esc to cancel.

Settings are saved to `BepInEx\config\local.flymod.cfg`.
