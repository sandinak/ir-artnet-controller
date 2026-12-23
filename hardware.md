# Hardware — ArtNet IR Blaster driver stage (tower role)

> **No SMD, ever.** This build is **through-hole only** — Q1 is an IRLB8721
> (TO-220), not the SOT-23 AO3400A referenced for the shared fleet HAT in
> `UNIFIED-DESIGN.md`. That doc's AO3400A population plan does not apply to
> the tower role; treat this file as the source of truth for the tower driver
> stage. (`UNIFIED-DESIGN.md` still needs a pass to catch up on this — flagged,
> not yet done.)
>
> **Gate drive needs a level-shifter.** GPIO18 is 3.3V-only and that isn't
> enough to fully turn on the IRLB8721 for this load — confirmed on the bench,
> not just a datasheet worry. A 2N3904 (TO-92, through-hole) sits between
> GPIO18 and R1, boosting the gate signal to a full 5V swing. It inverts the
> signal, so the daemon runs on the **`pigpio`** transmit backend with
> `active_low: true` (not the kernel `gpio-ir-tx` + `ir-ctl` path) to
> compensate in software. See `schematic.svg` / `breadboard-ir.svg` /
> `hat-layout.svg` for the level-shifter stage.


This is the electronics that sits between the Pi's GPIO pin and the high-power
IR LED array in each front tower. It's a textbook **low-side N-channel MOSFET
switch**: a 3.3V→5V gate-drive stage (2N3904) turns a logic-level FET on and
off at 38 kHz, and the FET switches the LED string current from a separate
12 V supply. "Logic-level" MOSFETs don't all reliably saturate straight off
a 3.3V GPIO despite the marketing — plan for the level-shifter stage rather
than assuming a bare GPIO-to-gate wire will work. No PCB fabrication is
required — everything below builds on a proto/terminal HAT with point-to-point
soldering or screw terminals.

## What we're controlling

