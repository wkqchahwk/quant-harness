# Status

**Experimental.** This project is under active research and is not a finished product. It trades a demo account, not real capital, and nothing in this repository is a claim of profitability.

## Implemented

- Two strategy loops (core and tactical) sharing one account, one risk gate, and one ledger
- Append-only P&L ledger with confirmed / estimated / model trade states
- Fill quality and exchange reconciliation per trade
- Evidence-gated allocation policy with per-direction budget blocks and trial sizing
- Market data layer with local caching for quotes, funding, open interest, derivative metrics, and macro series
- Observation / shadow / demo intel modes that gate how much the model layer can influence orders
- Ledger report CLI
- Deploy pipeline: Windows launch scripts, Docker Compose, Ubuntu release with swap and automatic rollback, observation-only container deployment
- Heartbeat, watchdog, and alerting
- Test suite passing at the last green checkpoint (over one hundred tests)

## Being validated

- Allocation gate thresholds on small samples, where the conservative deduction dominates
- Event windows and rate limits in the fast intel path
- Replacement logic for tactical positions at full capacity
- How much the intel layer actually contributes once fees are included

## Known limitations

- Demo account only. Any result shown so far is a sandbox result.
- One account, one writer. There is no multi-account or multi-venue coordination yet.
- Ledger replay is not a substitute for counterfactual replay where trade candidates differ.
- No live-funding attribution beyond estimated fees; funding and incidental costs are follow-up work.
- Strategy definitions and research reports are private, so published numbers cannot be reproduced from this repository alone.

## Next

1. Walk-forward validation with fixed risk budget across the old policy, the new allocation policy, and a cash baseline.
2. Ablation of the intel layer: what changes when the model is reduced to a shadow log.
3. Cost sensitivity report, since fees decide whether an intraday loop is worth running at all.
4. Cleaner separation between research notebooks and the operating path.
