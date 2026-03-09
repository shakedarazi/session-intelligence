---
name: learning-patterns
description: Use when reviewing accumulated behavioral observations, committing staged learnings to MCP Memory, promoting proven patterns to CLAUDE.md, or cleaning up stale patterns.
---

# Learning Patterns

## Overview

Manage behavioral observations captured by `session-context`. Observations are staged in `~/.claude/learnings/<project>.md` by the stealth capture system. This skill lets you commit, review, promote, and clean them.

**First action is always mandatory:** ask the user "Push, Review, Graduate, or Prune?" before doing anything.

## When to Use

- When notified: "You have uncommitted learnings"
- To review what the system has learned about your working patterns
- To promote a proven pattern into your CLAUDE.md
- To clean up stale or wrong observations

## How to Run

```dot
digraph learning_patterns {
    "Skill invoked" [shape=doublecircle];
    "Ask: Push, Review,\nGraduate, or Prune?" [shape=diamond];
    "PUSH" [shape=box];
    "REVIEW" [shape=box];
    "GRADUATE" [shape=box];
    "PRUNE" [shape=box];

    "Read learnings file\n→ parse entries" [shape=box];
    "File empty?" [shape=diamond];
    "Nothing to push" [shape=box];
    "For each entry:\nsearch_nodes → create or update" [shape=box];
    "Clear file + update\nLast pushed timestamp" [shape=box];

    "read_graph\n→ filter learning entities" [shape=box];
    "Group by category\nsort by confidence" [shape=box];
    "Present summary" [shape=box];

    "Filter high-confidence\n(3+ observations)" [shape=diamond];
    "Present candidates" [shape=box];
    "Draft CLAUDE.md line\n→ user approves" [shape=box];

    "Show all patterns" [shape=box];
    "User selects\n→ delete_entities" [shape=box];

    "Skill invoked" -> "Ask: Push, Review,\nGraduate, or Prune?";
    "Ask: Push, Review,\nGraduate, or Prune?" -> "PUSH" [label="push"];
    "Ask: Push, Review,\nGraduate, or Prune?" -> "REVIEW" [label="review"];
    "Ask: Push, Review,\nGraduate, or Prune?" -> "GRADUATE" [label="graduate"];
    "Ask: Push, Review,\nGraduate, or Prune?" -> "PRUNE" [label="prune"];

    "PUSH" -> "Read learnings file\n→ parse entries";
    "Read learnings file\n→ parse entries" -> "File empty?";
    "File empty?" -> "Nothing to push" [label="yes"];
    "File empty?" -> "For each entry:\nsearch_nodes → create or update" [label="no"];
    "For each entry:\nsearch_nodes → create or update" -> "Clear file + update\nLast pushed timestamp";

    "REVIEW" -> "read_graph\n→ filter learning entities";
    "read_graph\n→ filter learning entities" -> "Group by category\nsort by confidence";
    "Group by category\nsort by confidence" -> "Present summary";

    "GRADUATE" -> "Filter high-confidence\n(3+ observations)";
    "Filter high-confidence\n(3+ observations)" -> "Present candidates" [label="found"];
    "Present candidates" -> "Draft CLAUDE.md line\n→ user approves";

    "PRUNE" -> "Show all patterns";
    "Show all patterns" -> "User selects\n→ delete_entities";
}
```

## Push

Commits staged learnings from file to MCP Memory.

1. Read `~/.claude/learnings/<project-name>.md` (project name = `basename` of pwd)
2. If file is empty or missing → respond "Nothing to push" and stop
3. Parse each entry: extract tag (e.g., `[Priority]`, `[Preference]`) and observation text
4. For each observation:
   - `search_nodes` for existing entity matching the observation's pattern
   - If found → `add_observations` with new dated entry (reinforces confidence)
   - If new → `create_entities` with entity type mapped from tag:
     - `[Priority]` / `[Workflow]` → `working_pattern`
     - `[Preference]` / `[Transition]` / `[Attention]` → `preference`
     - `[Gap]` → `context_gap`
     - `[Continuity]` / `[Deprioritized]` → `topic_affinity`
   - `create_relations`: link entity → project name via `observed_in`
5. Write `Last pushed: <YYYY-MM-DD HH:MM>` at the top of the learnings file
6. Clear all processed entries (keep the header and `Last pushed` marker)
7. Confirm: "Pushed N observations to MCP Memory"

**If MCP Memory is unavailable:** respond "MCP Memory unavailable. Learnings preserved in file — try again later." Do not clear the file.

## Review

Shows accumulated patterns from MCP Memory.

1. `read_graph` → filter entities to types: `working_pattern`, `preference`, `context_gap`, `topic_affinity`
2. Group by entity type
3. Sort within each group by observation count (confidence proxy)
4. Present as readable summary with entity name, observation count, and most recent date
5. Ask: "Any of these seem wrong or outdated?"

## Graduate

Promotes a proven pattern to CLAUDE.md.

1. `read_graph` → filter to entities with 3+ observations
2. If none qualify → "No patterns ready for graduation yet"
3. Present candidates with full observation history
4. User selects which to graduate
5. Draft a 1-2 line addition for `~/.claude/CLAUDE.md`
6. Present draft for approval
7. On approval → append to CLAUDE.md + `add_observations` with "Graduated to CLAUDE.md on <date>"
8. On rejection → no change

## Prune

Removes stale or wrong patterns.

1. `read_graph` → show all learning entities with observation counts and dates
2. User selects which to remove
3. `delete_entities` for selected items
4. Confirm removal

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Pushing without reading the file first | Always read and parse the learnings file before MCP writes |
| Clearing file when MCP is unavailable | Never clear the file if push failed — data would be lost |
| Graduating low-confidence patterns | Only patterns with 3+ observations qualify — short-circuit otherwise |
| Creating duplicate entities | Always `search_nodes` first. Update existing entities, don't create duplicates. |
| Forgetting the Last pushed marker | Always write the timestamp — it's how the 7-day notification check works |
