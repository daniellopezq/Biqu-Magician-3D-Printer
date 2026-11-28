# Clip-on Z-probe mount

A removable mount for a roller-lever microswitch probe (Steren **SS0505A** or any subminiature switch with 2.3 mm holes 9.5 mm apart). It pushes onto the **two small tabs** on the side of the Magician's effector, with nothing to drill, and pulls off before printing.

![Clip mounted: switch on the pins, roller below the nozzle](images/probe-clip-mounted-front.jpg)

| File | What it is |
|---|---|
| `probe_clip_drop10.stl` | **The one to print.** Two 6.0 × 3.8 mm pockets with a 1 mm wall between them, for the effector tabs. The switch hangs 10 mm lower on two 2.1 mm pins. |
| `probe_clip_drop10_pin22.stl` | Same, with 2.2 mm pins for a snugger fit on the switch. |
| `tab_gauge_2.stl` | Fit gauge: slots 3.8–5.4 mm wide (1–6 notches). Print it first if your effector tabs might differ. |

## How it fits

![The two tabs on the effector, next to the rod end](images/effector-band-lugs-side.jpg)

- The effector has a raised band with **two small tabs** hanging under it, next to a rod-end joint. On our unit the tabs fit a **3.8 mm slot snugly**, with a **1 mm gap** between them. The band's underside is about **29.5 mm above the nozzle tip**.
- The clip slides onto both tabs **from the side**. The pockets are closed on all four sides, so it can only come off when pulled straight off.
- The switch goes on the pins on the face **behind the tab pockets**, lever pointing down. Push it on; melt the pin tips with a soldering iron or add a drop of glue if it's loose.
- With the drop10 version the roller hangs about **4 mm below the nozzle tip**. That leaves about 2–3 mm of margin after the lever's travel before it clicks. (The 8 mm drop gave about 3 mm, which was too tight.)

![Tape measure on the glass, hook on the roller](images/probe-drop10-roller-tape.jpg)

## Printing

- Tab holes face down on the bed, pins up (as exported). No supports, and the pins print as round columns.
- PLA or PETG, 0.2 mm layers, outer walls about 15 mm/s. Set **Minimum Layer Time to about 10 s**, since the pins are tiny layers.

## After fitting

1. Check that the roller hangs **below the nozzle tip** (tape or ruler, with the case on the glass).
2. `QUERY_PROBE`: open at rest, TRIGGERED when pressed.
3. **Trigger margin:** the paper test with the nozzle gives Za. Then step the roller down onto the same spot until it triggers, which gives Zt. Zt − Za must be **at least 2 mm**.
4. X/Y offsets with the dot method ([Klipper guide](../../docs/klipper.md#probe)), then `PROBE_CALIBRATE`, `SAVE_CONFIG`, `DELTA_CALIBRATE`.
5. `horizontal_move_z` can drop to about 10.
6. **Unclip it before printing.**
