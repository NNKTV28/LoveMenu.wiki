`lc_patches/` holds standalone tools built on `lcmem`.

The `chat_integration` chat logger was removed in 1.1.0: it recorded other
players' messages, which the [project rules](https://github.com/NNKTV28/LoveMenu/blob/main/CONTRIBUTING.md#project-rules)
no longer allow.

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
