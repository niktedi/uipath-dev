# 02 — Agentic mailbox triage

🇵🇱 [Wersja polska](README_PL.md)

Sorts the shared accounts payable (AP) mailbox. An AI agent reads every incoming e-mail and says what it is; UiPath Maestro routes it by fixed rules. Invoices are saved for processing, every bank account change goes to a person, and an approved change is sent to vendor verification (scenario [01](../01-vendor-verification/)). Each e-mail ends up labelled in Gmail and logged in a sheet.

## Business problem

An AP mailbox receives a mix of invoices, payment reminders, vendor questions, newsletters and spam — in Polish and English. Someone has to read every message, decide what it is and pass it on. Most of it is routine, but one kind is dangerous: **an e-mail that changes a vendor's bank account**.

Bank account change fraud (business e-mail compromise, BEC) is one of the most common attacks on finance teams: a look-alike sender, an urgent tone, "do not call us", and a new account number. It can also hide inside an ordinary invoice that simply carries a different account. One missed e-mail means money sent to a fraudster; in Poland, an invoice of 15 000 PLN or more paid to an account that is not on the VAT White List also makes the buyer jointly liable for the vendor's VAT (see [01](../01-vendor-verification/README.md#business-context)).

The automation:

- classifies every e-mail and extracts the key data (vendor, NIP, IBAN, invoice number, amount);
- **never lets a bank account change through without a person** — the rule is enforced by the process, not by the AI;
- checks the new account before the reviewer decides: is the sender a known contact, is the IBAN valid, is it on the vendor's VAT White List;
- sends an approved change to the vendor verification robot, which reports to the reviewer — not to the sender;
- saves invoice attachments for invoice processing (scenario 03) and keeps an audit log of every e-mail.

## How it works

```mermaid
flowchart LR
    V[Vendor e-mail] --> G[Gmail<br/>label AP/New]
    G -- "Email Received<br/>(polling 5 min)" --> M[Maestro<br/>MailboxTriageProcess]
    M <--> R[Unattended robot<br/>5 RPA workflows]
    M <--> A[AI agent<br/>MailboxTriageAgent]
    M <--> H[Action Center<br/>BankDetailsReview]
    R --> L[(Sheet TriageLog)]
    R --> D[Drive AP/Inbox<br/>invoices for 03]
    R --> Q[[Queue VV_VerificationQueue]]
    Q --> P[Scenario 01<br/>vendor verification]
    P --> E[PDF report<br/>to the reviewer]
    R --> GL[Gmail labels<br/>AP/Class, AP/Processed]
```

1. A Gmail filter puts every e-mail sent to the AP address under the label `AP/New`. The Integration Service event **Email Received** starts one Maestro instance per e-mail.
2. **Get Mail** (robot) reads the e-mail: plain text without quoted history, attachment names, IBANs and NIPs found in the text. An e-mail that is already in the log is skipped.
3. **Classify email** (agent) returns the class — `Invoice`, `BankDetailsChange`, `PaymentReminder`, `VendorQuestion` or `Other` — with confidence, a short summary, entities and risk signals (urgency, secrecy, account change request, instructions to the system, …). The agent has no tools and writes nothing.
4. If the e-mail is a bank account change **or** contains any IBAN, **Check bank details** (robot) finds the vendor in `VendorMaster` (by sender address, NIP or name), compares the IBAN with the one on file, checks the new IBAN in the VAT White List and sets a risk level **Low / Medium / High** with reasons.
5. A bank account change, or an IBAN that differs from `VendorMaster`, creates a task in **Action Center**. The reviewer sees the e-mail, the old and new account, the checks and the risk, and approves or rejects (a comment is required to reject).
6. **Approve** → the robot adds a queue item `MB-…` to the vendor verification queue of scenario 01; its robot rechecks the vendor with the new IBAN and e-mails the PDF report to the reviewer.
7. An invoice with confidence ≥ 0.7 → **Save invoice attachments** puts the PDF / XML into Drive `AP/Inbox` for scenario 03.
8. **Finalize Email** writes the row to `TriageLog`, sets the labels `AP/<Class>` (+ `AP/Needs-human`, `AP/Rejected`) and `AP/Processed`, and removes `AP/New`.

