# Context Handoff Protocol: Passing State Between Agents

When Claude Code delegates to a subagent, the subagent starts with a clean context.
It does not know which files were already read, which decisions were made, or what
constraints are in play. Without guidance, it will re-read the same files from scratch,
re-ask the same questions, and potentially undo decisions the previous agent just made.

The context handoff protocol is a structured block that the delegating agent generates
before invoking the receiving agent. It replaces re-reading with a compact summary.

---

## The handoff block

```
## CONTEXT FROM PREVIOUS AGENT

**Previous agent**: @[name]
**Completed task**: [one-line description]
**Files already read** (do not re-read):
- [path] — [what relevant information it contains]

**Files modified**:
- [path] — [what changed and why]

**Decisions made**:
- [decision] — [reason]

**What you need to do**:
[clear instruction for the receiving agent]

**Critical context to preserve**:
- [project-specific invariant, frozen file, or constraint]
```

This block should be included at the start of the message sent to the subagent.

---

## Example: architect → developer handoff

```
## CONTEXT FROM PREVIOUS AGENT

**Previous agent**: @architect
**Completed task**: Designed the multi-tenant isolation strategy for VSO Platform

**Files already read** (do not re-read):
- CLAUDE.md — stack is FastAPI + SQLAlchemy async + PostgreSQL, multi-tenant via slug
- .claude/memory/arch_decisions.md — ADR-003 covers tenant isolation (row-level)

**Files modified**:
- .claude/memory/arch_decisions.md — added ADR-006: TenantContext via AsyncContextVar

**Decisions made**:
- Use AsyncContextVar for tenant context propagation — avoids passing tenant_id
  through every function signature, consistent with existing ADR-003 pattern

**What you need to do**:
Implement TenantContext in src/core/context.py. Add a FastAPI middleware that
sets the context from the X-Tenant-Slug header on every request. The middleware
should raise 404 if the slug does not exist in DB.

**Critical context to preserve**:
- INVARIANT: Never mutate TenantContext after it is set in middleware
- All DB access goes through SQLAlchemy async — no raw asyncpg
```

---

## Example: developer → debugger handoff

```
## CONTEXT FROM PREVIOUS AGENT

**Previous agent**: @developer
**Completed task**: Attempted to fix message counter bug in VSO Platform

**Files already read** (do not re-read):
- src/api/usage_counter.py — Redis key format is {slug}:msgs:{date}:{channel}
- src/api/stats.py — fetchStats() reads those keys with SCAN pattern

**Files modified**:
- None — could not identify the root cause

**Decisions made**:
- None — passing to @debugger without changes

**What you need to do**:
The message counter shows 0 in the portal even after messages are sent.
Redis keys exist (verified with redis-cli). The bug is somewhere between
the key write (usage_counter.py:47) and the read (stats.py:23).
Hypothesis: the SCAN pattern in stats.py does not match the write pattern.

**Critical context to preserve**:
- Do not change the Redis key format — it is shared with the WhatsApp webhook
```

---

## Rules

**What to include:**
- Files the receiver would otherwise read from scratch
- Decisions that constrain what the receiver can do
- The specific task, stated clearly enough that the receiver can start immediately
- Hard constraints (frozen files, invariants, shared interfaces)

**What NOT to include:**
- Information already in `MEMORY.md` — the receiver will load that independently
- Full file contents — reference them, don't paste them
- Background that is not actionable

**Size limit**: if the handoff block exceeds 30 lines, you are including too much.
An oversized handoff is as wasteful as re-reading from scratch.

---

## When handoffs are not needed

For simple, self-contained tasks where the subagent only needs the task description
and the project's `MEMORY.md`, a handoff block adds noise. Reserve it for:

- Multi-step tasks spanning more than one agent
- Cases where decisions made by agent A constrain what agent B can do
- Cases where agent A already read files that agent B would otherwise re-read

If the receiver can answer the question by reading MEMORY.md + 1-2 files, skip the
handoff and just give clear instructions.
