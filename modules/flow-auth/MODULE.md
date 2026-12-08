# Module: flow-auth

**Applies when** a web app has accounts of its own (sign-up, sign-in, second factors, machine tokens), or any part of it is reachable from outside the tailnet (public pages, a public API or MCP endpoint). **"Flow auth" is this module:** when Finn says "let's use flow auth for this project", he means add it (through `/flow update` in a set-up repo). Distilled from switchyard's step O (`FinnE145/switchyard`, `docs/specs/login-O.md`, the worked example for the accounts half) and from satura and tasksmcp on fe-pro (the public half).

## The standard code
The standard auth code lives in this module's `files/`: a core that doesn't depend on the web framework (the account logic and its SQLite schema and queries) and a thin layer per framework (the gate, cookies, pages). **It isn't there yet:** it is being extracted from switchyard (FastAPI), with a Flask layer for symr. Until it lands, a repo builds its own from switchyard's spec O and code, keeping the rules below, and setup says so in one line.

Once it's there:
- Setup copies the core and the repo's framework layer into the repo and names them in the Codebase Map.
- **The repo's copy is its own to customise.** Changes that only suit the project stay there; a fix or improvement that any project would want goes in `.claude/flow/for-harvest.md`, and `/flow harvest` diffs the repo's copy against `files/` to carry it back.
- **`/flow update` brings new versions of `files/` in**, like any module file: it diffs `files/` since the repo's stamp and proposes each change, merged around the repo's own customisations, never over them.

## What setup asks
- **Accounts:** none of its own (an outside sign-in, like tasksmcp's Google sign-in limited to Finn's address), one owner (switchyard: a sign-up page that disappears once the account exists), or open sign-up (satura).
- **With accounts:** the second factors and recovery (switchyard's default: password plus a TOTP or emailed code, a passkey on its own, recovery codes, and a reset command on the box as the last step); machine tokens and what their permissions cover; the mail provider and sender (`<name>@fmje.dev` through SMTP2GO, a send-only key per service; SMTP2GO's sender list is account-wide, so a service's key can send as the others until they get subaccounts).
- **Reachable from outside the tailnet?** Which part (the whole app, or named endpoints), and how (on fe-pro: `docker-fe-pro`'s public variant).

## What it adds
- **CLAUDE.md → Keep It Simple:** the security bullet ends "Here that includes everything in *Auth and public pages*."
- **CLAUDE.md**, a section at the `flow:modules` marker, with the half or halves that apply:
  "## Auth and public pages
  - **The gate is one middleware over the whole app, never a per-route check**, so a new route is gated by default and an unknown path answers exactly like a known one (401, or a redirect to sign-in for a page) before any 404. A test lists the gate's allowlist and checks every other route against it.
  - **Credentials are stored only in forms that are useless if read:** passwords as Argon2id, every random token, code and link as SHA-256, a second-factor secret encrypted with a key that is never in the database (so a backup can't produce codes). A raw token, code, password or secret never reaches a query, a log or a backup.
  - **Every use-once and try-limit is one UPDATE whose row count says who won**, so two racing requests can't both spend one code.
  - **A request with an `Authorization` header is decided by it alone, never by a cookie.** The origin check exempts bearer requests, so a bad bearer must not fall through to the browser's sign-in.
  - **Cross-site requests:** every request whose method isn't GET, HEAD or OPTIONS carries an `Origin` equal to the configured origin, or `Sec-Fetch-Site: same-origin`, or is refused; bearer requests are exempt. `SameSite=Lax` is the second layer. `Referrer-Policy: same-origin`, never `no-referrer`: browsers then send `Origin: null` on the app's own form posts, and the check refuses them.
  - **The sign-in cookie** is `HttpOnly`, `SameSite=Lax`, `Path=/`, and on HTTPS `Secure` with a `__Host-` name. Anything that refreshes it on every response skips a response that already sets it, or it undoes sign-out.
  - **`next` is followed only if it's a local path:** it starts with `/`, and not `//` or `/\`.
  - **Nothing reveals whether an account exists:** a wrong address and a wrong password get the same message and the same work, and \"forgot password\" answers the same for every address.
  - **Throttle, never lock out:** consecutive failures back off (doubling, capped, counted in the database so a restart doesn't reset them); no hard lockout of the owner. Every endpoint that sends mail has an hourly cap under the provider's daily limit.
  - **No refusal or failure is silent:** a failed send is shown on the page and logged (status, no content).
  - **One module sends mail**, and it never logs a code, link, key or body. Dev writes mail as files to an outbox, so sessions read codes without me, and never sends real mail; production refuses to start with an outbox set.
  - **One module creates accounts. Recovery's last step is a command I run on the box**, never reachable through the web or by an agent.
  - **A fresh second factor** (in the last 10 minutes) guards changing a credential or making a token. Making things safer (revoking, signing out) never needs one.
  - **Security emails** (password changed, a factor added or removed, a token made, a recovery code used, the reset run) are the one mail sent unasked. The action never waits on them or fails because of them.
  - **Startup refuses bad config:** in production a missing origin, key file or mail key, or an outbox set.
  - **Nothing goes public before its authentication works** on the deployed app. What answers without signing in is a short list (health, the sign-in pages, a privacy page) and a test keeps it that short.
  - **A public service's secrets are made or typed on the box, never seen by the agent:** a script asks for them with `read -s` and writes them to the env file."
  The bullets up to "Startup refuses bad config" are the accounts half; the last two are the public half. With an outside sign-in and no accounts, keep the gate, the `Authorization`, cross-site and `next` bullets, and the public half.
- **CLAUDE.md → Codebase Map:** a bullet for each auth module with its invariant: the gate (one middleware), the account logic (runs no SQL, renders nothing), the only module that sends mail, the only one that creates accounts, the reset command (run only as a command, never imported by the app).
- **CLAUDE.md → Tech Stack:** the auth libraries, pinned to the exact versions current at setup (switchyard's Python set: `argon2-cffi`, `pyotp`, `webauthn`, `segno`, `cryptography`, `httpx` for the mail API).
- **With `fe-pro`:** on the box, recovery's command is run by Finn with `docker compose … exec`, and `stackctl` never gains an `exec` verb for the stack, which would put it in an agent's reach. Going public uses `docker-fe-pro`'s public variant.
