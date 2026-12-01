# Paper Handoff · 科研论文交接与上手

`paper-handoff` 是一个面向科研论文、学位论文和期刊返修的 AI Agent 技能。它把作者决定、权威稿件、证据、待确认事项和下一步写进项目交接页，让新对话可以从正确的版本接着做。支持 Word、LaTeX 和 Markdown 论文项目。

## 安装

### Codex

运行下面与你的系统对应的命令。安装后，在论文项目对话中输入 `$paper-handoff`。

**Windows PowerShell**

```powershell
git clone https://github.com/Marcochen23/paper-handoff.git (Join-Path $env:USERPROFILE '.codex/skills/paper-handoff')
```

**macOS / Linux**

```bash
git clone https://github.com/Marcochen23/paper-handoff.git ~/.codex/skills/paper-handoff
```

如果已经手动安装过同名技能，可下载整个仓库，将其中的技能文件更新到原来的 `paper-handoff` 目录。保留 `agents/`、`assets/`、`references/` 与 `SKILL.md` 的相对位置。

### 其他 Agent 客户端

如果你的客户端支持 `SKILL.md` 技能，请按客户端的说明导入整个仓库目录，并用该客户端支持的方式调用 `paper-handoff`。

## 怎么用

下面是可以发给你的 Agent 的示例。`$paper-handoff` 是 Codex 的调用写法，其他客户端请使用对应的调用方式。

| 场景 | 示例提示词 |
| --- | --- |
| 旧对话准备收尾 | 用 `$paper-handoff` 保存这篇论文的进度并交接，给我一段可以直接贴到新对话的开场白。 |
| 新对话接手 | 用 `$paper-handoff` 接手这篇论文。先读项目规则和交接页，核对当前主稿与作者的新改动，再告诉我下一步。 |
| 已有项目首次建档 | 用 `$paper-handoff` 为这篇论文建立项目规则和交接页，标出主稿、图表、数据、回复信以及待确认的事项。 |
| 确实需要整理文件夹 | 用 `$paper-handoff` 整理这篇论文的项目文件夹，把归属明确的散文件归位，修复引用后再更新交接。 |

默认复用项目已有的规则、进展页和目录，缺少交接入口时可建立 `docs/paper-handoff.md`。文件位置默认通过文档导航维护，明确要求整理目录时才移动文件。新对话会先核对主稿、批注或修订，以及第一步需要的附件；发现版本冲突时先请作者确认。

期刊返修项目可以通过**审稿意见编号 → 正文位置 → 图表或补充材料 → 回复信**追踪同一项修改。在没有共享目录时，技能可以把交接内容和需要重传的附件清单放进一条可复制消息。

## 仓库文件

- [`SKILL.md`](SKILL.md) — 技能入口与执行流程。
- [`agents/openai.yaml`](agents/openai.yaml) — Codex 专用的显示信息和默认提示词配置。
- [`assets/paper-handoff.template.md`](assets/paper-handoff.template.md) — 交接记录、项目启动必读提示和开场白模板。
- [`references/folder-tidy.md`](references/folder-tidy.md) — 目录整理与引用核对规范。
