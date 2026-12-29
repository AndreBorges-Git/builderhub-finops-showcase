# Builder Hub FinOps

![Status](https://img.shields.io/badge/status-in%20production-2ea44f) ![Stack](https://img.shields.io/badge/stack-React%20%C2%B7%20TypeScript%20%C2%B7%20Postgres-blue) ![AI](https://img.shields.io/badge/AI-6%20agents-8250df) ![Code](https://img.shields.io/badge/source-private-lightgrey)

Financial operations for Brazilian small businesses and their accounting firms. The owner records what happens, the accountant closes the month, and AI explains what the numbers mean.

![FinOps landing page](screenshots/finops-landing.jpg)

> This is a public showcase: product, architecture and decisions. The source code is private and available on request.

## Contents

- [The problem](#the-problem)
- [What it does](#what-it-does)
- [Screens](#screens)
- [Architecture](#architecture)
- [AI agents](#ai-agents)
- [Key decisions](#key-decisions)
- [Stack](#stack)

## The problem

In a small Brazilian company, the owner keeps receipts and bank statements, and the accountant rebuilds the month from them weeks later. Errors surface late, deadlines are missed, and nobody sees cash trouble coming. With the tax reform starting, the gap gets more expensive.

FinOps puts the owner and the accounting firm on the same live ledger.

## What it does

| Area | Features |
| --- | --- |
| Access | Three levels: platform, accounting firm, client company. Each firm sees only its clients; each company sees only itself. |
| Daily records | Expenses and receipts with AI-suggested account; photo or PDF of invoices, receipts and payment slips read automatically |
| Bank | Reconciliation from OFX, CSV, Excel, PDF or TXT statements |
| Review | One queue for everything the AI classified or extracted, approved by a person |
| Fiscal | Service invoice (NFS-e) issuing and cancellation through the national system |
| Tasks | Task center with automatic tasks from fiscal deadlines and alerts by email |
| Month close | One active close per company, entries locked for the period, export to the accounting system |
| Analysis | Month-over-month analysis, costing analysis, cash and anomaly alerts |
| Business | Plans, feature limits per plan and recurring billing |
| Languages | Portuguese and English interface |

## Screens

Sample data only.

| Accounting firm view across clients | Task center |
| --- | --- |
| ![Accounting firm view](screenshots/finops-office-notifications.png) | ![Task center](screenshots/finops-task-center.png) |
| **Bank reconciliation** | **Month close** |
| ![Bank reconciliation](screenshots/finops-bank-reconciliation.png) | ![Month close](screenshots/finops-month-close.png) |

## Architecture

```mermaid
flowchart LR
  U[Owner and accountant<br/>web app] --> S[Server functions]
  S --> DB[(Postgres<br/>row-level security)]
  S --> AI[AI gateway<br/>constrained JSON]
  SCH[Database scheduler] --> R[Routines and agents]
  R --> DB
  R --> AI
  S --> N[Automation layer<br/>n8n]
  N --> GOV[National NFS-e system]
  N --> MAIL[Email]
  S --> ACC[Accounting system export]
```

- **One database, many tenants.** Every table is protected by row-level security that follows the firm and company tree, so a wrong query cannot leak another client's data.
- **AI behind one gateway.** Every model call goes through a single wrapper that asks for structured JSON, validates it and logs it.
- **Automation layer for the outside world.** Calls that need special certificates or third-party services (tax authority, email) are relayed through n8n, with each product holding its own credential.
- **Audit by default.** Routines record each run; a back office shows the health of every routine.

The main flow, from an expense to a closed month:

```mermaid
flowchart LR
  A[Expense or document] --> B[AI suggests account<br/>or extracts data]
  B --> C[Person reviews]
  C --> D[Bank reconciliation]
  D --> E[Tasks and deadlines]
  E --> F[Month close and lock]
  F --> G[Export to accounting]
```

## AI agents

No agent writes or changes entries, payments or invoices on its own. Every output is a suggestion in a form, an alert or stored commentary that a person acts on.

| Agent | When it runs | What it does |
| --- | --- | --- |
| Account classifier | While the user types an expense | Suggests the chart-of-accounts entry |
| Document extractor | When a photo or PDF is captured | Reads invoices, receipts and payment slips into a draft entry |
| Monthly analyst | On request | Compares two periods and explains what changed, in plain language |
| Costing analyst | On request | Reads products, inventory and sales and explains margins |
| Cash sentinel | Daily | Warns about payables and receivables that put cash at risk in the next 30 days |
| Anomaly detector | Weekly | Flags entries far from each account's usual pattern |

Rule-based routines (no AI) handle the weekly digest, fiscal deadline tasks and notifications.

## Key decisions

| # | Decision | Why |
| --- | --- | --- |
| 1 | Access tree enforced in the database | Security does not depend on every screen getting it right |
| 2 | One authorization rule for all scheduled routines | Same check whether the database scheduler or n8n starts a job |
| 3 | AI through a single gateway with validated JSON | Predictable output, one place to log cost and errors |
| 4 | Duplicate company prevention in layers | Form, server and database each block it |
| 5 | One active month close with a database lock | Closed months cannot be edited by accident |
| 6 | Plan features enforced in the database | Limits hold even if someone calls the server directly |
| 7 | Invoice signing in the app, delivery through the automation layer, retry only when safe | No duplicate invoices |
| 8 | A single delivery ledger for the accounting system export | Every export can be traced and repeated |
| 9 | Bilingual interface, stored text kept in Portuguese | Translation never changes the records |

## Stack

React, TypeScript, TanStack Start, Tailwind, Postgres (Supabase) with row-level security, database scheduler, n8n, Claude models through an AI gateway. Built with Lovable and Claude.

---

Part of [Builder Hub](https://github.com/AndreBorges-Git/builder-hub) · All rights reserved
