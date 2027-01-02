---
title: "CEO Launch Briefing — State of the Business"
date: 2026-03-23
version: v1
tags: [briefing, launch, business-state, lucavo, saas]
status: active
type: project
project: co-work
priority: high
---

# Lucavo / LifeOS — CEO Launch Briefing

**Date:** March 23, 2026 &nbsp;|&nbsp; **Version:** v1
**Prepared by:** Nico — AI Chief of Staff
**Source:** 280+ tasks, 35 work sessions, 60+ research notes

---

## Overview

Everything you need to know to launch. One document. Every system, every decision, every open question — synthesized from the entire vault.

| Metric | Value |
|--------|-------|
| Business Lines | 2 |
| AI Agents Planned | 7 |
| Work Sessions Done | 35 |
| Blockers / Open Qs | 12 |

---

## The Business

### Two Business Lines, One Operating System

#### Lucavo Design — Revenue Generator

Custom cabinet design and manufacturing. Active client operations. The cash engine that funds the SaaS development.

| Attribute | Detail |
|-----------|--------|
| Model | Service business — project-based |
| Status | Active |
| Processes | Client intake, quoting, project tracking, invoicing |
| Agent Role | Nico + LettaBot manage client comms & ops |

#### Cabinet Agent SaaS Portal — Scale Play

AI-native client portal built on Next.js + Supabase. The vision: productize every internal workflow and sell the operating system to other businesses.

| Attribute | Detail |
|-----------|--------|
| Model | SaaS — subscription-based |
| Status | Pre-Build |
| Stack | Next.js, Supabase, Vercel |
| Key Insight | Every workflow perfected internally = feature to sell |

### Core Thesis

> You're not building a company that *uses* AI. You're building an **AI-native company where the operating system IS the product.** Lucavo Design is the proving ground. The SaaS portal is the scale vehicle. Every workflow perfected with Nico and the agent fleet becomes a sellable feature.

---

## System Architecture

### The Multi-Agent Operating System

#### Coordination Stack

```
VINCENT (CEO)
    Telegram / Slack / Linear UI
        |
        v
NICO — Chief of Staff (Coordinator)
        |
        v
[ LINEAR ]  [ GITHUB ]  [ SLACK ]  [ OBSIDIAN ]  [ LETTA ]
  Tasks      Code+CI      Comms      Knowledge     Memory
        |
        v
[ Claude Code ]  [ Codex ]  [ Copilot ]  [ Antigravity ]  [ LettaBot ]
        |
        v
GIT WORKTREES → ISOLATED BRANCHES → PRs → MAIN
```

#### Five-Layer Data Architecture

| Layer | System | Write Access |
|-------|--------|--------------|
| Tasks | Linear / GitHub Issues | Any agent writes |
| Knowledge | Obsidian Vault | Designated writer |
| Code | GitHub Repos | Agent via branch |
| Comms | Slack + Telegram | Any agent |
| Memory | Letta Persistent | Letta agents only |

##### Key Principle

> Tasks go in a database (Linear), not a file. Files are for knowledge. Code is in repos. Never mix these. Never maintain two mutable copies of anything.

---

## The Agent Fleet

### 7 Agents, Defined Roles

| Agent | Platform | Role | Strength | Status |
|-------|----------|------|----------|--------|
| **Nico** | Claude Code | Chief of Staff — delegates, coordinates, reviews | Strategic planning, task decomposition | Active |
| **LettaBot** | Letta (always-on) | Executive Assistant — 24/7 interface via Telegram | Persistent memory, heartbeats | Needs Fix |
| **Claude Code** | Claude Code CLI | Senior Engineer — complex builds, architecture | Deep reasoning, multi-file refactors | Active |
| **Codex** | OpenAI Codex CLI | Mid Engineer — focused implementation | Fast execution, boilerplate, tests | Setup TBD |
| **Copilot** | GitHub Native | Junior Engineer — PR-scoped tasks | GitHub-native, auto-PR, CI integration | Setup TBD |
| **Antigravity** | Antigravity IDE | Specialist — skill-based execution | 1200+ pre-built skills | Setup TBD |
| **Gemini / ChatGPT** | Chat interfaces | Research Analysts | Broad knowledge, web access | Available |

### Agent Task Routing Matrix

#### Claude Code

- Complex architecture
- Multi-file refactors
- Spec writing
- DevOps / CI/CD
- Financial modeling

#### Codex + Copilot

- Feature implementation
- Bug fixes
- Test writing
- Overnight batch work
- Boilerplate generation

#### LettaBot + Research

- Client communications
- Telegram interface
- Competitive analysis
- SEO research
- Content brainstorming

---

## Daily Operations

### How the Day Actually Runs

#### Morning (8 AM)

1. LettaBot sends Telegram briefing: priorities, overnight PRs, blockers
2. Nico scans Linear, updates priorities, assigns agents
3. Vincent reviews, reprioritizes via Telegram or Linear

