# Claude Code — [Research Project Name]

## Session startup

**Read in this order before responding:**

1. `.claude/MEMORY.md` — compact index (4 lines)
2. `.claude/memory/session_state.md` — what was pending
3. `.claude/memory/project_state.md` — only if the task is experiment implementation
4. `.claude/memory/research_decisions.md` — only if the task involves methodology or design

The root `CLAUDE.md` is already loaded automatically. Do not re-read it.

## Task routing

| Task type | Agent / model |
|---|---|
| Experiment design, hypothesis formulation | `@architect` |
| Implementation (scripts, analysis, pipelines) | `@developer` / sonnet |
| Debugging (distinguish bug from valid negative) | `@debugger` / opus |
| Exploration, "where is X?", read-only | `@researcher` / haiku |
| Paper, reports, documentation | `@documenter` / haiku |

## General rules

- Do not modify frozen files without explicit user instruction.
  Frozen files are listed in `project_state.md`.
- For experiment design, always specify the control condition before implementation.
- A result that refutes a hypothesis is a valid result. Document it; do not discard it.
- If context exceeds 70%, delegate the current subtask to a subagent.

## Context handoff between agents

When delegating to another agent, use `.claude/agents/context_handoff.md` format.
Include files already read, decisions made, and what the receiver needs to do.

## Session close

At the end of any session, update:
- `.claude/memory/session_state.md` — files touched, pending, notes
- `.claude/memory/project_state.md` — if an experiment changed status
- `.claude/memory/research_decisions.md` — if a methodological decision was made
