## Overview
{{PROJECT_NAME}} — {{ONE_LINE_PURPOSE}}

{{OVERVIEW: two or three sentences on what it is}}

This repo runs the **lite** setup: no Plan/Implement/Verify phases, no specs, no roadmap. `.claude/flow.json` records that; `/flow update` can upgrade it to the full workflow.

## Tech Stack
{{TECH_STACK: language and exact version, framework(s), storage, environment — one bullet each}}
- Never assume an unstated version or library.

## Codebase Map
{{MAP_ENTRIES: one bullet per module, directory or file that matters, each saying what it owns}}
- **`.claude/flow/for-harvest.md` is where notes for the flow skill go.** When a session learns something other repos should start with (a rule, a trap, a better way to do a kind of work), or I ask to have something raised at the next `/flow harvest`, add it there under a dated heading. Not anywhere else.
- Update this map when you add, move or rename something — it's what a fresh session reads first.

## Keep It Simple
- KISS. The goal is code that is **done, understandable, and works** — not production-grade or clever. AI tends to overdo complexity; don't. Reach for the simplest thing that fully solves the problem.
- **Security is the one exception to KISS — never do the bare minimum here.** Everything security-related must be done *fully and properly*, not just "right": secure coding practice (never leak tokens/secrets) **and** the implementation of things like login, auth, and session handling. Do those thoroughly.
{{HARD_REQUIREMENT: either "- The other hard requirement: never corrupt or wrongly modify <the real data/account>. Beyond security and that, favor simplicity over robustness — the rest just needs to be done right." or, with none, "- Beyond security, favor simplicity over robustness — the rest just needs to be done right."}}

## Code Hygiene
- **Comments explain *why*, not *what*** — most of the valuable ones record a failure that actually happened. Never strip them to "clean up".
- **Placeholders for personal identifiers in docs** — contact/sender names, Wi-Fi SSIDs, MAC addresses and the like. The repo, and anyone reading it, doesn't need them to understand anything.
{{PUBLIC_NOTE: if the repo is public, add: "- **The repo is public.** Never commit secrets, signing certificates or keys, {{what identifies the owner's setup here, as they listed it: real hostnames, device names, IPs, account names}}, **or any person's name** (the owner's included) **or personal relation** (a partner, family, a friend), in code, docs, specs, commit messages or test fixtures. Say "the owner" or name a role, never a person. Git's own author field is the one place a name has to be." For a private repo, drop this line.}}
- **TODOs stay rare** (aim for none), with zero `FIXME`/`HACK`/`XXX` and no commented-out code.

## Commands
{{OS_NOTE: if the repo is worked on from both Windows and macOS/Linux, add: "Commands below give a variant per OS where they differ — use the one for the OS you're running on."}}
- **Run:** {{RUN_COMMAND, or "none"}}
- **Dev port:** {{DEV_PORT, or "none"}}
- **Test:** {{TEST_COMMAND, or "none"}} — run it before telling me you're done, whenever there is one.
- **Slow commands carry a measured time.** Any command here that takes more than a few seconds (the suite, a mutation run, a build, a flash) says how long it took and when that was measured, e.g. "about 3 minutes (2026-10-14)". Time it the first time it runs, or after it changes a lot, and write it here.

<!-- flow:lite-tests — keep this section only if the repo has a Test command -->
## Tests
A test's whole value is whether it can **fail**. Ask of each test what a wrong implementation would have produced, and of each module what it produces that no test reads at all. Write expected values as literals, never read back off the code under test. Never weaken or delete a test to get a green run.
<!-- /flow:lite-tests -->

## Time Estimates
- **Estimate from measurements, never from how long a person would take.** Your sense of time comes from people working by hand, and you can't see how long your own turns take. Build an estimate from what's recorded: the measured times in *Commands*. Give two numbers: wall time, and my hands-on time (approvals, sudo, watching a device). Where nothing recorded covers the work yet, run `date` when you start and when you estimate, so you can see how far off you are and say so. I use estimates to judge whether something fits in this session, how long I need to be at hand, and sometimes how a whole step fits around my quota.

