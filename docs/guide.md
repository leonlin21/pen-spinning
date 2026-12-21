[转笔动作库](../README.md) / 使用指南

# 把转笔放进自己的作品

第一次试动作，可以先下 [轻量包](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/PenSpinning-GLB.zip)，解压后导入 `PenSpinning.glb`。这个文件带齐了模型、贴图和 9 段动画。如果软件只显示第一段，打开它的动画列表，或从 [完整包](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/PenSpinning.zip) 的 `Clips` 里挑一个单招。

## 在 Blender 里播放

1. 解压完整包，打开 `Blender/PenSpinning.blend`。把鼠标移到三维视图上，按空格。手和笔会一起完成约 14 秒的连招。
2. 想看掌纹和笔身的材质，按 `Z` 选择「材质预览」。白色是手模本身的颜色。
3. 想单独看一招，选中骨架 `Grip`，把一个编辑区域切到「摄影表」，再切到「动作编辑器」。在动作列表里选一个名字。
4. 时间轴从第 1 帧开始，按下表设置结束帧。把播放头移到开头再播放。

| 动作 | 动作名 | 结束帧 |
| --- | --- | ---: |
| 完整连招 | `FullCombo` | 1678 |
| 隔指夹转 | `SplitRoll` | 105 |
| 两指夹转 | `PairRoll` | 97 |
| 小指递笔 | `RingPass` | 144 |
| 绕过食指 | `IndexAround` | 119 |
| 笔端换握 | `EndGrip` | 190 |
| 拇指交接 | `Handoff` | 124 |
| 隔指循环 | `SplitLoop` | 46 |
| 两指循环 | `PairLoop` | 36 |

两个循环的末帧和首帧相同。逐帧反复播放时，`SplitLoop` 用第 1 到 45 帧，`PairLoop` 用第 1 到 35 帧。这样接缝处不会把同一个姿势播两次。

## 在 Godot 里播放

1. 把完整包里的 `Godot/PenSpinning.scn` 复制到自己的项目目录。在「文件系统」面板中双击它。
2. 在场景树里选择 `AnimationPlayer`，在动画面板选 `FullCombo`，点播放，检查手指和笔是否一起移动。
3. 把这个场景实例放进自己的场景。默认自动播放完整连招。要一直转笔，改选 `PairLoop` 或 `SplitLoop` 作为自动播放的动画。两招已经设好循环。

想让角色一进入场景就循环转笔，可以把下面的 GDScript 挂在自己的节点上。在检查器中，把转笔场景的实例根节点拖进 `Spinner`。需要整套动作时调用 `play_combo()`。

```gdscript
extends Node

@export var spinner: Node3D
@onready var player: AnimationPlayer = spinner.get_node("AnimationPlayer")

func _ready() -> void:
    player.play("PairLoop")

func play_combo() -> void:
    player.play("FullCombo")
```

工程在 Blender 5.2.2 LTS 和 Godot 4.6.1 中验证过。Godot 优先用随包的 `.scn`。其他引擎导入 GLB 时，先保留原有关键帧，再检查快速旋转和换握处的细节。

<a name="rig"></a>

## 让已有角色转笔

**先对齐右腕。** 想保留角色原来的手臂动作，可以把转笔的手腕对到角色右腕，先检查手掌方向和手指弯曲方向，再逐节转移手指的旋转。手指长短不同，保留角色自己的骨长。

**让笔独立运动。** 笔心对齐 `Pen.R`，金端朝 `CapA`，蓝端朝 `CapB`。让它保留相对手腕的平移和旋转。若把笔固定在食指上，换握时它会跟着食指走。

**用两招检查。** 慢放 `Handoff`，看拇指接住时笔有没有滑开。再看 `EndGrip`，确认换到笔端时手指没有穿过笔杆。手掌大小差得多时，笔长和笔心相对手腕的移动距离也要一起调。

如果只换笔，`Models/Pen.glb` 的原点在笔心，金端沿局部正 Y 轴。只取手模时用 `Models/RightHand.glb`，这份模型带前臂和绑定，不带手绳。需要自己写程序时，见[骨骼与动作数据](motion.md)。

## 近看手指

从[动作表](../README.md#moves)选一个特写包，整包解压。比如下载「拇指交接」，会看到 `Handoff.blend` 和 `Hand.pc2`。直接打开前者，后者负责还原每一帧的手部形状。移动文件时两个一起带走。

如果手指不动或形状不对，先核对旁边的 `Hand.pc2` 是否来自同一包。要编辑骨骼或换角色，请使用完整包中的骨骼版。

<a name="verify"></a>

## 检查下载是否完整

把 [SHA256SUMS.txt](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/SHA256SUMS.txt) 和下载的 ZIP 放进同一文件夹，在该文件夹中打开终端。下面以完整包为例，下载其他包时替换文件名即可。

macOS 或 Linux

```sh
shasum -a 256 PenSpinning.zip
```

Windows PowerShell

```powershell
Get-FileHash -Algorithm SHA256 .\PenSpinning.zip
```

把结果和清单中同名文件对应的 64 位校验值对照，大小写不影响结果。只要有一位不同，就重新下载这个包。

[全部下载](https://github.com/leonlin21/pen-spinning/releases/tag/v1.0.0) · [素材署名](../ASSET-LICENSE.md) · [示例代码许可](../LICENSE-CODE)
