# session-handoff

A [Claude Code](https://claude.com/claude-code) skill that **saves your working context at the end of a session and restores it at the start of the next one** — so you never re-explain the project to Claude again.

## Why

Every new session, `/clear`, or auto-compaction loses the things that matter most:

- what you are trying to build and what "done" means,
- which decisions were made, and **why**,
- which approaches already failed (so Claude tries them again),
- what the very next step was.

Re-explaining all of this at the start of each session is the most common Claude Code frustration. session-handoff keeps it in one short file, `HANDOFF.md`, in your project root.

## What it does

### Save — end of session, or before `/clear` / `/compact`

1. Gathers facts from `git status`, `git diff --stat`, `git log` and the conversation — not from memory alone.
2. Writes `HANDOFF.md` with fixed sections: **Goal, Status, Done this session, Decisions (with reasons), Dead ends, Open questions, Next step, Key files.**
3. Keeps it under 60 lines, with exact paths, commands and errors. Never writes secrets.
4. Tells you the file path and the single next step.

### Restore — start of session

1. Reads `HANDOFF.md`.
2. Checks it against git and flags anything that changed since the handoff.
3. Gives you a 3–5 line summary: goal, status, next step, open questions.
4. Asks whether to continue or change direction — it does not start editing on its own.

## Install

Personal (all your projects):

```bash
git clone https://github.com/Muhad01/session-handoff.git ~/.claude/skills/session-handoff
```

One project only (shared with your team through git):

```bash
git clone https://github.com/Muhad01/session-handoff.git .claude/skills/session-handoff
```

On Windows, `~` is `%USERPROFILE%`, for example `C:\Users\<you>\.claude\skills\session-handoff`.

Restart Claude Code after installing.

## Usage

Type `/session-handoff`, or ask in plain words.

To save:

- "Save where we are."
- "Wrap up, I'll continue tomorrow."
- "Write a handoff before I clear the context."

To restore:

- "Resume."
- "Pick up where we left off."
- "What were we doing?"

### Example `HANDOFF.md`

```markdown
# Handoff — 2026-12-08 18:40

## Goal
Add refresh-token support to the API. Done = expired access tokens renew without re-login, all auth tests pass.

## Status
In progress — 1 failing test.

## Done this session
- Added refresh endpoint (src/auth/routes.py)
- Stored refresh tokens hashed (src/auth/store.py)

## Decisions
- Refresh tokens rotate on every use — because a stolen token then works only once.

## Dead ends
- Storing refresh tokens in a cookie — CORS blocks it from the mobile client.

## Open questions
- Refresh token lifetime: 7 or 30 days? (ask product)

## Next step
Fix tests/test_auth.py::test_refresh_expired — expiry check uses < instead of <= in src/auth/jwt.py:88.

## Key files
- src/auth/jwt.py — token creation and expiry checks
```

## Optional: load the handoff automatically

Add a `SessionStart` hook to `.claude/settings.json`. Claude Code adds the hook's output to the context, so every new session starts with the handoff already loaded:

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

## Tips

- Decide whether `HANDOFF.md` belongs in git. Commit it to share progress with teammates; add it to `.gitignore` to keep it personal. The skill asks you.
- Permanent project rules ("always use pnpm") belong in `CLAUDE.md`, not in a handoff. The skill suggests moving them.

## Files

- `SKILL.md` — the skill itself (instructions Claude follows).
- `README.md` — this file.

## Note

Issues and pull requests are welcome.
