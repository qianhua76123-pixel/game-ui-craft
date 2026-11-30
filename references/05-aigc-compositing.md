# AIGC 拆层生图与自然合成映射

AIGC 生产模式（Unity / Unreal / Godot 等）必读。原型代码模式在需要拆层 Prompt 或合成顺序时也读本文件。先划边界，再按背景板、中景、UI 容器拆层出图，再按页面合成顺序与组件 5 步叠回。禁止生成「带当前数值和当前状态的一体成品图」当交付。

参数与混合模式均为意图说明，不是引擎实参。看不出的光效和 Grain 不要编进管线。

---

## 1. 资产边界矩阵

在已验收样本上，边界只收紧、不放松。

| 交给 AI 生图或手绘资产 | 严禁一体生成，必须程序叠加 |
| --- | --- |
| 风格化主图标：徽章、武器、技能图形、道具、事件圆章、法印 | 一切文字与数字，含价格、限购、REQ、等级、任务名、键帽字形、「+」、截断省略号 |
| 不可变形的端饰：尖端收口、右端盖、金环、石像、银质花纹、折叠缎带外形（缎带上的字仍归程序） | 动态条、弧、冷却扇形、时间环、进度填充的当前长度 |
| 可平铺或可被 Mask 裁的材质：静脉、血液络纹、PCB、纸纹、织物、极淡水印。没有可分离材质就不出这张图 | 可拉伸但必须有厚度的中段可以由程序或 9-Slice 完成；禁止用一层平涂 CSS 色块冒充价格板、图标井或填充 |
| 纯黑底光效精灵：外光、选中红晕、拖尾、玻璃高光 | 页级或簇级的基础暗底、模糊、scrim（包括「不要自动补」） |
| 统一画风的类型剪影、货币图标、简单箭头（不含底托） | 标准状态：选中 tint、置灰、已拥有换底栏、红点、Keycap 容器、比较箭头底托 |
| 正圆暗盘、有斜面或内凹的图标井、铭牌价格板等可复用底板（无字、无当前状态）。不要默认出一张白底圆角 iOS 图标井 | 交互态滤镜、底板染色、角标开关、布局缩放 |
| 背景板：远景、天空或墙面光线、地面氛围。不含会和 UI 抢位的中景家具主体，也不含货架、纸卡、招牌等 UI 容器 | 一切文字与当前数值（重申，不进背景板） |
| 中景场景：桥、岸、侧边餐桌或沙发等世界道具或空气覆盖。可做成空缺或两侧分开的图层，以避让 UI 安全区 | 把中景烤进背景板，或在安全区内画茶几一类抢位家具 |

补充禁令：

- 不要让模型一次画出带当前血量、当前价格、当前任务名或当前选中态的完整界面。
- 半透明卡面若要透出页底，禁止把页底花纹烤进卡面。
- 正圆金环和圆章按正圆缩放，不要压成椭圆去填布局。
- 状态滤镜、底栏替换、角标开关全部留给引擎。
- 场景与界面套件必须同一套绘制语言：禁止为扁平控件搭配写实照片室内，也禁止把照片底和 CSS 气泡一次性当成成品。
- 排印永远不进生图。字体按 `06-typography.md` 在程序层嵌入。
- 商店要出页级框架或货架，不要只出三张无框圆角卡。角色碎片按道具残件出图，不要出拼图贴纸。
- 环境必须拆成背景板与中景场景两张可合成资产，再叠加独立的 UI 容器。禁止把背景与中景烤成一张整板再把界面硬贴上去。
- 背景板不画会抢位的中景道具；中景可以有空缺或两侧拆开，以让出 UI 安全区。货架、招牌、纸卡、安全条等容器不能烤进背景板。

---

## 2. 拆层出图 Prompt 模板

模板只给结构。把 `[主题]`、`[件名]` 换成项目词，**不要把当前数值、折扣百分比、选中态写进 Prompt**。统一锁：正交或极弱透视、同一主光（样本常见左上约 45°）、同一材质词、同一线粗。

### 2.1 主图标（实心件，中灰底）

```
front-facing game UI icon, [件名与材质词], isolated on solid mid-grey,
upper-left 45-degree studio light, orthographic or very weak perspective,
no typography, no health bar, no price, no card frame, no background scene
```

适用：徽章、武器、宝石、技能图形、圆章。需要自发光的图标可再出一张纯黑底版本，专供 Additive。

