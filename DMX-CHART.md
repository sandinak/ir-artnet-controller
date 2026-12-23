# DMX chart — tower IR blaster (candles)

The desk patch for the tower IR controller, and how a button on the physical candle
remote becomes a DMX channel. Implemented by `config.candles.yaml` driving the
`ir_artnet` daemon.

## How a Flipper capture becomes a DMX channel

Four hops, remote → desk:

```
  1. CAPTURE   Flipper Zero learns a remote button   →  a named signal in a .ir file
                 (e.g. the "ON" button              →  name: ON  in remotes/candles.ir)

  2. NAME      You keep that signal name             →  "candles:ON"
                 (file key "candles" + signal "ON")     (file key set in ir_files:)

  3. MAP       config.candles.yaml's table ties a     →  SELECT value 1, table:
                 SELECT value to that command             "1": "candles:ON"

  4. FIRE      Desk sets SELECT=1 and holds it         →  daemon transmits ON via
                 for the WINDOW duration                  ir-ctl / gpio-ir-tx on GPIO18
```

So the **only thing that must match** is the signal **name**: whatever you call a
button when you capture it on the Flipper must be the same name after the `:` in the
config. Everything else (DMX channel, table position, burst count) is just config.

### Capture procedure (do this once, with the real remote)

1. Flipper → **Infrared → Learn New Remote**; press a candle-remote button.
2. Name it **exactly** as the chart's *Command* column (`ON`, `OFF`, `DIM_UP`, …).
3. Save; repeat for every button you want on the desk.
4. Copy the Flipper's `.ir` into `remotes/candles.ir` (replace the placeholder file,
   keeping the names). If a button won't decode, capture it as **RAW** — it still
   transmits.
5. Verify: `python3 -m ir_artnet --config config.candles.yaml --list` should print
   `candles:ON`, `candles:OFF`, … Then bench-test one: `--send candles:ON`.

## The patch chart

