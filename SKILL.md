---
name: session-handoff
description: Save and restore working context across Claude Code sessions so the user never re-explains the project. Use when the user says "handoff", "save context", "wrap up", "end of session", "I'll continue tomorrow", "pick up where we left off", "resume", "what were we doing", or before /clear or /compact. Also use at the start of a session when a HANDOFF.md file exists in the project root.
---

# Session Handoff

Problem: every new session (or every compaction) loses the goal, decisions, dead ends and next steps. Users re-explain them by hand.
Fix: keep one short file, `HANDOFF.md` in the project root, that a fresh session can read in under a minute.

Two modes. Pick by intent.

## Mode 1: Save (end of session, before /clear or /compact)

1. Gather facts. Do not rely on memory of the chat alone.
   - Run `git status --short` and `git diff --stat` if the project is a git repo.
   - Run `git log --oneline -5` to see recent commits.
   - Re-read the user's original request in this conversation.
2. Write `HANDOFF.md` with exactly the sections in the template below. Overwrite the old file; keep only the latest state.
3. Rules for content:
   - Facts over narrative. Paths, commands, error text and numbers stay exact.
   - "Decisions" must include the reason. A decision without a reason gets reversed by the next session.
   - "Dead ends" lists what was tried and why it failed. This stops the next session repeating it.
   - "Next step" is one concrete action, not a list of ideas.
   - Total length: under 60 lines. Cut anything the code or git history already says.
   - Never write secrets, tokens, or credentials into the file.
4. Tell the user the file path and the single next step. Ask whether `HANDOFF.md` should be git-ignored if it is not already.

### Template

```markdown
# Handoff — <YYYY-MM-DD HH:MM>

## Goal
<one or two sentences: what the user wants, and what "done" means>

## Status
<done / in progress / blocked — one line>

## Done this session
- <change> (<file path>)

## Decisions
- <decision> — because <reason>

## Dead ends
- <approach tried> — failed because <reason / exact error>

## Open questions
- <question for the user, or unknown still to check>

## Next step
<one concrete action, with the file or command to start from>

## Key files
- <path> — <why it matters>
```

## Mode 2: Restore (start of session, "resume", "where were we")

1. Read `HANDOFF.md`. If missing, say so and offer to build one from `git log` and the current diff.
2. Check the file is still true:
   - Compare "Done this session" and "Key files" with `git status` and `git log`.
   - Flag anything that changed since the handoff timestamp (new commits, files gone).
3. Give the user a 3–5 line summary: goal, status, next step, any open question.
4. Ask one question only: proceed with the next step, or change direction? Do not start editing before the user answers.

## Example

User: "ok I'm done for today, save where we are"

Good `Next step`:
`Fix the failing test in tests/test_auth.py::test_refresh_expired — token expiry check uses < instead of <= in src/auth/jwt.py:88.`

Bad `Next step`:
`Continue working on auth and maybe look at the tests.`

## Optional: auto-load on every session start

Offer this only if the user wants it. A `SessionStart` hook prints the file, and Claude Code adds hook stdout to the context. Add to `.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "cat HANDOFF.md 2>/dev/null || true" }
        ]
      }
    ]
  }
}
```

On Windows without Git Bash, use `type HANDOFF.md 2>nul` instead of `cat`.

## Out of scope

- Long-term memory about the user (preferences, role). That belongs in Claude's memory or CLAUDE.md, not in a handoff.
- Permanent project rules ("always use pnpm"). Suggest moving those to CLAUDE.md instead.
