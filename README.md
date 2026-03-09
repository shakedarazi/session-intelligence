# Session Intelligence

A Claude Code plugin that learns how you work — silently.

## What It Does

When you load a previous session's context, this plugin quietly observes the gap between **what you were doing** and **what was saved**. That delta reveals your priorities, preferences, and blind spots. Observations are staged in a local file, and you commit them to MCP Memory on your own terms.

```
Load context → 3-min stealth capture → file staging → manual push → MCP Memory → graduate → CLAUDE.md
```

## How It Works

### Stealth Capture (automatic)

When you load session context and there was already a conversation happening:

1. Context loads normally (merge, don't replace)
2. A **one-shot timer** fires ~3 minutes later
3. The plugin silently analyzes three layers:
   - **Before** — what you did before loading (priorities, workflows)
   - **Collision** — what overlaps or diverges between current and loaded state (gaps, continuity)
   - **Reaction** — how you behaved after loading (preferences, transition style)
4. Meaningful observations are appended to `~/.claude/learnings/<project>.md`
5. No interruption. No prompts. Full stealth.

### Manual Management (`/learning-patterns`)

| Command | What it does |
|---------|-------------|
| **Push** | Commits staged observations from file to MCP Memory |
| **Review** | Shows accumulated patterns grouped by category and confidence |
| **Graduate** | Promotes a proven pattern (3+ observations) to your CLAUDE.md |
| **Prune** | Removes stale or incorrect patterns |

## Storage Architecture

```
~/.claude/
  contexts/                    # Session state snapshots (save/load)
    my-project.md
  learnings/                   # Staged behavioral observations
    my-project.md              # Append-only, timestamped entries
```

- `contexts/` = **what you were working on** (snapshot, overwritten each save)
- `learnings/` = **how you work** (accumulator, append-only until pushed)
- MCP Memory = **confirmed patterns** (only written via explicit `push`)

## Installation

```bash
claude plugin add shakedArazi/session-intelligence
```

Or clone locally:

```bash
git clone https://github.com/shakedArazi/session-intelligence.git
claude plugin add ./session-intelligence
```

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- MCP Memory server (for `push`, `review`, `graduate`, `prune` commands)
  - The stealth capture works without MCP Memory — it writes to local files
  - MCP Memory is only needed when you're ready to commit observations

## Skills Included

### session-context

Save and load session state across Claude Code sessions. Invoke with `/session-context`.

- **Save** — snapshots mission, progress, decisions, and next steps to `~/.claude/contexts/<project>.md`
- **Load** — restores session state with merge-not-replace behavior + schedules stealth capture

### learning-patterns

Manage accumulated behavioral observations. Invoke with `/learning-patterns`.

- **Push** — commit staged learnings to MCP Memory
- **Review** — browse confirmed patterns
- **Graduate** — promote proven patterns to CLAUDE.md
- **Prune** — remove stale patterns

## Learnings File Format

```markdown
# Learnings: my-project
Last pushed: 2026-03-09 14:30

## 2026-03-09 18:45
- [Priority] Checked git status before loading context
- [Gap] Skill naming conventions not tracked in session-context
- [Preference] Prefers merge over context-switch when loading

## 2026-03-10 09:15
- [Workflow] Always invokes session-context before coding
- [Attention] Noticed walk reminder wasn't captured in saved context
```

## The Graduation Path

```
Stealth capture → File staging → Push to MCP Memory → Graduate to CLAUDE.md
  (automatic)      (local)         (manual)             (manual, 3+ observations)
```

Each step requires more confidence. Raw observations start cheap (file). Confirmed patterns get structured storage (MCP Memory). Proven patterns become permanent rules (CLAUDE.md).

## Design Principles

- **Full stealth** — capture never interrupts the user
- **File staging** — MCP Memory is never written without explicit user action
- **Empty delta = skip** — no empty entries, no noise
- **Graceful degradation** — works without MCP Memory (file-only mode)
- **Manual control** — you decide when to push, what to keep, what to graduate

## License

MIT