## Process

![MailboxTriageProcess: BPMN diagram of the agentic process in UiPath Maestro](docs/mailbox-triage-bpmn.png)

*Agentic process `MailboxTriageProcess` (UiPath Maestro). Tasks with the robot icon run RPA workflows on the unattended robot, `Classify email` runs the `MailboxTriageAgent` agent (cloud, serverless), `Review bank details` is a human task in Action Center.*

| Element | Type | What it does |
|---|---|---|
| Email received | Message start event (Gmail "Email Received", label `AP/New`) | Starts an instance for each new e-mail in `AP/New` (polling every 5 min) |
| Get Mail | RPA `GetEmail` | Reads the e-mail: text without quotes, attachment names, IBANs / NIPs found in the text |
| Already processed? | Exclusive gateway | `MessageId` already finalized in `TriageLog` → **Skipped** |
| Classify email | Agent `MailboxTriageAgent` | Class, confidence, summary, entities, risk signals; on error (⚡ boundary) → Finalize Email |
| Bank details involved? | Exclusive gateway | Class `BankDetailsChange` or an IBAN in the text → bank check |
| Check bank details | RPA `CheckBankDetails` | Vendor lookup, IBAN vs `VendorMaster`, VAT White List, sender check → risk level and reasons |
| Need review? | Exclusive gateway | `BankDetailsChange` or IBAN differs from `VendorMaster` → human review |
| Review bank details | User task (Action app `BankDetailsReview`) | AP reviewer approves or rejects |
| Decision | Exclusive gateway | Approve (vendor and new IBAN known) → recheck; otherwise → Finalize Email |
| Create vendor recheck | RPA `CreateVendorRecheck` | Queue item `MB-…` in `VV_VerificationQueue` → vendor verification (scenario 01) |
| Route by Class | Exclusive gateway | `Invoice` with confidence ≥ 0.7 → save attachments; otherwise → Finalize Email |
| Save invoice attachments | RPA `SaveInvoiceAttachments` | PDF / XML attachments → Google Drive `AP/Inbox` |
| Finalize Email | RPA `FinalizeEmail` | Route, row in `TriageLog`, Gmail labels `AP/<Class>` + `AP/Processed` |

## Design decisions

- **The agent only reads; the process decides.** The agent classifies and extracts; everything that must always happen — a person on every bank account change, the log, the labels — is done by BPMN gateways and RPA steps. An agent's own escalations are its choice, so the rule "account change → human" lives in the process, not in the prompt.
- **The reviewer sees checked data, not the e-mail's claims.** Vendor, current and new IBAN, White List result and risk on the form come from `CheckBankDetails`; the agent's summary and signals are shown as context only.
- **An ordinary invoice can be a fraud too.** Any IBAN in the text is checked against `VendorMaster`; an invoice with a different account goes to review like an explicit change request.
- **The verification report goes to the reviewer**, never to the sender of the e-mail, who may be the fraudster.
- **Sender check by full address**, not by domain; a vendor can have several contact addresses (`ContactEmails` separated by `;`). A look-alike sender is matched to the vendor it imitates by name, so its new IBAN is still checked — and the risk stays High.
- **No tools for the agent.** Vendor lookup is done by the robot; an agent without tools cannot be talked into doing anything by a prompt injection in the e-mail (tested with an "ignore previous instructions" e-mail).
- **Idempotent.** The Gmail message ID is the key in `TriageLog`; an e-mail is "processed" only when `FinalizeEmail` has written `ProcessedAt`, so a failed instance can be repeated. The queue reference `MB-yyyyMMdd-HHmmss-XXXX` comes from the approval time and the message ID, and attachment file names from the message ID — a retry does not create duplicates.
- **Errors.** Agent failure → error boundary → the e-mail is logged as `NeedsHuman`. RPA failure → Maestro incident, the step can be retried after a fix.

