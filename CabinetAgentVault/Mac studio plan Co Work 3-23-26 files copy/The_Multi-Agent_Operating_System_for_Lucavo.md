# The multi-agent operating system for Lucavo

**Lucavo can run 4–7 AI coding agents in parallel today using git worktrees as the isolation primitive, Linear as the agent-native task board, and n8n as the automation glue — with the human founder acting as architect and final reviewer, not bottleneck.** This workflow is not theoretical. Block runs 3–5 parallel agents per engineer at "Stage 6," Ramp's Inspect agent generates **30%+ of all merged PRs**, and Anthropic reports **90% of Claude Code's own code is written by Claude Code**. The infrastructure Vincent already has — Mac Studio, GitHub monorepo, Slack, Tailscale — is the right foundation. What's missing is the orchestration layer, the daily rhythm, and the conflict-prevention discipline that turns chaos into throughput.

This report is a complete operational blueprint: the exact daily workflow, the git architecture, the task delegation system, the security model, the business operations layer, and a week-by-week implementation timeline.

---

## The daily rhythm: morning architecture, midday review, evening deploy

The emerging pattern across production multi-agent teams follows a three-phase daily cadence. Vincent's day should look like this:

**Phase 1 — Morning strategy (7:00–8:30 AM, 90 min)**

Nico (the Letta-based orchestrator) generates a morning briefing posted to **#ceo-desk** in Slack at 7:00 AM. This briefing contains: overnight agent PR results, any blocked tasks, cabinet business deadlines approaching, overdue invoices, and a prioritized task list for the day. Vincent reviews this on his phone or MacBook Pro, makes strategic decisions, and decomposes any new epics into task descriptions. He posts these to Linear or Slack, and Nico breaks them into agent-sized work units.

The critical insight from Cursor's FastRender experiment (hundreds of agents building a browser from scratch): **"Many improvements came from removing complexity rather than adding it."** Vincent should spend mornings on task decomposition and architecture decisions — the two things agents cannot do well — then dispatch work. Each task goes to Linear, gets assigned to a specific agent, and receives a worktree.

**Phase 2 — Midday review and redirect (12:00–1:00 PM, 60 min)**

By noon, the first wave of agent work lands as PRs. Vincent reviews diffs on his MacBook Pro or phone via GitHub Mobile. The review protocol is tiered: **test-only and documentation PRs auto-merge after CI passes**; single-file fixes need one human glance; multi-file features need careful review. Kill unproductive sessions, refine prompts, redirect agents to adjusted tasks. Launch the second wave of work.

**Phase 3 — Integration and queue (5:00–6:00 PM, 60 min)**

Merge the day's approved PRs sequentially (most foundational changes first, then rebase remaining branches). Run integration tests. Queue overnight tasks for background agents — long-running refactors, test generation, documentation. Claude Code and Codex both support headless mode for unattended execution on the Mac Studio.

**Between phases**, Vincent works on human-only tasks: client meetings, cabinet business site visits, product design decisions, investor conversations. Agents run autonomously. Slack notifications via **#alerts** channel fire only when an agent is blocked or a CI check fails.

---

## Git architecture: one worktree per agent, one branch per task

Git worktrees are the **universal isolation primitive** endorsed by every major agent tool. All five of Lucavo's agents — Claude Code, Codex, Gemini CLI, Antigravity, and Letta Code — support working in worktrees. The directory structure on the Mac Studio:

```
~/lucavo/                              # Main worktree (main branch)
~/lucavo/.worktrees/                   # All agent worktrees
├── agent-claude-code-auth/            # Claude Code: auth feature
├── agent-codex-api-endpoints/         # Codex CLI: API work
├── agent-gemini-test-coverage/        # Gemini CLI: test generation
├── agent-antigravity-ui-portal/       # Antigravity: frontend
└── agent-letta-refactor-db/           # Letta Code: database refactor
```

**Branch naming convention**: `agent/<agent-name>/<type>/<task-description>` (e.g., `agent/claude-code/feature/auth-oauth2-flow`). Human branches use `human/vincent/<description>`. This makes filtering, cleanup, and CODEOWNERS rules trivial.

