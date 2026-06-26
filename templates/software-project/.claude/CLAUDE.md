# Claude Code — [Project Name]

## Session startup

**Read in this order before responding:**

1. `.claude/MEMORY.md` — compact index (4 lines)
2. `.claude/memory/session_state.md` — what was pending
3. `.claude/memory/project_state.md` — only if the task is implementation work
4. `.claude/memory/arch_decisions.md` — only if design decisions are involved

The root `CLAUDE.md` is already loaded automatically. Do not re-read it.

## Task routing

| Task type | Agent / model |
|---|---|
| Security audit | `@security-auditor` |
| Architecture and design decisions | `@architect` |
| Implementation, refactors, features | `@developer` / sonnet |
| Hard debugging, regressions | `@debugger` / opus |
| Unit and integration tests | `@tester` / sonnet |
| Documentation, JSDoc, READMEs | `@documenter` / haiku |
| Exploration, "where is X?", read-only | `@researcher` / haiku |

## General rules

- Do not assume the tech stack; read the root `CLAUDE.md` if it exists.
- For ambiguous tasks that mix multiple types, ask before proceeding.
- For long autonomous tasks (>30 min estimated), use `@architect` or `@security-auditor`.
- If context exceeds 70%, delegate the current subtask to a subagent before continuing.

## Context handoff between agents

When delegating to another agent, use the format in `.claude/agents/context_handoff.md`.
Include which files you already read, decisions taken, and what the receiver needs to do.
This prevents the receiving agent from re-reading the same files from scratch.

## Session close

At the end of any session (with or without changes), update:
- `.claude/memory/session_state.md` — files touched, pending tasks, notes
- `.claude/memory/project_state.md` — if a task moved to completed
- `.claude/memory/arch_decisions.md` — if an architecture decision was made
