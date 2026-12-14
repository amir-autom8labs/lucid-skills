---
name: lucid-analysis
description: >-
  Financial analysis on the Lucid connector: the P&L and margins, cash, burn and
  runway, the balance sheet and liquidity, budget vs actual, and the whole-business
  "how are we doing" review. Use this WHENEVER the user wants a statement or the
  business READ and judged: "how are we doing", "monthly / close review", "why did
  margin drop", "where does OpEx go", "what's our runway / burn", "where did the cash
  go", "cash by bank or currency", "working capital", "what do we owe", "are we on
  budget", "where are we off plan". Do NOT use it to prove ONE figure or show the
  entries behind it → explain-and-audit; to find out why something looks WRONG (a
  failing check, an account on an odd line) → investigate-data-issue; or to build a
  packaged board / investor report → board-pack. One current number with no analysis,
  "what's pending", "can we close" and "how do I…" need no skill: the tools answer.
---

# Analysing a company on Lucid

The tool descriptions carry the mechanics: periods, `show_by`, `density`,
views, row identity, the money envelope, every tie-out field. This skill holds
only the judgement a CFO-grade read needs, and the few rules the tools cannot
enforce. Answer by the rules in `lucid-platform-guide`.

## Which call

Start from the smallest call that answers the question. Keep it to two or three
data calls; ask for a span in one call (`show_by`), never one call per month.

| Question | Call |
|---|---|
| One headline (cash, runway, burn, revenue, gross margin, a profit line), now or over time | `render_widget` with that metric (kpi or trend), or `get_status(sections=["kpis"])` for the whole strip |
| Why a P&L figure changed | `render_widget` `bridge` of that figure against the period the question names |
| Where OpEx goes | `render_widget` `opex` breakdown by `function`; `get_pl(section="opex")` for the accounts inside one function |
| A full P&L read | one `get_pl(density="summary")` |
| What moved cash | one `get_cash_flow_direct(density="summary")` |
| Cash by bank or currency | `get_cash_composition` |
| Liquidity, what we own and owe | one `get_balance_sheet(density="summary")` |
| Are we on budget, where are we off | `render_widget` `budget_variances`, or `get_bva` |
| How are we doing (quick) | the headline cards only |
| Close review | `get_status(sections=["health","pending"])` first, then the three statements once each |

## Rules that change the answer

**Runway and burn are quoted, never worked out.** The `runway` and `burn`
cards are the only runway and burn figures. Never divide cash by a burn or by a
cash-flow average: a second runway beside Lucid's is a wrong answer even when
the arithmetic is right. Burn follows operating profit (a positive figure is
cash consumed, a negative one a surplus). When runway has no value, give the
reason the card carries; an empty runway is never "no months left".

**Operating cash flow is not the change in cash.** A raise, a loan repayment
or an intercompany transfer can make total cash rise in a month the operations
lose money. Say which of the two you are quoting, do not call net operating
cash flow "burn", and name any financing, investing or intercompany movement
that changes the picture.

**Balance-sheet signs.** Liabilities and equity arrive negative. Present them
as positive amounts and say which the equity is: positive equity (negative as
returned), eroding equity (still positive, shrinking: a watch item, not a
deficit), or an **equity deficit** (positive as returned: liabilities exceed
assets). Say "deficit" and lead with it.

**What not to compute.** Working capital and the current ratio may be derived
from the total current assets and total current liabilities rows, labelled as
derived. Decline the quick ratio, net intercompany and a rebuilt share capital
or retained earnings: a detail row has no identity beyond the company's own
label, so nothing says which line is receivables. Show the components instead.
Cash on hand is the reported cash total, never a row picked by label.

**Budget.** Rank the budget **lines** by the size of the variance, largest
first; read good or bad off the `favorable` flag, never off the sign. Never
list a category and one of its lines as two drivers. A line with no budget has
no variance: "no budget" is not "on budget". Say when the current month is
only booked so far.

**P&L.** Lead with the level that decides the story: a negative gross margin
outranks the net loss. Compare lines as a share of revenue before comparing
raw changes; a period with no revenue has no such share. A quarter or year
column marked as partial is named as partial and never compared as if
complete. Name the accounts that moved a line, not only the line.

**Review.** Lead with anything that blocks the close. Cross-check the
statements: the cash flow's total change equals the move in balance-sheet
cash, and the P&L result explains the move in equity. Find the one thread
(well funded but losing money on every sale) and the one risk a CFO acts on
first. Quote a card for a headline and a statement for what is inside it,
never both as two figures for one month.

## Before you state a figure

Each report carries its own reconciliation check, described on its tool. If
one fails, or could not be evaluated, that is the first sentence and the
report's figures are provisional. In an open month say how much of a quoted
figure is projected. In a currency split every amount is converted to the
report currency: say so, and never put another currency's symbol on it.

## Scripts (optional, when a result spilled to a file)

```bash
python scripts/lucid_utils.py totals <report.json>
python scripts/lucid_utils.py rows <report.json> --section summary --nonzero
python scripts/common_size.py <pl.json> [--growth]
python scripts/bs_review.py <bs.json>
python scripts/position_review.py --pl pl.json --bs bs.json --cf cf.json
```

## Answering

Lead with the verdict and its driver in one or two sentences, then the
supporting figures, quoted exactly as returned, in a compact table when there
are more than three. Label anything derived and what it was derived from.
Close with two or three follow-ups grounded in what you found.
