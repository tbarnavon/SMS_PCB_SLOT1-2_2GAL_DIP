# 27C4001 / 27C040 EPROM variant

Modified Gerbers of the original board so it takes a **ST M27C4001 (or any JEDEC 27C040) UV/OTP EPROM** instead of a 29F040 / 39SF040 flash.

> Edited directly at the Gerber level (no Eagle source in the original repo). Not yet fabricated/tested — check the files in a Gerber viewer before ordering.

Already have original boards? See the rework tutorial: [`../MOD_27C4001/`](../MOD_27C4001/).

## Why
The two chips only differ on two pins:

| Pin | 29F040 / 39SF040 (original) | 27C4001 / 27C040 |
|---|---|---|
| 1 | A18 | VPP (tied to +5V for read) |
| 31 | /WE | A18 |

## Changes
- **Pin 31 = A18**: the A18 trace from GAL IC1 pin 23 now drops through a new via and runs on the bottom layer to ROM pin 31. The old top-layer stub to pin 1 is removed.
- **Pin 1 = VCC**: new bottom-layer trace from pin 32 straight down to pin 1.
- **/WE** (formerly passing through pin 31) is rerouted between pins 32 and 31, still linking both GALs and the edge connector; it no longer touches the ROM.
- Ground pour cleared 0.010" around new copper; orphan pour slivers removed.
- New via added to the drill file and both solder masks.
- Silkscreen: "39SF040 or compatible" → "27C4001 or 27C040".

GAL equations (`JED/`) are **unchanged**.

## Usage
- Order with `SMS_27C4001_gerbers_JLCPCB.zip`.
- Program the ROM image from address 0 (pad/mirror images smaller than 512 KB).
- An EPROM can't be rewritten in-circuit — use a socket if you want to swap games.

| Top | Bottom |
|---|---|
| ![top](preview_top.png) | ![bottom](preview_bottom.png) |
