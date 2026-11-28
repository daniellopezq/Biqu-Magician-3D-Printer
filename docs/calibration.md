# Calibrating the BIQU Magician

After replacing bearings, or anything else that changes the towers or the bed, a delta printer needs recalibrating.

> **Safety:** stay at the printer with a hand near the power switch whenever it moves under computer control. Start with the nozzle well above the bed and lower it in small steps.

## Stock firmware (Smoothieware)

- Connect over USB with the **touchscreen cable unplugged**, at 115200 baud.
- `G33` doesn't exist on this firmware, `G32` needs a probe, and `M500` can't save (there's no SD card).
- Calibrate by paper test, adjusting `M666` tower trims (≤ 0), then `M665 R`, then `M665 Z`, and put the values in the slicer's start G-code.

Full steps: [Reviving a BIQU Magician](reviving-the-magician.md#calibrating-on-the-stock-firmware-paper-test).

## Klipper (recommended)

Klipper keeps its settings on the host and does the delta maths for you. Install Klipper, Moonraker and Mainsail with [KIAUH](https://github.com/dw-0/kiauh), flash the board, and use [`klipper/printer.cfg`](../klipper/printer.cfg) as a starting point. Then:

1. `DELTA_CALIBRATE` with a probe, then `SAVE_CONFIG`.
2. Paper test at the centre for the true Z.
3. If the towers drift later, a quick paper-test tower trim is enough.

Full steps: [Klipper on the BIQU Magician](klipper.md#calibration).

## After any bed change

New glass, clamps, or moving the printer: re-check that the glass can't slide, then redo the Z height and `DELTA_CALIBRATE`. A first-layer test (a few small squares at the centre and toward each tower) shows quickly whether the bed is level: [models/reach-test](../models/reach-test/).

## Using an AI coding assistant

An AI coding assistant on the computer the printer is plugged into (for example Claude Code) can find the serial port, send G-code and edit `printer.cfg`. Have it **confirm before every downward move and before `SAVE_CONFIG`**, and do the paper tests yourself: only a person can feel the drag.
