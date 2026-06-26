---
name: claude-continuity
description: Session startup protocol and project map for Claude
metadata:
  type: reference
---

# Session startup protocol — [Research Project Name]

## On session start (in order)

1. Read `.claude/MEMORY.md` — 4-line index, always load completely
2. Read `.claude/memory/session_state.md` — what was pending from last session
3. Read `.claude/memory/project_state.md` — experiment branches and status (only for implementation)
4. Read `.claude/memory/research_decisions.md` — only if the task involves methodology
5. Root `CLAUDE.md` loads automatically — do NOT re-read unless needed

**Pay special attention to**: frozen files listed in `project_state.md` and
refuted hypotheses in `research_decisions.md`. Do not re-pursue refuted lines.

## Where everything lives

| What | Where |
|---|---|
| Research goals, methods, stack | Root `CLAUDE.md` (auto-loaded) |
| Current session state | `.claude/memory/session_state.md` |
| Experiment branches, frozen files | `.claude/memory/project_state.md` |
| Methodological decisions, pivots | `.claude/memory/research_decisions.md` |
| Analysis scripts | `src/` (adjust to your project) |
| Results / outputs | `results/` (adjust to your project) |
| Paper / reports | `docs/` (adjust to your project) |

## Update rules

- `session_state.md` — update AT THE END of every session
- `project_state.md` — update when an experiment status changes (✅ / ❌ / ⚠️)
- `research_decisions.md` — update when a pivot, methodology change, or negative result is confirmed
- NEVER overwrite without reading first
