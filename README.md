# AI-Assisted Budget Intake: Program Case Study

> **Note:** This is an anonymized case study. The organization is fictional ("Harborline Marketing"). **All data, names, amounts and request numbers in the demo are fictional sample data**, and the interactive demo is a recreation built for illustration, not a capture of any real system.

One governed path for incremental strategic budget requests, from ask to decision, where **AI advises, humans decide, and automation executes**.

**[▶ Live demo](https://peter0c.github.io/ai-budget-intake-case-study/demo/)** (click through it, or press → to advance)

![Demo walkthrough](docs/screenshots/demo-walkthrough.gif)

## At a glance

| | |
|---|---|
| **Type** | Program / TPM case study: process redesign plus an AI-assisted workflow |
| **My role** | Program lead, from problem framing through launch |
| **Approach** | Low-code, built with the engineering team |
| **Principles** | AI advises · Humans decide · Automation executes |
| **Project figures** | 4 manual hand-offs → 1 governed path · about 7 days request-to-decision (before) · launched in 3 weeks |

## My role

I led the program from problem framing through launch, working with the engineering team on a low-code build.

- [TBD: scope of ownership, e.g. what I owned end to end vs. partnered on]
- [TBD: team size and composition]
- [TBD: how I drove delivery, e.g. planning, cadence, stakeholder management]
- [TBD: what I personally decided or unblocked]

## Problem and old process

Each fiscal year a marketing organization and its finance partners decide how to allocate incremental strategic budget. There was no standard way in:

- Requests were scattered across inboxes.
- Tracking happened offline, in spreadsheets that went stale, with no audit trail.
- Every ask looked different, so it was hard to compare requests or capture the ROI and KPIs behind them.

The old process had **four manual hand-offs** per request:

1. Email the ask (free-form, no standard fields)
2. Log it in a spreadsheet (the tracker goes stale quickly)
3. Chase missing detail (back-and-forth threads before review)
4. Follow up on status (requesters email to ask where things stand)

On average this took **about 7 days from request to decision**, with reviewers spending their time gathering detail instead of deciding.

![The old process](docs/screenshots/01-old-process.png)

## Solution and architecture

One governed path from ask to decision:

```mermaid
flowchart LR
    A[Requester opens<br/>intake portal] --> B[Low-code form app<br/>4 sections]
    B --> C[Workflow automation<br/>record + request number<br/>+ confirmation email]
    C --> D[(System of record)]
    D --> E[LLM review agents<br/>summary, gaps, rating,<br/>strategy fit]
    E -->|advisory only| F{Finance leads<br/>review and decide}
    F -->|approve / reject /<br/>ask for more info| G[Workflow automation<br/>Approval ID, emails,<br/>archive, status report]
    G --> D
    D -.-> H[Requester status report<br/>row-level security]
    D -.-> I[Weekly digest<br/>to finance leads]

    classDef ai fill:#FFF4E5,stroke:#D98E04,color:#5a3a00;
    classDef human fill:#E3F3F0,stroke:#0F766E,color:#0B2E2C;
    class E ai;
    class F human;
```

| Stage | Who/what | Role |
|---|---|---|
| 1. Start at the portal | Requester | One front door for all requests |
| 2. Submit the form | Requester | Low-code form app captures the full business case in 4 sections |
| 3. Get confirmation | Automation | Record and request number created; confirmation email sent |
| 4. Agents review | AI (advisory) | Summary, gaps, rating and strategy fit saved to the record |
| 5. Finance leads decide | Human | Approve, reject or ask for more info |
| 6. Workflow completes | Automation | Approval ID, emails, archive and status report |

The system is built on a **low-code enterprise stack**: an intake portal, a low-code form app, workflow automation, LLM review agents, a BI status report, and a review app for finance leads.

### Walkthrough

1. **Start on the intake portal**, the single front door for every budget request.
   ![Intake portal](docs/screenshots/03-intake-site.png)
2. **Complete the four-section form:** request details; strategy and impact (including the KPI it should move); investment by quarter; risks and dependencies.
   ![Intake form: request details](docs/screenshots/04-intake-form-details.png)
   ![Intake form: investment and risks](docs/screenshots/05-intake-form-investment.png)
3. **Submit.** The request is saved to one system of record and a request number is assigned automatically.
   ![Submitted](docs/screenshots/06-submitted-request-number.png)
4. **Confirmation email** with every detail of the request and a link to check for updates.
   ![Confirmation email](docs/screenshots/07-confirmation-email.png)
5. **Track status** in an embedded report; row-level security shows each requester only their own requests.
   ![Status report](docs/screenshots/08-requester-status-report.png)
6. **AI agents review each request** in parallel (advisory only).
   ![AI review agents](docs/screenshots/09-ai-review-agents.png)
7. **Weekly digest** of pending requests with AI ratings and summaries.
   ![Weekly digest](docs/screenshots/10-weekly-digest.png)
8. **Finance leads review one request at a time**, starting from an AI-generated executive brief.
   ![Review queue](docs/screenshots/11-review-queue.png)
9. **A human records the decision:** approved amount, quarterly split and approval status.
   ![Decision form](docs/screenshots/12-decision-form.png)
10. **Approval email** with the Approval ID, the approved quarterly split and the next step.
    ![Approval email](docs/screenshots/13-approval-email.png)

## AI agent design

As shown in the demo, two agents review every request in parallel, and **both are advisory only**:

- **Review agent.** Summarizes the ask, gives an advisory rating (with confidence and risk level) and flags gaps, such as a KPI with no baseline or target.
- **Strategy agent.** Checks whether the request aligns with leadership's strategic priorities and feeds that result to the review agent to enrich its rating and flags.

Results are written back to the request record and surface in the weekly digest and in the review app's executive brief. The agents never approve or reject.

- [TBD: model and platform choices and why]
- [TBD: prompt / rubric design and how the rating scale was defined]
- [TBD: how agent output quality was evaluated and tuned]
- [TBD: safeguards for errors or unreliable output]

## Governance

- **Human in the loop.** Agent output is labeled *advisory only*; finance leads make every decision.
- **Audit trail.** One system of record replaces inboxes and offline trackers, and every decision is stored with its own Approval ID.
- **Access control.** Requesters see only their own requests (row-level security on the status report).
- **Consistent inputs.** A standard form with required fields means every request carries the same strategy, KPI, investment and risk information before anyone reviews it.
- **Separation of duties.** AI summarizes and flags, humans judge, automation handles the routine steps (numbering, notifications, archiving).

## Stakeholders

Roles visible in the demo: **requesters** who submit and track requests, **sponsors** named on each request, **finance leads** who review and decide, and the **engineering team** that built the solution with me.

- [TBD: stakeholder list: names or functions, and what each needed from the program]
- [TBD: how stakeholders were engaged and aligned]
- [TBD: who sponsored or approved the program]

## Decisions and trade-offs

Design decisions visible in the demo: AI is advisory and people decide; one front door and one system of record; a standard four-section form; routine steps are automated; the build is low-code.

- [TBD: key decisions, and the alternatives considered]
- [TBD: trade-offs, e.g. speed to launch vs. scope, build vs. buy]
- [TBD: what was deliberately left out of the first release]

## Risks

Risk controls visible in the demo: advisory-only AI, row-level security, required form fields, and an auditable Approval ID for each decision.

- [TBD: delivery risks and how they were managed]
- [TBD: adoption and change-management risks]
- [TBD: AI / data-quality risks and mitigations]

## Results

Figures from the project itself:

| Measure | Figure |
|---|---|
| Manual hand-offs per request, before | **4** (now one governed path) |
| Average request-to-decision time, before | **about 7 days** |
| Time to launch | **3 weeks**, low-code |

![Project results](docs/screenshots/14-project-results.png)

## Lessons learned

Design principles this project reflects:

- **Give people one front door.** A single entry point and one system of record removes the scattered-inbox problem.
- **Make AI advisory.** Agents that summarize, rate and flag gaps spare reviewers from gathering detail, while the decision stays with people.
- **Standardize the ask.** Required fields (strategy, KPI, quarterly investment, risks) make requests comparable and reviewable.
- **Automate the routine, not the judgment.** Request numbers, confirmations, digests and approval notices are automated; approval is not.
- **Keep requesters informed automatically.** Confirmation emails, a status report and approval notices remove status-chasing emails.
- **Low-code gets to launch quickly.** Building on a low-code stack with the engineering team kept time to launch to 3 weeks.

- [TBD: personal reflections: what I would do differently]

## Demo, contents and license

**Live demo:** https://peter0c.github.io/ai-budget-intake-case-study/demo/. It is a single self-contained HTML file with no external assets, so you can also open [`demo/index.html`](demo/index.html) locally.

Controls: **→ / Space** next, **←** back, **N** speaker notes, **F** full screen, **Home / End** first / last screen. Click the pulsing highlights to advance, or jump to a screen with a URL hash such as `#7` or `#7.2`.

```
.
├── README.md
├── LICENSE                  MIT
├── demo/index.html          Interactive demo (fictional sample data)
└── docs/screenshots/        Screenshots and a short GIF of the demo
```

Licensed under the [MIT License](LICENSE).