### 2.2 不可拉伸端饰 / 环 / 缎带（中灰或透明底，中空）

```
game UI [end cap / circular ring / folded ribbon], beveled, orthographic, isolated,
hollow center, no icon inside, no typography, no stretchable mid-section
```

端盖、金环、石像、银质花纹、尖端收口、折叠缎带外形走这条。缎带中心留空给引擎写字。

### 2.3 可复用底板（无字）

```
flat [circular near-black plate / recessed beveled item well / engraved nameplate],
slight inner bevel or soft edge, no logo, no typography, orthographic, solid mid-grey background,
not a flat white iOS app-icon rounded rectangle
```

中段若只是纯色或浅渐变（黑槽、霜玻璃、黄价格条、胶囊），**不必出图**，由引擎或矢量拉伸。不要为了「有一张九宫格贴图」把复杂角饰和中段画在同一张里再硬拉。

### 2.4 无缝或可 Mask 材质（按需，不是每卡必出）

```
tileable [dark red vein / cyan PCB traces on pure black / faint watermark],
seamless or horizontally extendable, no frame, no typography, no logo
```

电路类可出纯黑底便于 Screen / Additive。看不出可分离材质就跳过本项，禁止为每张卡生成羊皮纸。

### 2.5 纯黑底光效精灵

```
soft additive glow sprite, [color], fading to black, pure black background,
no outline, no icon, no typography, no scene
```

适用：外光、选中红晕（中心可空的环形）、拖尾、微光。引擎里 Additive 或 Screen 去黑，禁止先抠再修白边。

### 2.6 类型剪影与简单箭头

```
set of flat category silhouettes, same stroke weight, same height,
orthographic, transparent background, no button plate, no typography
```

箭头只出图标，不出底托。底托由程序画，才能保证各状态尺寸一致。

### 2.7 背景板（不含抢位中景，无字）

```
[style] establishing environment plate, [far mountains and misty sky / ornate shop wall floor and light shaft / illustrated interior window walls and ambient light],
no mid-ground furniture that would collide with UI, no cabinet, no table in the center, no bridge in the HUD corners,
no typography, no letters, no numbers, no UI frames, no watermarks
```

背景板只承担远景和空间氛围。不要在将要放状态簇、追踪栏、货架或事件卡的安全区里画抢位道具。

### 2.8 中景场景（可空缺或两侧拆开，无字）

```
[style] mid-ground world props, [stone bridge and near river banks / left dining table and right sofa],
isolated on solid mid-grey or with an empty reserved center,
leave clear space for a UI safe zone, no typography, no UI chrome, no watermarks
```

中景可以是一张带空缺的图层，也可以左右拆开。安全区内保持空，让 UI 容器落在空气里，而不是搁在茶几或柜面上。

一致性锁死：同一套组件不要一张俯视一张仰视；金环、货币、键帽底托只做一套再缩放。背景板、中景与 UI 容器必须同一套绘制语言和主光。

---

## 3. 页面合成顺序，然后才是组件 5 步

整页先按这个顺序叠，再对每个 UI 模块走下面的 5 步。不要先出一张烤死的整板场景再把界面硬贴上去。

1. **背景板**：铺满远景、天空或墙面光线、地面氛围。
2. **中景场景**：叠世界道具或空气覆盖，避让已规划的 UI 安全区；可以空缺或两侧拆开。
3. **UI 容器**：货架、招牌、纸卡、连体安全条、状态槽等，全部是独立资产，位置由结构或安全区决定。相关容器必须连体。
4. **程序文字与状态**：标题、价格、名称、血量、选中态、填充长度全部程序叠加，写进容器或锁定字栏。

## 4. 自然美术映射：组件 5 步合成

按这个顺序叠单个模块，不要先把所有层摊开再「看看怎么融合」。

### 第 1 步  确认隔离，scrim 默认关

先问隔离是不是已经由 3D 场景或页级底色完成。战斗 HUD 让场景透过；菜单卡用页底；弹窗不要默认加全屏黑罩。模块 scrim 默认关闭，只有某一行无框字站不住时才开，并且只盖那一行。

### 第 2 步  放下 L1 容器与不可拉伸端饰，中段拉伸

先放槽、盘、切角卡、霜玻璃或气泡。中段用纯色、浅渐变或 9-Slice 拉伸。端盖、环、石像、缎带、尖端收口按原比例放置，禁止拉变形。无框模块这一步可以只有一行羽化 scrim，或什么都不放。

