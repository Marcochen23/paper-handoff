[简体中文](README.md) | English

# Paper Handoff

`paper-handoff` is a cross-client agent skill for academic manuscripts, theses, and journal revisions. It helps a fresh chat recover the author's research intent and decisions, verify the working draft, and continue the agreed next action in Word, LaTeX, or Markdown projects.

## How 2.0 preserves research context

- **Master Context** holds the author-confirmed research question, competing explanations, hypotheses, and scope. Explicitly approved changes carry a version and a rationale.
- **Decision history** retains current, rejected, and superseded options. Handoffs link to the entries relevant to the next task.
- **The handoff page** records the editable draft, evidence locations, readiness for the next action, and who checked it. Revision tracking still links review comments to the manuscript, figures, and response letter.
- **Onboarding** starts with project entry points and the protected research intent, then opens the material needed for the task. You can also save an individual decision or ask for a goal drift check.

## Installation

### Universal Install (Recommended — Codex, Claude Code, Cursor, Antigravity, etc.)

```bash
npx skills add Marcochen23/paper-handoff
```

### Codex (Manual)

**Windows PowerShell**

```powershell
git clone https://github.com/Marcochen23/paper-handoff.git (Join-Path $env:USERPROFILE '.codex/skills/paper-handoff')
```

**macOS / Linux**

```bash
git clone https://github.com/Marcochen23/paper-handoff.git ~/.codex/skills/paper-handoff
```

Invoke in Codex with `$paper-handoff` (or via natural language).

### Claude Code (Manual)

```bash
git clone https://github.com/Marcochen23/paper-handoff.git ~/.claude/skills/paper-handoff
```

Invoke in Claude Code with `/paper-handoff` (or via natural language).

### Other `SKILL.md`-Compatible Clients

Clone into `~/.agents/skills/paper-handoff` or your client's skills folder. If updating manually, keep `agents/`, `assets/`, `references/`, and `SKILL.md` in their relative positions.

## Usage

Send these natural-language prompts to your agent. Clients that load project rules can follow the startup links when configured.

| Scenario | Example Prompt |
| --- | --- |
| Wrap up a long chat (Outbound) | Save this manuscript's progress and prepare a handoff. Capture the wording and decisions we just agreed on in chat, and give me a copyable opening prompt for a fresh session. |
| Start a fresh chat (Inbound) | Onboard to this paper project. Read the rules file and handoff doc, check for any external edits to the manuscript, and give me an alignment brief before making changes. |
| Initialize an existing paper (Bootstrap) | Set up `AGENTS.md` startup hooks and a paper handoff navigation page for this manuscript, distinguishing editable sources, generated tables, data, response letters, and open questions. |
| Save a decision | Record the analysis choice and rationale I just confirmed, and update the affected progress. |
| Check for goal drift | Compare this Discussion claim with Master Context and the cited evidence. Tell me what needs author review. |
| Tidy messy paper folders (Opt-in) | Tidy this paper's folders: propose a move plan for my approval first, then move confirmed files, fix broken references, and update the handoff doc. |

Existing projects migrate on the next requested save or setup, using their current rules and handoff pages. A read-only onboarding session can use the existing 1.x files. Without a shared writable directory, the skill gives you a copyable message with the research definition, current task, and attachments to provide.

## Repository Files

- [`SKILL.md`](SKILL.md) — Skill entry point, task-based reading order, and handoff workflows.
- [`agents/openai.yaml`](agents/openai.yaml) — Codex display metadata and default prompt configuration.
- [`assets/paper-handoff.template.md`](assets/paper-handoff.template.md) — `AGENTS.md`/`CLAUDE.md` startup hook snippet, paper handoff skeleton, and opening prompt templates.
- [Master Context template](assets/master-context.template.md) and [decision history template](assets/decisions.template.md).
- [Governance and migration](references/context-governance.md) and [goal drift check](references/goal-drift-check.md).
- [Acceptance tests](tests/acceptance.md) — legacy migration, fresh-session onboarding, and 20-round handoff checks.
- [`references/folder-tidy.md`](references/folder-tidy.md) — On-demand rules for safe folder reorganization, keep-in-place red lines, and bidirectional link repair.
- [`README.md`](README.md) — 简体中文说明文档。
- [`LICENSE`](LICENSE) — MIT License.
