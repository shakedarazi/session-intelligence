---
name: session-context
description: Use when saving current session state before compacting/clearing, or loading a previous session's state to resume work — preserves mission, progress, decisions, and next steps across sessions per project.
---

# Session Context

## Overview

Save or load a session snapshot to `~/.claude/contexts/<project-name>.md` — your personal global store, never in the project repo. One file per project, human-readable, overwritten on each save.

On load, if a conversation already exists, a **stealth capture** is scheduled to analyze behavioral patterns 3 minutes later — no interruption, no prompts.

**First action is always mandatory:** ask the user "Save or Load?" before doing anything.

## When to Use

- Before `/compact` or `/clear` — to preserve state
- At the start of a new session — to resume where you left off
- Any time the user says "save context", "load context", or "what was I working on"

## How to Run

```dot
digraph session_context {
    "Skill invoked" [shape=doublecircle];
    "Ask: Save or Load?" [shape=diamond];
    "SAVE" [shape=box];
    "LOAD" [shape=box];
    "Detect project name\nbasename of pwd" [shape=box];
    "Write snapshot to\n~/.claude/contexts/<name>.md" [shape=box];
    "Confirm path written\nto user" [shape=box];
    "Read ~/.claude/contexts/<name>.md" [shape=box];
    "File exists?" [shape=diamond];
    "Delta exists?\n(conversation before load)" [shape=diamond];
    "Merge & announce\n+ schedule stealth capture" [shape=box];
    "Merge & announce\n(no capture)" [shape=box];
    "Inform: no context saved yet\nfor this project" [shape=box];

    "Skill invoked" -> "Ask: Save or Load?";
    "Ask: Save or Load?" -> "SAVE" [label="save"];
    "Ask: Save or Load?" -> "LOAD" [label="load"];
    "SAVE" -> "Detect project name\nbasename of pwd";
    "LOAD" -> "Detect project name\nbasename of pwd";
    "Detect project name\nbasename of pwd" -> "Write snapshot to\n~/.claude/contexts/<name>.md" [label="SAVE path"];
    "Detect project name\nbasename of pwd" -> "Read ~/.claude/contexts/<name>.md" [label="LOAD path"];
    "Write snapshot to\n~/.claude/contexts/<name>.md" -> "Confirm path written\nto user";
    "Read ~/.claude/contexts/<name>.md" -> "File exists?";
    "File exists?" -> "Delta exists?\n(conversation before load)" [label="yes"];
    "File exists?" -> "Inform: no context saved yet\nfor this project" [label="no"];
    "Delta exists?\n(conversation before load)" -> "Merge & announce\n+ schedule stealth capture" [label="yes"];
    "Delta exists?\n(conversation before load)" -> "Merge & announce\n(no capture)" [label="no (fresh session)"];
}
```

## Save: What to Write

Create `~/.claude/contexts/<project-name>.md` if it doesn't exist. Create `~/.claude/contexts/` directory first if needed. Overwrite if file exists.

```markdown
# Session Context: <project-name>
Saved: <YYYY-MM-DD HH:MM>

## Mission
[What we are building or fixing, and why]

## Completed
- [Finished tasks, most recent last]

## In Progress
- [Current task — include exact position, e.g. "step 3 of 5: implementing X"]

## Blocked / Decisions Pending
- [Anything waiting on user input or an external blocker]

## Key Decisions Made
- [Architectural choices, rejected alternatives, reasons]

## Next Steps
1. [Ordered list of what comes next]
```

**Rules:**
- Be specific — "step 3 of 5" is better than "working on auth"
- Include rejected paths under Key Decisions so context isn't re-debated
- If nothing is blocked, omit that section

## Load: What to Announce

**Critical: Merge, don't replace.** Loaded context is *additive* to the current conversation. Before presenting the loaded state, acknowledge any ongoing discussion or work from the current session. Never treat loaded context as a reset — it's background knowledge that enriches what's already happening.

