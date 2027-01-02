# Mac Studio Migration — Context Handoff
## Created: 2026-03-14 | Source: Chief of Staff project (Claude Chat)

---

## PURPOSE
This document captures everything verified from a deep vault audit so the next session can produce a complete Mac Studio migration guide without re-reading the vault.

---

## MACHINE BEING REPLACED
- **M1 MacBook Air** — hostname: `nico-agent`, Tailscale IP: `100.87.182.78`, macOS user: `lifeos.nico`
- **Apple ID on machine**: `lifeos.nico@gmail.com`

## NEW MACHINE
- **Mac Studio** — not yet set up (clean install, no Migration Assistant)

## OTHER MACHINES IN THE NETWORK
- **M3 MacBook Pro** (Vincent's daily driver) — hostname: `macbook-pro`, Tailscale IP: `100.72.130.40`
- **iPhone** — Tailscale installed, Termius installed, Slack installed

---

## VERIFIED COMPLETED INFRASTRUCTURE ON M1 (as of 2026-03-09)

### Core System
- [x] M1 factory reset + fresh macOS (2026-02-14)
- [x] Apple ID: lifeos.nico@gmail.com (iCloud Keychain OFF)
- [x] macOS hardened: FileVault ON, Location OFF, Siri OFF, Analytics OFF, Apple Intelligence ON
- [x] Hostname: nico-agent
- [x] Caffeinate / sleep prevention configured
- [x] Passwordless sudo enabled (NOPASSWD: ALL)

### Developer Tools
- [x] Homebrew, Git, GitHub CLI installed
- [x] Git identity: "Nico (LifeOS Agent)" / lifeos.nico@gmail.com
- [x] GitHub account: lifeos.nico@gmail.com, authenticated via `gh auth login`
- [x] Claude Code installed + authenticated (YOLO mode / --dangerously-skip-permissions)
- [x] DuckDuckGo search script (`~/Nico/Scripts/search.sh`)
- [x] Exa API key obtained (free tier)

### Networking
- [x] Tailscale: M1 (100.87.182.78) ↔ M3 (100.72.130.40) ↔ iPhone
- [x] SSH: M3 → M1 working (passwordless)
- [x] SSH: iPhone → M1 via Termius + Tailscale

### Letta / LettaBot
- [x] LettaBot installed locally (NOT Docker) at `~/Nico/lettabot/`
- [x] Config: `~/Nico/lettabot/lettabot/lettabot.yaml`
- [x] Architecture: LettaBot → Letta Cloud API (`api.letta.com`), NOT local server
- [x] Config key: `server.mode: api`
- [x] Agent: `agent-5a9b0e69-1f30-476d-a89a-30c8e21c9668` (Nico)
- [x] Model: GPT-4.5, via chatgpt_oauth, temp 1.0, 128k context
- [x] Telegram DM connected (Chat ID: `8385420240`)
- [x] iMessage connected (active on M1)

### Claude Code
- [x] YOLO mode active (`--dangerously-skip-permissions`)
- [x] CLAUDE.md at `~/Nico/CLAUDE.md` — defines Nico identity, workspace, memory structure
- [x] Skills: `/handoff` and `/mem`
- [x] Workspace: `~/Nico/` with subdirs: Projects, Logs, Memory

### Obsidian
- [x] Phase 1 complete: installed, community plugins enabled, Git repo `nico-vault` pushed to GitHub
- [ ] Phase 2 NOT complete: Obsidian Sync not signed in, iPhone install pending, CLI not registered

### LaunchAgents (tracked as code in `~/Nico/ops/launchd/`)
- [x] `com.nico.memfs-autosync.plist` — MemFS autosync
- [x] `com.nico.lettabot.plist` — LettaBot daemon
- [x] `com.nico.claude-monitor.plist` — Claude Code session monitor
- [x] `com.nico.daily-briefing.plist` — Daily briefing trigger
- [x] `com.nico.git-backup.plist` — Git backup cron

### Slack
- [x] Two-way bot in Socket Mode
- [x] Seven channels: #ceo-desk, #status, #alerts, #tasks, #dev, #decisions, #client-inbox

---

## OPEN SECURITY ITEMS (P1 — do before anything on Mac Studio)
1. **Rotate Telegram bot token** — exposed in session compaction summaries since March 9. Do via BotFather `/revoke`.
2. **Rotate Letta API key** — exposed. Regenerate at api.letta.com → Settings → API Keys.
3. **Create 1Password account** — never done. Required before writing any config on Mac Studio. go to 1password.com → Individual plan.

---

## WHAT TO BRING FORWARD TO MAC STUDIO

### Bring (with fresh credentials)
- `lettabot.yaml` — rewrite paths for new machine, rotate token first
- `CLAUDE.md` — rewrite for new directory structure
- Obsidian vault — clone from `nico-vault` GitHub repo
- `decisions.md` — inside vault, do not re-litigate settled questions
- 47-item LettaBot diagnostic checklist (2026-03-09)
- Claude Code skills: `/handoff` and `/mem`

### Do NOT bring as-is
- LaunchAgent plists — rewrite for new paths
- Shell scripts — most have hardcoded M1 paths, audit each
- `.zshrc` with embedded secrets — start fresh with 1Password CLI references
- `~/Nico/` flat directory structure — replaced by new monorepo structure
- SSH keys from M1 — generate fresh on Mac Studio

---

## KEY DECISIONS (do not re-litigate)
- Clean install on Mac Studio — no Migration Assistant
- Security steps before any data transfer
- Complete Obsidian Phase 2 on new machine
- Run both machines in parallel for one week before decommissioning M1
- Git worktrees as the isolation primitive for parallel agents
- PR-based workflow: `nico/{task-name}` branches, never push main
- 1Password CLI for all secrets (no hardcoded tokens anywhere)
- Tailscale mesh: Mac Studio gets new IP, update Termius + scripts + docs

---

## VAULT LOCATION
`/Users/vincentimbriani/Library/Mobile Documents/iCloud~md~obsidian/Documents/CabinetAgentVault/`
