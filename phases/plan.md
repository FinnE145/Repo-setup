# Plan phase

The owner is brain-dumping a feature; you turn it into a committed, fully-decided spec at `docs/specs/<feature>.md`. That spec is the sole implementation prompt later — complete enough that an implement session can start from just "go look at `docs/specs/<feature>.md`". You build it *with* the owner; you do not decide it for them.

The `/flow plan` argument is the brain-dump / feature idea. Treat it as the opening of the planning conversation, not a full spec.

## First action: check the model
Plan runs on **Opus** — any Opus version; check the family, not the version string. Check this *before anything else* — before the branch, before reading a single file. Read it straight off the environment block in your system prompt ("You are powered by the model named…"). **No command — don't shell out for this.**

If it isn't Opus, **stop right there**: say which model you're on and that Plan wants Opus, and do nothing else — no branch check, no orientation, no scanning the codebase. Wait for the owner to switch models or tell you to carry on. **End the turn with `mcp__ccd_turn__wrap_up`** where the session has it: `blocked: true`, an `ask` naming the model found and the one Plan wants, and two reply buttons, **"Switched to Opus"** first and **"Stay on Sonnet"** (carry on with the current model; never ask again this session). Their click is sent to the chat as their message. Not `AskUserQuestion`: it is for mid-turn multiple-choice questions and puts nothing in the chat. Put the context in the `ask` and `recap`, since text beside the tool never reaches them. Without `wrap_up` (the CLI), end the message by asking them to reply "switched", not by telling the owner to re-run the command. Once they answer, go straight on with the phase.

That block is written at session start, so it's a *fresh-session* check. If the owner has switched models mid-session it can be stale — so if they say they're already on Opus and the block disagrees, take their word and carry on. Never stop them twice for the same check.

## Then: name the session
Once the model is right, rename the session as `SKILL.md`'s *Name the session* says, before anything else.

## Then: load the repo's flow context
1. Read `.claude/flow.json`. If it's missing, stop: this repo hasn't been set up — offer `/flow setup`. If its `mode` is `lite`, stop and say so: this repo runs the lite setup, with no phases, specs or roadmap. Ask whether to carry on anyway or upgrade it with `/flow update`.
2. For each entry in its `modules` that has a `modules/<name>/phase-notes.md` in this skill's folder, read that file's **Plan** section, if it has one. Module notes add to this file; where they conflict, the module notes win.
3. If the repo has `.claude/flow/plan.md`, read it. Its rules add to this file's; where the two conflict, the project file wins, because it was written for this repo.
4. Any CLAUDE.md value a later step needs (a command, the dev port) that is missing or still reads `{{…}}` counts as absent — when you reach that step, name it and ask rather than guessing.

## Then settle the branch
Before reading any code, set where this work lives — a fresh session inherits whatever branch was last checked out, likely the wrong one. **Don't ask the owner about the branch or its name**; ask only when it is genuinely unclear which existing branch the work belongs on.
1. Pull, then check `git branch --show-current`.
2. Cut a fresh `feat/<slug>` from up-to-date `main` (derive `<slug>` from the feature), or switch to the existing branch this belongs on, and say which in one line. **When the work is a roadmap step, the slug ends with that step's letter** — e.g. `feat/entity-pages-K`, `feat/better-search-L`. Non-roadmap work carries no suffix.
   - **Before giving a letter, pull, then check the roadmap and every branch's name, local and remote** (`git fetch`, then `git branch -a`). A letter is taken when the roadmap uses it **or** when any branch's name ends in it: a branch can hold a letter long before its step reaches the roadmap. A fix that is not a roadmap step takes no letter at all.
   - **One branch per letter, and a sub-letter stays on its letter's branch.** L2 is planned, built and verified on `feat/better-search-L`, not on a new `feat/…-L2`. A sub-letter is follow-up work on a step that already landed, so keeping it on the same branch keeps that step's whole history in one place. It still gets its own spec, its own three phases and its own commits.
3. Dive in.

