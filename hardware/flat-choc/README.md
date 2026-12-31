# Flat Choc build (planned)

A third board next to the flat MX and the Dactyl MX. Aim: the same key layout and key distance as the flat MX board, with low-profile Choc switches, so the wrists sit lower and need no wrist rest.

## What it should have

- Same 42-key Corne layout, 6 columns, 3 thumb keys, MX spacing (19 mm), so the fingers find the keys in the same places.
- Rotary encoder.
- Bluetooth, like the flat board.
- A pocket for the battery. The flat MX board has none.
- Low-profile Choc V1 switches.

## Decisions so far

- **Switches: Kailh Choc V1** (two-blade stem).
- **Handwired, no PCB, no hot-swap sockets** (sockets need a PCB).
- **Same wiring and pins as the flat board**, so the same `corne_handwired` firmware works.
- **Keycaps: KLP Lame, Choc stem + MX size.** The MX size keeps the 19 mm spacing. See `keycaps/SOURCES.md`.
- Not usable: KLP Lame MX-stem files, Choc V2 ultra-thin keycaps (they need Choc V2).
- **Battery:** 402030, 3.7 V, 200 mAh, one per half. It stands on its edge in a bay behind the T and R columns (Y and U on the right half).
- **Case base:** the astrolemonade enclosure in `examples/`, changed for handwiring.
- **Case screws I already have:** M2.5 × 12 countersunk (DIN 965), PH1, with M2.5 nuts and washers, zinc, 20 pcs. Design the case around these. Photo: `parts/m2.5x12-countersunk-screws-expert.png`.

## Folders

- `examples/` — other people's STL/STEP models, see `examples/SOURCES.md`.
- `keycaps/` — keycap sources, see `keycaps/SOURCES.md`.
- `parts/` — photos of parts I already have.
- `case/` — my own design and prints (later).
- `photos/` — build photos (later).
