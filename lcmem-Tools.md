Two standalone tools in `lc_patches/` are built on `lcmem`.

## chat_integration

Reads the client's chat from memory and writes it to disk, one file per
conversation per day. Read-only: nothing is written into the game.

```bash
cd lc_patches/chat_integration
python chat_logger.py              # follow chat as it arrives
python chat_logger.py --once       # dump what is in memory now, then exit
python chat_logger.py --jsonl      # also write structured .jsonl files
```

Output layout:

```
chat_integration/
  local/2026-09-09.log
  private/SomePlayer/2026-09-09.log
  channel/SomeGroup/2026-09-09.log
  system/GLOBAL EUROPE/2026-09-09.log
```

Lines match how the client shows them:

```
21:02 [some_player] : hi, anyone here?
```

Rich-text colour markup is stripped from `.log`; `--jsonl` keeps the raw
text.

The log folders are in `.gitignore`. They contain other players' messages,
so do not commit or share them.

## lc_flight

Vertical movement for your avatar, mainly for getting out of geometry you are
stuck in.

```bash
cd lc_patches/lc_flight
python flight.py status            # read current values, write nothing
python flight.py enable-teleport   # switch on the client's own double-click teleport
python flight.py unstick           # one upward nudge, then restore and exit
python flight.py fly               # hold Space / Ctrl to rise / sink
```

Try `enable-teleport` first. The client already has a double-click-to-move
feature behind `AvControl.m_DoubleClickTeleportEnabled`. Turning it on is the
least invasive fix: one byte, and a shipped feature. `unstick` is the next
step. Full `fly` is rarely needed.

`lc_flight` drives the game's own movement code instead of fighting physics.
Details are in `lc_patches/lc_flight/README.md`.

For a menu with fly built in, use [[Love Menu]] instead.