Universe **0** (set `artnet.universe` to the tower's universe). Channels are 1-based.
One `mode: window` fixture drives everything — a single output, so two channels never
fight over the IR bus:

| DMX ch | Function | What the value does |
|:------:|----------|----------------------|
| **1** | **SELECT** | `0` = nothing. A value in the table below = that code. Any other (unmapped) value = nothing. |
| **2** | **WINDOW** | How long to keep resending once (re)triggered, in **tenths of a second** (`20` = 2.0 s). `255` = resend **constantly**, no timeout. |

**SELECT value → code:**

| Value | Command |
|:-----:|---------|
| 1 | `candles:ON` |
| 2 | `candles:OFF` |
| 3 | `candles:FLICKER` |
| 4 | `candles:STEADY` |
| 5 | `candles:DIM_DOWN` |
| 6 | `candles:DIM_UP` |

Channels 3+ are free for expansion — add a second `window` fixture (its own
SELECT/WINDOW pair) for another remote, or extend this table for more buttons on the
same one.

### The window model (what the desk should send)

Set **SELECT** to the code you want, and **WINDOW** to how long you want it resent
(in tenths of a second). The daemon fires that code repeatedly, **as fast as the IR
bus allows** (paced only by `transmitter.min_gap_ms`), until the window elapses —
then it stops, even if SELECT/WINDOW are still sitting at the same values:

```
   SELECT held steady, WINDOW elapsed  → daemon goes idle, nothing resent
   SELECT changes (to any new value)   → window restarts, new/same code resends
   WINDOW changes (even if SELECT      → window restarts (e.g. desk wants a
     doesn't)                            longer hold without picking a new code)
   WINDOW = 255                        → resends constantly, no timeout, until
                                          SELECT changes/clears or WINDOW drops
   SELECT = 0 or unmapped               → stops immediately, overrides WINDOW
```

So a cue is: set SELECT, set WINDOW long enough to cover the choreography (candles
turning, cast catching the beam), and the daemon does the resending. To repeat the
same cue later, bump WINDOW (even by 1) or blip SELECT off and back — either counts
as a change and restarts the burst. For a look that must hold for an
unknown/indefinite time (e.g. "ALL ON" for the whole scene), park WINDOW at 255
instead of guessing a duration — drop SELECT to 0 (or move it to another code) to
end it.

Because holding steady does **not** keep resending, there's no held-look flip-flop
risk the way there was in the old per-channel design — SELECT only ever points at one
code at a time by construction.

### One code at a time, and who wins

The daemon transmits **one IR code at a time** (single serial worker + minimum gap).
With everything on one SELECT channel there's nothing to queue-race against — but if
you add more `window`/`rate`/`threshold` fixtures on other channels, the same rules
apply:

- **Priority** — a channel with `priority: true` jumps ahead of anything queued from
  other fixtures. It preempts the *queue*, not a code already mid-transmit (≤ ~130 ms).
- **Coalescing** — each fixture keeps at most **one** pending shot of itself (latest
  wins), so a fast resend window can't flood the queue with stale repeats.

### Tuning for the hit-rate test

Use **`--watch`** (see README) during the hit-rate test — it shows SELECT, WINDOW
(as remaining seconds), and the `tx / drop / coal / preempt` counters, so you can see
exactly what the desk is sending and what the daemon does with it.

If candles occasionally miss during a turn, raise **WINDOW** from the desk (resend for
longer) or bump `repeats:` in `config.candles.yaml` (more IR shots per resend). If IR
feels "busy" or candles double-trigger, shorten WINDOW.

## Alternative: rate/count/GO selector fixture

`ir_artnet` also ships an older 4-channel `mode: selector` (Select + Rate + Count +
GO), generated by `python3 -m ir_artnet --gen-config --ir remotes/candles.ir`. It
gives explicit Hz control and a GO trigger instead of a resend window, but isn't what
the Ansible role deploys today — the 2-channel `window` fixture above covers this rig.
Reach for `--gen-config` if a future remote needs finer rate control than a resend
window gives you; see the daemon's module docstring (`ir_artnet/controller.py`) for
the full mode list.

## QLC+ patching (fleet desk)

Patch an **Art-Net output universe** to the tower's universe, then drive:

- **SELECT (ch 1)** as a generic (non-fading) channel — a **button → scene** per code
  that jumps straight to the value (1..6), no fade, so it doesn't pass through other
  codes on the way.
- **WINDOW (ch 2)** as a plain value (deciseconds) — a fixed value per cue, or a fader
  if you want manual control over resend duration.

Keep the tower on the same universe number in QLC+ and in `artnet.universe`.

## Wireless (unicast) notes

Towers run over WiFi with **unicast** Art-Net (broadcast is unreliable on WiFi).

- **Reserve an IP per tower** (DHCP reservation/static). In the QLC+ Art-Net plugin,
  set the node to **unicast** to that IP (the tower answers ArtPoll, so it also shows
  up for discovery). One universe per tower IP.
- **Hold SELECT/WINDOW for the whole cue, not a single-frame flash.** Art-Net is UDP
  with no retransmit; a one-frame bump can drop over WiFi. Edge detection compares to
  the last *received* frame, so one dropped frame is fine as long as the values stay
  put — and `repeats: 3` adds margin per shot.
- **Universe must match** between the QLC+ output and each tower's `artnet.universe`.

## Changing the patch

Everything is in `config.candles.yaml` — no code changes:

- **Add a button:** capture it on the Flipper into `remotes/candles.ir`, then add a
  `table:` entry (`"7": "candles:<name>"`) — SELECT=7 now fires it.
- **Move SELECT/WINDOW to other channels:** edit `select_channel:` / `window_channel:`.
- **Change burst density:** edit `repeats:` (IR shots per resend).
- **Second tower:** identical config; just set each tower's `artnet.universe` (and, if
  you want independent control, give it its own universe/channels).
