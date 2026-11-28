# Klipper on the BIQU Magician

How to move the Magician from stock Smoothieware to Klipper (v0.14.0), what we learned doing it, and how to go back. The final config is [`klipper/printer.cfg`](../klipper/printer.cfg). Board details and photos are in [Reviving a BIQU Magician](reviving-the-magician.md); the stock settings are in [stock-firmware-dump.md](stock-firmware-dump.md).

> **Safety first: the heater heats by itself in ISP mode.** With the BOOT jumper fitted and the board powered, nothing drives the heater pin (P2.7) and the nozzle climbed from 27 to 115 °C in about a minute (and past 209 °C when left longer). **Disconnect one heater wire before any ISP step** (flash, backup read, chip detect), and keep a hand on the power switch.

## Setup

| Part | What |
|---|---|
| Host | Any Linux PC or Raspberry Pi, USB to the printer (CP2102, `/dev/ttyUSB0`) |
| Software | Klipper v0.14.0, Moonraker, Mainsail (installed with KIAUH) |
| MCU | LPC1768, 12 MHz crystal, 100 MHz core |
| Serial | UART0 P0.3/P0.2 through the CP2102, **250000 baud** |
| Touchscreen | unplugged: it shares the serial line |

`ModemManager` was masked (`sudo systemctl mask ModemManager`), since it probes serial ports. The user is in `dialout`.

## Build settings (`make menuconfig`)

Saved as [`klipper/klipper-menuconfig.txt`](../klipper/klipper-menuconfig.txt).

- Micro-controller: **LPC176x**, processor **LPC1768 (100 MHz)**
- Bootloader offset: **No bootloader** (application at 0x0)
- Communication: **Serial (on UART0 P0.3/P0.2)**, baud **250000**
- **GPIO pins to set at micro-controller startup: `!P2.7,P2.4`**

The last one matters. At reset the LPC pins float with pull-ups, which turns the heater on until the host connects. This line drives the heater low and the fans on from the first microseconds of boot, with no host involved. Without it, the printer could heat unattended whenever it is powered and Klipper is not running.

## Flashing

1. Stop Klipper (`sudo systemctl stop klipper`) so it does not hold the serial port.
2. **Disconnect a heater wire.**
3. Power off, fit the **J11 "BOOT"** jumper, power on. Check with a single `?` byte at 115200: the chip answers `Synchronized`.
4. `lpc21isp -bin -verify out/klipper.bin /dev/ttyUSB0 115200 12000`
5. **Sector 0 always ends with `COMPARE_ERROR`.** That is expected: the first 512 bytes cannot be read back over ISP (the boot ROM covers them). Read the flash back and compare from 0x200 on; it matches.
6. Power off, **remove the jumper**, power on. The fans run at once (startup pins).
7. Point `[mcu] serial:` at `/dev/serial/by-id/usb-Silicon_Labs_CP2102_...` with `baud: 250000`, restart Klipper, and it connects.

Opening the serial port resets this board (DTR drives reset), which is normal.

## Pin map and what was verified

