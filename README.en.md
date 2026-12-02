[简体中文](README.md) | English

# Paper Handoff

`paper-handoff` is a cross-agent Agent Skill for bidirectional handoff and fast onboarding on academic manuscripts, theses, and journal revisions (R&R) across **LaTeX, Word (`.docx`), and Markdown** projects (supporting both English and Chinese papers). It keeps canonical drafts, author decisions, locked numbers, review-response sync, and clear next actions structured on disk so every fresh AI session picks up cleanly without losing context or editing the wrong file.

## Why Not Just Ask AI to Summarize?

- **Zero-prompt onboarding once initialized**: Writes a lightweight startup hook into `AGENTS.md` / `CLAUDE.md` so fresh chats automatically read the handoff sheet first—even when you just say "revise paragraph 2 of the Discussion."
- **Guards against out-of-band edits**: Before editing, inbound sessions compare manuscript/script timestamps (`mtime` / `git status`) against the handoff timestamp, and inspect `.docx` Track Changes/Comments and multi-file `.tex` `\input`/`\include` trees.
- **Protects canonical drafts and generated outputs**: Never trusts `final` in filenames or modification times alone; explicitly separates `editable source`, `read-only proof/annotated copy`, `script-generated [do not hand-edit]` outputs, and `authoritative data/bib`.
- **Prevents spec drift & handoff bloat**: Locks core sample sizes, effect estimates, terminology, and chat-finalized sentences; tracks 4-way R&R sync (`Comment ID ↔ Manuscript ↔ Figures/SI ↔ Response Letter`); and overwrites state in place (capped at ~180 lines per paper) instead of appending chronological logs.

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

Send prompts like these to your agent (optionally prefix with `$paper-handoff` in Codex or `/paper-handoff` in Claude Code; once the startup hook is in `AGENTS.md` / `CLAUDE.md`, plain natural language works in new chats):

| Scenario | Example Prompt |
| --- | --- |
| Wrap up a long chat (Outbound) | Save this manuscript's progress and prepare a handoff. Capture the wording and decisions we just agreed on in chat, and give me a copyable opening prompt for a fresh session. |
| Start a fresh chat (Inbound) | Onboard to this paper project. Read the rules file and handoff doc, check for any external edits to the manuscript, and give me an alignment brief before making changes. |
| Initialize an existing paper (Bootstrap) | Set up `AGENTS.md` startup hooks and a paper handoff navigation page for this manuscript, distinguishing editable sources, generated tables, data, response letters, and open questions. |
| Tidy messy paper folders (Opt-in) | Tidy this paper's folders: propose a move plan for my approval first, then move confirmed files, fix broken references, and update the handoff doc. |

By default, the skill reuses your project's existing rule files, progress notes, and folder layout (creating `docs/paper-handoff.md` only when no handoff target exists). It maintains file locations through navigation maps rather than moving files unprompted. When no shared writable directory exists, it packages full context and required attachments into one copyable message.

## Repository Files

- [`SKILL.md`](SKILL.md) — Core skill entrypoint and bidirectional workflows (Inbound, Outbound, Bootstrap, Cold-Read Check).
- [`agents/openai.yaml`](agents/openai.yaml) — Codex display metadata and default prompt configuration.
- [`assets/paper-handoff.template.md`](assets/paper-handoff.template.md) — `AGENTS.md`/`CLAUDE.md` startup hook snippet, paper handoff skeleton, and opening prompt templates.
- [`references/folder-tidy.md`](references/folder-tidy.md) — On-demand rules for safe folder reorganization, keep-in-place red lines, and bidirectional link repair.
- [`README.md`](README.md) — 简体中文说明文档。
- [`LICENSE`](LICENSE) — MIT License.
