---
name: claude-continuity
description: Session startup protocol and project map for Claude
metadata:
  type: reference
---

# Session startup protocol — [Project Name]

## On session start (in order)

1. Read `.claude/MEMORY.md` — 4-line index, always load completely
2. Read `.claude/memory/session_state.md` — what was pending from last session
3. Read `.claude/memory/project_state.md` — current phase and backlog (only for implementation tasks)
4. Read `.claude/memory/arch_decisions.md` — only if the task involves design decisions
5. Root `CLAUDE.md` loads automatically — do NOT re-read unless you need something specific

## Where everything lives

| What | Where |
|---|---|
| Stack, architecture, conventions | Root `CLAUDE.md` (auto-loaded) |
| Current session state | `.claude/memory/session_state.md` |
| Project phase, backlog | `.claude/memory/project_state.md` |
| Architecture decisions (ADRs) | `.claude/memory/arch_decisions.md` |
| Source code | `src/` (adjust to your project) |
| Tests | `tests/` (adjust to your project) |

## Update rules

- `session_state.md` — update AT THE END of every session with files touched and pending tasks
- `project_state.md` — update when a task moves from backlog to completed
- `arch_decisions.md` — update when a new architectural decision is made (ADR format)
- NEVER overwrite without reading first