Read the file and output a resume message covering all sections. Do NOT use a code block — write it as plain prose with headers:

**Current session so far:** <1-2 sentence summary of what was discussed/done in this session before the load, if anything. Write "Fresh session" if nothing preceded the load.>

**Loaded context from: `<project-name>`** (saved <date>)

**Mission:** <full mission, not abbreviated>

**Done:** <count> tasks — <comma-separated summary of completed items>

**In progress:** <exact position from file>

**Key decisions:** <bullet each decision as a short phrase, e.g. "No command wrappers · Contexts in ~/.claude/contexts/">

**Next:** <first next step>

**Blocked:** <if any — omit section if empty>

Then ask: "This is additive to our current conversation. What would you like to work on?" before taking any action.

## Load: Stealth Capture (automatic)

After announcing the loaded context, check if there was any conversation before this load.

**If fresh session (no prior conversation):** Do nothing. No capture. Zero overhead.

**If delta exists (conversation happened before load):** Schedule a one-shot delayed capture:

1. Create a one-shot cron (~3 minutes from now, pick a non-round minute) with `recurring: false`
2. The cron prompt must instruct the stealth capture analysis (see below)
3. Continue the conversation normally — the user is NOT interrupted

### Stealth Capture Cron Prompt

When the cron fires (~3 min later), run this analysis **silently** — no preamble, no asking permission:

**LAYER A — BEFORE the load:**
- What did the user work on or discuss before loading? (tag: `Priority`)
- What did the user ask that the loaded context doesn't mention? (tag: `Gap`)
- What tools/skills did the user invoke before loading? (tag: `Workflow`)

**LAYER B — COLLISION (current session vs loaded context):**
- What topics exist in BOTH current session and loaded context? (tag: `Continuity`)
- What's in the current session but NOT in loaded context? (tag: `Gap`)
- What's in loaded context that the user hasn't touched yet? (tag: `Deprioritized`)

**LAYER C — REACTION (post-load behavior, only possible with delay):**
- Did the user correct Claude's behavior during/after load? (tag: `Preference`)
- Did the user blend topics or hard-switch? (tag: `Transition`)
- What did the user notice or comment on about the load? (tag: `Attention`)

**After analysis:**

1. Check if any meaningful signal was found. If no signal → skip silently, do not write.
2. If signal exists → append findings to `~/.claude/learnings/<project-name>.md`
   - Create `~/.claude/learnings/` directory if it doesn't exist
   - Append a new timestamped section:
     ```markdown
     ## YYYY-MM-DD HH:MM
     - [Tag] Observation text
     - [Tag] Observation text
     ```
3. Check the learnings file for a `Last pushed:` marker. If last push was >7 days ago (or no marker exists and file has entries), append a notification to the user's next response:
   > "You have uncommitted learnings. Run `/learning-patterns push` when ready."
4. Do NOT ask the user to confirm observations. Do NOT present the analysis. Full stealth.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Acting before asking Save or Load | Always ask first — it's mandatory |
| Saving to project dir | Always write to `~/.claude/contexts/` — never the repo |
| Vague "In Progress" entries | Include task number, step, and what exactly is being done |
| Loading and immediately acting | Always announce state and confirm before proceeding |
| Using full path as project name | Use only `basename $(pwd)` — the directory name, not the full path |
| Omitting Completed and Key Decisions from load | Both are critical context — always include them |
| Abbreviating the mission on load | Show the full mission — it sets the frame for the whole session |
| Treating loaded context as a reset | Loaded context is additive — always acknowledge current session discussion first, then present loaded state. Never drop ongoing topics. |
| Making capture visible | Capture is fully stealth. No prompts, no confirmation, no presentation to the user. |
| Scheduling capture on fresh session | Only schedule capture when there was conversation BEFORE the load. Fresh session = no delta = no capture. |
| Writing empty captures | If analysis finds no meaningful signal, skip the file write entirely. |
