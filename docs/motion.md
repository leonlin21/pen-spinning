[Pen Spinning Motion Library](../README.md) / Motion data

# Motion data

The `Motion` folder in the [full pack](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/PenSpinning.zip) contains `skeleton.json` and nine CSV files with a total of 3,720 timestamped poses.

`skeleton.json` lists 30 joints, their parent relationships and rest transforms, 24 world-space points and nine animation records.

| File | Samples | Duration |
| --- | ---: | ---: |
| `FullCombo.csv` | 2,406 | 13.989 s |
| `SplitRoll.csv` | 125 | 0.868 s |
| `PairRoll.csv` | 119 | 0.801 s |
| `RingPass.csv` | 173 | 1.193 s |
| `IndexAround.csv` | 138 | 0.984 s |
| `EndGrip.csv` | 470 | 1.577 s |
| `Handoff.csv` | 186 | 1.026 s |
| `SplitLoop.csv` | 57 | 0.375 s |
| `PairLoop.csv` | 46 | 0.292 s |

## CSV columns

| Columns | Contents |
| --- | --- |
| 1 | Time in seconds |
| 2–64 | World positions of the wrist and 20 finger points |
| 65–73 | World positions of the pen center and both ends |
| 74–77 | World rotation of the pen |
| 78–287 | Local positions and rotations of 30 joints |

Positions are in meters. The coordinate system is right-handed with Y up. Quaternion components are ordered `x, y, z, w`.

[File list](guide.md) · [All animations](../README.md#moves) · [Asset license](../ASSET-LICENSE.md)
