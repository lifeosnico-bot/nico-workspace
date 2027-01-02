# Setup Reference Docs — Index

This file maps which documents from the old vault / Cowork sessions contain the detailed setup instructions for each tool. These are your reference materials for the Mac Studio build.

---

## Documents to Bring Forward (Best Version of Each)

### Architecture & Strategy

| Doc                                   | Location                                                              | What It Contains                                                                                                                                                                  |     |
| ------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| **Multi-Agent OS for Lucavo**         | Mac studio plan folder/The_Multi-Agent_Operating_System_for_Lucavo.md | Production blueprint: daily rhythm, git architecture (worktrees), Linear as task board, security model, n8n automation, 4-week timeline. Best single doc for how the system runs. |     |
| **Multi-Agent Startup Workflow Plan** | Root/multi-agent-startup-workflow-plan.md                             | Master plan: 9 parts, agent roster, coordination stack, daily ops, business modules, GitHub Actions, implementation prompts. The "north star" planning doc.                       |     |
| **QuantumBlack vs Nico Analysis**     | Mac studio plan folder/quantumblack-vs-nico-analysis.md               | What to adopt from McKinsey's agentic patterns: dual-gate validation, knowledge agent, .sdlc/ structure. 5-week implementation timeline.                                          |     |
| **CEO Launch Briefing**               | 10-projects/Co-Work/ceo-launch-briefing-v1.md                         | Full state-of-the-business synthesis. 12 open questions, decision log, finance, agent fleet, roadmap.                                                                             |     |

### Tool-Specific Setup

| Doc | Location | What It Contains |
|-----|----------|-----------------|
| **Linear Setup Plan** | Mac studio plan folder/linear-setup-plan.docx | Detailed plan for Linear workspace, teams, projects, GitHub integration, automation rules. |
| **AI-Native Company OS Production Plan** | Mac studio plan folder/ai-native-company-os-production-plan.docx | Production implementation plan for the full AI-native operating system. |
| **Lucavo Infrastructure v2** | Mac studio plan folder/lucavo-ai-native-startup-infrastructure-v2.docx | "Agents Are Employees" philosophy. Non-negotiable foundations. Three coordination options (Slack+Linear, multi-repo federated, Obsidian Sync). |
| **Operational Stack Addendum** | Mac studio plan folder/lucavo-operational-stack-addendum.docx | Missing business layers: CRM (Attio), database + RAG (Supabase + pgvector), routing/invoicing, unified dashboard. |
| **Mac Studio Workspace Options** | Mac studio plan folder/mac-studio-workspace-options.docx | Three workspace architectures compared: Lean Monorepo (Turborepo), Federated (just CLI), Platform Monorepo (Nx). Recommends Option A. |
| **LettaBot Features Reference** | Mac studio plan folder/Letta-Bot-Features-Reference.html | Internal reference: slash commands, memory system (4 blocks, 3 tiers), skills, tools, multi-channel routing. |
| **Mac Studio Migration Context** | Mac studio plan folder/mac-studio-migration-context-v1-2026-03-14.md | What to bring vs. what to rewrite. Security items. Verified infrastructure list from M1. |

### Operational Reference

| Doc | Location | What It Contains |
|-----|----------|-----------------|
| **Decisions Log** | 00-dashboard/decisions.md | Append-only decision log with timestamps and reasoning. Feb 14 – Mar 8. |
| **Nico Guidebook** | 30-resources/reference/nico-guidebook.md | Quick reference: what Nico is, core surfaces, daily checklist, emergency procedures. |
| **Nico Operator's Manual** | 30-resources/reference/nico-operators-manual.md | Detailed operations: daily workflow, interfaces, behavior rules, key file locations. |
| **Memory Layers Explainer** | 00-dashboard/memory-layers-explainer.md | Three-layer memory architecture: live context, Letta persistent, Obsidian docs. |

---

## Documents to Archive (Superseded or One-Time Use)

These served their purpose. Archive the whole old vault folder — don't delete — but don't bring these forward individually.

- **status.md** — Superseded by Linear once set up. Historical value only.
- **task-board.md** — Auto-generated snapshot. Superseded by Linear.
- **ops-index.md** — Manifest for old vault structure. Won't match new vault.
- **session-index.md** + all session notes — Historical record. Archive.
- **setup-consolidation.md** — Phase 0A snapshot. Superseded by migration context doc.
- **vault-consolidation-review.md** — One-time decision (keep CabinetAgentVault). Done.
- **master-task-rollup.md** — Extraction from status.md. Superseded by this migration package.
- **All 67 Letta video transcripts** — Raw research. Keep in archived vault if ever needed.
- **All daily notes** — Mostly empty. Fresh start.
- **new-vault-build/ folder** — Research project. All usable findings extracted into above docs.
- **01-inbox/vault-salvage/** — Complete duplicates of files in 30-resources/. Archive.

---

## What the New Vault Structure Should Look Like

```
CabinetAgentVault/
├── CLAUDE.md                        ← Rewrite for Studio
├── 00-dashboard/
│   ├── home.md                      ← Landing page
│   └── decisions.md                 ← Bring forward, append-only
├── 01-inbox/                        ← Start empty
├── 05-templates/                    ← Bring forward from old vault
├── 10-projects/
│   ├── lucavo-design/               ← Cabinet business ops
│   ├── cabinet-agent-saas/          ← SaaS portal build
│   └── nico-agent/                  ← Agent system infrastructure
├── 20-areas/
│   ├── business-ops/
│   ├── clients/
│   ├── development/
│   ├── finance/
│   └── marketing/
├── 30-resources/
│   ├── reference/                   ← Guidebook, operator's manual, memory explainer
│   └── setup/                       ← All setup docs from this package
├── 40-archive/                      ← Link to archived old vault
└── 50-clippings/                    ← Start empty
```

**Key change from old vault:** Tasks go in Linear, not in markdown files. The vault is for knowledge and decisions only. No more status.md as task tracker.
