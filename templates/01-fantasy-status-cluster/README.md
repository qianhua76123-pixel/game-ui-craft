# 工艺样板：奇幻状态簇

用浏览器直接打开 `index.html`。这是可运行的 HTML / SVG / CSS 原型，用来迁移工艺，不是原作复刻。图形为原创示意，不要把外形或像素当作某款游戏的官方资产。

## 打开方式

用 Chrome、Edge、Firefox 或 Safari 打开本目录中的 `index.html` 即可，不需要本地服务器，也不依赖 Tailwind 或其他框架。

## 这个样板在演示什么

- 半开放暗盘 + 尖端槽，天空从空隙透过，**无整簇 scrim**
- 单件徽章不对称破框，并反向压住条的左端
- 静脉肌理用 `feTurbulence` 生成，并被生命填充 Mask 裁切
- 银框与内唇位于填充之上（Frame Over Content）
- 生命、经验长度由程序驱动，没有焊死在图里

底部可以拖动填充，也可以展开叠层查看谁压谁。

## 缓降残血（必须读）

分析帧中生命右缘是硬切，**未见白 / 黄残血尾巴**。样板里的「演示缓降残血」开关默认关闭。若打开，它只是**可选的程序层 / 引擎层演示，本样本未见**，不能写成该结构的既成部分。

## 叠层对照

| 层 | 本样板对应 |
| --- | --- |
| L0 | `.hud` 亮天空背景 |
| L1 | 暗圆盘、近黑尖端槽、圆章底板 |
| L2 | `#veinNoise` 肌理，随生命 Mask 裁切 |
| L3 | 徽章图形、生命 / 经验填充、法印与增益图标 |
| L4 | 银框、箭头收口、红内唇、金环 |
| L5 | 红眼微光、法印外光（`screen`） |
| L6 | 技能点菱形、增益「+」；缓降层仅在开关打开时存在 |

## 迁到引擎时怎么拆

同一套「谁压谁」不变，只换实现手段。

**UGUI（Unity）：** L1 槽和盘用 Image；尖端中段用 9-Slice，端盖单独 Image 且关闭错误拉伸。生命 / 经验用 Image Filled 或 Mask。徽章放在更高的 Canvas 排序上，锚到条的左端并允许越界。静脉是一张纹理，用 Mask 或 Shader 裁在当前填充内。银框是单独 Image，盖在填充上。文字或「+」用 Text，不要进徽章贴图。缓降若采用，用第二条更慢的 Fill，默认关闭。

**UMG（Unreal）：** 用 Overlay 按 L0–L6 叠放。切角或尖端用 Retainer / 自定义 Mask 或字体/矢量框。进度用 ProgressBar 或 Material 的 Scalar Parameter。Additive 光效用偏黑底的 Image，混合模式设为 Additive。不要把当前血量烘焙进 Texture。

**Godot Control：** 根节点用 Control，槽用 `TextureRect` + `StyleBox` 或 `Polygon2D` 做 Mask。`TextureProgressBar` 负责填充。徽章用 `TextureRect`，`z_index` 高于条左端。噪声材质可用 `ShaderMaterial` 代替 `feTurbulence`。缓降用第二条 `TextureProgressBar`，默认 `visible = false`。
