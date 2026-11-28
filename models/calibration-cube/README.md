# 10 mm XYZ calibration cube: the reference print

The same small cube is printed on each firmware or hardware change, so results can be compared like for like: first on the stock Smoothieware firmware, later on Klipper. Everything needed to repeat it is below.

## The file

The STL is **not included here**: it is a third-party download and we could not confirm its author or license (the pages we tried to read refused automated access). Fetch it yourself and check that it matches:

| | |
|---|---|
| File name | `xyz-10mm-calibration-cube.stl` |
| Size | 6,884 bytes, binary STL, 136 triangles |
| SHA-256 | `812e9f3b896ad2331693c232fa4fbbf234231ff06ca133e15247e3cadcad849f` |
| Bounding box | 10.0 × 10.0 × 10.0 mm (the model's origin is not at its center; the slicer recenters it) |
| Faces | X, Y and Z embossed on three faces |

It was probably downloaded from one of the Printables "XYZ-10mm Calibration Cube" models ([32539](https://www.printables.com/model/32539-xyz-10mm-calibration-cube) or [279946](https://www.printables.com/model/279946-xyz-10mm-calibration-cube)), but that is unverified. Any 10 mm cube works for a rough comparison; for a strict one, match the hash. If you confirm the license is CC BY or CC0, add the file here with its attribution.

Do not reuse G-code from another printer: slice the STL with your own settings (see [Slicing](../../docs/reviving-the-magician.md#slicing-cura)).

## Settings used (stock Smoothieware, Cura 5.14)

| Setting | Value |
|---|---|
| Printer | Custom FFF, 100 mm round bed, origin at center, G-code flavor Marlin |
| Layer height | 0.2 mm (first layer 0.3 mm) |
| Temperature | 200 °C, bed unheated |
| Speed | 30 mm/s, first layer and walls 15 mm/s |
| Fan | 100% from the first layer |
| Adhesion | skirt, 2 loops |
| Infill | 20% |
| Retraction | Cura default (6.5 mm) |
| Surface | one thin coat of glue stick on the bare acrylic bed |
| Material | grey PLA, 1.75 mm |

The print takes about 7 minutes and uses about 1 g of filament.

## What the cube tells you

Printed after every firmware or bed change, the same cube shows where tuning is needed:

| What you see | Cause | Fix |
|---|---|---|
| Messy top, blobbed "Z" | each small layer doesn't cool | minimum layer time about 10 s |
| Elephant's foot, flared bottom | first layer too close | raise Z 0.05 mm; Cura "Initial Layer Horizontal Expansion" −0.1 |
| Separate lines with gaps on the bottom, lip at the edge | first layer too high, or the glass moving | lower Z 0.02–0.05 mm; check the glass is clamped; glue stick |
| Zits on the letters, strings | extrusion at line starts and ends | pressure advance, retraction |

On ours, Klipper gave a clearly cleaner top than stock Smoothieware (left: stock, right: Klipper):

![Top face: stock left, Klipper right](../../docs/images/compare-cube-top-z.jpg)

On the glass, the bottom showed separate lines until the first layer was lowered and the glass clamped firmly (right):

![Bottoms: the glass cube (right) shows separate first-layer lines](../../docs/images/compare3-bottom.jpg)