### 第 3 步  放入 L2 / L3 内容，并用 Mask 裁切

材质层（若有）放在主图之下，被容器 Mask 裁切。主图、填充、程序文字放进 L3。填充用独立 Mask，不要把当前长度画进贴图。并排主图保持内嵌。需要破框的单件，在这一步就用 Mask 伸出，不要留到最后用阴影假装出去。

### 第 4 步  Frame Over Content，补接触关系

把框、环、端盖、白底托、胶囊压在内容外沿上。补槽内阴影或图标底边接触投影，参数要轻，不写死像素。破框处必须是真的越界。例外必须写明理由：强制约束居中盖图、促销缎带破外卡、单件英雄压住相邻件、浮动状态出环。

### 第 5 步  可开关的光与状态，必要时才罩染

加 L5 光效和 L6 角标 / tint，默认都可关。图上没有的扫光、光晕、粒子、冷却扇形、进度环一律空着。仅在多张贴图颗粒明显不统一时，加极低透明的统一噪声；条槽纯黑或已有 PCB 线时不要硬加胶片颗粒。统一色温或暗角只在看得见环境反照时才加，不要编一层看不见的环境光。

叠完后的最小嵌合检查：有槽就要有内阴影或框压填充；有图标底托就要有接触关系；有破框就必须真的越界；无框模块则靠羽化 scrim 与描边把字印在空气里。

---

## 5. 两种落地模式如何衔接同一套 5 步

边界、5 步顺序和「谁压谁」两套模式共用。变的是实现手段，不是结构。

### 原型代码模式（Web / HTML / SVG / Canvas）

- 用 SVG 画出异形轮廓、尖端、切角、正圆环、气泡路径，作为 Mask 和压边框，禁止裸写 Tailwind 或标准卡片组件冒充游戏 UI。
- L1–L4 用多层 DOM / SVG，按 z-index 对应 Layer 0–6。
- 材质用 `feTurbulence` 等噪声滤镜，或一张平铺纹理，再以 `mix-blend-mode`（multiply / overlay / screen）叠在填充上；禁止用手写大量 `box-shadow` 假装金属和静脉。
- 发光层用偏黑底的半透明层，以 `screen` 或等效方式叠加，边缘衰减。
- 文字、数值、填充宽度、扇形角度全部是程序或 CSS 变量，不能写死在 SVG 的一张背景图里。
- 对照 `templates/` 里的三个样板迁移工艺，不要死抄题材。

### AIGC 生产模式（Unity / Unreal / Godot）

- 按本节模板拆层出图，导入为 Sprite / Texture，过滤模式与 Mip 按项目规范设置。
- 中段用 9-Slice 或纯色 Image；端饰独立 Rect / Widget，关闭错误的拉伸。
- 填充用 Image Fill、Mask 或 Shader 的 fill amount；冷却扇形用程序扇形，不进图标贴图。
- 光效用纯黑底贴图 + Additive / Screen 材质。
- 文字全部用 Text / UMG Text / Label。状态用 Color、Material tint 和控件显隐，不换一张「状态整图」。
- Shader 负责内唇、内阴影、极弱 Grain（仅当需要）和边光；不要把复杂材质烘焙回一张 UI 大图。

禁止混用偷懒写法：用网页卡片组件冒充引擎 UI，或把整屏 AI 图当成一张 Sprite 交付。

---

## 6. 出图与合成的最短核对

1. 清单里有没有文字、当前值、填充长度或选中态被写进 Prompt？有就删掉重出。
2. 中段和端饰是否画在同一张里准备硬拉？有就拆开。
3. 发光是不是纯黑底？是不是准备先抠再修白边？
4. 模块 scrim 是不是又被当成必选项打开了？有没有做成脏墨斑？
5. 5 步里第 4 步的压边和接触做了没有？破框是不是真越界？条、井、板、印记是不是物体而不是平涂块？
6. L5 / L6 有没有按类型名补造样本或规划里不存在的扇形、扫光、进度环？
7. 场景和界面套件是不是同一套绘制语言？商店有没有页级框架？字体是否按 `06` 在程序层嵌入？
8. 背景板和中景是不是两张可合成资产？安全区内有没有抢位的中景家具？UI 容器有没有被烤进背景板？
9. 文字是不是写进了容器或锁定字栏？安全条是否与纸卡连体，而不是搁在景物上？
