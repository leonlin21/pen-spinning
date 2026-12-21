# 转笔动作库 · Pen Spinning

一套约 14 秒的连招，6 个单招，2 个循环。手指和笔的动作已经对齐，导入就能播放。

**[下载轻量包 · 12.5 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/PenSpinning-GLB.zip)**　[下载完整包 · 160.2 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/PenSpinning.zip)　[按招选特写](#moves)　[看原速连招](docs/combo.md)

[![隔指循环。白色右手在指间转动一支蓝金色的笔，点击查看原速连招。](docs/media/split-loop.webp)](docs/combo.md)

*隔指循环 · ¼ 倍速。看蓝色笔端绕一圈，留意哪根手指先让开。*

## 怎么选

- **给角色加一个待机动作**　下载轻量包。把 `PenSpinning.glb` 导入游戏引擎，选 `PairLoop` 循环播放。想看整套动作，选 `FullCombo`。
- **改指法、换模型或读取动作数据**　下载完整包。里面有 Blender 工程、Godot 场景、分招 GLB、独立模型、骨骼表和逐帧 CSV。轻量包里的 GLB 也在其中。
- **拍手部特写**　从下表单独下载一招。用 Blender 打开，近看指腹和指节随握笔改变的形状。特写包独立提供。

手模是带掌纹和指甲细节的白色右手，连着前臂，腕上有手绳。蓝金转笔长 22 厘米，原点在笔心。想用自己的手或笔，可以单独取用另一件模型。

[在 Blender 和 Godot 里播放](docs/guide.md) · [换成自己的角色](docs/guide.md#rig) · [用程序读取动作](docs/motion.md)

<a name="moves"></a>

## 选一招

下表是 9 个 Blender 特写包。完整包里的 `Clips` 文件夹也按这些名字分招，每个 GLB 都自带手、笔和对应动作。

| 动作 | 动作名 | 原速时长 | 下载特写 |
| --- | --- | ---: | ---: |
| 完整连招 | `FullCombo` | 13.989 秒 | [1.79 GB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-FullCombo.zip) |
| 隔指夹转 | `SplitRoll` | 0.868 秒 | [116.1 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-SplitRoll.zip) |
| 两指夹转 | `PairRoll` | 0.801 秒 | [103.5 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-PairRoll.zip) |
| 小指递笔 | `RingPass` | 1.193 秒 | [140.2 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-RingPass.zip) |
| 绕过食指 | `IndexAround` | 0.984 秒 | [111.5 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-IndexAround.zip) |
| 笔端换握 | `EndGrip` | 1.577 秒 | [327.0 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-EndGrip.zip) |
| 拇指交接 | `Handoff` | 1.026 秒 | [147.8 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-Handoff.zip) |
| 隔指循环 | `SplitLoop` | 0.375 秒 | [71.8 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-SplitLoop.zip) |
| 两指循环 | `PairLoop` | 0.292 秒 | [54.3 MB](https://github.com/leonlin21/pen-spinning/releases/download/v1.0.0/CloseUp-PairLoop.zip) |

特写包请完整解压，把 `Hand.pc2` 和 `.blend` 文件放在一起。每招保留自己的文件夹，避免同名文件互相覆盖。

[全部下载与校验清单](https://github.com/leonlin21/pen-spinning/releases/tag/v1.0.0) · [检查文件是否完整](docs/guide.md#verify)

## 许可与署名

手、笔、材质、骨骼、动画、动作数据和演示采用 [CC BY 4.0](ASSET-LICENSE.md)。可以修改、商用和再分发，包括出售原件或改编版。分享时请注明作者、保留许可信息，并说明改动。

> 《转笔动作库》© 2026 二一的笔记@21makes.com · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

可以把这行写在制作人员名单、项目说明或视频简介里。改了动作时，可补一句「已适配新角色并调整动作速度」。

文档里的示例代码采用 [MIT 许可](LICENSE-CODE)。分发代码副本或实质部分时，请保留版权和许可声明。
