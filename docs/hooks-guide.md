# Hooks Guide: SessionStart, PreCompact, and Stop

Claude Code supports lifecycle hooks that fire at specific moments in a session.
This guide covers the three hooks used in this template and why each one matters.

---

## What are hooks?

Hooks are shell commands defined in `.claude/settings.json` that execute automatically
at specific events. They can inject text into Claude's context via `hookSpecificOutput`.

The hook system is officially documented at `code.claude.com/docs`.

---

## SessionStart

**When it fires**: at the beginning of every new Claude Code session, before any
user message is processed.

**What we use it for**: inject a compact reminder telling Claude which files to
read first, and what NOT to read (the full CLAUDE.md again, the wiki, etc.).

**Why it matters**: without this hook, Claude has no instruction about what context
to load. It either reads too much (loads the entire CLAUDE.md plus every file it
finds relevant) or starts cold with no project state. The hook bridges that gap
without requiring the user to type context instructions on every session.

### Format

```json
"SessionStart": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "Write-Output '{\"hookSpecificOutput\":{\"hookEventName\":\"SessionStart\",\"additionalContext\":\"YOUR MESSAGE HERE\"}}'",
        "shell": "powershell",
        "statusMessage": "Loading compact project context..."
      }
    ]
  }
]
```

The `additionalContext` string is what Claude reads. Keep it under 3–4 sentences:

```
STARTUP — [Project Name]: Read .claude/MEMORY.md (4-line index) then
.claude/memory/session_state.md for session context. Do NOT read the full
project CLAUDE.md unless you need something specific.
```

For research projects, add frozen file reminders and refuted hypotheses directly
in the startup message so Claude cannot miss them:

```
STARTUP — NQP/ATLAS: Read .claude/MEMORY.md then session_state.md.
CRITICAL: docs/paper_draft.md is FROZEN. NQP-C1 hypothesis is REFUTED.
Central result: O_h ≈ 0.28.
```

### Shell compatibility

The template uses `powershell` shell. For macOS/Linux projects, use `bash` and
replace `Write-Output` with `echo`:

```json
"command": "echo '{\"hookSpecificOutput\":{\"hookEventName\":\"SessionStart\",\"additionalContext\":\"YOUR MESSAGE\"}}'",
"shell": "bash"
```

---

## PreCompact

**When it fires**: just before Claude Code compresses the conversation context
to free up space (this happens automatically when context approaches the limit).

**What we use it for**: warn Claude that it is about to lose context, and instruct
it to save the current session state to `session_state.md` before compression happens.

**Why it matters**: context compression is invisible to the user. Without this hook,
Claude may be in the middle of a task, the context gets compressed, and all memory
of what was modified and what decisions were made in that session is lost. The hook
turns an invisible event into an explicit checkpoint.

### Format

```json
"PreCompact": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "Write-Output '{\"hookSpecificOutput\":{\"hookEventName\":\"PreCompact\",\"additionalContext\":\"WARNING: Context is about to be compressed. BEFORE it happens: (1) List files modified this session. (2) Write down decisions made. (3) Update .claude/memory/session_state.md with that summary. Do it NOW before losing context.\"}}'",
        "shell": "powershell",
        "statusMessage": "Saving state before compression..."
      }
    ]
  }
]
```

The instruction is imperative and urgent on purpose — Claude should act on it
immediately, not treat it as background information.

---

## Stop

**When it fires**: when the Claude Code session ends.

**What we use it for**: nothing. The hook is defined as an empty array.

**Why not use it**: the Stop hook runs after the session closes, at which point
Claude can no longer write files or update memory. Any instruction to "save state
on exit" in a Stop hook is too late — the session is already over. Use `PreCompact`
for state preservation instead.

### Correct format

```json
"Stop": []
```

Or the SSPA variant that is also valid:

```json
"Stop": [{"matcher": "", "hooks": []}]
```

**Do not** put `Write-Output` commands in the Stop hook — they execute after the
session ends and cannot influence Claude's behavior.

---

## Complete settings.json example

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "Write-Output '{\"hookSpecificOutput\":{\"hookEventName\":\"SessionStart\",\"additionalContext\":\"STARTUP — MyProject: Read .claude/MEMORY.md then .claude/memory/session_state.md.\"}}'",
            "shell": "powershell",
            "statusMessage": "Loading compact project context..."
          }
        ]
      }
    ],
    "PreCompact": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "Write-Output '{\"hookSpecificOutput\":{\"hookEventName\":\"PreCompact\",\"additionalContext\":\"WARNING: Context compressing. Update .claude/memory/session_state.md NOW.\"}}'",
            "shell": "powershell",
            "statusMessage": "Saving state before compression..."
          }
        ]
      }
    ],
    "Stop": []
  }
}
```

---

## Combining hooks with permissions

If your project also needs `permissions.allow` (to auto-approve specific commands),
add it as a sibling to `hooks` in `settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(docker compose up -d)"
    ]
  },
  "hooks": {
    "SessionStart": [...],
    "PreCompact": [...],
    "Stop": []
  }
}
```
