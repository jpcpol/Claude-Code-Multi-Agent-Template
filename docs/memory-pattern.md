# The MEMORY.md Pattern: Compact Context Loading

## The problem

In a typical Claude Code project, `CLAUDE.md` grows over time. It starts as a
short conventions file and accumulates architecture notes, stack descriptions,
project history, current tasks, and session state. After a few months of active
use, 400–800 lines is common.

Claude loads `CLAUDE.md` automatically on every session start. This means:

- A simple "where is the login function?" query loads 600 lines of architecture docs
- A one-line bug fix loads the full project history
- Every session pays the same context cost regardless of task complexity

This is not a Claude failure — it is a structural problem. The solution is to
separate **what Claude always needs** from **what Claude sometimes needs**.

---

## The solution: MEMORY.md as a dispatch table

Instead of one large file, split project context into topic-specific files and
create a 4-line index that tells Claude where each topic lives.

### MEMORY.md (always loaded via SessionStart hook)

```markdown
# Memory Index — [Project Name]

- [Project state](memory/project_state.md) — current phase, tasks, backlog
- [Architecture decisions](memory/arch_decisions.md) — ADRs, invariants, constraints
- [Session state](memory/session_state.md) — last session, files touched, pending
- [Claude continuity](memory/claude_continuity.md) — startup protocol, where everything lives
```

That is the entire file. 4 lines of content. Claude reads it in milliseconds and
now knows where to find everything — without actually loading any of it.

### Reading strategy

| Task type | Files to read |
|---|---|
| "Where is X?" | MEMORY.md only → delegate to @researcher |
| Bug fix | MEMORY.md + session_state.md |
| Feature implementation | MEMORY.md + session_state.md + project_state.md |
| Architecture decision | MEMORY.md + session_state.md + arch_decisions.md |
| Full project review | All four files |

A simple lookup query never touches `arch_decisions.md`. An architecture review
never triggers a re-read of `session_state.md` unless it is relevant.

---

## File structure

```
.claude/
├── CLAUDE.md           ← session routing rules + agent table (stays small)
├── MEMORY.md           ← 4-line dispatch index (always loaded)
└── memory/
    ├── claude_continuity.md   ← startup protocol, where-is-everything table
    ├── project_state.md       ← phase, task status, backlog, invariants
    ├── arch_decisions.md      ← ADRs (software) or research_decisions.md (research)
    └── session_state.md       ← what happened last session, what is pending
```

The root `CLAUDE.md` (outside `.claude/`) keeps only: stack description, conventions,
and a pointer to `.claude/CLAUDE.md` for session routing. It should stay under 100 lines.

---

## session_state.md: the checkpoint file

This is the most important file in the memory system. It answers: "if I open this
project cold tomorrow, what do I need to know to continue?"

```markdown
# Session State — [Project Name]

**Session**: 042
**Date**: 2026-06-26

## Files modified this session
- src/api/usage_counter.py — fixed SCAN pattern to match write key format
- .claude/memory/arch_decisions.md — added ADR-007

## Decisions made
- Redis key format stays as {slug}:msgs:{date}:{channel} — shared with webhook

## Pending for next session
- [ ] Customer profiling endpoint — customer_profile(tenant_id, contact_id, ...)
- [ ] Agency billing UI tab

## Notes
- The bug was in stats.py:23, not usage_counter.py — SCAN glob was missing channel suffix
```

Claude updates this file at the end of every session (or on `PreCompact` if context
runs out). The next session reads it first and resumes from this checkpoint.

---

## research_decisions.md: the research variant

For research projects, `arch_decisions.md` is replaced by `research_decisions.md`.
The difference is structural: software projects record ADRs (design decisions that
constrain future code). Research projects need to record:

- **Pivots**: why a hypothesis was abandoned
- **Negative results**: what was tried and refuted (with evidence)
- **Methodological invariants**: rules about how analysis is done
- **A graveyard**: refuted hypotheses, so they are not re-pursued accidentally

```markdown
## Graveyard: refuted hypotheses

| Hypothesis | Refuted by | Date |
|---|---|---|
| Fisher basis minimizes quantization error | EXP-C1: Fisher rank ≈ 2 | 2026-06-24 |
```

This section alone is worth having. Research projects have a tendency to accidentally
re-explore dead ends, especially after context compression. An explicit graveyard
prevents that.

---

## What NOT to put in memory files

Memory files are for state that **changes and needs to persist**. Do not put in them:

- Code conventions, style guides → root `CLAUDE.md`
- Tech stack description → root `CLAUDE.md`
- File structure documentation → root `CLAUDE.md` or a README
- Git history or changelogs → `git log` is authoritative
- Content that is already in source code → read the source

Memory files rot when they duplicate static information. Keep them lean and
update them only when state actually changes.

---

## Comparison to the naive approach

| | Single large CLAUDE.md | MEMORY.md pattern |
|---|---|---|
| Context loaded per session | Full file always | Only what the task needs |
| Update discipline | Edit one large file | Edit the relevant memory file |
| Works after context compression | Partial (whatever fits in summary) | Full (files persist on disk) |
| Scales with project age | Gets heavier every month | Stays flat (old state is archived) |
| Session resume quality | Depends on compression quality | Explicit checkpoint in session_state.md |
