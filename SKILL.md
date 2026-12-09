---
name: flow
description: The owner's project workflow — Plan → Implement → Verify phases plus repo setup and maintenance. Invoke as `/flow plan <brain-dump>`, `/flow implement [spec]` (alias `build`), `/flow verify`, `/flow setup`, `/flow update`, or `/flow harvest`. Also use it whenever the owner is clearly brain-dumping a feature to spec, coding a feature from a `docs/specs/` spec, reviewing a finished feature against its spec, starting a new repo or project, or tidying how a repo is set up — even if they don't type the command.
---

# flow — router

This file only routes. Every real instruction lives in the one file it routes to, so a session loads **one** phase or command and never the others.

This skill's own folder (the one this `SKILL.md` is in, normally `~/.claude/skills/flow`) is a git clone of `FinnE145/Repo-setup`. Paths below are relative to it.

## Route
Read the first word of the argument:

| argument | read and follow |
|---|---|
| `plan` | `phases/plan.md` — the rest of the argument is the brain-dump |
| `implement` or `build` | `phases/implement.md` — the rest of the argument, if any, names the spec |
| `verify` | `phases/verify.md` |
| `setup` | `commands/setup.md` |
| `update` | `commands/update.md` |
| `harvest` | `commands/harvest.md` |

**No argument, or an unrecognised one:** if the repo has no `.claude/flow.json`, it hasn't been set up — offer `/flow setup`. Otherwise, if the owner is clearly in one phase, infer it and load that **one** file (never more than one; if it's ambiguous, ask which). If you inferred, say which file you loaded in one line before starting.

Read the routed file and follow it exactly as if it were this skill. Don't read the other phase or command files.

## Name the session
Where the session has `mcp__ccd_session_mgmt__set_session_title` (the desktop app), rename it at the start with `session_id: "self"`; if the owner set the title themselves, the app asks them first. The CLI has no such tool, so a CLI session keeps its generated title.
- **Phases:** `<Plan|Implement|Verify> <step>`, e.g. `Plan A`. Add ` (<device>)` only when the step has two sessions in that phase, e.g. `Implement A (fe-pro)`.
- **The skill's own commands** keep the `Flow` prefix: `Flow harvest`, `Flow update`, `Flow setup`.
- **Two things in one session** go in one title, separated by semicolons, without repeating the prefix: `Flow harvest; update`. A small step done whole in one session lists its phases before the step: `Plan implement verify A`.
- **Small extras** picked up along the way don't change the title.