**Conflict prevention** relies on three strategies working together. First, **task decomposition by module**: assign agents to non-overlapping directories. Claude Code #1 owns `src/api/**`, Codex owns `src/payments/**`, Gemini owns `tests/**`, Antigravity owns `src/ui/**`. Include this ownership matrix in AGENTS.md. Second, **sequential merge ordering**: merge the most foundational changes first, then rebase remaining branches onto the updated main before merging them. Third, **shared-file discipline**: for files that multiple agents might touch (route registrations, barrel exports, config files), designate one agent as the integrator or handle them in Phase 3 manually.

**Branch protection on main**: require 1 human review on all PRs, require CI (tests + lint + typecheck) to pass, dismiss stale reviews, enforce for admins. A GitHub Actions workflow runs weekly to prune agent branches older than 7 days.

Claude Code's `--worktree` flag creates isolated worktrees natively. The experimental **Agent Teams** feature (requires Opus 4.6, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) enables a team lead session to spawn teammates in separate worktrees with peer-to-peer messaging. For non-Claude agents, a simple shell function handles worktree lifecycle:

```bash
create_agent_worktree() {
    local AGENT=$1 TASK=$2
    git worktree add ".worktrees/agent-${AGENT}-${TASK}" \
        -b "agent/${AGENT}/feature/${TASK}" main
    cp .env ".worktrees/agent-${AGENT}-${TASK}/.env"
}
```

---

## Steering files: AGENTS.md as the universal contract

Every agent entering the repo reads a steering file. The ecosystem has fragmented — Claude Code reads `CLAUDE.md`, Gemini reads `GEMINI.md`, Antigravity reads `.agent/rules/agents.md`, and Codex reads `AGENTS.md` — but all of them also support `AGENTS.md` as an emerging open standard. The solution: **make AGENTS.md the single source of truth**, with thin redirects for agent-specific formats.

`CLAUDE.md` contains one line: `Read @AGENTS.md`. `GEMINI.md` is a symlink to `AGENTS.md`. Antigravity's `.agent/rules/agents.md` is also a symlink. The root `AGENTS.md` encodes: project overview, build/test commands, architecture map, code conventions, git workflow rules (never commit to main, branch naming, PR guidelines), worktree rules (stay in your assigned scope), and security rules (no hardcoded secrets).

Subdirectory-level AGENTS.md files provide module-specific context: `src/api/AGENTS.md` describes the repository pattern, Zod validation, and endpoint creation steps. **Over 60,000 GitHub repos** now include agent instruction files, and the data from Block's "Repo Quest" program confirms this is the single highest-leverage investment for agent productivity.

---

## Task management: Linear as the agent-native command center

**Linear is the clear winner** for agent-native task management in March 2026. It has a production MCP server at `https://mcp.linear.app/mcp` with 21+ tools, a dedicated Agent API (developer preview) where agents are first-class workspace members with sessions and delegation, and **deep-link integration** with Claude Code, Cursor, and Codex that launches a coding agent directly from a Linear issue with prefilled context.

Every agent in Lucavo's stack can consume Linear's MCP server natively — Claude Code, Codex, Gemini CLI, Antigravity, and Letta all support MCP clients. This means Nico (on Letta) orchestrates through Linear, and every worker agent reads its assignments from Linear.

**Linear workspace structure for Lucavo:**

| Team | Purpose | Custom Statuses |
|------|---------|----------------|
| **ENG** | SaaS product development | Triage → Todo → In Progress → In Review → Done |
| **CAB** | Cabinet business operations | Lead → Estimating → Scheduled → In Progress → Inspection → Invoiced |
| **BIZ** | Cross-cutting business ops | Triage → Todo → In Progress → Done |

**The orchestration pattern** is centralized: Nico is the single orchestrator. Vincent creates epics (strategic level). Nico decomposes epics into agent-sized tasks — each touching **1–5 files** with a single clear objective — and creates Linear issues with specific assignees, labels (`agent:claude-code`, `agent:codex`, etc.), priority, dependency links, and rich descriptions including acceptance criteria and expected file scope. When an agent picks up a task, it transitions status from `Todo` → `In Progress`, which acts as a lock preventing duplicate work. On completion, it moves to `In Review` and posts the PR link as a comment.

**Preventing duplicate work** uses four mechanisms: single assignment (each task has exactly one agent assignee), status-based locking (In Progress = claimed), scope isolation via worktrees/branches, and Linear's Triage Intelligence for duplicate detection before task creation.

---

## Nico as orchestrator: the delegation architecture

