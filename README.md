# BIQU Magician 3D Printer

A revival and setup guide for the **BIQU Magician**, a small delta 3D printer: getting a second-hand one working again, calibrating it, moving it to Klipper, and the printable parts that made ours reliable.

## Guides

- **[Reviving a BIQU Magician](docs/reviving-the-magician.md)**: start here. What's inside, why USB seems dead (unplug the touchscreen), the missing SD card, calibrating the stock firmware by paper test, the fan-wiring warning, the glass bed, the probe, the print area and slicer settings.
- **[Replacing the linear bearings](docs/bearing-replacement/README.md)**: rescuing seized, rusty carriages, step by step with photos ([PDF](docs/bearing-replacement/biqu-magician-bearing-replacement.pdf)).
- **[Klipper on the BIQU Magician](docs/klipper.md)**: build, flashing over the BOOT/ISP jumper, pin map, calibration, probe, Cura, pressure advance, and restoring the stock firmware.
- **[Calibration overview](docs/calibration.md)**: stock firmware and Klipper, side by side.
- **[Stock firmware dump](docs/stock-firmware-dump.md)**: the stock Smoothieware settings and pin map, read over USB.

## Printable parts

| Folder | What |
|---|---|
| [`models/probe-mount/`](models/probe-mount/) | Clip-on mount for a roller-lever microswitch probe: pushes onto the effector's two tabs, no drilling |
| [`models/glass-clamp/`](models/glass-clamp/) | Clamps for a round glass bed on the M3 bed screws, in several lip heights |
| [`models/filament-guide/`](models/filament-guide/) | Filament guide for the extruder inlet, and a spool clip |
| [`models/reach-test/`](models/reach-test/) | Reach and first-layer test prints |
| [`models/pressure-advance/`](models/pressure-advance/) | How to tune pressure advance |
| [`models/calibration-cube/`](models/calibration-cube/) | The reference 10 mm cube and what it tells you |

## Files

- [`klipper/printer.cfg`](klipper/printer.cfg): working Klipper config for the Magician (BQ111-A6 / LPC1768), with every pin verified. Also the build settings, PrusaSlicer profiles and a webcam service.
- [`firmware/`](firmware/): the Klipper v0.14.0 build for this board, and the SHA-256 of a stock-firmware backup (the backup itself isn't published).
- [`tools/printer_link.py`](tools/printer_link.py): keeps one USB serial connection open (opening the port resets the board) and sends G-code or streams a file. Needs Python 3 and `pyserial`.

## The printer at a glance

| | |
|---|---|
| Board | BIQU BQ111-A6, LPC1768, CP2102 USB at 115200 (stock) |
| Stock firmware | Smoothieware, no SD card on the board |
| Geometry | arm 146.03 mm, delta radius ~62, height ~160 mm |
| Reach | ~105 mm circle (110 mm toward the gaps between towers) |
| Bed | unheated; 120 mm glass on the stock acrylic |
| Fans | all three on one switched output: a `[heater_fan]` on Klipper |

<img src="docs/images/compare-cube-top-z.jpg" alt="10 mm cube tops: stock Smoothieware left, Klipper right" width="320">

## License

Guides and photos in `docs/` are licensed [CC BY-SA 4.0](docs/LICENSE).
