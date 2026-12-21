[Pen Spinning Motion Library](../README.md) / Motion data

# Read the hand and pen motion

Extract the [full pack](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/PenSpinning.zip) and open `Motion`. The file `skeleton.json` lists the 30 joints, their parents and rest transforms, the order of 24 world points and an index of all nine clips. Each clip has a CSV with a header row followed by one pose per sample.

Use world positions to plot the path of a pen tip, measure fingertip distances or prepare data for an AI model. To drive a rig, use the local position and rotation of each joint.

## Check the pen length

Run this example from the extracted `PenSpinning` folder with Python 3.8 or later. It uses only the standard library. It checks that the two ends of the pen remain 22 cm apart and that `Pen.R` stays at their midpoint throughout `SplitLoop`.

```python
import csv
import math
from pathlib import Path

def point(row, name):
    return tuple(float(row[f"{name}.world.{axis}"]) for axis in "xyz")

with Path("Motion/SplitLoop.csv").open(encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f))

for row in rows:
    gold = point(row, "CapA")
    blue = point(row, "CapB")
    center = point(row, "Pen.R")
    midpoint = tuple((x + y) / 2 for x, y in zip(gold, blue))
    assert abs(math.dist(gold, blue) - 0.22) < 0.00001
    assert math.dist(midpoint, center) < 0.00001

print(len(rows), round(float(rows[-1]["time_s"]), 3))
```

You should see `57 0.375`, meaning 57 samples over roughly 0.375 seconds. Replace `SplitLoop.csv` with `FullCombo.csv` to check the full sequence. That should print `2406 13.989`.

## Timing and coordinates

- **Time.** `time_s` starts at zero and uses seconds. Sample intervals vary. For 60 fps, sample at 0, 1/60, 2/60 seconds and so on. Interpolate between the two rows that bracket each time.
- **Position.** Values are in meters in a right-handed, Y-up glTF coordinate system. World coordinates use the clip's origin. To convert a point to Blender's coordinate system, map `(x, y, z)` to `(x, -z, y)`.
- **Rotation.** Quaternion components are stored as `qx, qy, qz, qw`. Use linear interpolation for positions and shortest-path spherical interpolation (SLERP) for rotations. If consecutive quaternions have a negative dot product, negate all four components of the second one before interpolating.
- **Loops.** The first and last poses match in `SplitLoop` and `PairLoop`. Use `time_s % duration_s` for looping playback.

## CSV layout

Each row has 287 columns. The first 73 give you the time and all world positions. Read through column 77 to get the pen's orientation too. Column numbers start at 1.

| Columns | Values | Example |
| --- | --- | --- |
| 1 | Time in seconds | `time_s` |
| 2–64 | World positions of the wrist and 20 finger points | `IndexTip.R.world.x` |
| 65–73 | World positions of the pen center, gold end and blue end | `CapA.world.y` |
| 74–77 | World rotation of the pen | `Pen.R.world.qw` |
| 78–287 | Local position and rotation for each of 30 joints, seven values per joint | `Index2.R.local.qx` |

The hand points start with the wrist, followed by the thumb, index, middle, ring and little fingers. Each finger has four points, one at the base of each of its three segments and one at the fingertip.

## Drive a rig

Each `local` transform gives a joint's full position and rotation relative to its parent at that time. The component order is `x, y, z, qx, qy, qz, qw`. In `skeleton.json`, `parent` identifies the parent joint. `Root` has no parent.

For a matching rig, start at the root. Multiply each parent's world transform by its child's local transform to obtain the child's world transform. Applying the rest pose a second time will rotate the fingers out of place.

| Part | Joints |
| --- | --- |
| Forearm and wrist | `Forearm.R`, `Wrist.R` |
| Thumb | `Thumb1.R`, `Thumb2.R`, `Thumb3.R`, `ThumbTip.R` |
| Index finger | `Index1.R`, `Index2.R`, `Index3.R`, `IndexTip.R` |
| Middle finger | `Middle1.R`, `Middle2.R`, `Middle3.R`, `MiddleTip.R` |
| Ring finger | `Ring1.R`, `Ring2.R`, `Ring3.R`, `RingTip.R` |
| Little finger | `Little1.R`, `Little2.R`, `Little3.R`, `LittleTip.R` |
| Palm helpers | `Palm1.R` through `Palm4.R` |
| Pen center and ends | `Pen.R`, `CapA`, `CapB` |

For a different rig, align the rest poses and joint axes first. Preserve the target character's bone lengths and arm animation, then transfer the changes in wrist and finger rotation from the rest pose. If the target has no fingertip joint, use the end of the third segment.

`Pen.R` is a child of `Wrist.R`. Transfer both position and rotation in wrist space. The gold end points along the pen's local +Y axis and the blue end along −Y. If the target hand is a different size, scale the pen length and the distance it travels relative to the wrist together. Play a grip change slowly and check that the finger pads stay in contact with the barrel.

[Playback and retargeting](guide.md) · [Data license](../ASSET-LICENSE.md) · [Code license](../LICENSE-CODE)
