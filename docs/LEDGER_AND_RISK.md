# Ledger and Risk

## Why the ledger exists

A trading system without an accounting model is a random number generator with a UI. The ledger is the single source of truth for what actually happened, and every risk decision reads from it.

## Trade states

| State | Meaning | Counts as evidence |
| --- | --- | --- |
| `confirmed` | fill quantity and average price verified from the exchange | yes |
| `estimated` | inferred from a server-side exit or a later snapshot | no |
| `model` | simulated trade, no exchange involvement | no |

Confirmed, estimated, and model trades are stored separately and never blended into one performance number. Historic rows that were never confirmed are used only to reduce exposure, never to justify increasing it.

## What each row records

- trade id, loop (core or tactical), symbol, direction
- entry and exit timestamps, entry regime tag
- notional exposure at entry, quantity, average prices
- estimated fees, funding attribution where available
- fill quality (slippage against the decision price)
- reconciliation status and the exchange identifier used to confirm it

Per-trade performance is measured as P&L divided by entry notional exposure, then grouped by strategy, direction, and entry regime.

## Reconciliation

1. Read the exchange order and fill records for the trade.
2. Compare filled quantity, average price, and protective orders against the local record.
3. Mark the row `confirmed` only when the exchange agrees. Otherwise keep it `estimated` and raise the discrepancy in the daily check.
4. Block new entries in a direction whose ledger cannot be reconciled.

## Allocation gating

Budget per direction is earned, not assumed.

- Observation window: 30 days, up to the 40 most recent real trades per strategy and direction.
- If the sample has at least 5 trades and both average net return and profit factor fall below 0 and 1, new budget for that direction goes to 0.
- Below 10 confirmed trades, observe at 25% of normal budget. Promote only when the conservative score (average net return minus one standard error) is positive.
- A blocked direction can re-enter observation at 25% budget after 12 or more model trades close with a positive conservative score.
- Research hypotheses are written down separately and never wired directly into allocation or orders.

## Exposure limits

| Limit | Value |
| --- | --- |
| Total notional exposure | 3x account equity |
| Per-side exposure | 1.5x each for long and short |
| Trial order size | at most 25% of normal budget |
| New entry | blocked when a direction is unreconciled or gated off |

Existing positions are never resized by these rules; they exit by their own rules. On a stop-out the candidate set is recomputed and a new order is only sent if an eligible candidate and remaining risk budget both exist.

## Reporting

A ledger report CLI prints the current book, per-direction attribution, fill quality, and reconciliation state. Reports are the artefact used for every checkpoint decision, not screenshots of an equity curve.
