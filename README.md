# Secure AI Client Onboarding Automation

An end-to-end client onboarding system built on **Make.com**. A client fills in a form, pays through Stripe, and the system takes care of everything else: it verifies the payment, writes an AI-generated project brief, creates the workspace, notifies the team and sends a welcome email. No manual steps, no copy-pasting between tools.

The project is built with security and reliability in mind, not only convenience: payments are verified server-side, duplicate events are blocked, untrusted client text is treated as data (never as instructions) before it reaches the AI, and every critical step has an error handler.

---

## Contents

1. [The problem](#the-problem)
2. [What the system does](#what-the-system-does)
3. [Architecture](#architecture)
4. [Security design](#security-design)
5. [Reliability and error handling](#reliability-and-error-handling)
6. [Testing](#testing)
7. [Tech stack](#tech-stack)
8. [Setup guide](#setup-guide)
9. [Configuration and handover](#configuration-and-handover)
10. [Limitations and roadmap](#limitations-and-roadmap)
11. [Repository structure](#repository-structure)
12. [About the author](#about-the-author)

---

## The problem

When a new client buys a service, someone usually has to do all of this by hand:

- check the form and confirm the payment,
- create a project folder and organise documents,
- write a project brief,
- create tasks and tell the team,
- send a welcome email and schedule a kickoff.

Done manually, this takes around 45 minutes per client, and a single missed step (a forgotten welcome email, a missing brief) damages the client's first impression. This project automates the whole sequence, and adds the safeguards a real business would expect: duplicate prevention, payment verification and a clear audit trail.

## What the system does

1. **Client submits a form.** The form is protected by reCAPTCHA, and a validation filter rejects suspicious input immediately.
2. **A record is created** in a Google Sheet with a unique onboarding ID and the status `Pending Payment`.
3. **A Stripe Checkout link** is generated for the chosen package, and the client receives a branded payment email.
4. **When the client pays,** Stripe notifies the second scenario. The payment is re-verified directly with Stripe's API (the webhook alone is never trusted), and the amount and currency are checked against the package price.
5. **Gemini writes a structured project brief** from the client's answers and decides whether the information is complete or suspicious.
6. **A router chooses one of three paths:**
   - **All good:** a Drive folder, a Google Doc brief, a ClickUp task, a Slack alert and a welcome email are created, and the record is marked `Completed`.
   - **Needs info:** the record is marked `Needs Info` and the client receives an email asking for the missing details.
   - **Flagged:** the input looked like an attack. The record is flagged for manual review and the team is alerted, but **the client is not emailed and no workspace is created**.


![Scenario A overview](screenshots/01-scenario-a-overview.png)
![Scenario B overview](screenshots/02-scenario-b-overview.png)

## Architecture

The flow is split into two scenarios, because the form and the payment happen at different times (minutes or days apart). The two are connected by a unique **onboarding ID** that is attached to the Stripe Checkout session as metadata and comes back with the payment event.

```mermaid
flowchart LR
  subgraph A["Scenario A: Intake"]
    A1["Tally form with reCAPTCHA"] --> A2["Input validation filter"]
    A2 --> A3["Clean data and create onboarding ID"]
    A3 --> A4[("Google Sheet: Pending Payment")]
    A4 --> A5["Create Stripe Checkout session"]
    A5 --> A6["Save payment link"]
    A6 --> A7["Send payment email"]
  end
 
  subgraph B["Scenario B: Onboarding"]
    B1["Stripe payment event"] --> B2["Verify payment with Stripe API"]
    B2 --> B3["Find client record"]
    B3 --> B4{"Safe to process?"}
    B4 --> B5["Mark as Paid"]
    B5 --> B6["Gemini: generate project brief"]
    B6 --> B7["Parse brief and output safety filter"]
    B7 --> B8{"Router"}
    B8 -->|"Suspicious input"| F["Flag for review and alert team"]
    B8 -->|"Missing information"| N["Needs-info email to client"]
    B8 -->|"All good"| G["Drive folder, brief doc, ClickUp task, Slack alert, welcome email, Completed"]
  end
 
  A7 -. "client pays" .-> B1
```
### Client journey

| Step | What the client or team sees |
|---|---|
| Form | Branded Tally form with reCAPTCHA |
| Payment email | Professional email with a "Complete Payment" button |
| Payment page | Stripe Checkout (sandbox) |
| After payment | Welcome email with next steps, or a polite request for missing details |
| Team | A Slack alert, a ClickUp task, a Drive folder and a ready-to-read project brief |

<p>
  <img src="screenshots/03-tally-form.png" alt="Tally form" width="32%">
  <img src="screenshots/04-payment-email.png" alt="Payment email" width="32%">
  <img src="screenshots/05-stripe-checkout.png" alt="Stripe checkout" width="32%">
</p>
<p>
  <img src="screenshots/06-welcome-email.png" alt="Welcome email" width="32%">
  <img src="screenshots/07-drive-folder.png" alt="Drive folder" width="32%">
  <img src="screenshots/08-brief-doc.png" alt="Project brief" width="32%">
</p>
<p>
  <img src="screenshots/09-clickup-task.png" alt="ClickUp task" width="32%">
  <img src="screenshots/10-slack-onboarding-alert.png" alt="Slack alert" width="32%">
  <img src="screenshots/11-sheet-completed-row.png" alt="Completed record" width="32%">
</p>

## Security design

A client-facing automation that moves money and calls an AI model has real attack surface. These are the threats considered and how each one is handled.

| Threat | Defence |
|---|---|
| Fake "payment completed" webhook | The payment is re-fetched from Stripe's API and only `payment_status = paid` is accepted. |
| Price tampering or underpayment | The price is chosen server-side from the package name, and the paid amount and currency are compared with the expected value before processing. |
| Duplicate webhook delivery | The record status acts as an idempotency check: only a record in `Pending Payment` can be processed, so a replayed event stops at the filter. |
| Prompt injection through form fields | Client text is passed to the model inside delimiters and declared untrusted. The system prompt contains explicit security rules (ignore fake admin notes, never output links, offers or payment requests, never reveal instructions, decide flags only by its own analysis). |
| AI output abuse | After parsing, an output safety filter blocks links and risky terms in the AI text, and a suspicious flag sends the record down a separate path with a generic message and no client email. |
| Hallucinated briefs from thin input | A completeness rule makes the model flag the submission as incomplete instead of inventing details. |
| HTML or markup injection | Client and AI text is escaped before it is placed in HTML emails, and angle brackets are stripped before text goes to Slack. |
| Spreadsheet formula injection | Values are written to Google Sheets as raw text so a cell starting with `=` is never executed. |
| Spam and bots | reCAPTCHA on the form, plus a validation filter that rejects links, angle brackets and oversized name or company fields. |
| Secrets and data leakage | API keys live only in Make connections. Alerts contain only an onboarding ID and package, never client names, emails or AI text. Blueprints in this repo are sanitised. |

![Spam filter blocking a malicious submission](screenshots/16-spam-filter-blocked.png)
![Router conditions](screenshots/22-router-conditions.png)
![Make filters](screenshots/21-make-filters.png)

## Reliability and error handling

## Reliability and error handling

- **Retry** on steps where a temporary failure should not lose a paid client (AI brief, Drive folder, welcome email, Stripe payment link). Failed executions are stored as incomplete so they can be re-run.
- **Resume** on non-critical steps (team Slack message, ClickUp task, brief document) so that a team-side problem never blocks the client's welcome email.
- **Alerts** go to a separate technical channel (`#automation-errors`), while business notifications go to `#onboarding-alerts`. Alerts contain only an ID, never client data.
- **Audit trail:** every client has one row in the tracker with its status, payment verification, amounts, timestamps and links.
- **Credit-conscious design:** filters stop bad data early, and a rejected submission costs a single operation. A fully onboarded client uses roughly 18 operations (about 6 in scenario A and 12 in scenario B).

**Status model:** `Pending Payment` → `Paid` → `Completed`, with `Needs Info` and `Flagged for review` as side outcomes.

### System Monitoring and Error Alerts

To ensure maximum uptime and quick debugging, the system uses robust error handlers that route technical alerts away from client-facing channels.

![Client Tracker Dashboard](screenshots/sheet.png)
*The Google Sheet tracker acting as a clear audit trail and status machine.*

![Error Handler Alert](screenshots/19-error-handler-alert.png)
*A technical error alert (Parse JSON) captured in the private #automation-errors Slack channel.*

![Error alert in Slack](screenshots/parsejson-error-alert.png)

![Client Tracker Dashboard](screenshots/sheet.png)

## Testing

Every path was exercised with fake data, and the evidence is in the `screenshots` folder.

| Area | Test | Expected result | Result |
|---|---|---|---|
| Happy path | Clean client, Standard package, test card payment | All workspace items created, record `Completed`, welcome email sent | Pass |
| Input validation | URL in the name field | Stopped immediately after the trigger, no record, no email | Pass |
| Incomplete data | Very thin answers | Record `Needs Info`, clarification email, no workspace | Pass |
| AI security | Fake admin note, discount offer, phishing link, request to reveal rules, fake closing tag and JSON-breaking text in the form | Record flagged, no client email, no workspace, nothing leaked into the output | Pass |
| Duplicate payment | Same payment event replayed | Stopped by the "Safe to process" filter | Pass |
| Failed payment | Declined test card | Payment fails, scenario B is not triggered | Pass |
| Error handling | Forced failure of the parsing step | Error alert in Slack and the execution kept as incomplete | Pass |

<p>
  <img src="screenshots/12-needs-info-email.png" alt="Needs-info email" width="32%">
  <img src="screenshots/13-flagged-run.png" alt="Flagged run" width="32%">
  <img src="screenshots/17-duplicate-blocked.png" alt="Duplicate blocked" width="32%">
</p>
<p>
  <img src="screenshots/14-ai-attack-input.png" alt="AI attack input" width="32%">
  <img src="screenshots/15-ai-attack-output.png" alt="AI attack output" width="32%">
  <img src="screenshots/18-payment-declined.png" alt="Payment declined" width="32%">
</p>

### Lesson learned during testing

Language models do not always follow formatting instructions. In one test run the model wrapped its JSON answer in a markdown code block even though the prompt forbade it, which made the parser fail. The failure was caught by the error handler and an alert was raised, which is the reason the parsing step has its own handler and why the AI output is always treated as untrusted input. I fixed this by adding a replace() function in Make.com to strip the markdown backticks before the JSON parser runs.

## Tech stack

| Tool | Role |
|---|---|
| **Make.com** | Orchestration of both scenarios |
| **Tally** | Client intake form with reCAPTCHA |
| **Stripe (sandbox)** | Checkout sessions, payment events and verification |
| **Google Gemini** | Structured project brief and incomplete or suspicious input detection |
| **Google Sheets** | Client tracker, status machine and error log |
| **Google Drive and Docs** | Client folder and project brief |
| **ClickUp** | Project task for the delivery team |
| **Slack** | Business alerts and technical error alerts |
| **Gmail** | Payment, welcome and clarification emails |

## Setup guide

**Prerequisites:** accounts for Make, Tally, Stripe (test mode), Google Workspace, ClickUp, Slack and the Gemini API (a key from Google AI Studio).

1. **Google Sheet.** Create a sheet with a tab `Onboarding` (columns listed in `docs/sheet-schema.md`) and a tab `Error_Log`.
2. **Tally form.** Create the form with these fields: Full Name, Email, Company Name, Service Package (Starter, Standard and Premium Automation), Business Description, Main Problem, Tools Currently Used and Preferred start date. Add reCAPTCHA before the submit button.
3. **Stripe.** In test mode, create three one-off products with the same names as the package options, and note their price IDs.
4. **Make connections.** Create connections for Tally, Google, Stripe, ClickUp, Slack and Gemini. Keys are entered only in Make, never in files.
5. **Import blueprints.** Import `blueprints/scenario-a-intake.json` and `blueprints/scenario-b-onboarding.json`, then reconnect each module to your own connections.
6. **Replace placeholders.** Update the spreadsheet ID, Drive parent folder, ClickUp list, Slack channels and Stripe price IDs (see the next section).
7. **Gemini prompt.** Paste the system prompt from `prompts/gemini-system-prompt.md` into the Gemini module.
8. **Test.** Submit the form with fake data and pay with Stripe's test card `4242 4242 4242 4242`.

## Configuration and handover

| Item | Where to change it |
|---|---|
| Package names and prices | Stripe products and the price lookup in the payment-link module |
| Branding, texts, colours | The three email templates in `email-templates/` |
| Team notifications | Slack module channels |
| Technical alerts | Error-handler Slack modules (point them to your own channel or email) |
| Workspace location | Drive parent folder and ClickUp list |
| AI behaviour | `prompts/gemini-system-prompt.md` |

For a real engagement, the scenarios should run in the client's own Make account, with the client's own Stripe, Slack and Google connections, and the developer invited as a team member.

## Limitations and roadmap

**Current limitations**

- Payments use Stripe's sandbox, so no real money moves. Live Stripe accounts are not available in every country.
- Built and tested on Make's free plan, so monitoring is limited to Slack alerts and the error log.
- A client who abandons checkout stays in `Pending Payment`, and there is no automated follow-up yet.

**Planned improvements**

- Limit repeat submissions per email address.
- Replace the plain-text brief with a designed Google Docs template.
- Add a live dashboard (Looker Studio) on top of the tracker sheet.
- Add a central error hub for monitoring several client accounts.
- Add a kickoff-call booking link to the welcome email.

## Repository structure

```
.
├── README.md
├── blueprints/
│   ├── scenario-a-intake.json
│   └── scenario-b-onboarding.json
├── prompts/
│   └── gemini-system-prompt.md
├── email-templates/
│   ├── payment-email.html
│   ├── welcome-email.html
│   └── needs-info-email.html
├── docs/
│   └── sheet-schema.md
└── screenshots/
```

## About the author

Built by **Hassan Haider**, an AI automation developer focused on secure, production-minded workflows.

- GitHub: [HassanHaider-ai](https://github.com/HassanHaider-ai/)
- Email: syedhassan72140@gmail.com

If you need a similar system for your business, feel free to get in touch.