Nico runs on Letta Cloud with persistent memory, receiving messages via Telegram and Slack through LettaBot. Nico's role is the **Chief of Staff pattern**: decompose goals, assign work, monitor progress, detect blockers, aggregate results, and generate briefings.

```
                    ┌──────────────┐
                    │   Vincent    │
                    │  (Architect) │
                    └──────┬───────┘
                           │ Epics + Decisions
                    ┌──────▼───────┐
                    │     Nico     │
                    │ (Orchestrator│
                    │  on Letta)   │
                    └──┬──┬──┬──┬──┘
            Linear MCP │  │  │  │ GitHub MCP
         ┌─────────────┘  │  │  └─────────────┐
         ▼                 ▼  ▼                 ▼
    Claude Code       Codex CLI  Gemini CLI  Antigravity
    (complex          (fast      (tests,     (frontend,
     reasoning)        iteration) infra)      UI work)
```

**Agent selection heuristic for Nico:**

- **Complex reasoning, architecture**: Claude Code (Sonnet/Opus models)
- **Rapid iteration, bug fixes**: Codex CLI (fastest execution)
- **Test generation, infrastructure**: Gemini CLI (strong on tooling)
- **Frontend UI, visual work**: Antigravity (browser verification)
- **Stateful, long-running tasks**: Letta Code (persistent memory)
- **Strategic decisions, taste calls**: Vincent (human judgment)

The **Planner/Worker/Judge** pattern from Cursor's FastRender experiment is the aspirational model: Planners create tasks (Nico), Workers execute (coding agents), Judges evaluate quality (CI + Nico + Vincent). Cursor found that removing a dedicated "integrator" role actually improved throughput — workers handle their own conflicts, the planner just ensures non-overlapping scope.

---

## Security: per-agent identity, sandboxed execution, isolated secrets

**Every agent gets a unique identity.** Start with GitHub fine-grained Personal Access Tokens — one per agent, scoped to the Lucavo repo with minimum permissions: Contents R/W, Metadata R, Pull Requests R/W, Issues R. Set expiration to 30 days. Migrate to GitHub Apps when complexity justifies it (Apps issue 8-hour tokens, no human account required).

**1Password CLI provides secret isolation.** Create one vault per agent (`vault-agent-claude`, `vault-agent-codex`, etc.) and one service account per agent with read-only access to only its own vault. Secrets are fetched at runtime via `OP_SERVICE_ACCOUNT_TOKEN` — never hardcoded, never stored in containers. 1Password Business ($7.99/user/month) supports up to 100 service accounts.

**Docker Sandboxes (Docker Desktop 4.60+)** provide hardware-level isolation via microVMs. Each agent runs in a dedicated sandbox with: filesystem isolation (only the project directory mounted), network allowlists (GitHub, API providers only), resource limits (4 cores, 16–24GB RAM per agent on the Mac Studio), and unique git author configuration for commit attribution. Docker Sandboxes natively supports Claude Code, Gemini CLI, Codex, and Copilot as agent types.

```bash
# Per-agent git identity inside each sandbox
git config user.name "Lucavo Agent Claude-Code"
git config user.email "agent-claude@lucavo.dev"
```

---

## Observability: know what every agent did, when, why, and at what cost

**Cost tracking** routes through **Helicone** ($79/month Pro). Change each agent's LLM API base URL to Helicone's proxy, tag requests with `Helicone-User-Id: agent-claude-code` and `Helicone-Property-Task: LUC-123`. The dashboard shows real-time cost per agent, token usage, latency, and error rates. Set alerts: "$50/day per agent" as the tripwire.

**Session logging** captures structured JSON per agent session: session ID, agent ID, task reference, start/end timestamps, token usage, files modified, PR created, and (for Claude Code) the full reasoning trace available at claude.ai/code. Ship logs to a centralized store — Loki + Grafana (both free, self-hosted on the Mac Studio) for search and visualization.

**The audit trail has three layers.** Git-level: every commit attributed to a named agent via unique git config. PR-level: structured PR templates requiring agent name, task reference, session ID, and change summary. Decision-level: Nico posts daily summaries to **#status** in Slack with per-agent activity, costs, and outcomes. For compliance, retain session logs for 90 days minimum.

**Grafana dashboard panels**: Agent Status (active/idle/error), Daily Cost by Agent, Token Usage Trends, PRs Opened/Merged/Rejected per Agent, Average Task Completion Time, Mac Studio Resource Utilization (CPU/RAM/Disk per Docker sandbox).

