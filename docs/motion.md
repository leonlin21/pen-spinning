[转笔动作库](../README.md) / 动作数据

# 读取手指和笔的动作

下载[完整包](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/PenSpinning.zip)，解压后打开 `Motion`。`skeleton.json` 列出骨骼名称、父子关系、静止姿势和 9 个动作的索引。每招有一张 CSV，第一行是列名，之后每行对应一个时刻。

想画笔尖轨迹、检查指尖距离或给 AI 读取动作，用世界坐标。想让自己的骨架动起来，用每个节点相对父节点的位置和旋转。

## 先核对一支笔

用 Python 3.8 或更新版本，在解压出的 `PenSpinning` 目录运行下面的代码。只用标准库。它会读取「隔指循环」，检查笔的两端是否相距 22 厘米，笔心是否正好在中间。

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

应当看到 `57 0.375`，即 57 个采样时刻，时长约 0.375 秒。把 `SplitLoop.csv` 换成 `FullCombo.csv`，会看到 `2406 13.989`。

## 每一行的 287 列

| 列号 | 内容 | 例子 |
| --- | --- | --- |
| 1 | 从零起算的时间，单位为秒 | `time_s` |
| 2 到 64 | 手腕和五指共 21 个点的世界位置 | `IndexTip.R.world.x` |
| 65 到 73 | 笔心、金端、蓝端的世界位置 | `CapA.world.y` |
| 74 到 77 | 笔的世界旋转 | `Pen.R.world.qw` |
| 78 到 287 | 30 个节点各自相对父节点的 3 个位置分量和 4 个旋转分量 | `Index2.R.local.qx` |

- **单位与方向**　位置用米，采用 glTF 右手坐标系，Y 轴向上。转到 Blender，位置从 `(x, y, z)` 变为 `(x, -z, y)`。
- **播放速度**　采样间隔会变化。按 `time_s` 读取时间，以相邻两行插值。位置用线性插值，旋转用四元数最短路径球面插值。四元数的顺序是 `qx, qy, qz, qw`。
- **循环**　`SplitLoop` 和 `PairLoop` 的起止姿势一致。用播放时间对 `duration_s` 取余，避免接缝处多等一帧。

## 换到另一套骨骼

`joints` 中每个节点的 `parent` 指向上一级。`Root` 没有父节点。这里的 `local` 已经包含当前时刻的完整局部变换。如果骨架相同，从根开始，用父节点的世界变换乘上子节点的局部变换即可。重复叠加静止姿势会把手指转偏。

| 部位 | 节点 |
| --- | --- |
| 前臂和手腕 | `Forearm.R`、`Wrist.R` |
| 拇指 | `Thumb1.R`、`Thumb2.R`、`Thumb3.R`、`ThumbTip.R` |
| 食指 | `Index1.R`、`Index2.R`、`Index3.R`、`IndexTip.R` |
| 中指 | `Middle1.R`、`Middle2.R`、`Middle3.R`、`MiddleTip.R` |
| 无名指 | `Ring1.R`、`Ring2.R`、`Ring3.R`、`RingTip.R` |
| 小指 | `Little1.R`、`Little2.R`、`Little3.R`、`LittleTip.R` |
| 掌部辅助骨 | `Palm1.R` 到 `Palm4.R` |
| 笔和两端 | `Pen.R`、`CapA`、`CapB` |

换成骨长不同的角色时，先对齐静止姿势和各节转轴，保留角色自己的骨长。把手腕和指节相对于静止姿势的旋转变化转给目标骨骼。没有指尖骨时，用第三节的末端作指尖。

`Pen.R` 挂在 `Wrist.R` 下。把笔心的位置和旋转一起转给自己的笔，金端沿笔的局部正 Y 轴，蓝端沿负 Y 轴。最后慢放一次换握，检查指腹与笔杆是否还贴合。

[回到使用指南](guide.md) · [动作数据许可](../ASSET-LICENSE.md) · [示例代码许可](../LICENSE-CODE)
