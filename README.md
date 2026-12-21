# Pen Spinning Motion Library

A rigged right hand spins a pen through a 14-second combo. Play the whole sequence, pick one of six moves or use either loop as an idle animation.

**[Get the GLB · 12.5 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/PenSpinning-GLB.zip)** · [Full pack · 160.2 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/PenSpinning.zip) · [Choose a close-up](#moves) · [Slow-motion detail](docs/combo.md)

[![FullCombo at normal speed. A white right hand spins a blue and gold pen through the full 14-second sequence.](docs/media/full-combo.webp)](docs/media/full-combo.webp)

*`FullCombo` at normal speed. Follow the blue tip as the pen passes from finger to finger.*

## Which pack should I use?

- **Add a spin to a game.** Import `PenSpinning.glb` from the GLB pack. Play `FullCombo` for the whole sequence or loop `PairLoop` for a continuous spin.
- **Edit the motion or use your own character.** The full pack includes the GLB, a Blender file, a Godot scene, individual clips, separate hand and pen models, a skeleton map and CSV motion data.
- **Render a close-up.** Download a separate Blender pack from the table below. It captures subtle changes in the shape of the fingertips as they press against the pen.

The white right hand has textured palm lines and detailed nails. The rig includes the forearm and a bracelet. The blue and gold pen is 22 cm long, with its origin at the center. You can use either model on its own.

[Play in Blender or Godot](docs/guide.md) · [Use your own character](docs/guide.md#rig) · [Read the motion data](docs/motion.md)

<a name="moves"></a>

## Choose a clip

Each download below contains one Blender close-up. For a rigged GLB of the same move, open the `Clips` folder in the full pack. Each file includes both the hand and the pen.

| Move | Action ID | Length | Close-up |
| --- | --- | ---: | ---: |
| Full combo | `FullCombo` | 13.989 s | [1.79 GB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-FullCombo.zip) |
| Split-finger roll | `SplitRoll` | 0.868 s | [116.1 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-SplitRoll.zip) |
| Two-finger roll | `PairRoll` | 0.801 s | [103.5 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-PairRoll.zip) |
| Pinky pass | `RingPass` | 1.193 s | [140.2 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-RingPass.zip) |
| Index wrap | `IndexAround` | 0.984 s | [111.5 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-IndexAround.zip) |
| Shift to the end | `EndGrip` | 1.577 s | [327.0 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-EndGrip.zip) |
| Thumb handoff | `Handoff` | 1.026 s | [147.8 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-Handoff.zip) |
| Split-finger loop | `SplitLoop` | 0.375 s | [71.8 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-SplitLoop.zip) |
| Two-finger loop | `PairLoop` | 0.292 s | [54.3 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.1/CloseUp-PairLoop.zip) |

Extract each close-up into its own folder. Keep `Hand.pc2` next to its matching `.blend` file. Every clip has a different cache with the same filename.

[All downloads and checksums](https://github.com/leonlin21/pen-spinning/releases/tag/v1.0.1) · [Verify a download](docs/guide.md#verify)

## Credit and licenses

The models, textures, rigs, animations, motion data and previews use [CC BY 4.0](ASSET-LICENSE.md). You may edit, use commercially and redistribute the assets, including selling original or modified copies. When sharing, credit the creator, keep the license notices and describe your changes.

> Pen Spinning Motion Library © 2026 二一的笔记@21makes.com · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

You can add the line above to your game credits, project notes or video description. For example, if you changed the motion, add “Retargeted to a new character and adjusted the timing.”

The code examples use the [MIT License](LICENSE-CODE). Keep the copyright and license notices when distributing copies or substantial portions of the code.
