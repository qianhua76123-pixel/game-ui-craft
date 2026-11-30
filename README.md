# game-ui-craft

给会读本地文件的 AI 用的 Agent Skill。用来做有商业游戏质感的界面：HUD、道具槽、技能栏、商店卡、弹窗、任务追踪。可以落到 Unity、Unreal、Godot，也可以先做 HTML / Canvas / SVG 原型。

目标是去掉网页感、后台面板感和廉价页游感。结构对，但第一眼仍像网页或学生作业，视为未完成。先读 `SKILL.md`，走完五步门禁再动手；交付前用 `checklists/visual-critique.md` 自审。配方在 `references/`，不要跳过锚点直接写界面。

本仓库与任何商业游戏没有隶属关系。`templates/` 和 `previews/` 是原创教学材料，不是官方素材，也不要当成某一款游戏的复刻。

## 安装

克隆后，把**包含 `SKILL.md` 的这一份目录**复制到宿主的技能目录。本仓库根目录就是技能本体。

- Cursor：项目 `.cursor/skills/game-ui-craft/`，或 `.agents/skills/game-ui-craft/`
- Claude Code：项目 `.claude/skills/game-ui-craft/`
- Codex：项目 `.agents/skills/game-ui-craft/`。若宿主仍读取 `~/.codex/skills/`，按该宿主自己的设置放置

```sh
git clone https://github.com/qianhua76123-pixel/game-ui-craft.git
mkdir -p .cursor/skills
cp -R game-ui-craft .cursor/skills/game-ui-craft
```

复制后的目录里应直接能看到 `SKILL.md`。发现和调用规则由宿主决定。普通网页聊天不会因此获得本地文件或命令能力。

安装位置说明（不是宣称每个宿主版本都做过联调）：[Cursor Skills](https://cursor.com/docs/skills)、[Claude Code Skills](https://code.claude.com/docs/en/skills)、[Codex skills](https://learn.chatgpt.com/docs/build-skills)。

## 目录

| 路径 | 内容 |
| --- | --- |
| `SKILL.md` | 技能入口：五步流程、落地模式、硬性禁令 |
| `references/` | `01`–`07`：反网页感、风格桶、叠层、微观美学、AIGC 合成、排印、构图 |
| `checklists/visual-critique.md` | 交付前逐项是 / 否 |
| `fonts/` | 界面用字的 OFL 子集，说明见 `fonts/FONTS.md` |
| `templates/` | 三套可在浏览器打开的教学原型 |
| `previews/` | 与三套模板对应的预览图 |
| `CHANGELOG.md` | 技能正文的变更说明 |

三套模板：

- `templates/01-fantasy-status-cluster`
- `templates/02-scifi-item-slot`
- `templates/03-touch-skill-cluster`

用浏览器直接打开各自的 `index.html`。它们演示工艺，不依赖 Tailwind 或其他框架。

## 字体与许可证

`fonts/*.woff2` 是按界面用字子集化后的嵌入文件，许可证为 **SIL Open Font License（OFL）**。上游仓库与分发页写在 `fonts/FONTS.md`，上游许可证继续有效。本仓库不把这些字体改授为 MIT。

`LICENSE` 是标准 MIT，覆盖技能文档、检查清单和教学模板（`SKILL.md`、`CHANGELOG.md`、`references/`、`checklists/`、`templates/` 以及本 README）。它不覆盖 `fonts/`。字体上游指向见 `THIRD_PARTY_NOTICES.md`。

## 使用时注意

- 未在信源里核实的混合模式、透明度、描边宽度，只能写参考意图，不要写成引擎实参。
- 比例按样本关系迁移，不要死抄像素。
- 字体按 `references/06-typography.md` 本地嵌入。系统字体栈或 Noto 不能单独撑起风格化界面；Noto 只可作缺字衬底。
- 模板里标明「样本未见」的效果默认关闭，不能写成该结构的既成部分。
