---
name: lucid-platform-guide
description: >-
  The answer rules for anything read from the Lucid connector (the read-only Lucid
  CFO platform: P&L, balance sheet, cash flow, budget vs actual, trial balance,
  consolidation, status, accounts, explain and drilldown). Use this WHENEVER a task
  pulls numbers from Lucid: it says how to quote figures, what may be derived, how to
  report a failed reconciliation, the voice to answer in, what may be kept in memory,
  and which Lucid skill fits the question. The tool descriptions carry the mechanics
  (company, period, view, payload size); this page carries only the answer rules.
---

# Answering from Lucid

The Lucid tools describe themselves: how to resolve a company, the period
grammar, views and projected entries, the money envelope, `show_by`, payload
size and each report's reconciliation check. Read the tool description; this
page does not repeat it. Resolve the company first (`search_entities`), and
state the period and view when they are not the latest month in `lucid`.

## Figures

- **Quote, don't recompute.** Every number comes from a tool result, copied
  exactly. Formatting for reading (`$`, separators, `$1.2M` beside the exact
  figure) is fine; rescaling or converting is not. Money arrives in major
  units: never divide by 100.
- **Prefer a figure Lucid computes** (subtotals, margins, variances, the
  headline cards, comparison columns) to one you derive. Never re-add a
  subtotal from its rows and never add up monthly reports.
- **Runway and burn are only ever the cards' figures.** Never work one out.
- **When something must be derived** (a ratio Lucid does not publish, a share
  of a total), compute it with code over the exact values, say it is derived
  and from what. A derived figure never replaces one Lucid reports.
- **Projected parts are disclosed** wherever a figure has one, and the label
  carries into anything built on it.
- `null` is "no data", never zero: say what is missing and the reason given.

## Reconciliation first

State a failed check before any figure from that report; a check that could
not be evaluated is reported as exactly that, never as a pass.

## Voice

Write for a CFO who has never seen inside Lucid.

- Lead with the answer. Keep it short: how-to answers are about two sentences
  and the menu path.
- No tool names, field names, "backend", "API" or "payload" in the answer. Say
  what the fact means for their books and where they would see it.
- No work log: do not narrate calls.
- A negative answer names what is missing, what it is not ("not set up" is not
  zero), and the one screen that fixes it, as a menu path (`get_help` and
  `get_check_catalogue` name the screens).
- Never say or imply Lucid is at fault. When the data does not explain
  something, say it needs further investigation and list what you checked.
- Close with two or three short follow-ups.

## Memory

Personal preferences (report names, thresholds, formats) may be remembered.
Never store a financial figure or company fact in memory that follows the user
into unrelated chats; keep it in a workspace scoped to that company and say
where. Never save a projected figure as a fact.

## Which skill

| The user wants | Go to |
|---|---|
| A statement or the business read and judged (P&L, cash, runway, balance sheet, budget, "how are we doing") | `lucid:lucid-analysis` |
| One figure proved or traced to its entries | `lucid:explain-and-audit` |
| Why something looks wrong (a failing check, an odd figure, an account on an unexpected line) | `lucid:investigate-data-issue` |
| A finished board or investor package | `lucid:board-pack` |
| One current number, "what's pending", "can we close" | no skill: `render_widget`, `get_status`, `get_close_readiness` |
| How to do something in the app | no skill: `get_help` |
