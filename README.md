# grok-bot-life-ops

A real household operations system built on [Grok Bot](https://grok.com): a team of specialist agents, a Raspberry Pi 5 as an always-on workplace, and scheduled routines with hard approval gates.

I am not a professional developer. I work in IT operations and security in north Alabama. I built this to run family logistics and personal finance in production — not as a demo app, but as the way my week actually works.

This repository is the public, sanitized write-up I am linking as work sample for [Grok for Builders](https://grok.com/builders). It describes the architecture, the guardrails, and a few reusable routine templates. It does not contain credentials, private logs, or family data.

## Why this exists

Grok Bot can already chat, browse, run commands, and keep a schedule. The useful part, for me, was turning that into an *operating system* for life ops:

- One main operator, plus specialist agents that actually coordinate with each other
- Routines that fire on a clock or when mail arrives, and stay quiet when there is nothing to say
- A home server the agents can use without tying work to my laptop
- Research that would burn the weekly Grok usage budget, offloaded to a CLI on the Pi
- A short list of non-negotiable guardrails: secrets in a vault, read-only by default, and no send or purchase without my yes in chat

## Architecture

```mermaid
flowchart TB
  subgraph Inputs["Inputs"]
    Mail["Mail and calendars"]
    Newsletters["School newsletters"]
    Alerts["Public market alerts"]
    HomeNet["Home network and Pis"]
  end

  subgraph Team["Grok Bot team"]
    Sadie["Sadie — main operator"]
    Finance["FinanceBot"]
    Cards["Credit Card Bot"]
    Travel["TravelBot"]
    Kids["Per-kid schedule bots"]
  end

  subgraph Pi["Raspberry Pi 5"]
    Pihole["Pi-hole"]
    Tailscale["Tailscale exit node and subnet router"]
    Shell["Always-on agent shell"]
    Research["Offloaded research CLI"]
  end

  Vault["Credential vault"]
  David["Me — approvals and decisions"]
  Ledgers["Local ledgers and files — receipts, paper trades, notes"]

  Mail --> Sadie
  Newsletters --> Sadie
  Alerts --> Sadie
  Vault --> Sadie
  HomeNet --> Shell
  Sadie <--> Finance
  Sadie <--> Cards
  Sadie <--> Travel
  Sadie <--> Kids
  Sadie --> Shell
  Sadie --> Research
  Sadie --> Ledgers
  Sadie --> David
  David -->|"yes in chat"| Sadie
```

Sadie is the operator. The other bots own a domain. When a question belongs to another bot, Sadie checks with that bot and comes back with one answer — no half-updates. Reminders land as chat pop-ups on my phone. Calendars stay visual; they are not the notification channel.

## The agent team

Six Grok Bot agents, each with a narrow job:

| Agent | Role |
| --- | --- |
| **Sadie** | Main operator. Morning brief, mail triage, home-server work, orchestration, and anything that does not belong to a specialist. |
| **FinanceBot** | Household finance: benefits and plan choices, HSA/FSA, retirement contributions, taxes, and investment accounts that stay with this bot. Never moves money or submits enrollments without my OK. |
| **Credit Card Bot** | Benefits inventory: credits and reset dates, multipliers, protections, and "which card for this purchase?" Research comes from issuer pages. Full card numbers do not belong in chat. |
| **TravelBot** | Upcoming trips: watches for schedule changes, cancellations, equipment swaps, and seat changes, and only pings me when something changed or needs action. Never books, changes, or cancels without my yes. |
| **Per-kid schedule bots** | One bot per child for school schedules, activities, and reminders. They coordinate with each other on pickups and conflicts, and they do not message anyone outside my bots unless I say so. |

## What runs on a schedule

I run a set of scheduled routines on this team. I am not publishing a live count here, because that number moves as I add, merge, or retire jobs. The ones that matter week to week:

- **Daily morning brief, by 6:30 AM Central.** It has to land before I get into work — a little early is fine, late is not. Empty sections are omitted. Reminders appear when they first come due, then again the day before and the day of, not every morning.
- **Mail-triggered inbox triage.** Personal and professional inboxes are checked when mail arrives, not on a wasteful all-day poll. Newsletters and promotions are dropped before they spend usage. Family and other personal mail is summarized, and replies are drafted, not sent.
- **School newsletter to family calendar.** Newsletters are pulled on a weekday schedule, compared to the prior issue, and turned into calendar events. Existing entries on the shared family calendar are left alone so nothing is duplicated.
- **Weekly birthday look-ahead.** A Sunday scan of the birthday list and family calendars, so new dates make it into the next Monday brief and into the day-of reminders.
- **Saturday Pi security checks.** Both household Raspberry Pis are checked mid-morning for updates and serious issues (OS updates, SSH, Tailscale, Pi-hole, disk, services). I get a short status on the first Saturday of the month; other weeks stay silent unless something needs attention. Installs wait for my yes.
- **Usage-aware weekly memory sweep.** Timed to finish *before* the weekly Grok usage reset. If remaining usage is too low, the sweep shrinks or skips the week rather than blowing the budget. Recent chats and open items are reviewed; heavier research is offloaded.
- **Deal and credit watch.** A few weekday mornings, live deal pages and card- or program-specific offers are checked. I only want a ping when something actually matches what I use — not a daily digest of noise.
- **Options paper trial.** On weekdays, public trading alerts are read once and paper-traded against a notional $1,000 starting balance, with results logged to CSV. Risk rules are a $50 maximum per trade and a $25 daily loss stop. This is a log-and-learn trial, not a claim of live results.

Reusable, sanitized versions of three of these prompts are in [`examples/`](examples/).

## Home server

The always-on machine is a Raspberry Pi 5 (8 GB, 64-bit Raspberry Pi OS, desktop autologin, sleep disabled). Grok Bot starts on the main desktop at boot and stays signed in. SSH accepts a key, not a password.

The same Pi runs:

- **Pi-hole**, so household DNS can filter ads
- **A Tailscale exit node**, and a **subnet router** for selected home devices, so the agents can reach the home network without my laptop being open
- **An always-on shell** the operator agent uses for commands and checks
- **An offloaded research CLI** (Antigravity, signed into a Google AI Pro plan). Heavy research runs there — default one tightly scoped job, hard cap of three parallel jobs when the work actually splits — so it does not chew through the weekly Grok usage limit. Grok Bot stays the operator and decision layer.

Read-only commands on my computers and Pis are always fine. Installs, reboots, and network changes wait for my OK in chat.

## Workflows I actually use

**HSA receipt ledger.** Starting with a high-deductible plan year, medical expenses I forward or scan are logged in a yearly CSV, with the files stored beside it. The ledger tracks the unreimbursed total and what proof sits with each row (explanation of benefits plus proof of payment, or a receipt for pharmacy, OTC, and vision). The pipeline is in place; it is a ledger, not a reimbursement product.

**School-to-calendar.** Newsletter dates become family-calendar events with dedupe, so a shared calendar does not get double-booked when someone else already added the item.

**Benefits and insurance research.** Open enrollment and an insurance claim were researched end to end: plan comparisons, contribution math, claim documentation, and drafts I review before anything goes out.

**Deal and credit monitoring.** Card credits, program offers, and a small set of deal sites are watched with a high bar for alerting.

**Paper trading log.** Alerts, entries, exits, and P&L are appended to a CSV. I will only consider live money if the paper log looks promising. No results are claimed here; the weekday trial is set to begin 7 December 2026.

## Guardrails

These are standing rules, not suggestions:

- **Human approval for anything outward.** Emails, messages, bookings, and purchases are drafted and sent or spent only after my yes in chat. No acknowledgment mail unless I ask for a reply.
- **Secrets stay in the vault.** Logins, cards, and other credentials are not written into chat, routines that get published, or this repo.
- **Read-only by default** on my machines. Changes need an explicit OK.
- **Specialists do not freelance.** They do not message people outside my bots, move money, or change a reservation on their own.
- **Usage is treated as a budget.** Routines should stay quiet when they have nothing useful to say, drop low-value mail before it costs tokens, and skip or shrink a sweep when the weekly limit is tight.
- **No invented numbers.** Finance work shows the math and labels assumptions. This README follows the same rule.

## Results so far

Only figures I can stand behind:

- **6 Grok Bot agents** in active use, with a clear operator-plus-specialists split
- **A standing set of production routines**, including a daily 6:30 AM Central brief, mail-triggered triage, weekly birthday look-ahead, Saturday Pi checks, a pre-reset memory sweep, newsletter-to-calendar, deal and credit watches, and a paper-trading log
- **A Pi 5 home server** running Pi-hole, a Tailscale exit node and subnet router, and the agent workplace, with research jobs capped at three in parallel
- **An HSA ledger schema and file layout** ready for the coming plan year
- **Benefits-enrollment and insurance-claim research** completed as real work, with drafts held for my approval
- **Calendar dedupe** in regular use on a shared family calendar

I am not publishing hours saved, dollars saved, trading P&L, user counts, or stars. Those would either be guesses or private.

## What I want to build next

I have been researching a small, keyboard-only side project: a catalog of finance and ops spreadsheet templates, with a micro-tool only after there is a real signal that people want one. In parallel, I want to open-source sanitized routine prompts like the ones in this repo, so other people can run a similar life-ops setup without starting from a blank page.

Grok for Builders — Ultra, early access, and a direct line to the team — is how I would like to take the next step: tighter agent coordination, better use of the API, and turning the templates into a small tool without giving up the guardrails that make the household system trustworthy.

## What's in this repo

- This write-up
- [`examples/`](examples/) — sanitized, generic routine prompt templates you can adapt
- [`application.md`](application.md) — suggested GitHub description and a short application pitch

Nothing else is included on purpose: no vault material, no ledgers with real rows, no private calendars, and no trading logs.

## License

The text and example prompts in this repository are released under [MIT](LICENSE) so they are easy to reuse. The system they describe is my household setup, not a hosted product.