---

## Business operations in the same system

Lucavo runs both a SaaS product and a cabinet business. These operations belong in the same system, not in separate silos. **Linear's multi-team structure** handles this: the ENG team tracks SaaS development, the CAB team tracks cabinet projects through their lifecycle (Lead → Estimating → Scheduled → In Progress → Inspection → Invoiced), and the BIZ team handles cross-cutting work.

**n8n is the automation glue layer**, self-hosted on the Mac Studio via Docker. It has native nodes for GitHub, Linear, Slack, Supabase, QuickBooks, Gmail, and Google Calendar — every tool in Lucavo's stack. Six concrete automation workflows are ready to build:

- **New client lead → pipeline**: form submission triggers n8n → AI extracts client info → creates Supabase record → creates Linear CAB issue → notifies Slack → sends acknowledgment email
- **Estimate generation → approval**: Linear issue moves to "Estimating" → n8n pulls project data from Supabase → AI generates estimate from templates → posts to Slack for Vincent's approval → generates PDF → emails client
- **Invoice → payment tracking**: Linear issue moves to "Complete" → n8n generates invoice → syncs to QuickBooks → emails client → schedules 7-day follow-up → alerts Vincent on overdue
- **Daily briefing**: 9 AM trigger → queries active projects, approaching milestones, overdue invoices → posts combined briefing to Slack
- **Material ordering**: Linear issue labeled "material-order" → AI parses specs → checks supplier pricing → posts order summary for approval → generates PO
- **Marketing content**: weekly trigger → reviews completed projects → generates social media drafts + blog post → creates Linear MKT issues for review

**Business decisions as pull requests**: create a `lucavo-business-ops` Git repository containing pricing schedules, contract templates, process docs, and decision logs in Markdown. Pricing changes go through PRs — proposed, reviewed (by Nico for consistency with active contracts, by Vincent for strategy), and merged. Git provides the audit trail automatically.

**Supabase** serves as the client database (clients, projects, estimates, invoices, materials, communications) and the client portal backend (Next.js app where clients view status, approve estimates, pay invoices). Use pgvector for AI-powered search across project history.

---

## What GitHub + Copilot + VS Code can handle natively

GitHub Copilot Coding Agent (GA since September 2025) handles the **issue → PR pipeline**: assign a GitHub Issue to Copilot, it spins up a secure Actions-based sandbox, writes code, self-reviews, creates a draft PR, and runs security scans. **Mission Control** provides a dashboard for multiple concurrent agent tasks. This covers the "autonomous background agent" use case well.

**GitHub Agentic Workflows** (tech preview, February 2026) adds event-driven repository automation in natural language Markdown: continuous triage, documentation maintenance, CI analysis, daily test improvement. It supports Claude Code, Codex, and Copilot as the underlying agent engine. Combined, these two GitHub features handle roughly **40% of the workflow** — the autonomous PR generation and the ongoing maintenance automation.

**What still requires additional tools:**