## Components

| Component | Built in | What it is |
|---|---|---|
| `Robot/` → `UipathDev.MailboxTriage` | Studio (Windows, C#), library `UipathDev.Shared` 1.0.0 | One package, five entry points published as separate processes in `uipath-dev`: `GetEmail`, `CheckBankDetails`, `CreateVendorRecheck`, `SaveInvoiceAttachments`, `FinalizeEmail` |
| `MailboxTriageAgent` | Studio Web, Agent Builder | Autonomous agent, UiPath-managed model, temperature 0, no tools; input: sender, subject, text, attachment names, IBANs found; output: class, confidence, language, summary, entities (object), risk signals (array) |
| `BankDetailsReview` | Studio Web, Action app | Review form: risk banner with reasons, e-mail block, "bank account: before → after", checks, comment; outcomes `approve` / `reject` |
| `MailboxTriageProcess` | Studio Web, Maestro (BPMN) | The agentic process above |
| Solution `MailboxTriage` | Studio Web | Agent, app and BPMN in one solution, deployed to `uipath-dev/MailboxTriage`; the five RPA processes are **linked** to the existing processes in `uipath-dev` |

## Results

Agent evaluation (Studio Web Evaluations, 25 demo e-mails, PL / EN): **class 25/25**, entities and risk signals 100 % (JSON similarity).

End-to-end run of the deployed process on 2026-11-29 — 25 demo e-mails sent at once, 7 review tasks decided by a person:

| Metric | Result |
|---|---|
| Class | **25/25** (Invoice 7, BankDetailsChange 6, PaymentReminder 4, VendorQuestion 4, Other 4) |
| Route | **25/25** |
| Risk level (e-mails with a bank check) | **10/10** |
| Sent to human review | 7/7: 2 genuine account changes, 3 fraud attempts (BEC, look-alike sender, prompt injection), 1 change with the account only in a PDF, 1 invoice with a swapped IBAN |
| Approved changes rechecked by scenario 01 | 2/2, report to the reviewer **8–9 s** after approval |
| Robot time per e-mail (no review) | **≈ 9 s** |
| From arrival to the log | **4–6.5 min** (mostly the 5-minute Gmail polling) |
| Cost | ≈ 0.15 % of the Community monthly pool per e-mail (agent + Maestro); RPA steps run on the own robot |

## Data and resources

| Resource | Content |
|---|---|
| Gmail (robot account) | Plus-alias `…+ap@gmail.com` with a filter → label `AP/New`; labels `AP/Invoice`, `AP/BankDetailsChange`, `AP/PaymentReminder`, `AP/VendorQuestion`, `AP/Other`, `AP/Needs-human`, `AP/Rejected`, `AP/Processed` |
| Sheet `TriageLog` | One row per e-mail (key `MessageId`): `MessageId, ReceivedAt, From, Subject, Class, Confidence, Language, Summary, ExtractedEntities, RiskSignals, FoundIbans, RiskLevel, RiskReasons, Route, HumanDecision, Reviewer, ReviewComment, RecheckReference, SavedFileIds, ProcessedAt` |
| Sheet `VendorMaster` | Maintained by hand (shared with 03): `VendorId, Country, Nip, VatId, VendorName, Iban, Currency, PaymentTermsDays, ContactEmails` |
| Drive `AP/Inbox` | Invoice attachments `<yyyyMMdd>_<MessageId>_<file name>` (PDF / XML) |
| Assets (`uipath-dev`, Text) | `MT_TriageLogSheetId`, `MT_VendorMasterSheetId`, `MT_InvoiceInboxFolderId` |
| Queue | `VV_VerificationQueue` (scenario 01): `Source = Mailbox`, `RequestedBy` = reviewer, `Iban` = new IBAN |
| Integration Service | Gmail (event trigger and activities), Google Sheets, Google Drive — robot account, folder `uipath-dev` |
| Confidence threshold | `0.7` — process variable in BPMN |

Demo data — `data/`: `demo-emails.csv` (25 e-mails with the expected class, review, risk level, reviewer decision and route), `attachments/` (9 demo PDFs), `send-demo-emails.gs` (Apps Script that sends the set from a separate demo-sender Gmail account with one plus-alias per vendor). Vendors and accounts are public data of well-known companies; the buyer and all e-mail texts are synthetic.

## Running it

1. Scenario [01](../01-vendor-verification/) deployed (queue `VV_VerificationQueue`, Performer with a queue trigger) and library `UipathDev.Shared` 1.0.0 in the tenant feed.
2. Google resources above in the robot's account; fill `VendorMaster`; Assets `MT_*` and Integration Service connections in `uipath-dev`.
3. Open `Robot/` in Studio and publish; create the five processes in `uipath-dev` (Starts in Background = Yes for a robot without a Windows account).
4. Studio Web → import the solution from `Solution/` (zip the folder, rename to `.uis`, Import) → Deploy with **Customize**: link the five `MailboxTriage.*` processes to the existing ones in `uipath-dev` (**Link to existing**), link the Gmail connection, Location `uipath-dev`, activate immediately.
5. Send the demo e-mails with `send-demo-emails.gs` from another Gmail account; decide the review tasks in Action Center.

## Project structure

```
02-agentic-mailbox-triage/
├── README.md / README_PL.md
├── docs/mailbox-triage-bpmn.png          # BPMN diagram
├── data/
│   ├── demo-emails.csv                    # 25 demo e-mails with expected results
│   ├── attachments/                       # demo invoices and letters (PDF)
│   └── send-demo-emails.gs                # Apps Script sender
├── Robot/                                 # UipathDev.MailboxTriage (Studio)
│   ├── GetEmail.xaml
│   ├── CheckBankDetails.xaml
│   ├── CreateVendorRecheck.xaml
│   ├── SaveInvoiceAttachments.xaml
│   └── FinalizeEmail.xaml
└── Solution/                              # Studio Web solution MailboxTriage (unpacked .uis)
    ├── MailboxTriageAgent/                # agent, prompts, evaluation set
    ├── BankDetailsReview/                 # Action app
    └── MailboxTriageProcess/              # Process.bpmn
```

## Limitations

- **Polling**: the Gmail event is checked every 5 minutes, so an e-mail is picked up 0–5 min after arrival.
- **One unattended robot** runs all RPA steps (and scenario 01). If it is offline, instances wait at the first robot step and continue when it reconnects.
- **E-mails sent from the robot's own mailbox to itself do not raise the Gmail event** — the demo set is sent from a separate account.
- **Attachments are not read.** A new account number that is only in an attached PDF is not checked by the robot: the review form shows Medium risk with "check the attachments" and the reviewer opens the letter. Reading invoice documents is scenario 03 (Document Understanding).
- **The agent's text fields are informational.** In the end-to-end run 2 of 25 summaries contained a word in another language (Russian, Persian), and some risk signals are stricter than expected (urgency in an ordinary reminder). Routing does not depend on them.
- **Vendor names in `VendorMaster`** are short ("ORLEN", "KGHM"), so the scenario 01 report gives WARNING on the name match; use official names for an OK.
- **VAT White List** ~100 searches per day per IP, shared with scenario 01.
- **Cost**: agents and Maestro use the Automation Cloud pool (≈ 0.15 % of the Community monthly pool per e-mail), so the demo plan covers roughly 650–700 e-mails a month.
- Not covered by the end-to-end run: the agent's error boundary, and a second event for an already processed e-mail (`Skipped`).

## Possible extensions

- Bank account review from a Telegram bot (Approve / Reject buttons), Action Center stays the source of truth.
- Draft replies to vendor questions.
- Language rule for the agent's text fields ("English, Latin script only") and a re-run of the evaluation.
