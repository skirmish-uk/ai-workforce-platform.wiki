# AI Workforce Platform

A multi-tenant platform for deploying AI employees: agents with contracts, playbooks and tests, approval-gated actions, teamwork and memory, voice, and a Workforce Manager that improves the team. These pages are the design and operating notes from [`docs/`](https://github.com/skirmish-uk/ai-workforce-platform/tree/feat/agent-operating-system/docs); start with **[Onboarding](Onboarding)**. The overall project guide is [`CLAUDE.md`](https://github.com/skirmish-uk/ai-workforce-platform/blob/feat/agent-operating-system/CLAUDE.md) and the demo script is [`DEMO.md`](https://github.com/skirmish-uk/ai-workforce-platform/blob/feat/agent-operating-system/DEMO.md).

| Page | What it covers |
|---|---|
| [Agent Operating System — implementation notes](Agent-Operating-System) | How the "AI Agent Operating System" brief (`claude_ai_agent_implementation_brief.md`) is implemented in this repository, what is deliberately not implemented, and how to operate it. |
| [Architecture / Product Decisions](Decisions) | Record material decisions here. |
| [Deploying the demo (Docker behind nginx-proxy)](Deploy) | The persistent demo runs on a Docker host that already has **nginx-proxy + acme-companion** on the external `rproxy` network (the same pattern as the other sites on the VPS). |
| [Connecting any mailbox (IMAP/SMTP)](Email-Connect) | For businesses whose email isn't Gmail: Zoho Mail, Fastmail, Yahoo, and most web hosts' mailboxes. |
| [Connecting Google (Gmail and Calendar)](Google-Connect) | Agents use a business's own mailbox and calendar through **Connect Google** on **Integrations**. |
| [Impact (dashboard home)](Impact) | `/dashboard` shows what the AI team did and what it was worth, for today, 7 or 30 days (`GET /api/impact?days=`, `packages/executor/src/impact.ts`), from the audit trail. |
| [Onboarding: AI Workforce Platform](Onboarding) | A briefing for engineers joining the project: what the product is, how the code is organised, how a request actually executes, what is real versus demo, and what changed recently. |
| [Learn from your website](Onboarding-Website) | Onboarding a business from its own public website. |
| [Teamwork and memory](Teamwork) | How the agents work together on one piece of work, and how they learn about the business they work for. |
| [Voice agents](Voice) | Agents can be talked to, not just typed to. |
| [Workforce Manager and self-improving agents](Workforce-Manager) | This doc covers how agents on the platform improve themselves, how new agents get built, and what stops either from going wrong. |

_Generated from `docs/` on branch `feat/agent-operating-system` (abd836b) by `scripts/publish-wiki.mjs`._
