Welcome to the LoveMenu wiki. This repository holds two separate projects for
the **Lovecraft** client (`Curio.exe`, Unity 64-bit, Mono backend):

| Project | What it is | For whom |
|---|---|---|
| [[Love Menu]] | In-game menu (BepInEx + Harmony plugin) plus a one-file launcher | Players |
| [[lcmem]] | Python memory reader/writer that understands the game's C# metadata | Modders and tinkerers |

## Quick start

- **Just want the menu?** Download `LoveMenu-<version>.exe` from
  [Releases](https://github.com/NNKTV28/LoveMenu/releases) and follow
  [[Love Menu Installation|Love-Menu-Installation]].
- **Want to look inside the client?** Start at [[lcmem]].

## Contributing

Bug reports, ideas and fixes are welcome. Read
[CONTRIBUTING.md](https://github.com/NNKTV28/LoveMenu/blob/main/CONTRIBUTING.md)
first: it has the project rules and the templates to use.

## Read this first

Lovecraft is an online game. Everything here is **client-side only**.
Currency, inventory, entitlements and progression are validated by the
server; changing them locally does nothing except desync your client and put
your account at risk. Movement features such as fly, speed boost and teleport
may also be visible to other players and to the server. Use them at your own
risk, and check the game's terms of service.
