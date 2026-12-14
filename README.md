# FileTracker

**Chain-of-custody tracking for physical patient files in hospitals, from admission at Reception to offsite scanning and archiving.**

> This is a showcase repository. The source code is private.
> All screenshots use sample data. No real patient or staff information appears here.

---

## The problem

In a hospital filing room, nobody can say for certain who holds a particular patient file right now. Files pass between Reception, ward clerks, case managers, filing clerks and an offsite scanning vendor. Each handover is recorded on paper or in a handover book, if it is recorded at all. Finding one file can take up to an hour of phone calls and walking between wards, and urgent requests have to wait.

I work as a filing clerk at a Life Healthcare hospital and saw this every day. FileTracker is my answer to it.

## What it does

- **One named custodian per file.** Every physical file always has exactly one responsible person. A file someone sends stays their responsibility until the recipient accepts it.
- **Send and receive on a phone or PC.** Time-stamped handovers replace handover books: tick the files, choose a person, send.
- **File search.** Shows where a file is, who has it, and its full history.
- **Boxing for offsite scanning.** Files are boxed against the vendor's validation sheet, and the system flags any file not yet handed over.
- **Internal requests.** Request, approve, issue and return files, with due dates and overdue flags.
- **Monthly admissions reconciliation.** Upload the month's admissions report and see, per visit, which files are archived, outstanding or overdue for scanning. A manager then signs it off in the system.
- **Automatic clocks.** Overdue handovers, scanning deadlines and loan due dates are flagged without anyone checking by hand.
- **Multi-hospital from day one.** Each hospital's data is kept separate from every other hospital's.

## A file's journey

```mermaid
flowchart LR
    A[Reception<br/>logs the file] --> B[Ward clerk<br/>scrubs on discharge]
    B --> C[Case manager<br/>receives and checks]
    C --> D[Filing clerk<br/>receives]
    D --> E[Boxed against<br/>validation sheet]
    E --> F[Collected for<br/>offsite scanning]
    D -.-> R[Requested, approved,<br/>issued and returned]
    R -.-> D
```

Every arrow is a send followed by a receive, recorded with who, when and to whom.

## Screenshots

| Log a new file (desktop) | Send files from a phone |
| --- | --- |
| <img src="screenshots/01-log-a-file.png" width="420" alt="Log a file form with visit number confirmation, file type and admitting ward"> | <img src="screenshots/02-send-from-phone.png" width="240" alt="Phone screen with ticked files and a recipient picker"> |

**Create a box for offsite scanning.** The system matches every visit on the vendor's validation sheet and flags files still held elsewhere.

<img src="screenshots/03-create-box.png" width="760" alt="Create new box screen matching visits against a validation sheet">

**Internal request and approval.** No paper form, and the approval stays on record.

<img src="screenshots/04-internal-request.png" width="760" alt="Internal requests register with a request awaiting approval">

**Monthly admissions reconciliation and manager sign-off.**

<img src="screenshots/05-adm016-sign-off.png" width="760" alt="Admissions report with archive status per visit and a sign-off dialog">

**One search, the whole story.** Every step of a file's life, from logging to collection.

<img src="screenshots/06-file-history.png" width="420" alt="File history timeline from logging to collection">

## Architecture

```mermaid
flowchart LR
    U[Staff on phone or PC] --> FE[React single-page app<br/>hosted on Cloudflare Pages]
    FE -->|sign-in| AUTH[Supabase Auth]
    FE -->|reads, filtered by<br/>row-level security| DB[(PostgreSQL)]
    FE -->|every write| FN[Database functions<br/>check role, file state<br/>and hospital]
    FN --> DB
    FN --> AUD[(Append-only<br/>audit trail)]
    FE -->|admin tasks only| EF[Edge Functions]
    EF --> AUTH
```

## Engineering highlights

- **Security in the database, not just the UI.** Row-level security is on for every table. The app cannot write to a table directly. Every write goes through a PostgreSQL function that checks the caller's role, the file's current state and the hospital boundary, and records its audit entry in the same transaction.
- **Tamper-proof audit trail.** Custody events and the access log are append-only. Updates, deletes and truncation are blocked at three separate layers. Corrections are added as new entries and never overwrite history.
- **Role-based capabilities.** There are 21 roles. Each user's menu is built from what their role is allowed to do, not from separate screens for each role.
- **Tested.** 1,758 database assertions and 1,563 interface checks were passing in November 2026. A full conformance review of the permission model, done by impersonating real accounts, closed 20 of 20 findings.
- **Load-tested.** A separate project was seeded with six months of simulated activity (39,500 files, 215,663 custody events). After performance work, the slowest read fell from 1.4 s to 107 ms.
- **Privacy by design.** The system tracks visit numbers, not clinical content. It stores no documents, diagnoses or ID numbers.
- **Preview-first releases.** Every change goes to a preview deployment and is tested with a real login before it is merged and goes live.

## How it was built

I am the product owner and architect. I built FileTracker over about six months in 2026, alongside my final-year Computer Science studies, using AI-assisted development: Claude for planning and Claude Code for implementation.

My part:

- Writing the requirements from the hospital's records procedures and from how work actually happens on the floor
- Designing the data model, business rules, user roles and screen structure
- Making every product decision and specifying each change
- Reviewing the results and testing every release myself before it went live
- Presenting the system to management and IT, and running the test with staff

## Tech stack

| Layer | Technology |
| --- | --- |
| Front end | React (Vite), JavaScript |
| Back end | Supabase: PostgreSQL, Auth, Edge Functions |
| Security | Row-level security, PostgreSQL functions, append-only audit tables |
| Hosting | Cloudflare Pages |
| Testing | Database assertion suite, interface checks, screenshot comparison, load testing |
| Workflow | Git and GitHub, preview deployments, AI-assisted development (Claude Code) |

## Status

The dummy-file test with hospital staff was completed in November 2026. FileTracker is currently being evaluated by Life Healthcare.

## About me

**Sizwesamantungwa Khumalo.** BSc Computer Science (UNISA). All modules are complete and I graduate in 2027. I'm looking for an entry-level software developer role or a graduate programme.

---

© 2026 Sizwesamantungwa Khumalo. All rights reserved. FileTracker is my original work. No licence to use, copy or modify it is granted.
