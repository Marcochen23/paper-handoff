简体中文 | [English](README.en.md)

# Paper Handoff · 科研论文交接与上手

`paper-handoff` 是一个面向中英文科研论文、学位论文和期刊返修（R&R）的跨客户端 AI Agent Skill，支持 **Word（`.docx`）、LaTeX 与 Markdown** 论文项目。它把作者已定决策、权威主稿、锁死数字、审稿返修同步状态与下一步写进结构化交接页，让新对话不丢上下文、不改错文件、直接从准确版本接着写。

## 为什么不只让 AI 总结一次

- **建档后免贴开场白**：会在项目 `AGENTS.md` / `CLAUDE.md` 顶部写入启动必读钩子，后续新开对话直接说“改 Discussion 第二段”，Agent 也会自动先读交接页。
- **防外部改稿被覆盖**：新对话动手前先比对主稿与交接页的修改时间（`mtime` / `git status`），并核查 `.docx` 未接受修订/批注气泡与多文件 `.tex` 入口链路，检出私下或合作者改稿先停下来确认。
- **防主稿认错与手改生成物**：不凭文件名里的 `final` 或修改时间定主稿；明确区分 `可改源稿`、`只读校样/批注本`、`脚本生成[勿手改]`（附上游脚本）与 `权威数据/文献库`。
- **防口径漂移与交接页膨胀**：锁死核心样本量、效应量、术语译名与已敲定原句；返修期支持 `审稿意见编号 ↔ 正文 ↔ 图表/SI ↔ 回复信` 四方联动追踪；每次交接就地覆写现态（单篇控制在 180 行内），禁止往后追加流水账。

## 安装

### 通用一键安装（推荐，支持 Codex / Claude Code / Cursor / Antigravity 等）

```bash
npx skills add Marcochen23/paper-handoff
```

### Codex 手动安装

**Windows PowerShell**

```powershell
git clone https://github.com/Marcochen23/paper-handoff.git (Join-Path $env:USERPROFILE '.codex/skills/paper-handoff')
```

**macOS / Linux**

```bash
git clone https://github.com/Marcochen23/paper-handoff.git ~/.codex/skills/paper-handoff
```

安装后，在论文项目对话中可通过 `$paper-handoff` 显式调用（也可直接用自然语言触发）。

### Claude Code 手动安装

```bash
git clone https://github.com/Marcochen23/paper-handoff.git ~/.claude/skills/paper-handoff
```

安装后，可通过 `/paper-handoff` 或自然语言触发。

### 其他支持 `SKILL.md` 的客户端

可将仓库克隆至 `~/.agents/skills/paper-handoff` 或对应客户端的技能目录；手动拷贝更新时，请保留 `agents/`、`assets/`、`references/` 与 `SKILL.md` 的相对位置不变。

## 怎么用

下面示例可直接发送给你的 Agent（Codex 可前置 `$paper-handoff`，Claude Code 可前置 `/paper-handoff`；规则页已写好启动钩子时，新对话直接用自然语言即可）：

| 场景 | 示例提示词 |
| --- | --- |
| 旧对话准备收尾 | 请帮我保存这篇论文的改稿进度并做交接，抢救刚才定下的句式和决定，给我一段可直接贴到新对话的开场白。 |
| 新对话接手（可直接用自然语言） | 接手这篇论文。先读项目规则和交接页，核对主稿是否有会话外新改动，给我一份接手对齐简报再动手。 |
| 已有项目首次建档 | 为这篇论文建立项目规则钩子和交接导航页，标出权威主稿、脚本生成图表、原始数据、回复信与待确认项。 |
| 确实需要整理文件夹 | 整理这篇论文的项目文件夹，先列出拟移动清单给我确认，归位并修复引用后再更新交接页。 |

默认优先复用项目既有的规则页、进展页与目录；缺少交接入口时新建 `docs/paper-handoff.md`。默认仅通过文档路径导航维护文件位置，不会擅自移动论文、数据或云同步文件；没有共享可写目录时，会把完整上下文与需补传附件清单整理为一段可复制消息。

## 仓库文件

- [`SKILL.md`](SKILL.md) — 技能主流程：双向交接、外部改稿核验、冷读自检与模式分流。
- [`agents/openai.yaml`](agents/openai.yaml) — Codex 专用界面显示信息与默认提示词配置。
- [`assets/paper-handoff.template.md`](assets/paper-handoff.template.md) — `AGENTS.md`/`CLAUDE.md` 启动钩子、科研交接页标准骨架与开场白模板。
- [`references/folder-tidy.md`](references/folder-tidy.md) — 按需加载的目录整理、保留原位红线与双向修链规范。
- [`README.en.md`](README.en.md) — English documentation.
- [`LICENSE`](LICENSE) — MIT 开源协议。
