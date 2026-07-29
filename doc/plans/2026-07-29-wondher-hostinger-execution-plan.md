# Wondher Digital LTDA — Hostinger VPS Execution Plan

Status: Final execution plan (pre-purchase gate)
Date: 2026-07-29
Owner: Brian Mendes (Wondher Digital LTDA, GitHub user `wondher`)
Supersedes: `doc/plans/2026-07-29-wondher-fork-vps-deploy.md` (Phase 2/3 sections). The roadmap and fork plan stay valid; this doc replaces the VPS execution detail with the concrete Hostinger + all-in-one-VPS decisions.

## 1. Purpose

A single concrete, ordered, pre-purchase checklist Brian can follow to bring up a secure self-hosted Paperclip on a Hostinger VPS, alongside Supabase self-hosted, his website, and a multi-vendor AI agent team (Crush/Hyper Charm + Z.ai GLM). This document exists so Brian can verify the plan before paying for the VPS.

## 2. Locked Decisions

| Decision | Value | Rationale |
|---|---|---|
| VPS provider | Hostinger (domain `wondher.io` already there) | Centralize billing + DNS; low latency to Brazil |
| VPS specs | Start 8 GB, **plan to scale to 16 GB** | 8 GB is the floor with Supabase; 16 GB gives real headroom once agents run |
| OS | Ubuntu 22.04 LTS (or Debian 12) | Both CloudPanel-supported; Paperclip Dockerfile is Debian-based |
| Domain | `wondher.io` (+ subdomains) | Owned at Hostinger |
| Reverse proxy / SSL | CloudPanel (nginx + Let's Encrypt auto-renew) | Manages all public hostnames + certs in one panel |
| Database | Supabase self-hosted (Postgres) | User decision; kept even with RAM cost |
| Paperclip auth mode | `authenticated/private` | Login required, private-network trust |
| AI providers | Crush (Hyper Charm CLI) + Z.ai GLM Coding Plan | Multi-vendor agent team |
| SSH | Key-only (Brian's key already registered at Hostinger) | No password SSH |
| Codebase | `wondher/paperclip` fork | Company-owned; merges only here, never upstream `paperclipai/paperclip` |

## 3. Honest Compatibility Assessment

Each claim below is verified, not assumed.

### 3.1 Runs on Hostinger VPS

| Component | Verified? | Evidence |
|---|---|---|
| Paperclip | ✅ | `Dockerfile` base `node:lts-trixie-slim` (Debian); runs on any Linux |
| Supabase self-hosted | ✅ | Docker; Hostinger KVM VPS supports Docker natively |
| CloudPanel | ✅ | Officially supports Ubuntu 22.04 / Debian 12 |
| Crush CLI | ✅ | `npm install -g @charmland/crush`; Go binary, runs on Linux |
| Z.ai | ✅ | HTTP API gateway; no local runtime needed |

### 3.2 The AI Agent Stack — Critical Finding

**Paperclip has NO native "crush_local" or "zai_local" adapter.** Verified in `server/src/adapters/builtin-adapter-types.ts`. The built-in types are:

```
acpx_local, claude_local, codex_local, cursor_cloud, cursor,
gemini_local, grok_local, hermes_gateway, hermes_local,
openclaw_gateway, opencode_local, pi_local, process, http
```

**This is not a blocker, but it changes the work.** Two integration paths:

| Path | For | How | Effort |
|---|---|---|---|
| **`process` adapter** | Crush (CLI agent) | Configure agent with `adapterType: "process"` + command template invoking `crush`. Paperclip spawns it like any local CLI. | Low config, no code |
| **`http` adapter** | Z.ai / Hyper (gateway) | Configure agent with `adapterType: "http"` + endpoint/auth. Paperclip calls the gateway per heartbeat. | Low config, no code |
| Use built-in `claude_local`/`codex_local` pointed at Z.ai endpoint | Claude Code/Codex CLI configured to use Z.ai GLM backend | Z.ai's GLM Coding Plan integrates with Claude Code/Cline. Reuse existing adapters. | Lowest |

**Recommendation:** for Z.ai, the lowest-effort path is to configure the existing `claude_local` and `codex_local` adapters' CLI to point at Z.ai's GLM endpoint (Z.ai documents this integration). For Crush, use the generic `process` adapter. No custom adapter code needed for a first deployment.

**Known Z.ai auth caveat:** a [reported issue](https://github.com/NousResearch/hermes-agent/issues/4167) shows standard Z.ai API keys can lack the scope required by some agent frameworks that mint their own agent keys. Workaround (documented in the issue): call Z.ai directly via API rather than relying on agent-key minting. This affects the `hermes_*` adapters more than `claude_local`/`codex_local`, but worth knowing before debugging auth.

### 3.3 RAM Budget (honest, with Supabase kept)

| Component | RAM | Notes |
|---|---|---|
| OS + Docker daemon | ~1 GB | |
| CloudPanel (nginx + PHP-FPM + MySQL) | ~0.5–1 GB | MySQL/PHP mostly idle if unused |
| Supabase self-hosted (all 10+ containers) | ~3–4 GB | Kong + Analytics are heavy |
| Paperclip server | ~1 GB | |
| Website | ~0.3–1 GB | Depends on stack (static/PHP/Node) |
| Crush CLI per active agent | ~0.5–1 GB each | Spikes during heartbeats |
| **Baseline (idle, no agents running)** | **~6–7 GB** | Fits in 8 GB |
| **With 1–2 Crush agents active** | **~7–9 GB** | **At or over 8 GB ceiling** |

**Verdict:** 8 GB boots and idles fine. It will strain the first time multiple agents run concurrently alongside the site. **Plan the deployment so scaling the VPS to 16 GB is a one-click Hostinger action, not a migration.** Use the monitoring in Phase 4 to catch pressure before it bites.

## 4. Architecture

```
                 wondher.io (Hostinger DNS)
                       │
       ┌───────────────┼───────────────┬─────────────────┐
       ▼               ▼               ▼                 ▼
  paperclip.       app.           db.              panel.
  wondher.io       wondher.io     wondher.io       wondher.io
   (UI+API)        (your site)    (Supabase        (CloudPanel
                                  Studio)           admin)
       │               │               │
       ▼               ▼               ▼
  ┌──────────────────────────────────────────────────────┐
  │ CloudPanel nginx :80/:443  (Let's Encrypt auto-TLS)  │
  └──────────────────────────────────────────────────────┘
       │                              │
       ▼ (rev proxy 127.0.0.1:3100)   ▼ (rev proxy 127.0.0.1:8000)
  ┌──────────────┐              ┌──────────────────────┐
  │  Paperclip   │  DATABASE_   │  Supabase self-host  │
  │  (Docker)    │──URL────────▶│  Postgres :5432      │
  │  + Crush CLI │              │  (internal net)      │
  │  + Claude/   │              │                      │
  │    Codex CLI │              │                      │
  │  → Z.ai/Hyper│              │                      │
  └──────────────┘              └──────────────────────┘
```

**Subdomains (all via CloudPanel reverse-proxy vhosts, all auto-HTTPS):**
- `paperclip.wondher.io` → Paperclip UI + API
- `app.wondher.io` (or `wondher.io` apex) → your website
- `db.wondher.io` → Supabase Studio (**IP-allowlist or basic-auth** — never public-open)
- `panel.wondher.io` → CloudPanel admin (**IP-allowlist** — 8443)

## 5. Execution Phases

Ordered. Do not advance until each phase's exit criteria pass.

### Phase A — Buy & Harden VPS (before installing anything)

1. **Purchase** Hostinger KVM VPS, Ubuntu 22.04 LTS. Start at 8 GB if budget-tight, **16 GB recommended** given Section 3.3.
2. Point `wondher.io` A record → VPS IP (done via Hostinger hPanel DNS if domain is there).
3. SSH in with the key Brian already registered:
   ```sh
   ssh root@<vps-ip>   # first login
   ```
4. Create non-root sudo user, disable root + password SSH:
   ```sh
   adduser wondher && usermod -aG sudo wondher
   mkdir -p /home/wondher/.ssh && cp ~/.ssh/authorized_keys /home/wondher/.ssh/
   chown -R wondher:wondher /home/wondher/.ssh && chmod 700 /home/wondher/.ssh && chmod 600 /home/wondher/.ssh/authorized_keys
   # Edit /etc/ssh/sshd_config: PermitRootLogin no, PasswordAuthentication no
   systemctl restart sshd
   ```
5. Baseline firewall + intrusion protection:
   ```sh
   sudo apt update && sudo apt -y full-upgrade
   sudo apt install -y ufw fail2ban unattended-upgrades curl ca-certificates
   sudo ufw default deny incoming && sudo ufw default allow outgoing
   sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
   sudo ufw enable
   sudo dpkg-reconfigure -plow unattended-upgrades
   ```

**Exit criteria:** `ssh wondher@<vps-ip>` works with key; root login refused; `ufw status` shows only 22/80/443; `fail2ban` running.

### Phase B — Install CloudPanel + DNS + TLS

1. Install CloudPanel (use the official installer current at install time from cloudpanel.io for Ubuntu 22.04).
2. Browse `https://<vps-ip>:8443`, complete CloudPanel first-run (set admin password).
3. In CloudPanel, create 4 reverse-proxy vhosts (domain → localhost port). Configure each with Let's Encrypt SSL:
   - `paperclip.wondher.io` → `http://127.0.0.1:3100`
   - `app.wondher.io` (or apex) → your site's port
   - `db.wondher.io` → `http://127.0.0.1:8000` (Supabase Studio) — **add CloudPanel basic-auth + IP allowlist**
   - `panel.wondher.io` → `http://127.0.0.1:8443` — **IP allowlist only**

**Exit criteria:** all 4 subdomains resolve; CloudPanel certs issued (green lock); `curl https://paperclip.wondher.io` returns 502 (expected — Paperclip not up yet).

### Phase C — Install Docker + Supabase

1. Install Docker Engine + Compose plugin:
   ```sh
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker wondher
   # log out and back in for the group change
   ```
2. Deploy Supabase self-hosted:
   ```sh
   git clone --depth 1 https://github.com/supabase/supabase ~/supabase
   cd ~/supabase/docker
   cp .env.example .env
   # Edit .env per Supabase docs: strong POSTGRES_PASSWORD, JWT_SECRET,
   # generate ANON_KEY + SERVICE_ROLE_KEY from the JWT_SECRET
   docker compose up -d
   docker compose ps   # all services healthy
   ```
3. Create the Paperclip database + required extensions:
   ```sh
   docker compose exec db psql -U postgres -c "CREATE DATABASE paperclip;"
   docker compose exec db psql -U postgres -d paperclip -c \
     "CREATE EXTENSION IF NOT EXISTS pg_trgm; CREATE EXTENSION IF NOT EXISTS fuzzystrmatch;"
   ```
4. Wire Supabase Studio to `db.wondher.io` (CloudPanel vhost from Phase B). Confirm it loads behind basic-auth.

**Exit criteria:** `docker compose ps` healthy; `psql` into `paperclip` DB succeeds; extensions confirmed; Studio reachable at `https://db.wondher.io` behind auth.

### Phase D — Deploy Paperclip + Seed

1. Clone the Wondher fork on the VPS:
   ```sh
   git clone https://github.com/wondher/paperclip.git ~/paperclip
   cd ~/paperclip
   ```
2. Create env file (chmod 600, never committed):
   ```sh
   install -m 600 /dev/null ~/paperclip.env
   # DATABASE_URL: use the Supabase db service name on the shared Docker network
   #   (e.g. postgres://postgres:<PWD>@db:5432/paperclip) — NOT 127.0.0.1
   # BETTER_AUTH_SECRET=$(openssl rand -hex 32)
   # PAPERCLIP_TOOL_ACTION_SIGNING_SECRET=$(openssl rand -hex 32)
   # PAPERCLIP_PUBLIC_URL=https://paperclip.wondher.io
   # PAPERCLIP_DEPLOYMENT_MODE=authenticated
   # PAPERCLIP_DEPLOYMENT_EXPOSURE=private
   # PAPERCLIP_SECRETS_STRICT_MODE=true
   ```
3. Create `docker/docker-compose.wondher.yml` (no `db` service — Supabase owns Postgres; both Compose projects share the `wondher-net` external network):
   ```yaml
   networks:
     wondher-net:
       external: true
   services:
     server:
       build: { context: .., dockerfile: Dockerfile }
       networks: [ wondher-net ]
       ports: [ "127.0.0.1:3100:3100" ]
       env_file: [ "/home/wondher/paperclip.env" ]   # absolute path; Compose does not expand ~ 
       environment:
         DATABASE_URL: ${DATABASE_URL}
         PORT: "3100"
         SERVE_UI: "true"
       volumes: [ "paperclip-data:/paperclip" ]
       restart: unless-stopped
   volumes:
     paperclip-data:
   ```
4. Create the shared network and bring Paperclip up:
   ```sh
   docker network create wondher-net
   # Add `networks: [wondher-net]` to Supabase's db service in ~/supabase/docker/docker-compose.yml
   #   (or expose Postgres 127.0.0.1:5432 and use host.docker.internal as a fallback)
   docker compose -f docker/docker-compose.wondher.yml --env-file ~/paperclip.env up -d --build
   ```
5. Smoke test through the public URL:
   ```sh
   curl -I https://paperclip.wondher.io/api/health   # expect 200 {"status":"ok"}
   ```
6. Run doctor from the VPS clone:
   ```sh
   pnpm install --frozen-lockfile
   pnpm paperclipai doctor
   ```
7. Bootstrap first admin (browser claim flow, `authenticated/private` supports it) or CLI fallback:
   ```sh
   pnpm paperclipai auth bootstrap-ceo
   ```
8. (Optional) Seed from the local Phase-1 backup:
   ```sh
   # scp the local backup to the VPS, then restore into Supabase Postgres
   docker compose -f ~/supabase/docker/docker-compose.yml exec -T db \
     psql -U postgres -d paperclip < /tmp/paperclip-seed.sql
   ```

**Exit criteria:** `https://paperclip.wondher.io` loads UI over HTTPS; login works; first admin claimed; `doctor` clean; one heartbeat run completes against Supabase Postgres.

### Phase E — Configure the AI Agent Team

This is where the multi-vendor agent team comes alive. Three configurations:

1. **Z.ai GLM via existing Claude Code / Codex adapters (lowest effort):**
   - Install `claude` and `codex` CLIs in the Paperclip container (the `Dockerfile` already installs them globally).
   - Point each CLI at Z.ai's GLM Coding Plan endpoint (Z.ai documents the env vars: base URL + API key).
   - Configure Paperclip agents with `adapterType: claude_local` / `codex_local` as usual.
   - Set the Z.ai key as a secret (strict mode) rather than inline env.

2. **Crush (Hyper Charm) via generic `process` adapter:**
   - Install Crush in the container: `npm install -g @charmland/crush`.
   - Configure a Paperclip agent with `adapterType: "process"`, command template invoking `crush` with the issue prompt.
   - Hyper subscription credentials go in as secrets.

3. **Z.ai direct via `http` adapter (if CLI integration hits the known auth bug):**
   - Configure `adapterType: "http"` with the Z.ai API endpoint + key. Bypasses agent-key minting.

**Exit criteria:** at least one agent from each provider (Z.ai-backed Claude/Codex + Crush) completes a real heartbeat run on the VPS; cost events appear in the dashboard.

### Phase F — Operate, Monitor, Back Up

- **Backups:** keep Paperclip's built-in DB timer (`paperclipai configure --section database`); add daily offsite of Supabase Postgres dumps (Hostinger has object storage, or Borgbase); monthly restore drill.
- **Monitoring:** Uptime Kuma (can run as another Docker container) hitting `/api/health`; alert on stale-backup marker; alert on `lostRunIds` in `$PAPERCLIP_HOME/hot-restart-report.json`.
- **RAM alerting:** set an alert at 75% RAM sustained — that's the early-warning that you need to scale 8 GB → 16 GB.
- **Updates:** pin to `wondher/paperclip` tags; use the hot-restart flow (`request-hot-restart.ts`) for near-zero-downtime rebuilds; pin Supabase versions (never `latest`).
- **Runbook:** deploy, hot-restart, rollback, restore, secret rotation, security-advisory response. Link from this doc.
- **Security advisories:** use the `deal-with-security-advisory` skill; do not patch unilaterally.

**Exit criteria (ongoing):** first restore drill passes; runbook linked; monitoring green 2 weeks; RAM headroom confirmed or scaled.

## 6. Pre-Purchase Verification Checklist

Before Brian pays, confirm each:

- [ ] This plan is reviewed and approved
- [ ] VPS size decision made: **8 GB (tight) vs 16 GB (recommended)** per Section 3.3
- [ ] 4 subdomains planned: `paperclip.`, `app.`, `db.`, `panel.` `.wondher.io`
- [ ] SSH key confirmed registered at Hostinger
- [ ] AI provider credentials in hand: Z.ai GLM Coding Plan key + Hyper/Charm subscription
- [ ] Acceptance that Crush/Z.ai run via `process`/`http` generic adapters (no native buttons) — Section 3.2

## 7. Risks (Updated)

| Risk | Mitigation |
|---|---|
| 8 GB RAM saturates with Supabase + agents + site | Plan scale-to-16GB as one-click Hostinger action; RAM alert at 75% (Phase F) |
| No native Crush/Z.ai adapters | Use `process` (Crush) and `http`/CLI-pointed (Z.ai) per Section 3.2; document config in runbook |
| Z.ai agent-key auth bug | Fall back to direct `http` adapter or CLI env config; track the upstream issue |
| Three public subdomains increase attack surface | `db.` and `panel.` behind IP allowlist + basic-auth; only `paperclip.` and `app.` open |
| `BETTER_AUTH_SECRET` rotation invalidates sessions | Document; rotate only in maintenance window |
| Supabase upgrade breaks Paperclip schema | Pin Supabase version; snapshot before upgrades; extensions are stable core Postgres |
| Docker networking `127.0.0.1` confusion | Use shared `wondher-net` external network; `DATABASE_URL` host = `db` service name, never `127.0.0.1` from a container |

## 8. Relationship to Other Docs

- `doc/plans/2026-07-27-wondher-vps-hosting-roadmap.md` — roadmap (Phase model) — still valid.
- `doc/plans/2026-07-29-wondher-fork-vps-deploy.md` — fork setup + earlier VPS architecture — superseded by this doc for VPS execution; fork section still valid.
- `doc/DEPLOYMENT-MODES.md`, `doc/DOCKER.md`, `doc/DEVELOPING.md` — authoritative upstream docs; this plan conforms.
- `AGENTS.md` §10 — PR requirements apply to every Wondher fork change (including this doc).
