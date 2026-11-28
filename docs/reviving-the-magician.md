# Reviving a BIQU Magician

A guide to bringing a second-hand BIQU Magician delta printer back to life: what's inside, why USB seems dead, calibrating it on the stock firmware, and the upgrades that made ours reliable: a glass bed, a clip-on probe, and Klipper. Findings come from one unit, so check them against yours.

If the carriages are rusty or seized, start with [Replacing the linear bearings](bearing-replacement/README.md). For Klipper, see [Klipper on the BIQU Magician](klipper.md).

![Front view: extruder on top, bowden tube down to the nozzle block](images/front-extruder-bowden.jpg)

## What's inside

| Part | On our unit |
|---|---|
| Mainboard | BIQU **BQ111-A6**, NXP **LPC1768** (100 MHz), stepper drivers soldered on |
| Firmware | **Smoothieware** (not Marlin), build `~11myvar2`, April 2018 |
| USB | **CP2102** USB-to-serial chip, **115200 baud** |
| Touchscreen | **BIGTREETECH 2.8" TFT** (board BQ112-A4), a separate controller on the mainboard's serial line |
| Extruder | Titan-style geared Bowden extruder |
| Bed | Round acrylic plate, about 100 mm across, unheated, screwed to a steel base |
| Probe | Not fitted, but the firmware's probe input and a plug by the nozzle are there |
| Reach | about ±50 mm from the centre (see [print area](#print-area)), about 150 mm tall |

![Mainboard with the LPC1768](images/mainboard-lpc1768.jpg)
![Titan-style extruder](images/extruder-titan-style.jpg)

## Getting USB to work

1. **Driver.** Windows needs the **Silicon Labs CP210x** driver. Linux has it built in (`/dev/ttyUSB0`).
2. **Unplug the touchscreen's serial cable.** The screen and the USB chip share one serial line. With the screen connected, you'll see `ok T:...` every few seconds, and **every command sent over USB is ignored**. Unplug the cable from the screen board (the white connector by the "5V" label) with the printer off. The screen then stays dark, which is expected.
3. **Opening the port resets the board**, so homing is lost on each new connection. Keep one connection open; [`tools/printer_link.py`](../tools/printer_link.py) does that.
4. `M115` returns only `ok` on this Smoothie build. Use `version`.

## No SD card

The SD slot on the side belongs to the touchscreen board (ours had broken off), and **the mainboard had no SD card**. Smoothie runs on settings built into the firmware, and **`M500` has nowhere to save**: calibrated values have to go in the slicer's start G-code. This is a good reason to move to [Klipper](klipper.md), which keeps its settings on the host.

Smoothie's `config-get <setting>` reads the built-in values over USB (for example `config-get zprobe.probe_pin`). That's how we got the full pin map: see [stock-firmware-dump.md](stock-firmware-dump.md).

## Calibrating on the stock firmware (paper test)

Stock values: `M665 L146.03 R61.7 Z150`, `M666 X0 Y0 Z0`, `M92 X100 Y100 Z100 E395`. The max height can be more than 10 mm off, so approach the bed carefully the first time.

![Paper test under the nozzle](images/paper-test.jpg)

Points: the centre, plus the three towers at 30 mm: front-left (X-26 Y-15), front-right (X26 Y-15), back (X0 Y30). At each point, lower the nozzle in 0.25 then 0.1 mm steps over a sheet of paper until it drags lightly, and note Z.

1. **Tower trims (`M666 X Y Z`, X = front-left, Y = front-right, Z = back).** Smoothie wants trims ≤ 0: the tower that meets the bed soonest keeps 0, the others go negative. Trims apply at the next `G28`. On ours, 1 mm of trim corrected only about 0.5 mm, and three rounds got the towers within 0.05 mm.
2. **Delta radius (`M665 R`)**, only if the centre still differs from the towers.
3. **Max height (`M665 Z`):** subtract the centre's drag height (drag at Z -10 with Z150 means Z160).

Put the results in the start G-code, since `M500` can't save them.

## Fans: important

**All three fans, including the heatsink fan above the nozzle, are on the switched fan output.** They don't start by themselves when the hotend heats, and a heatsink fan that's off means jams and softened plastic. On stock firmware, start every print with `M106 S255` before heating, and leave the fans on until the hotend is below 50 °C. On Klipper, make the output a `[heater_fan]` ([details](klipper.md#the-fan)).

## Extruder steps

Mark the filament 50 mm above the extruder inlet, extrude 40 mm slowly (`M83`, `G1 E40 F60`), and measure what's left. New value = old × 40 ÷ (50 − measured). Ours went from 395 to **405** steps/mm (Klipper `rotation_distance: 7.901`).

## Glass bed

The acrylic bed is soft, pitted at the edges, and can't be cleaned with alcohol. A **120 mm round glass plate** (about 2 mm thick) laid on top is flatter, and releases PLA once it cools. Use a thin layer of glue stick, since the bed is unheated.

- **Clean between the layers.** Dust or glue under the glass makes it rock.
- **Clamp it firmly:** use three [printed clamps](../models/glass-clamp/) on the existing M3 bed screws, sliding in until each riser pushes the glass edge.
- **Check before every print.** Push the glass sideways with a finger; it must not move. **A slightly shifting glass caused most of our first-layer problems**: gaps between lines, lips at the edges, prints that varied run to run.
- **Recalibrate after any bed change.** The glass raises the bed by its thickness.

![Clamps holding the glass](images/bed-clamps-installed-top.jpg)

## Probe

The probe input is already wired. There's a loose **2-pin plug next to the nozzle block** (about 3.3 V across it), read on **P1.28**. Only the switch is missing.

![The loose probe plug by the nozzle block](images/probe-plug-by-nozzle-block.jpg)

- **Use a roller-lever microswitch** (e.g. Steren SS0505A). Wire it **C + NC** for Klipper (`pin: ^P1.28`), so a broken wire reads as "triggered" instead of crashing the nozzle. Stock Smoothie expects C + NO.
- **Mount it with the [clip-on probe mount](../models/probe-mount/).** It pushes onto the effector's two tabs and hangs the roller about 4 mm below the nozzle. **Remove it before printing.**
- **Inductive sensors won't work** on a glass or acrylic bed.

## Print area

Toward a tower, the effector reaches that tower's belt at about 55 mm from the centre. Between towers it reaches farther. On ours:

- keep centred parts within **105 mm**;
- **110 mm** only for parts shifted toward a gap between two towers;
- in Cura, a **108 mm elliptic** bed.

Details and test files are in [models/reach-test](../models/reach-test/).

## Slicing (Cura)

- Add a *Custom FFF printer*:
  - bed: elliptic, origin at centre;
  - no heated bed;
  - G-code flavour Marlin;
  - **material diameter 1.75** (Cura defaults to 2.85).
- **Settings that worked on glass:**
  - 0.2 mm layers;
  - 205 °C, with 215 °C for the first layer;
  - first layer and outer walls at 15 mm/s, the rest at 40;
  - 2 walls, 4 top and 4 bottom layers;
  - retraction 6.5 mm at 25 mm/s (Bowden);
  - brim on small or tall parts;
  - **minimum layer time about 10 s** for small parts.
- **Don't print downloaded G-code.** Files sliced for other printers move outside the Magician's reach and expect a heated bed. Slice the STL yourself.
- **Check the size first.** Parts sold as "for the Magician" don't always fit on it.

## Next upgrades

- **Bigger glass:** a 150 mm round glass or mirror covers the extra reach between the towers (someone has fitted a 143.6 mm mirror).
- **Heated bed:**
  - **Bed:** a 120 × 120 mm 12 V silicone pad on a 3–4 mm aluminium plate, on standoffs, with the acrylic removed.
  - **Power:** a 120 W pad draws about 10 A, the whole stock supply. Use a **second 12 V supply** through a logic-level MOSFET module.
  - **Control:** the board's bed output, or a Raspberry Pi Pico as a second Klipper MCU.
  - **Payoff:** this makes PETG possible.
- **A silicone sock** on the heater block.
