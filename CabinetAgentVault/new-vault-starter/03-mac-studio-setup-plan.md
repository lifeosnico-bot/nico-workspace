# Mac Studio Setup Plan — New Machine, Clean Start

**Machine:** Mac Studio (clean install, no Migration Assistant)
**Replacing:** M1 MacBook Air (hostname: nico-agent)
**Network:** M3 MacBook Pro (Vincent's daily driver) + iPhone

---

## Phase 0: Security First (Before ANY Data Transfer)

**Do these on the OLD machine / web before touching the Studio:**

1. [ ] Rotate Telegram bot token — BotFather /revoke → new token
2. [ ] Rotate Letta API key — api.letta.com → Settings → API Keys
3. [ ] Create 1Password account — 1password.com → Individual ($2.99/mo)
4. [ ] Save 1Password Secret Key safely
5. [ ] Store ALL existing credentials in 1Password: Anthropic API key, GitHub token, Slack bot token, Letta API key, new Telegram token, Exa API key

---

## Phase 1: Mac Studio Base Setup (~2 hours)

### System
1. [ ] Fresh macOS — do NOT use Migration Assistant
2. [ ] Apple ID: lifeos.nico@gmail.com (same as M1)
3. [ ] Harden: FileVault ON, Location OFF, Siri OFF, Analytics OFF
4. [ ] Set hostname (decide: keep "nico-agent" or new name for Studio)
5. [ ] Caffeinate / sleep prevention configured
6. [ ] Passwordless sudo (NOPASSWD: ALL)

### Dev Tools
7. [ ] Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
8. [ ] Git: `brew install git`
9. [ ] GitHub CLI: `brew install gh` → `gh auth login`
10. [ ] Git identity: `git config --global user.name "Nico (LifeOS Agent)"` + email
11. [ ] 1Password CLI: `brew install 1password-cli` → `op signin`
12. [ ] Generate fresh SSH keys on Studio (do NOT copy M1 keys)
13. [ ] Add new SSH key to GitHub

### Networking
14. [ ] Install Tailscale → join network → Studio gets new IP
15. [ ] Update Termius on iPhone with new Studio IP
16. [ ] Test SSH: M3 → Studio, iPhone → Studio
17. [ ] Update any scripts/docs referencing old M1 Tailscale IP (100.87.182.78)

---

## Phase 2: Claude Code + Workspace (~1 hour)

1. [ ] Install Claude Code: `brew install claude-code` (or latest method)
2. [ ] Authenticate + enable YOLO mode
3. [ ] Create workspace structure (decide: ~/Nico/ or new layout)
4. [ ] Write fresh CLAUDE.md for new machine (use old as template, update all paths)
5. [ ] Install skills: /handoff, /mem (copy from old machine or rebuild)
6. [ ] Set up hooks: context monitor, permission alert, Slack posting

---

## Phase 3: Obsidian + Vault (~30 min)

1. [ ] Install Obsidian
2. [ ] Clone vault from GitHub: `git clone` nico-vault repo
3. [ ] Open vault in Obsidian
4. [ ] Sign in to Obsidian account (Catalyst license)
5. [ ] Enable Obsidian Sync → create remote vault "CabinetAgent"
6. [ ] Enable community plugins
7. [ ] Register CLI
8. [ ] Install Obsidian on iPhone → same account → vault syncs
9. [ ] Configure Obsidian Git plugin: auto-commit 10 min, auto-pull 10 min

---

## Phase 4: Letta / LettaBot (~1 hour)

1. [ ] Clone LettaBot repo
2. [ ] Rewrite lettabot.yaml with new paths + fresh credentials (from 1Password)
3. [ ] Configure: server.mode: api, point to api.letta.com
4. [ ] Connect Telegram with new (rotated) bot token
5. [ ] Test: send message from Telegram, confirm response
6. [ ] Set up LaunchAgent for auto-start
7. [ ] Run 44-item diagnostic checklist (see old-vault-unfinished-tasks.md)

---

## Phase 5: Slack + Communication (~30 min)

1. [ ] Install Slack bot dependencies
2. [ ] Configure bot with token from 1Password (NOT hardcoded)
3. [ ] Test two-way messaging in all channels
4. [ ] Set up background Slack polling
5. [ ] Wire alert hooks (context monitor, permission prompt → Slack)

---

## Phase 6: GitHub + Git Workflow (~30 min)

1. [ ] Clone all repos: nico-workspace, nico-vault, cabinet-portal (when created)
2. [ ] Verify branch protection rules still active
3. [ ] Set up auto-backup LaunchAgent (rewrite paths for Studio)
4. [ ] Test: create branch → commit → push → PR → merge

---

## Phase 7: LaunchAgents — Rewrite All (~1 hour)

Every LaunchAgent from M1 needs path rewrites. Do NOT copy them — rewrite from scratch using 1Password references for any secrets.

1. [ ] com.nico.lettabot.plist
2. [ ] com.nico.memfs-autosync.plist
3. [ ] com.nico.claude-monitor.plist
4. [ ] com.nico.daily-briefing.plist
5. [ ] com.nico.git-backup.plist
6. [ ] com.nico.overnight-runner.plist
7. [ ] com.nico.heartbeat-healthcheck.plist
8. [ ] Track all as code in GitHub (~/Nico/ops/launchd/ or equivalent)

---

## Phase 8: Linear Setup (~1 hour)

1. [ ] Create Linear workspace
2. [ ] Invite Vincent
3. [ ] Create teams/projects matching business modules
4. [ ] Enable GitHub integration (bi-directional sync)
5. [ ] Set up automation rules (auto-assign, status transitions)
6. [ ] Create labels: agent names, priority levels, business modules
7. [ ] Migrate key tasks from old status.md into Linear

---

## Phase 9: Multi-Agent Infrastructure (~2 hours)

1. [ ] Create AGENTS.md in each repo (ownership matrix)
2. [ ] Set up git worktree automation scripts
3. [ ] Create separate GitHub bot accounts: codex-bot, antigravity-bot, copilot
4. [ ] Set up VS Code workspace config for Studio
5. [ ] Install additional agent tools: Codex CLI, Copilot, Antigravity (as access allows)
6. [ ] Build Nico delegation loop (30-min cycle)
7. [ ] Set up GitHub Actions CI pipeline

---

## Phase 10: Parallel Run + Decommission M1 (~1 week)

1. [ ] Run both machines in parallel for one week
2. [ ] Verify all LaunchAgents fire correctly on Studio
3. [ ] Verify Obsidian Sync works Studio → iPhone
4. [ ] Verify overnight runner produces expected output
5. [ ] Confirm no task or data loss
6. [ ] Decommission M1 (or repurpose)

---

## Decision Points for Vincent

These need your call before or during setup:

1. **Hostname** — keep "nico-agent" or rename for Studio?
2. **Workspace layout** — keep ~/Nico/ flat structure or adopt monorepo?
3. **Linear seats** — just Vincent+Nico ($16/mo) or per-agent ($48/mo)?
4. **GitHub org** — create "lucavo" org or keep using lifeosnico-bot?
5. **Overnight scope** — conservative (docs only), moderate (+tests +small features), or aggressive (full features)?
6. **SaaS MVP features** — rank your top 3: client onboarding, project tracking, invoicing, quote generation?
7. **Antigravity/Codex access** — do you have these? What level?