The targets are **commercial IR-remote flameless candles** (the Amazon board is
the candles' own driver, not something we wire into). The Pi's job is simply to
**broadcast the candle remote's captured commands** across the stage so the candles
on all 12 steps react together. The "load" in this document is therefore *our own*
IR emitter array on the tower head — the thing that shines 830–850 nm IR at the
candles. We build one self-contained blaster (Pi + driver + emitter head) **per
tower** so a single failure never dark the whole rig.

> **Candle-receiver reality check:** flameless-candle IR receivers are cheap and
> tuned for short indoor range, so they're *less* sensitive than AV gear. Favour
> more emitters per head, aim the head down at the steps from the top of the tower
> (~8 ft is fine — height helps throw and bounce), and confirm range with the
> `--send` bench test before the show. 830 nm and 850 nm both fall well inside a
> candle receiver's response curve, so either wavelength works; 850 nm parts are
> just easier to source at high power.

## Recommended HAT (no fabrication)

You asked for a HAT you can build the circuit on without etching a board. Two good
routes, pick based on how much you want to solder:

**Option A — Proto HAT with a soldered perfboard area (recommended).**
The circuit is only ~8 components, so a proto HAT gives you a rock-solid, vibration-proof
build for touring.

- **Adafruit Perma-Proto HAT for Pi Mini Kit – No EEPROM** (Adafruit #2310, ~$5). Plated
  perfboard laid out as a breadboard, brings up all 40 GPIO. Solder Q1/Q2/R1/R2/R4/R5
  here and run the LED-array feed out to a screw terminal.
- Add a **2- or 3-position 5 mm screw terminal block** (e.g. Phoenix/generic, ~$1) soldered
  at the board edge for the LED-array + and – wires so tower cabling is tool-less.

**Option B — Screw-terminal breakout HAT (minimal soldering).**
If you'd rather not solder to a perfboard at all, use a GPIO screw-terminal HAT and mount
Q1 (plus the Q2 level-shifter) on small through-hole carriers.

- **GPIO screw-terminal breakout HAT** (52Pi "GPIO Terminal Block" / Electronics-Salon RPi
  T-block HAT, ~$10). Every GPIO and power pin lands on a labeled screw terminal.
- Build the Q2/R4/R5 level-shifter and Q1/R1/R2 switch stage (see wiring below) and land
  their leads on the screw terminals — no perfboard soldering, just point-to-point wire.

> ⚠️ **"Logic-level" doesn't always mean 3.3V-ready — confirmed the hard way on this
> build.** The ubiquitous blue "IRF520 MOSFET module" is well-known to need ~4.5V on the
> gate. Less obvious: even parts marketed as logic-level, including the **IRLB8721** this
> BOM uses, may not fully saturate off a bare 3.3V GPIO for a multi-hundred-mA load —
> confirmed on the bench, not a hypothetical. **Don't wire GPIO18 straight to Q1's gate.**
> Build the Q2 (2N3904) level-shifter into the gate-drive path from the start; it's two
> resistors and a $0.05 transistor, and it removes this whole failure mode regardless of
> which specific "logic-level" FET ends up in the Q1 spot.

## Bill of materials (per tower / per Pi)

You'll build **one complete blaster per tower** (Pi + driver + emitter head) for
redundancy — two towers = two identical kits. Quantities below are for **one** tower:
one driver stage + one blaster head of ~6–8 LEDs.

### Control / driver stage

| Ref | Part | Value / P/N | Qty | ~Price | Notes |
|-----|------|-------------|-----|--------|-------|
| — | Raspberry Pi | Pi 4 / Pi 3B+ / Pi Zero 2 W | 1 | $15–55 | Any Pi with a 40-pin header; needs wired or Wi-Fi Ethernet for ArtNet |
| — | Proto/terminal HAT | Adafruit #2310 **or** GPIO screw-terminal HAT | 1 | $5–10 | See "Recommended HAT" |
| Q1 | Logic-level N-MOSFET | **IRLB8721** (TO-220) | 1–2 | $0.50 | Through-hole, no SMD. ~1 A/string practical; split a big tower array across **two** Q1/driver channels if needed |
| Q2 | NPN switching transistor | **2N3904** (TO-92) | 1 | $0.05 | Gate-drive level-shifter — GPIO18's 3.3V isn't enough to fully turn on Q1. Inverts the signal (`transmitter.active_low: true`, `pigpio` backend compensates) |
| R1 | Resistor | 220 Ω, ¼ W | 1 | $0.10 | Gate series, after the level-shifter (limits inrush into Q1's gate) |
| R2 | Resistor | 10 kΩ, ¼ W | 1 | $0.10 | Gate pulldown (LED off during boot/reset) |
| R4 | Resistor | 1 kΩ, ¼ W | 1 | $0.10 | Q2 base series (limits GPIO18 drive current into Q2) |
| R5 | Resistor | 1 kΩ, ¼ W | 1 | $0.10 | Q2 collector pull-up to 5V (Pi's 5V pin) — sets the level-shifted signal's high level |
| — | Screw terminal | 5 mm, 2- or 3-pos | 1–2 | $1 | LED-array feed + 12 V in |
| — | Flyback/decoupling | 100 µF electrolytic + 0.1 µF across 12 V | 1 ea | $0.50 | Stiffens the rail against 38 kHz switching |

### IR LED blaster head (per tower)

Aim for **6–8 high-power 850 nm emitters** per head, wired as parallel strings of 2 in
series (see math below). 850 nm is what almost all consumer/AV IR receivers expect; use
940 nm only if your target gear specifically wants it.

| Ref | Part | Value / P/N | Qty | ~Price | Notes |
|-----|------|-------------|-----|--------|-------|
| D1–Dn | High-power IR LED | **Osram SFH 4715AS** (850 nm, 1 A, ~½ W) — or any 830–850 nm high-power emitter | 6–8 | $1–2 ea | Very high radiant intensity; great throw to the candles. 830/850 nm both fine |
| R3… | Current-limit resistor | 8.2 Ω, **5 W** (one per 2-LED string) | 3–4 | $0.30 ea | Or replace all with one CC driver (below) |
| — | *(optional)* Constant-current LED driver | e.g. Recom RCD-24 or Mean Well LDD-700H (700 mA) | 1 | $8–12 | Cleaner than resistors, no wasted heat, steady output as Vf drifts |
| — | Heatsink / aluminum bar | small, for the LED cluster | 1 | $2–5 | SFH 4715AS runs warm at 1 A; mount on metal |
| — | 12 V PSU | ≥ 3 A per tower (LED load + margin) | 1 | $10 | Separate from the Pi's 5 V supply; **common ground** |

### Wiring

| Item | Spec | Notes |
|------|------|-------|
| Pi → level-shifter | any hookup wire | GPIO18 → R4 → Q2 base |
| Level-shifter → gate | any hookup wire | Q2 collector → R1 → Q1 gate |
| LED feed to tower | 18 AWG 2-conductor | carries the array current from Q1 drain / 12 V |
| Ethernet | Cat5e | ArtNet from the lighting network to the Pi |

## Pi-HAT solder layout

See **hat-layout.svg** for the top-down placement/soldering diagram. Six
components live on the HAT — Q1, Q2, R1, R2, R4, R5 — plus a 4-position screw
terminal at the board edge for the tower cabling. The per-string current-limit
resistors (R3) live out at the emitter head, not on the HAT.

Solder connections (all point-to-point on the proto field):

| # | From | To | Wire |
|---|------|-----|------|
| 1 | Header **pin 12 (GPIO18)** | R4 pad A | signal |
| 2 | R4 pad B | Q2 **base** | signal |
| 3 | Q2 **emitter** | GND rail (blue) | black |
| 4 | Q2 **collector** | R5 pad A | — |
| 5 | R5 pad B | +5V (header **pin 2 or 4**) | red |
| 6 | Q2 **collector** | R1 pad A | signal (shared node with #4) |
| 7 | R1 pad B | Q1 **gate** | signal |
| 8 | Q1 **gate** | R2 pad A | — |
| 9 | R2 pad B | GND rail (blue) | — |
| 10 | Header **pin 14 (GND)** | GND rail (blue) | black |
| 11 | Q1 **source** | GND rail (blue) | black |
| 12 | Q1 **drain** | screw terminal **LED–** | — |
| 13 | Screw **12V+** | +12 V rail (red) | red |
| 14 | Screw **12V–** | GND rail (blue) | black |
| 15 | Screw **LED+** | +12 V rail (red) | red |

**Verify Q2's B/C/E pinout against the actual 2N3904 datasheet/package markings
before soldering** — this has bitten us twice already on other parts in this build.

Screw-terminal outward cabling: **12V+/12V–** → the 12 V PSU; **LED+/LED–** → the
emitter head (2-conductor to the tower top). Keep the Pi on its own 5 V USB supply;
the 12 V PSU only feeds the emitters. **One common ground** ties Pi GND, Q1 source,
and the PSU return together — this is mandatory or the FET won't switch.

## LED array design (the numbers)

Low-side switching means Q1 sits between the LED string and ground; the string runs from
+12 V through a current-limit resistor down into Q1's drain.

Using the **SFH 4715AS** (Vf ≈ 3.5 V at 1 A) on a **12 V** rail, put **2 LEDs in series**
per string (2 × 3.5 V = 7 V), leaving ~5 V across the resistor:

```
R = (Vsupply − 2·Vf) / I = (12 − 7) / 0.7 A ≈ 7.1 Ω  → use 8.2 Ω
P = I²·R = 0.7² × 8.2 ≈ 4 W  → use a 5 W resistor
```

Run each string at ~0.7 A for a comfortable thermal margin (the part is rated 1 A
continuous, more when pulsed). Parallel **3–4 of these strings** per tower head for
6–8 emitters and a wide, bright cone. Because the IR carrier is only on during "marks"
(and only ~33 % duty even then), average power is well below the continuous worst case —
but size R3 and the PSU for the continuous case to be safe.

**Prefer a constant-current driver** (the optional LDD-700H/RCD line) if you want to skip
the hot 5 W resistors and keep output rock-steady as the LEDs warm up — feed the whole
series string from it and drop the per-string resistor.

## Assembly steps

1. Solder Q1, Q2, R1, R2, R4, R5 and the decoupling caps onto the proto HAT (Option A), or
   land them point-to-point on the screw-terminal HAT (Option B).
2. Wire **GPIO18 → R4 → Q2 base**; **Q2 emitter → GND**; **Q2 collector → R5 → +5V** and
   **Q2 collector → R1 → Q1 gate**; **R2 from Q1 gate to GND**.
3. **Q1 source → Pi GND** (and to the 12 V return — one common ground; this is essential).
4. Build the LED head: 2-in-series strings, each with its R3 (or one CC driver), all
   strings in parallel. Cathode end of each string ties together → **Q1 drain**. Anode
   end → **+12 V**.
5. Run the 12 V PSU's + and – to the head and to the common ground. Keep the Pi on its own
   5 V supply.
6. Mount the LED head on a heatsink in the tower, aimed back at the step fixtures.

## Bench test before hanging it

```bash
# with pigpiod running on the Pi:
python3 -m ir_artnet --config config.yaml --send projector:Power
```

Point a phone camera at the LEDs — most phone cameras see 850 nm as a faint purple/white
flicker, so you can confirm the array is firing before you ever touch the lighting desk.

## Why this topology (quick rationale)

Coverage across a stage is a **power/optics** problem, not a protocol one — a USB blaster
or a single-LED HAT can't throw far enough. Driving a MOSFET from one GPIO lets you hang
as many high-power emitters as your 12 V supply can feed and aim them from the towers, so
one or two heads replace IR hardware on all 12 steps. Using `pigpio` for the carrier (not
the kernel `gpio-ir-tx` driver) means the software can replay Flipper **raw** captures at
exact timing and any carrier frequency, so any remote you capture will work.
