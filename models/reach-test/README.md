# Reach and first-layer tests

A delta's reach isn't a circle. Toward a tower, the effector runs into that tower's belt sooner. Between two towers, it reaches farther. On our Magician the effector lightly rubs a tower belt at about **55 mm from the centre toward a tower**.

| File | What it tests |
|---|---|
| `reach_test_110.stl` | Rings at 80, 100 and 110 mm plus spokes, 3 layers (about 1.4 g). Full reach and edge levelness. |
| `bar_105.stl`, `bar_110.stl` | 20 mm wide bars with numbers 0–10, a zigzag and 3 mm holes along their length. A real print that shows whether quality holds out to the ends. |

![Reach rings and first-layer squares on the glass](images/reach-test-3-top.jpg)

**Before any reach test:** remove the probe clip, `G28`, `G1 Z10`, and jog to the far points by hand. Watch for rubbing.

**Placing a long part:** any straight line through the centre runs from a **gap** (30°, 150°, 270°) to a **tower** (opposite). So shift long parts toward a gap. For example, a 110 mm bar from Y −60 (front gap) to Y +50 (toward tower C), GAP end at the front.

**What we settled on:**
- **105 mm** circle for centred parts.
- **110 mm** only for parts shifted toward a gap.
- Cura bed **108 mm elliptic**. Cura keeps a margin, so centred parts stay around 105 mm. Don't push big parts to Cura's edge toward a tower.

**Reading the first layer:** separate lines with gaps mean too high; a solid fused sheet is right. If every spot looks the same, the bed is level. If one spot differs, check first that the glass hasn't shifted or lifted near a clamp, then recalibrate.
