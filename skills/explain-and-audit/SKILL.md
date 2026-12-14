---
name: explain-and-audit
description: >-
  prove-figure intent: trace ONE reported financial number to its source and prove
  it, using the Lucid connector's explain (7-part cell derivation) and drilldown (the
  real journal lines under a cell, split JE/AJE). Use this WHENEVER someone questions
  or wants to verify ONE figure from a Lucid report: "why is this number what it is",
  "explain this figure", "where does this come from", "what makes up {line}", "break
  down {number}", "show me the journal entries behind this", "drill INTO this number",
  "audit this", "reconcile / tie this out", "is this right, prove it". The
  why-is-this-number and show-me-the-receipts skill. Do NOT use it for the PRODUCT
  how-to "how do I drill down / navigate the app" → call the `get_help` product-manual
  tool instead; and do
  NOT use it to analyze a statement's TREND or drivers ("why did margin DROP over
  time", OpEx composition, revenue growth) → that is lucid-analysis. This proves ONE cell, not a whole statement.
---

# Explain & audit a Lucid number

Someone does not trust one number, or does not understand it. Do what a
controller does at sign-off: say how that one cell was built, show the entries
under it, and say plainly whether it reconciles. `explain` gives the story (the
formula, the accounts, the adjusting entries, the projected part); `drilldown`
gives the receipts (the journal lines, with `sum_matches_cell`). Their
descriptions carry the parameters and the payload. This skill holds the method.

## The method

1. **Find the cell.** Read its `row_num` (or `row_id` on budget vs actual) off
   the report response, matched by `role` or label. Never guess a row number:
   they differ per company. A `density="summary"` pull is enough to find it.
2. **`explain` first.** It is cheap and frames everything else.
3. **`drilldown` only where there are lines**, same company, period and view.
4. **State the reconciliation**, then the number.

`explain` plus one `drilldown` answers most questions. Page further only when
the user wants every line; for the check, trust the full totals
(`je_total_sum`, `aje_total_sum`, `projected_total_sum`), not the page you hold.

## Screen cells before you drill

`drilldown` returns nothing useful on two kinds of cell. Skip them:

- **Rows that add up other rows**: any `is_subtotal: true` row, a header, an
  opening or closing balance, a check row. They have no lines of their own and
  `sum_matches_cell` comes back false. For a subtotal, use `explain` (it shows
  the children) or read its detail rows.
- **Zero or empty cells.** A whole section of zeros is "nothing happened here",
  said in one line.

Asked to trace several cells, keep the detail rows with a value and drill them
largest first (`python scripts/lucid_utils.py drillable <file> --section
<name> --top 10` on a spilled file).

## The layers are usually the answer

A `lucid` figure is the ledger (the ERP's own lines, never changed) plus the
adjusting entries made at close, plus, in an open month, projected entries
(estimates of recurring entries not booked yet). "Why is this different from
the bookkeeping" is answered by the adjusting and projected lines: name them,
and name the projected part separately as an estimate that leaves once the real
entry is booked. An adjusting entry can offset a ledger line entirely, so the
ledger alone can mislead.

## Never skip the check

`sum_matches_cell` must be true: the lines shown add up to the number being
questioned. If it is false on a detail cell, say so first; do not put a clean
story over a broken reconciliation. Also mention the host report's own tie-out
when it is off.

Keep any account name or description in another language exactly as returned;
add a short gloss if it helps, never a silent translation.

Before calling a number correct, run `reference/audit-checklist.md`.

## Answering

Answer by the rules in `lucid-platform-guide`, story first, receipts second:

1. **The verdict**: reconciled or not, and whether the host report ties out.
   If not, this sentence is the warning.
2. **The figure and its formula in plain words**: the cell (line, report,
   period, view), its value as returned, and which classes feed it.
3. **What moved it**: the accounts and adjusting entries behind the number,
   with their amounts quoted from `explain`, the projected part named
   separately as an estimate.
4. **The entries**: the material lines (date, account, description, amount) in
   a short table, quoted from `drilldown`, and the bridge from ledger total
   plus adjusting total plus projected total to the cell.

Close with two or three grounded follow-ups ("Page the remaining adjusting
lines?", "Compare this cell in the base view?"). Name the view when it is not
`lucid`.
