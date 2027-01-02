# Unfinished Tasks from Old Vault — Carried Forward

Extracted from status.md, ceo-launch-briefing-v1.md, and session notes.
Everything marked ✅ in the old vault has been excluded. This is what remains.

---

## SECURITY — DO FIRST (P1)

- [ ] Rotate Telegram bot token (BotFather /revoke → new token). Exposed in session compaction summaries since March 9.
- [ ] Rotate Letta API key (api.letta.com → Settings → API Keys). Also exposed.
- [ ] Create 1Password account ($2.99/mo, Individual plan). Required before writing any config on Mac Studio. All secrets go here.
- [ ] Store all API keys in 1Password: Anthropic, GitHub, Telegram, Letta, Slack, Exa

---

## OBSIDIAN — PHASE 2 (P1, requires Vincent)

- [ ] Sign in to Obsidian account on new machine
- [ ] Enable Obsidian Sync → create remote vault "CabinetAgent"
- [ ] Install Obsidian on iPhone → log into same account
- [ ] Register CLI (Settings → Command Line Interface → toggle ON)
- [ ] Verify CLI: obsidian version, obsidian vault, obsidian files total

---

## LETTABOT — 44-ITEM DIAGNOSTIC (P1)

### Critical (fixes conversation drift)
- [ ] Lower temperature (currently too high)
- [ ] Attach memory tools
- [ ] Enable sleeptime agent
- [ ] Fix conversation isolation
- [ ] Fix message sending configuration

### Config & Cleanup
- [ ] Clean 60+ duplicate todos in LettaBot memory
- [ ] Fix lettabot.yaml streaming/images config
- [ ] Reconfigure heartbeat settings
- [ ] Add GitHub/Obsidian/Google skills
- [ ] Set timezone

### Cron Jobs to Create
- [ ] Morning briefing (daily)
- [ ] Daily note triage
- [ ] Weekly review generation
- [ ] Memory sync health check
- [ ] Overnight summary

---

## LINEAR SETUP (P1)

- [ ] Create Linear workspace
- [ ] Decide: seats for just Vincent+Nico or per-agent ($8/user/mo)
- [ ] Enable bi-directional GitHub sync
- [ ] Create project structure matching business modules
- [ ] Migrate task tracking from status.md → Linear
- [ ] Set up automation rules and cycles

---

## COMMUNICATION & ACCESS (P2)

- [ ] Final comms decision: pick canonical channel (Telegram vs iMessage vs other)
- [ ] Test Claude Code remote sessions from iPhone (claude.ai/code in Safari)
- [ ] Test SSH from iPhone → Mac Studio via Termius
- [ ] Document the access architecture: iPhone/M3/Studio paths to all agents

---

## GIT & METADATA (P2)

- [ ] Phase 0E metadata standards enforcement (audit files, define format per doc type, checklist in CLAUDE.md)
- [ ] Verify auto-backup runs correctly on new machine
- [ ] Document "Cloud MCP sync disabled" in CLAUDE.md
- [ ] Audit remaining MCP context usage (13 .mcp.json files)
- [ ] Phase 0A: deduplicate Chat Imports, extract any unmigrated decisions

---

## OVERNIGHT AUTONOMY (P2)

- [ ] Upgrade overnight runner from report-only → branch + PR (gated)
- [ ] Decide: LettaBot cron vs launchd-only for scheduled work
- [ ] Fix nighttime report job (missing script on old machine)
- [ ] Phase 7 top-20 checklist: single task queue, definition-of-done checks, report spec enforcement, auth alignment, memory sync health checks, log rotation, escalation channels, subagent policy, backup drills

---

## MULTI-AGENT DELEGATION ENGINE (P2)

- [ ] Set up git worktree automation scripts
- [ ] Build Nico delegation loop (30-min cycle)
- [ ] Set up GitHub Actions CI pipeline
- [ ] Create AGENTS.md per repo (ownership matrix)
- [ ] Set up VS Code workspace config
- [ ] Create separate GitHub bot accounts per agent (codex-bot, antigravity-bot, copilot)

---

## SAAS PORTAL — CABINET AGENT (P3)

- [ ] Scaffold Next.js project with App Router
- [ ] Set up Supabase project (store creds in 1Password)
- [ ] Design schema: users, projects, documents
- [ ] Build auth flow (login, signup, protected routes)
- [ ] Build dashboard (layout, sidebar, project listing)
- [ ] PDF upload component + storage bucket
- [ ] Deploy to Vercel

---

## BACKUP & REDUNDANCY (P3)

- [ ] Set up Obsidian Git plugin: auto-commit every 10 min
- [ ] Verify workspace auto-backup on new machine
- [ ] Sync verification: Obsidian Sync M1→iPhone, GitHub repos from M3
- [ ] Write disaster recovery plan (how to restore from GitHub if Studio dies)

---

## FUTURE / LOW PRIORITY (P4-P5)

- [ ] TickTick integration (if still in use)
- [ ] Google Calendar integration (events in daily notes)
- [ ] Research Agent: YouTube saves, Reddit saves, web clips → organized vault notes
- [ ] Docker Desktop install (prereq for some agent tooling)
- [ ] Google Workspace evaluation for lifeos.nico@gmail.com
- [ ] GitHub org structure decision (lucavo org vs lifeosnico-bot for everything)
- [ ] GitHub Actions background agent lane pilot
- [ ] Troubleshoot copy/paste issues in Claude Code
- [ ] Widget boxes on screens for quick status
- [ ] Cursor Mac-to-Mac issue investigation
- [ ] Heartbeat + cron "OpenClaw"-style agent loop
