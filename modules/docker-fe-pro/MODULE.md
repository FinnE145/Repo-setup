# Module: docker-fe-pro

**Applies when** the project is deployed to `fe-pro`, the owner's home server, as a Docker stack. Distilled from Symr's hosting step, which is the worked example.

**Requires the `fe-pro` module**, which carries the machine-wide rules (read `SERVER.md` first and keep it updated, UTC, `sudo` is the owner's, through `run-reviewed` from a checkout on the box). Setup adds both.

## The stack conventions this module relies on
**`~/SERVER.md` on `fe-pro` is authoritative over this summary.** Before writing any deploy file, read it (as the `fe-pro` section of CLAUDE.md says) and trust it wherever it disagrees with the list below.
- Ubuntu 26.04 LTS, reached over Tailscale as `fe-pro`. The owner's user `finne` is uid:gid `1000:1000` and in the `docker` group, which makes it root-equivalent — so **no service runs as 1000**.
- **One directory per service: `/srv/stacks/<name>/`**, holding `repo/` (the git clone), `<name>.env` (mode 600, never in git) and `data/` (bind-mounted to `/data` in the container). Creating it is the one `sudo` step. The stack directory is `finne`-owned so deploys never need `sudo`; `data/` belongs to the service's account.
- **The service's account** (SERVER.md, "Accounts"): **`svc` (2003) by default.** Setup proposes a new account instead — and asks the owner — when the service holds a credential the other `svc` services must not read, needs a group that opens hardware or a system interface, is reachable from the internet or runs other people's code, or is one of a family that shares secrets only among itself. SERVER.md has the full rule and how to make one. Never 1000, `agent` or root.
- A service built from source keeps its compose file in `repo/deploy/`, versioned with the code it builds — not at the stack root, where it would be a second copy free to disagree with git.
- Docker's `data-root` is on `/srv`; containers run `restart: unless-stopped`.
- **Caddy** is a machine-level stack at `/srv/stacks/caddy/` (not this repo's). It binds **only the tailnet interface** and gets Let's Encrypt certs via Cloudflare DNS-01. A service is exposed by adding a site block to its `Caddyfile` and an `A` record `<sub>.fmje.dev` → the tailnet IP (DNS-only, never proxied).
- Backups go on the OS drive under `/var/backups/<name>/`; hosted material lives on `/srv`.

## Security model — read before changing any bind
- The container publishes to **loopback only** (`127.0.0.1:<port>:<port>`), never `0.0.0.0`. A loopback publish also sidesteps Docker writing iptables rules that bypass the firewall.
- An app with no login of its own is acceptable **only because Tailscale is the boundary**. **The tripwire:** the moment the app is reachable from anything outside the tailnet — a port forward, a proxied DNS record, Caddy bound wider than the tailnet IP, `tailscale funnel`, sharing it with anyone — real authentication becomes a prerequisite, its own roadmap step, not a follow-up. That step adds the `flow-auth` module and goes public the way below.

## The public variant
How a stack goes public on fe-pro, the way satura and tasksmcp did (`/srv/fe-pro/services/satura.md` and `tasksmcp.md`; `network.md` is authoritative for the firewall rules). Only with `flow-auth`, and only once its authentication works on the deployed app.
- **A cloudflared tunnel container beside the app**, on the stack's own Docker network with pinned `ipv4_address`es (the firewall rules key on them), and **nothing published on the host**. A locally managed tunnel whose ingress names only the app (everything else 404), its credentials `tunnel.json` at the stack root (65532, 400), run with `--protocol http2`: QUIC from fe-pro to Cloudflare times out every 20–30 s, and a request landing in a reconnect gets a 502. **Only one machine may run a tunnel:** a second connector takes half the traffic.
- **Firewall rules for both containers**, added to `network.md`'s table in the same change: the tunnel reaches only the app and the internet; the app starts no connection unless it needs one (satura: none; tasksmcp: the internet only), and never one into a private range. Each is checked from inside its container at install.
- **Its own account** (SERVER.md *Accounts*, reason 3), a read-only root filesystem, `cap_drop: ALL`, `no-new-privileges`, only `/data` writable.
- **With `Secure` cookies, Cloudflare's "Always Use HTTPS" stays on** for the domain, or a sign-in over `http://` silently fails.
- **Never Cloudflare Access in front of an OAuth endpoint:** it breaks OAuth discovery (tasksmcp).
- **Secrets** (the app's key, the mail key, the tunnel's credentials) are made or typed on the box and never seen by the agent; with the checkout on fe-pro, the `run-reviewed` script asks for them with `read -s` (`run-reviewed` logs only stdout and stderr).
- **SERVER.md's index row says "public"** and how it's signed into.
- Part of an app can go public while the rest stays on the tailnet (switchyard's planned claude.ai endpoint): the spec lists the public paths, the tunnel's ingress rules take a `path` to name only those, and the app's gate still refuses everything else from outside.

## What setup asks
- **The account** it runs as: `svc` unless one of the reasons above applies. If one does, say which and propose a name (and the next free uid from SERVER.md); the owner decides. Fills `{{ACCOUNT}}`/`{{UID}}`.
- The service name (used for `/srv/stacks/<name>/`, the container and the `<name>.fmje.dev` subdomain).
- The container port. The owner's convention: a service takes **456x0**, with **456x1** for its second port (dev, or a second listener); only when none is free, 457xx. Check a candidate against `ss -ltn` on the box and every file in `/srv/fe-pro/` (plans and registered redirect URIs reserve ports too, and nothing listens on those), not only SERVER.md's index.
- A **health endpoint**: one that does no work and makes no outbound request (e.g. a login route that only builds a redirect), with its expected status code.
- Whether the app keeps a SQLite database worth backing up (adds the backup files). Backups stay on fe-pro's OS drive (`/var/backups/<name>/`); pulling the newest one to the laptop on deploy is an option the owner doesn't usually take, so offer it rather than ask it (and with it, that laptop's hostname).
- Whether any of it is reachable from outside the tailnet. If so, it adds `flow-auth` and the public variant above, and setup asks which paths.
- Whether the server runs in-process background state (job locks, workers, singletons). If so, the production server must be **single-process** — say so in the Codebase Map.

## What it adds
- **Files** from `files/deploy/`, with the `{{…}}` values filled: `Dockerfile` (Python-shaped; adapt the base image and install step for another stack, keeping the exact-patch pin, the service account's uid and the root-owned `/app`), `docker-compose.yml`, `app.env.example` (renamed `<name>.env.example`), `deploy.sh`, `bootstrap.md`, and — with a SQLite database — `backup.sh`, `backup.service`, `backup.timer` (renamed `<name>-backup.*`).
- **`deploy.sh` runs where the checkout is.** With the main checkout on the laptop it runs there and reaches the box over `ssh fe-pro` (on Windows, from Git Bash or WSL). **With the main checkout on fe-pro** (the `fe-pro` module's answer), it runs on the box as `finne` with no `ssh`: drop the `ssh "$HOST"` wrappers and the backup-pull block.
- **`bootstrap.md`'s commands are bare commands** for the owner to run as `finne` in a shell already on fe-pro, never wrapped in `ssh` (the owner's standing rule for commands on the server). With a new account, it gains a step before the stack directory that makes it (SERVER.md, *Accounts*, has the commands).
- **With the main checkout on fe-pro, the `sudo` steps become one `run-reviewed` script** (the `fe-pro` section's rules), not commands to paste. The agent writes it to `/srv/fe-pro/review/<name>-bootstrap.sh` at the first deploy, pinned to the commit it tested; it makes the account and the stack and backup directories, clones the repo as `finne`, installs the backup units, then starts the stack and checks it (the service's uid, the loopback-only bind, the health endpoint directly and through Caddy, one backup run), stopping the stack on a failed check. `bootstrap.md` drops its "deliberately not a script" line, lists in order what the script does, and gives the command (`run-reviewed -s /srv/fe-pro/review/<name>-bootstrap.sh`); the Cloudflare record stays a step of its own for the owner. Switchyard's `deploy/bootstrap.md` is the worked example.
- **CLAUDE.md → Commands:** `Deploy: deploy/deploy.sh — run {{from the laptop | on fe-pro, as the owner}} after a branch is merged to main and pushed. One-time server setup is deploy/bootstrap.md.`
- **CLAUDE.md → Codebase Map:** a `deploy/` bullet, including the loopback-only rule and the tripwire above in one line each.
- **A `.gitattributes` line `*.sh text eol=lf`** — a repo checked out on Windows would otherwise give `deploy.sh` and `backup.sh` CRLF line endings, and they then fail on the server.
- **A `.dockerignore`** excluding `.git`, the venv, local data, databases and caches — so nothing local or secret is baked into the image.
- **Two copies of the data, one of them real.** Once deployed, the server's data is the source of truth and the laptop's is dev scratch; there is no laptop → server direction. Record that in CLAUDE.md's Overview.