#### Work Hours

1. Nico decomposes tasks into 5-15 min agent-sized issues
2. Agents pick up issues → branch → work → PR
3. CI runs tests on every PR automatically
4. Nico reviews PRs for architecture; Vincent reviews business-critical

#### Overnight

1. Runner picks up "overnight-ok" labeled tasks
2. Agents work in isolated worktrees, open draft PRs
3. Nothing merges without morning review
4. LettaBot consolidates day's decisions to memory

### Task Pipeline

```
INTAKE → TRIAGE → DECOMPOSE → ASSIGN → EXECUTE → REVIEW → MERGE
Vincent    Nico      Nico       Nico     Agent    CI+Nico  Nico/Vincent
```

### Business Modules (Business-as-Software)

#### Engineering — Owner: Nico + Claude Code

| Module | Progress | Status |
|--------|----------|--------|
| Features | 15% | Pre-build |
| CI/CD | 40% | GitHub Actions |
| Testing | 10% | Planned |

#### Operations — Owner: Nico + LettaBot

| Module | Progress | Status |
|--------|----------|--------|
| Task System | 65% | status.md live |
| Briefings | 30% | Needs LettaBot |
| Overnight | 50% | PR #14 pending |

#### Client Management — Owner: Nico + LettaBot

| Module | Progress | Status |
|--------|----------|--------|
| Intake | 20% | Template ready |
| Quoting | 10% | Manual |
| Comms | 25% | LettaBot planned |

---

## Infrastructure

### What's Built vs. What's Needed

#### Operational (Done)

- M1 Mac factory reset + hardened
- Claude Code + YOLO alias
- Letta / LettaBot on M1
- GitHub repos + branch protection
- Tailscale M1 ↔ M3 + SSH
- Obsidian Catalyst + CLI
- Slack workspace + bot token
- Vault structure (PARA-based)
- Session/decision logging

#### Still Needed

**Blocked (requires Vincent):**
- Telegram token rotation
- 1Password account ($2.99/mo)
- Obsidian Sync + community plugins

**Pending:**
- PR #14 merge (overnight runner)
- Linear workspace setup
- LettaBot diagnostic fixes (44 items)
- Agent GitHub accounts
- Mac Studio procurement
- AGENTS.md per repo

### Three-Layer Memory Architecture

| Layer | System | Details |
|-------|--------|---------|
| Layer 1: Live Context | Claude session window | 200k tokens, ephemeral, per-session |
| Layer 2: Persistent Memory | Letta agent memory blocks | Core + recall + archival + sleeptime |
| Layer 3: Operating Docs | Obsidian vault (git-backed) | SOPs, decisions, research, client docs |

---

## Decision Log — Locked

| Domain | Decision |
|--------|----------|
| Architecture | Build for N agents (5+), not single-agent shortcuts |
| Communication | Slack = infrastructure backbone, iMessage for escalation only |
| Platform | Slack over Discord (business perception) |
| Git Workflow | Branch protection now, not later. PR-required merges. |
| LettaBot Model | OpenAI GPT via Pro sub ($0 marginal cost) |
| Canonical Rule | Never maintain two mutable copies of anything |
| Autonomy | Nico owns infrastructure; Vincent owns business decisions |
| Sub-Agents | Letta for persistence, Claude Code for execution-only |
| Knowledge | Obsidian as sole doc front-end (no Apple Notes/Reminders) |
| Search | DuckDuckGo free over Exa shared credits |

---

## Implementation Roadmap

### Four-Week Launch Plan

#### Completed (Pre-Launch) — Foundation Infrastructure

M1 reset, Claude Code, Letta, GitHub, Tailscale, Obsidian, Slack — all operational. 35 work sessions, 60+ research notes processed. Vault structure established.

#### Week 1 — Foundation: Resolve Blockers + Linear Setup

Telegram token rotation, 1Password, Obsidian Sync, Linear workspace, AGENTS.md files, VS Code workspace config. **Vincent action required on 3 items.**

#### Week 2 — Automation: Worktree Scripts + Delegation Engine

Git worktree automation, Nico delegation loop (30-min cycle), GitHub Actions CI pipeline, migrate tasks from status.md to Linear.

#### Week 3 — Overnight + Metrics: Autonomous Work + Observability

Overnight runner upgrade (max 5 issues/night), metrics tracking (per-agent throughput, cycle time), first full autonomous cycle test.

#### Week 4 — Optimize: Tune + Document + Launch SaaS Build

Review Week 3 metrics, tune agent routing, document SOPs, begin SaaS portal feature development with full multi-agent pipeline.

### Phase Completion Status