## No Assumptions & the Stop-and-Ask Rule
- Never assume behavior, versions, libraries, or intent I haven't stated. If something is undefined, ask.
- **Stop-and-ask (token reduction):** the moment you're unsure or catch yourself weighing alternatives, stop right there and ask — do not keep reasoning through the options first. Ask immediately, get my answer, then continue the train of thought.
- **One try, then ask.** If an approach doesn't work on the first attempt, stop and ask for direction. Do not try a second approach, and never layer hacky fixes (overrides, workarounds) to force something through. Surface the problem instead of digging deeper.
- Prefer asking me over reading large, token-expensive docs. Only open those if I point you to them or say broader context is needed.
- **What not to ask.** These are decided, so do them and say so in a line:
  - **Anything the repo, a command or a measurement can answer.** Look it up instead.
  - **Fixing what is plainly wrong or minor**: a test written wrong, a stale line in a doc that the code and its comment contradict, a typo. Fix it and list it in the report. Ask only when two things conflict and it isn't obvious which is right.

## When Asking Questions
- Always **number** questions (use sub-letters when nesting, e.g. 1, 2a, 2b) so I can reply item-by-item. This applies to any list I'll respond to point-by-point; plain prose replies don't need identifiers. Numbers run consecutively with no gaps: the app renders markdown lists sequentially, so a list numbered 40, 42, 43 shows up as 40, 41, 42 and my answers land on the wrong items. Re-asked leftovers get fresh consecutive numbers, never their old ones; sub-items stay letters inside a line, not a nested list.
- **Brief first, then ballot.** Findings, reasoning and recommendations go in prose *above* the numbered list; each numbered item is the decision itself, ideally one line.
- **Compressing a question moves its "why" up, never deletes it.** If a fact matters enough to state, it stays on the page — just above the list rather than inside it.
- **Mid-run questions go through the question tool.** When you stop partway through a run for one or two questions, ask them with the question tool so I get a notification. Long question batches stay as a numbered list in chat.
- **Commands go in the chat, never only in a doc.** I don't read specs, READMEs or tests, only the chat. Anything I have to run goes in the reply as the exact command, real paths filled in, one per fenced block, saying where to run it if it needs a TTY or my password. Docs still get updated, but they are never the delivery.
- **Text written beside the task list, the question tool or the wrap-up box never reaches me.** The desktop app draws those tools as their own interface and drops any text in the same message, with no way to open it. For the question tool and the wrap-up box, put the context in the tool itself (the question's own text, the recap); otherwise put it in a message of its own with no tool call. This is about where text goes, not when: say a thing when it's relevant, never hold it back for the end.
- **Never name a step, spec or branch by its letter alone.** I don't remember the roadmap's steps: whenever you mention another one, add a few words on what in it matters here.

## Session Names
- **Name the session.** Where the session has `mcp__ccd_session_mgmt__set_session_title` (the desktop app), a fix session renames itself at the start: `Fix: <short description>`, e.g. `Fix: blank cover images`; several issues in one session go in one title, separated by semicolons. Any other session not run through `/flow` names itself by its own judgement.

<!-- flow:modules — module sections are inserted here (frontend, external constraints, deploy, …) -->

## Git Workflow
<!-- flow:git -->
Solo repo. Warn *before* acting on any of these, then do whatever I decide:
1. **No committing to `main`** unless it's a tiny fix — say so first if you're about to.
2. **Commit only when I ask**, whole files at a time, in my name only — no Claude/AI co-author or attribution line. Just leave it out, don't mention that you did; say so only if you deviate.
3. **Don't push without being asked.** Merges into `main` are `git merge --ff-only`; if it can't fast-forward, stop and flag it.
<!-- /flow:git -->
