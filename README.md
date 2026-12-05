# uipath-dev

🇵🇱 [Wersja polska](README_PL.md)

End-to-end UiPath automations of everyday back-office tasks in a Polish company: vendor verification, mailbox triage with an AI agent, first-pass qualification of consumer complaints with an AI agent over Polish law, invoice processing (KSeF) and travel expenses. Each automation is a separate UiPath project built around a real business rule, deployed to Orchestrator and run by an unattended robot.

All projects share one UiPath library (`UipathDev.Shared`) and use Google Workspace (Sheets, Docs, Drive, Gmail, Forms) instead of Excel and Outlook. Classic RPA (Studio) is combined with the agentic part of the platform where it fits: AI agents (Agent Builder) with tools, context grounding (RAG) and memory, process orchestration (Maestro, BPMN) and human-in-the-loop tasks (Action Center).

## Projects

| # | Project | What it automates | Status |
|---|---|---|---|
| 00 | [shared-library](00-shared-library/) | Library `UipathDev.Shared`: NIP / IBAN validation, VAT White List check, Google Sheets / Docs / Gmail activities, business event logging | ✅ v1.0.0 |
| 01 | [vendor-verification](01-vendor-verification/) | Verifies vendors before they are added to the vendor master and rechecks them daily: Polish VAT White List, GUS REGON, EU VIES, name match → OK / WARNING / BLOCK, PDF report, email, register | ✅ v1.0.0 |
| 02 | [agentic-mailbox-triage](02-agentic-mailbox-triage/) | Sorts the accounts payable mailbox: an AI agent classifies each e-mail, Maestro routes it; every bank account change goes to a person in Action Center with White List checks, approved changes go to vendor verification (01), invoices are saved for 04, everything is logged | ✅ v1.0.0 |
| 03 | [consumer-complaints](03-consumer-complaints/) | First-pass qualification of consumer complaints (reklamacje) under Polish law: the customer gets an acknowledgement with the statutory 14-day deadline (and a request to correct a wrong order number or an unclear description); an AI agent with RAG over the Consumer Rights Act, the Civil Code and the shop's terms proposes the liability regime and the next step, asks a lawyer yes / no questions in Action Center, reuses past interpretations from memory and drafts a reply that a service employee checks and sends | 🚧 in progress |
| 04 | invoice-processing-ksef | Purchase invoices from KSeF (XML) and PDF (Document Understanding), pre-payment check, split payment (MPP), human review in Action Center | 🔜 planned |
| 05 | travel-expenses | Business trip settlement: receipts (Document Understanding), per diems (dieta), NBP exchange rates, approval | 🔜 planned |

Each project folder has its own README with the business context, process flow, configuration and limitations.

## Repository layout

```
uipath-dev/
├── README.md / README_PL.md        # this file
├── 00-shared-library/              # UiPath Library (UipathDev.Shared)
├── 01-vendor-verification/         # Dispatcher (Process) + Performer (REFramework)
├── 02-agentic-mailbox-triage/      # Robot (RPA workflows) + Solution (Studio Web: agent, Maestro process, Action app)
├── 03-consumer-complaints/         # Robot (RPA workflows, agent tools) + Solution (Studio Web: agent, Action app) + legal texts for RAG
├── 04-invoice-processing-ksef/     # planned
└── 05-travel-expenses/             # planned
```

The repository root is not a UiPath project. Every numbered folder holds one or more independent UiPath projects with their own `project.json`, package and README. Studio Web solutions (agents, Maestro processes, apps) are stored as the unpacked solution export (`.uis`) in a `Solution/` folder.

## Shared library

`00-shared-library` is published to the Orchestrator Tenant Libraries feed and installed in each process as a regular dependency. Versions follow semver (minor: new activities, major: changed signatures); a process upgrades the library on its own schedule. Release tags: `lib-vX.Y.Z`.

| Area | Activities (1.0.0) |
|---|---|
| Validation | `ValidateNip`, `ValidateIban` |
| Finance | `CheckVatWhiteList` (Polish VAT White List API: status and bank account) |
| Google | `SheetsReadTable`, `SheetsAppendRows`, `SheetsUpsertByKey`, `DocsRenderTemplate` (Docs template → PDF) |
| Notify | `SendGmail` (HTML template, attachments from Drive) |
| Common | `LogBusinessEvent` |

## Common conventions

- **Platform**: UiPath Studio 2026.x (Windows, C#) for RPA, Studio Web for agents, Maestro processes and apps, Orchestrator (Automation Cloud, Community plan), one unattended robot.
- **Orchestrator resources**: one folder `uipath-dev`; queues, Assets, storage buckets, context grounding indexes and Integration Service connections are project resources (bindings), never hard-coded. Asset names carry a project prefix (`SH_`, `VV_`, `MT_`, `CC_`, …). A Studio Web solution is deployed to its own subfolder (`uipath-dev/MailboxTriage`, `uipath-dev/ConsumerComplaints`) and links the RPA processes that live in `uipath-dev`.
- **Agents**: an AI agent reads, extracts and proposes; decisions that must always happen (a person on every bank account change, a person on every reply to a customer, logging) are made by the process — BPMN gateways and RPA steps — not by the prompt. Dates, deadlines and identifiers are computed by code, not by the model. Agents have no tools unless a tool is needed. A model may classify text, but text sent to a customer automatically comes from a fixed template.
- **Queue-based processes**: Dispatcher / Performer split, REFramework for the Performer, deterministic queue references (re-running the Dispatcher never creates duplicates). Sheet-based processes use deterministic record IDs and upserts for the same reason.
- **Error handling**: business rule exceptions are not retried; system exceptions are retried by the queue or by the next run; known temporary outages (API maintenance windows, daily limits) postpone the item instead of failing it.
- **Tests**: pure functions (validation, IDs, dates, mappings) have data-driven Test Cases with JSON data; activities that call external services are checked with private smoke workflows.
- **Naming**: English only in folders, packages, workflows, arguments, Assets, sheets and columns (the only exception is KSeF). Arguments `in_` / `out_` / `io_`, DataTables `dt_`.
- **Data**: synthetic test data, public data of well-known Polish and EU companies and public Polish legal texts (normative acts are not subject to copyright); no personal data. Email addresses are plus-aliases of the robot's mailbox or of a separate demo-sender mailbox.
- **Tags**: `lib-vX.Y.Z` for the library, `NN-vX.Y.Z` for a project (for example `01-v1.0.0`).

## Running a project

Each project README lists exactly what it needs. In general:

1. UiPath Studio 2026.x and an Orchestrator tenant with a folder `uipath-dev`.
2. The library `UipathDev.Shared` published to the tenant feed (see [00-shared-library](00-shared-library/)).
3. A Google account for the robot and Integration Service connections (Sheets, Docs, Drive, Gmail) in the folder; for 03 also the UiPath GenAI Activities connection.
4. The Google resources, queues, Assets, storage buckets and indexes described in the project README.
5. Publish the project, create the processes and triggers in Orchestrator.
6. For a Studio Web solution (02, 03): import `Solution/` into Studio Web and deploy it, linking the existing RPA processes and connections.
