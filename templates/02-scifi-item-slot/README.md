# 工艺样板：科幻道具格

用浏览器直接打开 `index.html`。这是可运行的 HTML / SVG / CSS 原型，用来迁移切角卡、端盖压边和状态改层的工艺。主图是原创侧视剪影，不是某款游戏的武器资产。

## 打开方式

直接打开本目录中的 `index.html` 即可，不需要打包工具，也不要改写成 Tailwind 卡片。

## 这个样板在演示什么

- 切角底板 + 可理解成 9-Slice 的中段 + 不可拉伸的右侧端盖
- 主图内嵌，左右和上下都留安全边
- 电路层用 `mix-blend-mode: screen`，干净态点亮，约束态压暗
- 细色边和端盖压在底板、电路、主图右缘之上
- REQ 居中覆盖主图；比较箭头待在右端保留位
- 三种状态只改底板染色、电路开关、等级数字、类型名和角标，**不换容器骨架**

底部按钮可在干净态、约束态、比较更差之间切换。

## 不要写死的事实

- 青色电路在此只作为干净 / 高亮态材质，**不能铁定为官方品阶色标**
- REQ 金色是否为某版本特有未核实，本样板只演示「约束框盖住主图」
- 微型属性只保留示意词头，不编造完整文案
- 本配方默认没有扫光层

## 叠层对照

| 层 | 本样板对应 |
| --- | --- |
| L0 | `.page` 近黑页底 + 网格 |
| L1 | `.board` 切角底板与左轨 |
| L2 | `.circuits` 电路，可关 |
| L3 | `.gun` 主图、等级、类型行 |
| L4 | `.edge` 细边、`.cap` 端盖 |
| L5 | 空（未见扫光，不补） |
| L6 | `.req-badge`、`.arrow` 保留位 |

## 迁到引擎时怎么拆

**UGUI：** 底板用带切角的 Image 或自定义 Mesh / SDF。中段 9-Slice，右端盖独立 Image，锚在右侧，不要和中段画在同一张里再拉伸。主图是单独 Sprite，留 padding。电路是 Screen 材质的子 Image，按状态改 Alpha。REQ 和箭头是独立控件，文字用 Text。比较更差只改箭头方向和底板 Color，不换 Prefab。

**UMG：** Overlay 中按层放。切角可用 Material Mask。状态用 Color 和 Visibility，不要各做一份卡 Widget。端盖 Size to Content，关闭 Size Stretch。

**Godot Control：** `NinePatchRect` 做中段，`TextureRect` 做端盖和主图。电路 `modulate` 或 `CanvasItemMaterial` 设为 add。REQ 是居中的 `Label` + `Panel`，`z_index` 最高。用一个状态枚举切换节点显隐，不要实例化三种不同外形的卡。
