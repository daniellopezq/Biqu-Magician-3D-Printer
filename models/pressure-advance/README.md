# Pressure advance (Klipper tuning tower)

Use Klipper's own `square_tower.stl` (from the Klipper repository, `docs/prints/square_tower.stl`).

**Slicer, for this print only:**
- 1 wall, 0 top layers, 0 % infill, 2–3 bottom layers, 0.2 mm layers.
- **Outer and inner wall speeds at 80–100 mm/s.** The effect only shows at speed. Raising "Print Speed" alone isn't enough, because Cura keeps the walls slow.

**Before printing**, in the Mainsail/Fluidd console:
```
SET_VELOCITY_LIMIT SQUARE_CORNER_VELOCITY=1 ACCEL=500
TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=.020
```
FACTOR .020 suits the Magician's Bowden extruder. Start the print right away (a restart clears it), and `RESTART` after it finishes.

**Reading it:** low on the tower the corners bulge; higher up they turn sharp; too high there are dotted gaps just after each corner. On a delta each corner uses a different motor mix, so **go by the worst corner**. Pick a height a few mm below where the gaps start: **PA = height (mm) × 0.020**. Measure from the bottom of the tower; many rulers start a few mm in from their end.

![Corner with gaps starting about 33 mm up](images/pa-corner-2.jpg)

On our unit, gaps started at about 33–36 mm, and we set **0.50** (0.55 also fine). Put it under `[extruder]` as `pressure_advance:`.