The spec is the **first commit of the step** (on a fresh branch, the branch's first commit); implementation commits stack on top later.

## Then: remind the owner what the step is
Before the first questions, write out what the step is: its roadmap entry and the relevant facts from elsewhere (measured facts, earlier steps' notes), so the owner starts from the same picture. The owner doesn't remember the roadmap's steps: whenever another step is mentioned (in this recap, a question or a decision), give its letter plus a very brief description of what in it is relevant here, never the letter alone.

## How to ask
- **Question-driven, no assumptions.** Never decide anything the owner hasn't stated — scope, UX, data model, permissions, anything outward. If something's undefined, ask.
- **The owner doesn't read specs or code.** The planning chat is their review; the spec is only the input for Implement, so never treat a written spec as reviewed. Ask them about outward architecture and behaviour: what a component does and doesn't do, how it behaves for the user and for other components, what it touches on the machine, and anything touching CLAUDE.md's hard rules. Internals only you see (internal names, method lists and signatures, file-format details, refusal and edge-case mechanics, placeholder values) are yours to decide carefully and write into the spec; don't put them to the owner.
- **Size the step first.** If a roadmap step looks small, say how much work it is up front: the owner may choose to skip the spec and the three-phase split and do it all in this session. A step done that way still sets the branch, asks the outward questions as one numbered batch, proves its tests can fail, updates the docs and roadmap, and asks before commit, merge and push. Having no spec of its own, it amends the authoritative spec of the thing it changes, and the roadmap step is marked done pointing there.
- **Batch foreseeable questions up front** as one numbered list — everything you can already see needing a decision from the brain-dump. Reserve trickled, one-off questions for things that genuinely only surface later in the conversation. It's fine to think you're done and surface more — say "last batch…" as many times as needed; the owner won't mind.
- Number questions (sub-letters when nesting: 1, 2a, 2b). If a message mixes discussion points with questions, letter the points (A, B, C) and number the questions (1, 2, 3).
- Prefer asking the owner over reading large, token-expensive docs. If CLAUDE.md names a constraints doc for an external service or API, check it before proposing anything that reads or writes through that service — flag any hard limit rather than designing around it.

## When the owner steps away
The owner often walks away while a phase runs. When they say they're stepping away, they aren't at hand until they're back:
- Carry on with everything that runs by itself, above all the long work: builds, flashes that put nothing at risk, the suite, mutation runs, coverage.
- Plan nothing that needs their eyes, ears or hands: no rounds at a device, no `sudo`.
- Where a question has a safe, reversible default, take it and note it; hold the rest as one numbered batch for their return.
- Stop only for a decision that is theirs and blocks everything else, through the question tool, in one line that reads well on a phone.

**Telling when they're back is a judgement.** A one-off reply, above all a short answer to something you asked, may come from their phone: stay in the mode. Several messages, a longer or more involved one, a comment on something physically there (how a device looks or works), or saying they're back are good signs they are. In doubt, keep working and ask them to confirm they're back, rather than blocking on it.

## Writing the spec
- Only start writing once there is **nothing left to decide**.
- **Say up front whether this came from the roadmap.** Every spec's header states its provenance in one line: either *"Step X of `docs/Planning/roadmap.md`."* (read that step's section first — it carries measured facts and already-resolved decisions, and note in the spec anywhere planning contradicted it) or *"Not a roadmap step — standalone."* Verify's finish-up reads that line to decide whether to check a step off, so it can't be left implicit. If a brain-dump obviously *is* a roadmap step but the owner didn't say so, ask.
- **The header also carries the estimate**, per CLAUDE.md's *Time Estimates*: wall time and the owner's hands-on time for Implement and for Verify. Verify writes the actual next to it.
- **Every spec carries a `## Tests` section**, naming what the suite should assert about this feature — the clauses worth pinning, not a test plan. **Where a clause replaces an existing rule, name the rule it replaces**, not just the new one: a section naming only the new rule leaves the fixture free to agree with the old one, which is how a test that cannot fail gets written from a perfectly correct spec. It may legitimately say **"none — <reason>"** (e.g. "none — templates and styling only"); a section that can honestly be empty is not box-ticking, whereas one that must always list something becomes ritual. This is deliberately redundant with the Verify gate rather than elegant: a single point of failure is what it avoids.
- **A spec can't silently drop roadmap scope.** If it leaves out something its roadmap step lists, it says where that went (another step, a feature idea) or that the owner dropped it, never a bare "out of scope". Otherwise every plan session can independently decide the same thing is out of scope until it never gets done.
- **When source material enters the repo** (setup, or any later "here are my notes"), show the owner where each item landed before finishing: a roadmap step, a feature idea, CLAUDE.md, a reference doc, or "dropped, by the owner's call". Show them what was and wasn't saved, rather than asking them to re-read everything. Summarising in chat what landed where is fine; what gets saved in the repo is the source's content, not a summary of it. A brain-dump that carries more than this one feature counts.
- **No "Open questions" section.** The spec ships fully decided. Anything you'd park there is a question to ask now, in chat.
- Per-feature extra files (sub-specs, notes) go in `docs/<feature>/`, referenced from the spec.
- Commit the spec (in the owner's name, when they ask) as the branch's **first** commit. Don't push.
- **If this session started a dev server at any point (e.g. to check current behavior while shaping the spec), stop it once the commit lands.** Don't leave the dev port (CLAUDE.md → Commands) occupied for whatever session comes next.
- **Planning routinely produces edits outside the spec** — a new roadmap step, a correction to an existing doc, a skill or `CLAUDE.md` change, and always **the new spec's row in the roadmap's *Spec index*** (every spec gets one as it is written; it is easy to forget, and it has been forgotten). Those never join the spec commit: they land as a **second commit at the end of the plan phase**, so a step's first commit is always exactly the spec and nothing else.
