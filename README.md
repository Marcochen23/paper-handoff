简体中文 | [English](README.en.md)

# Paper Handoff · 科研论文交接与上手

`paper-handoff` 是面向科研论文、学位论文和期刊返修的跨客户端 Agent 技能。它让新对话找回作者确认的研究目标与决定，核对 Word、LaTeX 或 Markdown 主稿，并从明确的下一步接手。

## 2.0 怎样保存研究上下文

- **Master Context** 保留作者确认的研究问题、竞争性理论、假设与研究边界。作者明确确认新的研究方向后，记录理由并更新版本。
- **决策历史** 保留有效、否决及被替代的方案。交接页引用与当前任务相关的编号，接手时按需查看。
- **交接页** 记录可编辑主稿、证据位置、首步材料是否齐备及谁核验过。返修仍可跟踪审稿意见、正文、图表和回复信。
- **接手** 先读取项目入口和受保护的研究目标，再按当前任务读取相关材料。可单独保存决定或检查工作是否偏离研究目标。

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

下面示例适用于自然语言交互。客户端支持项目规则自动加载时，可由已配置的入口定位资料。

| 场景 | 示例提示词 |
| --- | --- |
| 旧对话准备收尾 | 请帮我保存这篇论文的改稿进度并做交接，抢救刚才定下的句式和决定，给我一段可直接贴到新对话的开场白。 |
| 新对话接手（可直接用自然语言） | 接手这篇论文。先读项目规则和交接页，核对主稿是否有会话外新改动，给我一份接手对齐简报再动手。 |
| 已有项目首次建档 | 为这篇论文建立项目规则钩子和交接导航页，标出权威主稿、脚本生成图表、原始数据、回复信与待确认项。 |
| 轻量保存 | 记下我刚确认的分析口径和理由，并更新受影响的当前进度。 |
| 目标漂移检查 | 对照 Master Context 核对这段讨论的机制解释，给出证据出处及需要确认的差异。 |
| 确实需要整理文件夹 | 整理这篇论文的项目文件夹，先列出拟移动清单给我确认，归位并修复引用后再更新交接页。 |

已有项目在下次主动保存或建档时逐步迁移，复用现有规则页和交接页。首次接手可以先只读 1.x 材料。没有共享可写目录时，把关键研究定义、当前任务和需补传材料整理成一条消息。

## 仓库文件

- [`SKILL.md`](SKILL.md) — 技能入口、按需读取与交接流程。
- [`agents/openai.yaml`](agents/openai.yaml) — Codex 专用界面显示信息与默认提示词配置。
- [`assets/paper-handoff.template.md`](assets/paper-handoff.template.md) — `AGENTS.md`/`CLAUDE.md` 启动钩子、科研交接页标准骨架与开场白模板。
- [研究定义模板](assets/master-context.template.md)与[决策历史模板](assets/decisions.template.md)。
- [治理与迁移](references/context-governance.md)与[目标漂移检查](references/goal-drift-check.md)。
- [验收用例](tests/acceptance.md) — 旧项目迁移、无历史接手和 20 轮交接的验证方法。
- [`references/folder-tidy.md`](references/folder-tidy.md) — 按需加载的目录整理、保留原位红线与双向修链规范。
- [`README.en.md`](README.en.md) — English documentation.
- [`LICENSE`](LICENSE) — MIT 开源协议。