- **Task orchestration across heterogeneous agents**: Linear + Nico (GitHub alone can't assign work to Claude Code CLI, Codex CLI, etc.)
- **Persistent agent memory**: Letta (no GitHub equivalent)
- **Business operations automation**: n8n (GitHub Actions is for CI/CD, not business process automation)
- **Real-time agent coordination**: Claude Code Agent Teams or orchestration tools like Conductor, Claude Squad
- **Cost tracking and observability**: Helicone + Grafana (GitHub has no LLM cost tracking)
- **Secret management per agent**: 1Password (GitHub Secrets are repo-level, not agent-level)

---

## Implementation timeline: four weeks to operational

**Week 1 — Foundation (do this first)**

- Install n8n on Mac Studio via Docker (`docker-compose up -d` with PostgreSQL)
- Create Linear workspace with ENG, CAB, BIZ teams and configure statuses
- Write AGENTS.md for the monorepo (build commands, architecture, conventions, git rules)
- Create symlinks: CLAUDE.md → AGENTS.md, GEMINI.md → AGENTS.md
- Set up branch protection rules on `main` (require reviews, require CI)
- Create per-agent fine-grained GitHub PATs (5 agents = 5 tokens)
- Configure unique git author identity per agent
- Set up 1Password vaults + service accounts per agent
- Write the worktree lifecycle shell script
- Connect Linear ↔ GitHub integration (bidirectional PR linking)
- Connect Linear ↔ Slack integration (issue updates in channels)

**Week 2 — Agent runtime and orchestration**

- Install Docker Desktop 4.60+ and configure Docker Sandboxes for each agent
- Test all 5 agents in isolated worktrees with a sample task each
- Configure Nico (Letta) with Linear MCP server and GitHub MCP server
- Build the morning briefing n8n workflow (Nico → Slack #ceo-desk)
- Set up Helicone proxy for all LLM API calls with per-agent tagging
- Configure Claude Code Agent Teams (experimental flag) for the Mac Studio
- Create `.claude/agents/` custom agent definitions (backend-agent.md, test-agent.md)
- Test the full cycle: Vincent creates epic → Nico decomposes → agent executes → PR created → review → merge

**Week 3 — Business operations layer**

- Create `lucavo-business-ops` GitHub repo with pricing, contracts, process docs
- Build client lead → pipeline n8n workflow
- Build estimate generation workflow
- Set up Supabase project with client/project/invoice schema
- Build daily briefing workflow combining code + cabinet status
- Configure QuickBooks integration via n8n
- Build invoice automation workflow

**Week 4 — Observability and polish**

- Deploy Grafana + Prometheus + Loki on Mac Studio via Docker
- Create agent activity dashboards (cost, PRs, sessions, resource usage)
- Set up Helicone cost alerts per agent
- Write auto-cleanup GitHub Action for stale agent branches
- Build marketing content pipeline workflow
- Document all workflows in the business-ops repo
- Run a full-day stress test: 5 agents running simultaneously with business automation

---

## Decisions that still need Vincent's input

1. **Linear pricing tier**: Standard ($8/user/mo) covers most needs, but Plus ($14/user/mo) adds guest access and advanced analytics. Which matters more for cabinet clients who might view project status?

2. **Claude Code subscription model**: API (pay-per-token, best for variable workloads) vs Max subscription ($100–200/mo, best for heavy daily use). Running 3–5 parallel Claude Code sessions daily likely favors Max.

3. **GitHub plan**: Team ($4/user/mo) is needed for organization audit logs and advanced branch protection. Currently on Free or Pro?

4. **Agent trust levels**: Which PR categories should auto-merge after CI (tests-only, docs-only)? Or does Vincent want to review every agent PR initially and relax over time?

5. **Overnight agent work**: Should agents run tasks while Vincent sleeps? This multiplies throughput but means morning reviews of potentially large diffs. Ramp and Block both endorse this pattern.

6. **Cabinet client portal scope**: Build on the SaaS product being developed, or keep it separate? This affects whether CAB team tasks feed into ENG team tasks.

7. **Codex vs Cursor Background Agents**: Cursor Automations (GA March 2026) offer event-triggered cloud agents with memory, but they run on Cursor's cloud, not the Mac Studio. Codex App runs locally. Which model fits Lucavo's data sensitivity requirements?

8. **n8n vs Nico boundary**: How much business logic should live in n8n workflows (deterministic, visual) vs Nico's LLM reasoning (flexible, costly)? The recommended split: n8n handles all deterministic routing and integrations, Nico handles only tasks requiring judgment (task decomposition, estimate generation, triage decisions).

---

## The bottom line

The multi-agent startup operating model is no longer experimental. Block, Ramp, and Anthropic run it daily in production. The core architecture is proven: **worktrees for isolation, Linear for orchestration, AGENTS.md for context, n8n for automation, Helicone for cost visibility**. Lucavo's Mac Studio can comfortably run 5–7 parallel agents with Docker Sandboxes providing security boundaries.

The real competitive advantage is not in the tools — it's in the **task decomposition discipline**. An agent given a clear, scoped, 1–5 file task with acceptance criteria will ship a mergeable PR. An agent given a vague, cross-cutting task will waste tokens and time. Vincent's highest-leverage daily activity is spending 90 minutes in the morning writing precise task specs that Nico can route to the right agent. Everything else — execution, testing, documentation, invoicing, client updates — can flow through the system autonomously.

**Estimated monthly infrastructure cost**: Linear ($8) + GitHub Team ($4) + 1Password ($8) + Helicone ($79) + Docker Desktop ($0, Personal tier) + n8n ($0, self-hosted) + Claude Max/API ($100–400) + Codex/Gemini API ($50–150) = **$250–650/month** for a system that provides the throughput equivalent of a 3–5 person engineering team plus a part-time business operations manager.