# Glass bed clamps

Clamps for a round glass plate on the Magician's bed. Each one mounts on one of the **three M3 bed screws** through a slot, so it can slide in or out.

![Clamp on the bed screw, lip over the glass](../../docs/images/bed-clamps-installed-angle.jpg)

**How they hold the glass:**
- **Sideways:** the riser face pushes against the glass edge. Slide each clamp inward until it touches, then tighten. Three clamps at 120° lock the glass so it can't slide.
- **Down:** the lip presses on the glass top, directly or through a pad.

A glass that shifts even slightly ruins first layers, so check before each print: push the glass sideways with a finger. It must not move.

| File | Lip height | Use with |
|---|---|---|
| `glass-clamp-v2-lip18.stl` | 1.8 mm | ~2.0 mm glass, no pad (the lip flexes and presses) |
| `glass-clamp-v2-lip20.stl` | 2.0 mm | ~2.2 mm glass, no pad |
| `glass-clamp-v2-lip22.stl` | 2.2 mm | ~2.0 mm glass with thin (0.1–0.2 mm) double-sided tape, or ~2.4 mm glass |
| `glass-clamp-v2-foam-lip28.stl` | 2.8 mm | ~2.0 mm glass with ~1 mm foam tape |
| `glass-clamp-v2-foam-lip32.stl` | 3.2 mm | ~2.0 mm glass with ~1.5 mm foam tape |

Heights are measured from the surface the glass sits on. Measure your glass with calipers, and measure tape thickness by stacking 5 layers and dividing by 5. Foam tape alone creeps; the riser contact is what really stops sliding.

**Printing:** on its side, exactly as exported (no overhangs, no supports). Print all three at once so each layer has time to cool. 100 % infill.
