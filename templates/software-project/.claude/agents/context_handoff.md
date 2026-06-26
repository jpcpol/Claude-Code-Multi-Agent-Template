---
name: context_handoff
description: >
  Protocol document for passing context between agents. Do NOT invoke directly.
model: haiku
effort: low
tools: Read, Write
---

# Agent-to-agent context handoff protocol

When an agent delegates to another, generate this block BEFORE invoking the
receiving agent:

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
- [project-specific invariant or constraint]
```

## Rules

- This block replaces the need for the receiver to re-read CLAUDE.md from scratch.
- Do not include information already in MEMORY.md — the receiver will read that.
- If the handoff exceeds 30 lines, you are including too much. Summarize.
- The receiving agent should acknowledge the handoff block at the start of its
  response so both agents have a shared understanding of the state.
