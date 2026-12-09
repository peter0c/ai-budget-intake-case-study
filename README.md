# AI-Assisted Budget Intake: Program Case Study

> **Note:** This is an anonymized case study. The organization is fictional ("Harborline Marketing"), and **all data, names, amounts and request numbers in the demo are fictional sample data**. The interactive demo is a recreation built for illustration. It is not a screenshot of any real system.

An end-to-end workflow for **incremental strategic budget requests**: one governed path from ask to decision, where **AI advises, humans decide, and automation executes**.

![Demo walkthrough](docs/screenshots/demo-walkthrough.gif)

## At a glance

| | |
|---|---|
| **Type** | Program / TPM case study (process redesign + AI-assisted workflow) |
| **My role** | Program lead, from problem framing through launch |
| **Approach** | Low-code, built with the engineering team |
| **Principles** | AI advises · Humans decide · Automation executes |
| **Project figures** | 4 manual hand-offs → 1 governed path · about 7 days request-to-decision (before) · launched in 3 weeks |

## The problem

Each fiscal year a marketing organization and its finance partners decide how to allocate incremental strategic budget. There was no standard way in:

- Requests were scattered across inboxes.
- Tracking happened offline, in spreadsheets that went stale, with no audit trail.
- Every ask looked different, so it was hard to compare requests or capture the ROI and KPIs behind them.

## The old process

Four manual hand-offs per request:

1. Email the ask (free-form, no standard fields)
2. Log it in a spreadsheet (the tracker goes stale quickly)
3. Chase missing detail (back-and-forth threads before review)
4. Follow up on status (requesters email to ask where things stand)

On average this took **about 7 days from request to decision**, with reviewers spending their time gathering detail instead of deciding.

![The old process](docs/screenshots/01-old-process.png)

## The solution

One governed path from ask to decision:

```mermaid
flowchart LR
    A[Requester opens<br/>intake site] --> B[Low-code form app<br/>4 sections]
    B --> C[Workflow automation<br/>record + request number<br/>+ confirmation email]
    C --> D[(System of record)]
    D --> E[LLM review agents<br/>summary, gaps, rating,<br/>strategy fit]
    E -->|advisory only| F{Finance leads<br/>review and decide}
    F -->|approve / reject /<br/>ask for more info| G[Workflow automation<br/>approval ID, emails,<br/>archive, status report]
    G --> D
    D -.-> H[Requester status report<br/>row-level security]
    D -.-> I[Weekly digest<br/>to approvers]

    classDef ai fill:#FFF4E5,stroke:#D98E04,color:#5a3a00;
    classDef human fill:#E3F3F0,stroke:#0F766E,color:#0B2E2C;
    class E ai;
    class F human;
```

| Stage | Who/what | Role |
|---|---|---|
| 1. Start at the site | Requester | One front door for all requests |
| 2. Submit the form | Requester | Low-code form app captures the full business case in 4 sections |
| 3. Get confirmation | Automation | Record and request number created; confirmation email sent |
| 4. Agents review | AI (advisory) | Summary, gaps, rating and strategy fit saved to the record |
| 5. Finance leads decide | Human | Approve, reject or ask for more info |
| 6. Workflow completes | Automation | Approval ID, emails, archive and status report |

The system is built on a **low-code enterprise stack**: an intake site, a low-code form app, workflow automation, LLM review agents, a BI status report, and a review app for finance leads.

![Solution flow](docs/screenshots/02-solution-flow.png)

## User journey

**1. Start on the intake site.** A single front door for every budget request.

![Intake site](docs/screenshots/03-intake-site.png)

**2. Complete the form in four sections:** request details; strategy and impact (including the KPI it should move); investment by quarter; and risks and dependencies (including what happens if it is not funded).

![Intake form: request details](docs/screenshots/04-intake-form-details.png)
![Intake form: investment and risks](docs/screenshots/05-intake-form-investment.png)

**3. Submit.** The request is saved to one consolidated system of record and a request number is assigned automatically. Attachments are optional.

![Submitted](docs/screenshots/06-submitted-request-number.png)

**4. Get an instant confirmation email** listing every detail of the request, with a link to check for updates.

![Confirmation email](docs/screenshots/07-confirmation-email.png)

**5. Track status any time** in an embedded report. Row-level security means each requester sees only their own requests.

![Status report](docs/screenshots/08-requester-status-report.png)

**6. In parallel, AI agents review each request.** A review agent summarizes the ask, rates it and flags gaps; a strategy agent checks alignment with leadership priorities and feeds the review agent. Results are written back to the record. All of it is advisory.

![AI review agents](docs/screenshots/09-ai-review-agents.png)

**7. Weekly digest.** Approvers get one email listing every pending request with its AI rating and a plain-language summary of gaps.

![Weekly digest](docs/screenshots/10-weekly-digest.png)

**8. Finance leads review one request at a time** in a review app, starting from an AI-generated executive brief, the quarterly funding and the strategic context, then add review notes.

![Review queue](docs/screenshots/11-review-queue.png)

**9. A human records the decision:** approved amount, quarterly split and approval status.

![Decision form](docs/screenshots/12-decision-form.png)

**10. Approval email with the next step.** The decision is saved to the system of record and the requester receives an approval reference number and the approved quarterly split.

![Approval email](docs/screenshots/13-approval-email.png)

## Governance

- **Human in the loop.** The AI agents never approve or reject. Their output is labeled *advisory only* and finance leads make every decision.
- **Audit trail.** One consolidated system of record replaces inboxes and offline trackers. Every decision is stored with its own approval ID.
- **Access control.** Requesters see only their own requests (row-level security on the status report).
- **Consistent inputs.** A standard form with required fields means every request carries the same strategy, KPI, investment and risk information before anyone reviews it.
- **Clear separation of duties.** AI summarizes and flags, humans judge, automation handles the routine steps (numbering, notifications, archiving).

## My role

I led the program from problem framing through launch, working with the engineering team on a low-code build.

## Results

These are the figures from the project itself:

| Measure | Figure |
|---|---|
| Manual hand-offs per request, before | **4** (now one governed path) |
| Average request-to-decision time, before | **about 7 days** |
| Time to launch | **3 weeks**, low-code |

![Project results](docs/screenshots/14-project-results.png)

## Lessons learned: design principles from the demo

- **Give people one front door.** A single entry point and one system of record removes the scattered-inbox problem.
- **Make AI advisory.** Agents that summarize, rate and flag gaps save reviewers from gathering detail, while the decision stays with people.
- **Standardize the ask.** Required fields (strategy, KPI, quarterly investment, risks) make requests comparable and reviewable.
- **Automate the routine, not the judgment.** Request numbers, confirmations, digests and approval notices are automated; approval is not.
- **Keep requesters informed automatically.** Confirmation emails, a status report and approval notices remove the need for status-chasing emails.
- **Low-code gets to launch quickly.** Building on a low-code stack with the engineering team kept time to launch to 3 weeks.

## View the demo

The demo is a single self-contained HTML file with no external assets.

- Open [`demo/index.html`](demo/index.html) in a browser (download the repo or use "Raw" locally).
- Controls: **→ / Space** next, **←** back, **N** speaker notes, **F** full screen, **Home / End** first / last screen. Click the pulsing highlights on the walkthrough screens to advance. You can jump to a screen with a URL hash such as `#7` or `#7.2`.
- GitHub Pages hosting can be added later.

## Repository contents

```
.
├── README.md
├── LICENSE                  MIT
├── demo/index.html          Interactive demo (fictional sample data)
└── docs/screenshots/        Screenshots and a short GIF of the demo
```

## License

[MIT](LICENSE)
