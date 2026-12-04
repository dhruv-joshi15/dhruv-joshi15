# Dhruv Joshi

**Full-stack and AI product engineer · Former founding engineer at Connie AI**

I build workflow software for teams that need to turn messy data into decisions they can trust. At Connie AI, I helped build a unified inbox and AI workflows across email and messaging, working on OAuth integrations, APIs, queues, and agent evaluation.

## [Explore my portfolio ↗](https://dhruvjoshi-portfolio.vercel.app)

[![Dhruv Joshi’s Dhruvverse portfolio homepage](https://raw.githubusercontent.com/dhruv-joshi15/dhruv-joshi15/main/portfolio-homepage.jpg)](https://dhruvjoshi-portfolio.vercel.app)

Project case studies cover the problem, the architecture, and the decisions behind what shipped. [Résumé](https://dhruvjoshi-portfolio.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/dhruv-joshi15)

## Featured projects

### EventSpine · Durable AI event orchestration

An offline-first operator workspace for customer support, sales and talent operations. Built with **FastAPI, SQLite and JavaScript**, it combines transactional webhook deduplication, cross-channel identity resolution, checkpoint recovery and backend-enforced human takeover.

[![EventSpine operator inbox with live telemetry and canonical contact inspector](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/operator-inbox.png)](https://github.com/dhruv-joshi15/EventSpine)

[![Tests](https://github.com/dhruv-joshi15/EventSpine/actions/workflows/test.yml/badge.svg)](https://github.com/dhruv-joshi15/EventSpine/actions/workflows/test.yml) **34 automated test cases passed locally** · Offline mock provider · No external infrastructure required

| Execution Canvas | Identity Constellation |
| :---: | :---: |
| ![Persisted workflow checkpoints](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/workflow-checkpoint.png) | ![Canonical contact and linked aliases](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/identity-constellation.png) |
| **Intelligence** | **Demo Lab** |
| ![Database-backed operational analytics](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/insights.png) | ![Interactive recovery and routing scenarios](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/demo-lab.png) |

#### Architecture · From inbound events to durable decisions

```mermaid
flowchart TD
    CC["Contact Center"] --> API["FastAPI webhook"]
    Sales["Sales and C2A"] --> API
    Talent["Talent operations"] --> API
    API --> Dedup{"Unique event and delivery key?"}
    Dedup -->|No| Zero["HTTP 200 · zero cost"]
    Dedup -->|Yes| Identity["Canonical identity and audit"]
    Identity --> Gate{"Security and human-lock gate"}
    Gate -->|Blocked or L0| Review["Deterministic routing / operator review"]
    Gate -->|Eligible| Runner["Checkpoint runner · max 3 attempts"]
    Runner --> Mock["Offline mock provider"]
    Mock --> Commit["Atomic draft and cost commit"]
    Identity --> DB[("SQLite WAL")]
    Runner <--> DB
    Review --> DB
    Commit --> DB
    DB --> UI["Operator Inbox and Intelligence"]
```

**Engineering highlights:** persisted workflow checkpoints survive application restarts; conflicting identifiers are isolated for review; takeover blocks queued and future AI work until release permits eligible new events. Simulated charges are tracked in an integer microdollar ledger.

[Source code and architecture](https://github.com/dhruv-joshi15/EventSpine) · [Event Explorer](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/event-explorer.png) · [Mobile workspace](https://raw.githubusercontent.com/dhruv-joshi15/EventSpine/main/docs/screenshots/mobile.png)

### Ops Brain · From meeting notes to a delivery plan

Extracts proposed tasks from meeting notes written in English, Hindi, and Gujarati. A reviewer checks owners, dates, and source evidence before committing tasks. The dependency simulator then shows which deadlines move when a task slips, and whether the launch goal is still on track.

[![Ops Brain live dashboard showing goal health, deadlines, and operational priorities](https://raw.githubusercontent.com/dhruv-joshi15/dhruv-joshi15/main/ops-brain-dashboard.jpg)](https://ops-brain-ivory.vercel.app)

[Open the live demo](https://ops-brain-ivory.vercel.app)

```mermaid
flowchart LR
    Notes["Meeting notes"] --> Review["Review proposals"]
    Review --> Tasks["Commit tasks"]
    Tasks --> Simulate["Simulate a delay"]
    Simulate --> Deadlines["Downstream deadlines"]
    Simulate --> Goal["Launch goal health"]
```

[Source and setup](https://github.com/dhruv-joshi15/ops-brain) · [Recorded walkthrough](https://github.com/dhruv-joshi15/ops-brain/blob/main/docs/ops-brain-walkthrough.mp4) · [Architecture](https://github.com/dhruv-joshi15/ops-brain/blob/main/ARCHITECTURE.md)

<details>
<summary><strong>Ops Brain architecture · Review, persistence, and simulation</strong></summary>

```mermaid
flowchart TD
    Notes["Meeting notes"] --> Api["Next.js route"]
    Api --> Extract["Structured extraction"]
    Extract --> Review["Human review"]
    Review --> Tx["Prisma transaction"]
    Tx --> DB[("SQLite")]
    DB --> Graph["Dependency engine"]
    Graph --> Risk["Goal risk"]
    Graph --> Drafts["Slack draft previews"]
```

The review commits tasks and audit events in one transaction. Simulation computes a separate forecast from saved data.

</details>

### Wind Desk · Forecasts at the moment of decision

A dashboard for Great Britain wind generation that reconstructs which forecast was available at a purchasing cutoff and compares it with actual generation. The included snapshot aligned **744 hourly targets** with actuals.

[![Wind Desk dashboard with forecast accuracy charts and historical generation](https://raw.githubusercontent.com/dhruv-joshi15/werool/main/docs/screenshots/dashboard-desktop.png)](https://werool.vercel.app)

[Live dashboard](https://werool.vercel.app) · [Source and Docker setup](https://github.com/dhruv-joshi15/werool)

<details>
<summary><strong>Wind Desk architecture · What was knowable at the cutoff?</strong></summary>

```mermaid
flowchart TD
    Forecasts["Elexon forecast vintages"] --> Snapshot[("Versioned snapshot")]
    Actuals["Elexon generation actuals"] --> Snapshot
    Snapshot --> Api["FastAPI"]
    Api --> Decision["Latest eligible forecast"]
    Api --> Evaluation["Forecast vs. actual"]
    Decision --> UI["React dashboard"]
    Evaluation --> UI
```

The decision explorer filters by publication time. Historical evaluation joins forecasts with actual generation to calculate error and bias.

</details>

### CRM Reconciliation Engine · From evidence to approved changes

Matches locations found on public websites with CRM records. The review queue shows the evidence behind each match, and CRM writeback requires explicit approval for each change.

[![CRM Reconciliation Engine dashboard showing the review queue and proposed corrections](https://raw.githubusercontent.com/dhruv-joshi15/crm-reconciliation-engine/main/assets/dashboard-overview.png)](https://github.com/dhruv-joshi15/crm-reconciliation-engine)

[Source and implementation](https://github.com/dhruv-joshi15/crm-reconciliation-engine) · [Workflow diagram](https://github.com/dhruv-joshi15/crm-reconciliation-engine/blob/main/assets/reconciliation-workflow.png)

<details>
<summary><strong>CRM Reconcile architecture · Where the write boundary sits</strong></summary>

```mermaid
flowchart TD
    Website["Website locations"] --> Match["Normalize and match"]
    CRM["CRM snapshot"] --> Match
    Match --> Queue["Proposals with evidence"]
    Queue --> Decision{"Reviewer decision"}
    Decision -->|Approve| Write["Guarded CRM writeback"]
    Decision -->|Reject| Log["Record decision"]
```

Discovery and matching run read-only. The reviewer approves each individual write from the evidence-backed queue.

</details>

## More projects

| Project | What it shows | Explore |
| --- | --- | --- |
| **Clinote** | A React clinical editor with version history, offline recovery, and deterministic simulations for concurrent edits. | [Source](https://github.com/dhruv-joshi15/clinote) |
| **Mehlivo** | A wedding and events app with shared invitations, household RSVPs, guest counts, and spreadsheet exports. | [Live site](https://mehlivo.vercel.app) · [Sample invitation](https://mehlivo.vercel.app/demo) · [Source](https://github.com/dhruv-joshi15/mehlivo) |
| **WorkflowForge** | A Temporal agent runtime with deterministic orchestration and independently retryable activities. | [Source](https://github.com/dhruv-joshi15/workflowforge-temporal-agent) |

## How I build

**Product UI:** React, Next.js, TypeScript, Playwright  
**Backend and data:** Python, FastAPI, Node.js, PostgreSQL, Redis, Docker  
**AI and automation:** Agent tooling and evaluation, RAG, OAuth and webhook integrations, Temporal

## Sengar Sisters · Creative studio website

A Next.js site for an independent creative studio. Eight scroll-linked chapters bring the studio’s work to life through interactive case studies, scroll-driven motion, and dark and light themes.

[![Sengar Sisters homepage with lavender typography and illustrated studio artwork](https://raw.githubusercontent.com/dhruv-joshi15/dhruv-joshi15/main/sengar-sisters-homepage.jpg)](https://sengar-sisters.vercel.app/)

[Explore the live website](https://sengar-sisters.vercel.app/) · [Source code](https://github.com/dhruv-joshi15/Sengar-Sisters-Creative-Agency-Website)
