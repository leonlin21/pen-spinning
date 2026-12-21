[Pen Spinning Motion Library](../README.md) / Guide

# Play a clip and fit it to your character

For a quick test, extract the [GLB pack](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/PenSpinning-GLB.zip) and import `PenSpinning.glb`. It contains the models, textures and all nine animations. If your app shows only one clip, open its animation list or choose a single GLB from the `Clips` folder in the [full pack](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/PenSpinning.zip).

## Blender

1. Extract the full pack and open `Blender/PenSpinning.blend`. Move the pointer over the 3D Viewport and press Space. You should see the hand and pen move together through the 14-second combo.
2. Press `Z` and select **Material Preview** to see the palm texture and pen finish. The hand is intentionally white.
3. To play a different clip, select the `Grip` armature. Change an editor to **Dope Sheet**, switch its mode to **Action Editor** and choose an action from the list.
4. Set **Start** to 1 and **End** to the value below. Return to frame 1 and press Space.

| Move | Action ID | End frame |
| --- | --- | ---: |
| Full combo | `FullCombo` | 1678 |
| Split-finger roll | `SplitRoll` | 105 |
| Two-finger roll | `PairRoll` | 97 |
| Pinky pass | `RingPass` | 144 |
| Index wrap | `IndexAround` | 119 |
| Shift to the end | `EndGrip` | 190 |
| Thumb handoff | `Handoff` | 124 |
| Split-finger loop | `SplitLoop` | 46 |
| Two-finger loop | `PairLoop` | 36 |

Both loops end on their starting pose. For frame-by-frame playback, use frames 1–45 for `SplitLoop` or 1–35 for `PairLoop` to avoid holding the same pose twice at the seam.

## Godot

1. Copy `Godot/PenSpinning.scn` from the full pack into your project. Double-click it in the **FileSystem** dock.
2. Select `AnimationPlayer` in the scene tree. In the **Animation** panel, choose `FullCombo` and press Play. Check that the pen moves with the fingers.
3. Instantiate the scene in your own scene. It plays `FullCombo` automatically. For a continuous spin, set `PairLoop` or `SplitLoop` to autoplay instead. Both clips already loop.

To start with a loop and trigger the combo later, attach this GDScript to a node in your scene. In the Inspector, drag the root of the pen spinning instance into the **Spinner** field. Call `play_combo()` to play the full sequence.

```gdscript
extends Node

@export var spinner: Node3D
@onready var player: AnimationPlayer = spinner.get_node("AnimationPlayer")

func _ready() -> void:
    player.play("PairLoop")

func play_combo() -> void:
    player.play("FullCombo")
```

Tested with Blender 5.2.2 LTS and Godot 4.6.1. Use the included `.scn` in Godot to preserve timing. In other engines, start with keyframe reduction disabled and check the fast spins and grip changes.

<a name="rig"></a>

## Retarget the motion

**Start at the wrist.** Align the right wrists in the rest pose. Check the palm direction and the bending axis of each finger joint. Transfer the finger rotations one joint at a time, keeping your character's bone lengths. You can keep the arm animation your character already has.

**Give the pen room to move.** Match its center to `Pen.R`, its gold end to `CapA` and its blue end to `CapB`. Transfer the position and rotation of `Pen.R` relative to `Wrist.R`. If you attach the pen to the index finger, it will follow that finger through the next grip change.

**Check two moves.** Slow down `Handoff` and watch for slipping when the thumb catches the pen. In `EndGrip`, check whether the fingers pass through the barrel. If the hands differ in size, scale the length of the pen and its travel relative to the wrist together.

To replace just the pen, use `Models/Pen.glb`. Its origin is at the center, and the gold end points along local +Y. For the rigged right hand and forearm without the bracelet, use `Models/RightHand.glb`. The [motion data guide](motion.md) lists the joints and transforms.

## Render a close-up

Choose a [close-up pack](../README.md#moves) and extract the whole folder. For example, the thumb handoff includes `Handoff.blend` and `Hand.pc2`. Open the Blender file. It reads the cache to reproduce the shape of the hand at each frame. Move the two files together.

If the fingers freeze or deform unexpectedly, make sure `Hand.pc2` is beside the Blender file and comes from the same pack. Use the rigged version in the full pack to edit joints or change characters.

<a name="verify"></a>

## Verify a download

Save [SHA256SUMS.txt](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/SHA256SUMS.txt) alongside the ZIP file. Open a terminal in that folder. These commands check the full pack. Substitute the exact filename of your download for `PenSpinning.zip`.

**macOS or Linux**

```sh
shasum -a 256 PenSpinning.zip
```

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 .\PenSpinning.zip
```

Compare the 64 characters in the result to the value next to that filename in the checksum list. Uppercase and lowercase letters are equivalent. If any character differs, download the ZIP again.

[All downloads](https://github.com/leonlin21/pen-spinning/releases/tag/v1.0.1) · [Asset credit](../ASSET-LICENSE.md) · [Code license](../LICENSE-CODE)
