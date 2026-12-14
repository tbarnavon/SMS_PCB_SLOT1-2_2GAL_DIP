# Tutorial: modifying an original board for a 27C4001 / 27C040 EPROM

Already have boards from the original Gerbers (made for a 29F040 / 39SF040 flash chip)? This guide shows how to fit a **27C4001** (or any 27C040) EPROM on one with a little rework. The GAL files (`.jed`) don't change.

> The pictures and pin positions come from the original Gerbers. The rework is untested on real hardware, so check every step with a multimeter.

## Why only two pins change

| ROM pin | Flash (what the board provides) | 27C4001 needs |
|---|---|---|
| **1** | A18 (from GAL IC1 pin 23) | **+5V** (VPP, held at VCC to read) |
| **31** | /WE (write enable from the console) | **A18** |

All other pins are identical.

On the board, the ROM's square pad is pin 1 (bottom-left, near the edge connector). Pin 32 is directly above it on the other row, and pin 31 is next to pin 32.
On the two GALs, pin 1 is the bottom-left pin (the notch is on the left).

---

## Option A: no track cutting (easiest)

Instead of cutting tracks, you bend two of the EPROM's pins so they stay out of the board.

1. Bend **pins 1 and 31 of the EPROM** outward so they won't go into the holes. If you want to keep the chip removable, do this to a DIP-32 socket instead of the chip.
2. Solder the chip (or socket) in as usual. Holes 1 and 31 stay empty.
3. Solder a wire from the **bent pin 1** to **pin 32** of the chip. That gives pin 1 +5V.
4. Solder a wire from the **bent pin 31** to the **empty pin-1 hole** in the board. That hole carries A18 from the GAL.

That's it. The empty pin-31 pad still carries /WE between the two GALs, which is fine because nothing on the ROM uses it any more.

---

## Option B: cut tracks so the chip sits flush (3 cuts, 3 wires)

Use a sharp hobby knife and scrape a gap of about 0.5 mm all the way across each track. Then check with a multimeter that the track is really broken.

### Cuts

| # | Side | Where | What it disconnects |
|---|---|---|---|
| **CUT 1** | Top (components side) | The short track leaving the **top of ROM pin 1's square pad**, right where it leaves the pad | A18 from pin 1 |
| **CUT 2** | Bottom | The track entering **ROM pin 31** from the pin-32 side (the one that runs above the row of pins) | /WE (IC1 side) from pin 31 |
| **CUT 3** | Bottom | The track leaving **ROM pin 31** diagonally toward the middle of the chip | /WE (IC2/connector side) from pin 31 |

### Wires (on the bottom side, thin wire-wrap wire works well)

| Wire | From | To | Purpose |
|---|---|---|---|
| 🟧 orange | ROM **pin 1** | ROM **pin 32** | +5V to VPP |
| 🟦 cyan | GAL IC1 **pin 23** (top row, 2nd pin from the notch end) | ROM **pin 31** | A18 to the EPROM |
| 🟪 magenta | GAL IC1 **pin 1** | GAL IC2 **pin 1** | Joins the two halves of /WE that cuts 2 and 3 separated |

### Pictures

![Top overview](1_top_overview.png)
![Top close-up](2_top_zoom.png)

The board is shown **flipped over** below, so left and right are mirrored compared with the top view.

![Bottom overview](3_bottom_overview.png)
![Bottom close-up](4_bottom_zoom.png)

### Multimeter checks (before inserting any chip)

- ROM pin 1 to ROM pin 32: **connected** (+5V; also connected to IC1 pin 24)
- ROM pin 1 to IC1 pin 23: **open**
- ROM pin 31 to IC1 pin 23: **connected**
- ROM pin 31 to IC1 pin 1, and to IC2 pin 1: **open**
- IC1 pin 1 to IC2 pin 1 to the /WE finger on the edge connector: **connected**
- No short between +5V and GND

---

## Programming the EPROM

- Program the game image starting at address 0, exactly as for the flash version.
- If the image is smaller than 512 KB, pad it or repeat it to fill 512 KB. This doesn't matter for correctly mapped games, but it's harmless.
- An EPROM can't be rewritten on the board. Use a socket if you want to swap games.

If you're ordering new boards, use the ready-made modified Gerbers in [`../GERBER_27C4001/`](../GERBER_27C4001/), which need no rework.