| Phase | Progress |
|-------|----------|
| Phase 0A: LettaBot Core | 100% |
| Phase 0B: Obsidian Setup | 75% |
| Phase 0C: Access & Comms | 60% |
| Phase 0D: Git Workflow | 70% |
| Phase 0E: Metadata Standards | 40% |
| Phase 0G: Overnight Autonomy | 50% |
| Phase 1-7: Security → SaaS → Backup | 5% |

---

## Finance & Costs

### Monthly Recurring

| Tool | Cost | Status |
|------|------|--------|
| Claude Code (API) | ~$0.50/session | Active |
| Obsidian Catalyst | One-time | Paid |
| Obsidian Sync | $4/mo | TBD |
| 1Password | $2.99/mo | TBD |
| Linear (Standard) | $8/user/mo | TBD |
| OpenAI Pro (LettaBot) | $0 marginal | Active |
| GitHub | Free tier | Active |
| Tailscale | Free tier | Active |

### Cost Decisions Needed

| Decision | Impact |
|----------|--------|
| Linear seats — just Vincent+Nico or per-agent? | $8-$48/mo |
| Codex access — requires Copilot Pro+ | ~$19/mo |
| Mac Studio procurement | ~$2K one-time |
| Antigravity IDE access | Unknown |
| Vercel Pro (SaaS deploy) | $20/mo |
| Supabase Pro (SaaS DB) | $25/mo |

**Estimated monthly burn (minimal):** ~$35-55/mo
**Estimated monthly burn (full fleet):** ~$120-170/mo

---

## LettaBot — 44-Item Diagnostic (Needs Attention)

LettaBot is the always-on Telegram interface. It's running but has 44 diagnostic items to address. Items 1-9 fix conversation drift. Items 1-7 can be done via API without restart.

### Critical (Items 1-9)

- Temperature too high (needs lower)
- Memory tools not attached
- Sleeptime agent not enabled
- Conversation isolation broken
- Message sending misconfigured

### Config & Cleanup

- 60+ duplicate todos to clean
- lettabot.yaml streaming/images
- Heartbeat configuration
- GitHub/Obsidian/Google skills
- Timezone setting

### Cron Jobs to Create

- Morning briefing (daily)
- Daily note triage
- Weekly review generation
- Memory sync health check
- Overnight summary

---

## Open Questions for CEO — 12 Items Requiring Your Decision

These are blockers or decision points extracted from across all sessions and docs. Nothing moves forward on these without your input.

### Blockers

##### Q1 — Telegram token rotation — when are you doing this?

Requires BotFather /revoke command from your Telegram. Needs 1Password set up first to store the new token. LettaBot is unstable until this is done.

##### Q2 — 1Password account — ready to create it? ($2.99/mo)

All secrets (API keys, tokens, credentials) are currently unmanaged. Every agent needs access to secrets. This is foundational.

##### Q3 — Obsidian Sync + community plugins — ready to enable?

Phase 0B is 75% done. Need you to sign in, enable Sync, register CLI, and enable community plugins on the M1.

### Decisions

##### Q4 — Linear vs. GitHub Projects for task management?

Linear ($8/user/mo) has automation rules, cycles, bi-directional GitHub sync. GitHub Projects v2 is free but less sophisticated. Recommendation: Linear. How many seats — just you and Nico, or per-agent?

##### Q5 — Separate GitHub bot accounts per agent, or funnel through lifeosnico-bot?

Separate accounts give clearer audit trails (who did what). Single org account is simpler. Recommendation: separate for codex-bot, antigravity-bot, copilot.

##### Q6 — Overnight autonomy scope — how aggressive?

Conservative (research/docs only), Moderate (+ tests + small features as draft PRs), or Aggressive (full feature work, draft PRs). Recommendation: Moderate to start.

##### Q10 — GitHub org structure — lifeosnico-bot for everything, or separate org for the business?

Clean separation matters for the SaaS product later. Recommendation: creating a business org (e.g., "lucavo") and keeping lifeosnico-bot for agent infra.

##### Q12 — SaaS portal MVP features — what ships first?

Client onboarding? Project tracking? Invoicing? Quote generation? Need your top 3 features ranked to start the engineering queue once the agent pipeline is live.

### Timeline & Access

##### Q7 — Mac Studio timeline?

The delegation engine needs an always-on machine. M1 works for now but Mac Studio is the target for running multiple agents concurrently.

##### Q8 — Do you have Antigravity IDE access? What level?

Determines whether we include it in Week 1 rollout or defer. It has 1200+ pre-built skills which could accelerate UI work significantly.

##### Q9 — Do you have OpenAI Codex CLI access?

Requires Copilot Pro+ or Enterprise. Determines our dispatch mechanism for mid-level engineering tasks.

### Clarity

##### Q11 — What does "working overnight" success look like to you?

Need a concrete definition: number of PRs? Types of tasks? Zero-failure rate or acceptable failure %?

---

*Synthesized from 280+ tasks, 35 work sessions, 60+ research notes — March 23, 2026 — Lucavo / LifeOS*
