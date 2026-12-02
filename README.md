# Dhruv Joshi

**Full-stack and AI product engineer · Former founding engineer at Connie AI**

I build workflow software for teams that need to turn messy data into decisions they can trust. At Connie AI, I helped build a unified inbox and AI workflows across email and messaging, working on OAuth integrations, APIs, queues, and agent evaluation.

## [Explore my portfolio ↗](https://dhruvjoshi-portfolio.vercel.app)

[![Dhruv Joshi’s Dhruvverse portfolio homepage](https://raw.githubusercontent.com/dhruv-joshi15/dhruv-joshi15/main/portfolio-homepage.jpg)](https://dhruvjoshi-portfolio.vercel.app)

Project case studies cover the problem, the architecture, and the decisions behind what shipped. [Résumé](https://dhruvjoshi-portfolio.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/dhruv-joshi15)

## Featured projects

### Ops Brain · From meeting notes to a delivery plan

Extracts proposed tasks from meeting notes written in English, Hindi, and Gujarati. A reviewer checks owners, dates, and source evidence before committing tasks. The dependency simulator then shows which deadlines move when a task slips, and whether the launch goal is still on track.

```mermaid
flowchart LR
    Notes["Meeting notes"] --> Review["Review proposals"]
    Review --> Tasks["Commit tasks"]
    Tasks --> Simulate["Simulate a delay"]
    Simulate --> Deadlines["Downstream deadlines"]
    Simulate --> Goal["Launch goal health"]
```

[Source and setup](https://github.com/dhruv-joshi15/ops-brain) · [Recorded walkthrough](https://github.com/dhruv-joshi15/ops-brain/blob/main/docs/ops-brain-walkthrough.mp4) · [Architecture](https://github.com/dhruv-joshi15/ops-brain/blob/main/ARCHITECTURE.md)

### Wind Desk · Forecasts at the moment of decision

A dashboard for Great Britain wind generation that reconstructs which forecast was available at a purchasing cutoff and compares it with actual generation. The included snapshot aligned **744 hourly targets** with actuals.

[![Wind Desk dashboard with forecast accuracy charts and historical generation](https://raw.githubusercontent.com/dhruv-joshi15/werool/main/docs/screenshots/dashboard-desktop.png)](https://werool.vercel.app)

[Live dashboard](https://werool.vercel.app) · [Source and Docker setup](https://github.com/dhruv-joshi15/werool)

### CRM Reconciliation Engine · From evidence to approved changes

Matches locations found on public websites with CRM records. The review queue shows the evidence behind each match, and CRM writeback requires explicit approval for each change.

[![CRM Reconciliation Engine dashboard showing the review queue and proposed corrections](https://raw.githubusercontent.com/dhruv-joshi15/crm-reconciliation-engine/main/assets/dashboard-overview.png)](https://github.com/dhruv-joshi15/crm-reconciliation-engine)

[Source and implementation](https://github.com/dhruv-joshi15/crm-reconciliation-engine) · [Workflow diagram](https://github.com/dhruv-joshi15/crm-reconciliation-engine/blob/main/assets/reconciliation-workflow.png)

## More projects

| Project | What it shows | Explore |
| --- | --- | --- |
| **Clinote** | A React clinical editor with version history, offline recovery, and deterministic simulations for concurrent edits. | [Source](https://github.com/dhruv-joshi15/clinote) |
| **Mehlivo** | A wedding and events app with shared invitations, household RSVPs, guest counts, and spreadsheet exports. | [Live site](https://mehlivo.vercel.app) · [Sample invitation](https://mehlivo.vercel.app/demo) · [Source](https://github.com/dhruv-joshi15/mehlivo) |
| **WorkflowForge** | A Temporal agent runtime with deterministic orchestration and independently retryable activities. | [Source](https://github.com/dhruv-joshi15/workflowforge-temporal-agent) |
| **Sengar Sisters** | A Next.js creative studio website with interactive case studies and scroll-driven motion. | [Source](https://github.com/dhruv-joshi15/Sengar-Sisters-Creative-Agency-Website) |

## How I build

**Product UI:** React, Next.js, TypeScript, Playwright  
**Backend and data:** Python, FastAPI, Node.js, PostgreSQL, Redis, Docker  
**AI and automation:** Agent tooling and evaluation, RAG, OAuth and webhook integrations, Temporal