| Function | Klipper | Status |
|---|---|---|
| Steppers A / B / C step | `P2.0` / `P2.1` / `P2.2` | works |
| Direction | `P0.5`, `P0.11`, `P0.20` (**not** inverted: Smoothie's `!` was wrong here) | verified with `FORCE_MOVE` |
| Enable | `!P0.4`, `!P0.10`, `!P0.19` | verified |
| Endstops (max, homing up) | `^P1.25`, `^P1.27`, `^P1.29` | verified with `QUERY_ENDSTOPS` |
| Probe (SS0505A, C+NC) | `^P1.28` | verified: open at rest, TRIGGERED when pressed |
| Heater / thermistor | `P2.7` / `P0.24`, EPCOS 100K | reads room temperature, holds 200 °C |
| Heatsink + part fans (one output) | `P2.4` as a `[heater_fan]` | verified at 50 and 200 °C |
| Extruder step / dir / enable | `P2.3`, `P0.22` (not inverted), `!P0.21` | verified with `FORCE_MOVE`; 40 mm commanded = 40 mm fed at `rotation_distance: 7.901` |

The towers use 16 microsteps and `rotation_distance: 32` (a 16-tooth GT2 pulley, matching stock's 100 steps/mm). Prints came out true to size.

## The fan

All three fans, including the heatsink fan above the nozzle, share the switched output P2.4. In Klipper that fan is a `[heater_fan]` with `fan_speed: 1.0` and `shutdown_speed: 1.0`. It turns on as soon as the heater is switched on (not only at 50 °C) and stays on until the nozzle has cooled. `M106`/`M107` are overridden by do-nothing macros so a slicer cannot switch it off. There is no adjustable part cooling: every fan runs at 100% while the hotend is active.

## Calibration

First homing, with a deliberately low `position_endstop` placeholder:

1. `QUERY_ENDSTOPS`, `QUERY_PROBE` (pressed by hand), then `FORCE_MOVE` per tower to check directions, then `G28` at 20 mm/s.
2. `PROBE` from Z 10 to find the bed. Our real frame height was about 160 mm. While searching, set `minimum_z_position` low temporarily, then set it back to -5.
3. `DELTA_CALIBRATE` (radius 45), then `SAVE_CONFIG`.
4. Cold-nozzle paper test at the centre (`MANUAL_PROBE`, `TESTZ`, `ACCEPT`) to set the true Z.

### Tower trim by paper test

When the bed reads differently at the towers (after moving the printer or changing the bed), a paper test fixes it without the probe:

- Probe clip off, nozzle cold and clean. Points: centre (0, 0), A (-26, -15), B (26, -15), C (0, 30), then the centre again. If the two centre readings differ by more than about 0.05 mm, look for something loose first.
- Note the Z where the paper just drags at each point, and solve the three `position_endstop` values together. **Raising a tower's value brings the nozzle closer to the bed near that tower.** One round was enough on ours.

### Probe

Towers: **A = front-left (210°), B = front-right (330°), C = back (90°)**. Check by touching each endstop.

X/Y offsets, with the dot method:

1. Put masking tape near the centre and mark a dot.
2. Jog the **nozzle** over the dot (at about Z 1) and note X1, Y1.
3. Raise, then jog the **roller** over the dot and note X2, Y2.
4. `x_offset = X1 − X2`, `y_offset = Y1 − Y2`.

Z offset: `PROBE_CALIBRATE`, paper test with `TESTZ`, `ACCEPT`, `SAVE_CONFIG`. Keep `horizontal_move_z` above how far the roller hangs below the nozzle. With the [clip-on mount](../models/probe-mount/) (about 4 mm), 10 is enough. **Remove the probe before printing.**

## Slicing with Cura

**Machine (Custom FFF printer):** 108 × 108 mm **elliptic** plate, height 140, **origin at centre**, no heated bed, G-code flavour Marlin, nozzle 0.4, filament 1.75.

Start G-code:

```
G21
G90
M82
G28
M104 S{material_print_temperature_layer_0}
M109 S{material_print_temperature_layer_0}
G92 E0
G1 Z5 F1500
```

End G-code: `M104 S0`, `G91`, `G1 E-3 F1800`, `G1 Z20 F1200`, `G90`, `G1 X0 Y0 F3000`, `M84`.

There's no purge line, so use a skirt or brim to prime the nozzle (a file with neither started with an empty nozzle). Profile values are in [Reviving a BIQU Magician](reviving-the-magician.md#slicing-cura). To send files, use the Cura plugin *Moonraker Connection* (`http://<host>:7125`); turn off "start print after upload" and start from Mainsail. PrusaSlicer profiles are in [`klipper/slicer/`](../klipper/slicer/).

## Pressure advance

Tune with Klipper's tuning tower, walls at 80–100 mm/s: see [models/pressure-advance](../models/pressure-advance/). Ours is **`pressure_advance: 0.50`**. `RESTART` after a tuning tower.

## Webcam and failure detection

- **Webcam:** a USB webcam streamed with ustreamer ([`klipper/ustreamer.service`](../klipper/ustreamer.service)) and added in Mainsail. A good spot is in front of the gap between towers A and B, 10–15 cm above the bed, looking down.
- **Failure detection:** self-hosted [Obico](https://github.com/TheSpaghettiDetective/obico-server) with [moonraker-obico](https://github.com/TheSpaghettiDetective/moonraker-obico). Build the server with no print running: the image build loads every CPU core, and Klipper is timing-sensitive.

## Restoring the stock firmware

`firmware/stock-backup.bin` is a 512 KB read of the stock flash over ISP. It is **not published in this repository** (it is the vendor's build); only its SHA-256 is, in [`firmware/stock-backup.bin.sha256`](../firmware/stock-backup.bin.sha256). Two reads were identical and Code Read Protection was off. It is Smoothieware `~11myvar2` (2018-04-11). Read your own printer's flash the same way before flashing Klipper.

**Limit of the backup:** the first 512 bytes (0x000-0x1FF) could not be read over ISP; they hold the vector table and the boot checksum, and the image has the boot ROM's own words there instead. To restore stock:

1. Replace bytes 0x00-0x1FF of the backup with a rebuilt vector table: initial stack pointer `0x10008000`, the reset vector pointing into the bootloader (0x200 and up), and the checksum word at 0x1C set so the first 8 words sum to zero. A reference is the public Smoothie bootloader at the same address range.
2. Flash with the heater disconnected: `lpc21isp -bin -wipe stock-fixed.bin /dev/ttyUSB0 115200 12000`.

A reconstruction like this is likely to work but is **untested**. For an exact copy, read the flash over the **SWD header** (RST, TCK, TMS; a Pico running debugprobe plus OpenOCD, `target/lpc17xx.cfg`) before any further erasing. Either way the board is hard to brick: the ISP bootloader is in ROM, and BOOT plus SWD always allow reflashing.

Stock values for reference: M665 L146.03 R61.7 Z150, M666 trims 0, M92 X/Y/Z 100, E 395, M301 P22.2 I1.08 D114.
