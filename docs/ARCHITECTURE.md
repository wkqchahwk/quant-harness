# Architecture

## Two loops on one book

The harness runs two strategy loops against the same account and the same ledger.

| Loop | Horizon | Responsibility |
| --- | --- | --- |
| Core | 4-hour bars | regime-level positioning and rebalancing |
| Tactical | intraday | short-horizon entries, exits, and stop handling |

They share one broker connection, one risk gate, and one ledger. That is deliberate: two books that cannot be reconciled against each other are two ways to lose track of risk.

## Component map

```text
feeds        -> feature store (funding, OI, derivative metrics, macro series)
             -> market cache (per-timeframe OHLCV)
             -> news / event layer (optional, direction-neutral)

features     -> core strategy state
             -> tactical strategy state
             -> intel summaries (cached, versioned)

decision     -> allocation policy (per direction budget)
             -> risk gate (exposure limits, trial sizing, blocks)
             -> order intent

execution    -> broker adapter (exchange quotes, orders, protective orders)
             -> fill confirmation and reconciliation

accounting   -> append-only P&L ledger
             -> fill quality and slippage
             -> reconciliation status per trade

ops          -> heartbeat, watchdog, alerting
             -> ledger report CLI
             -> deploy, release, rollback
```

## Data flow per decision

1. Read cached market state and the latest account snapshot.
2. Compute strategy state for the current regime.
3. Ask the intel layer for a summary. In `observe` mode this is logged only; in `shadow` it cannot change orders; in `demo` it may contribute to trial-sized orders.
4. Apply the risk gate: exposure limits, per-direction budget, trial sizing, new-entry blocks.
5. Submit the order intent, then confirm the fill against the exchange.
6. Write the result into the ledger with a state of confirmed, estimated, or model.
7. Update heartbeat and reconciliation counters.

## Environments

| Environment | Purpose | Order mode |
| --- | --- | --- |
| Windows workstation | development, tests, debugging | orders disabled |
| Ubuntu server | production loop, single writer | demo orders enabled |
| Cloudflare container | observation-only validation | orders impossible |
| Docker Compose | reproducible local and staging runs | orders disabled by default |

## Boundaries

- Strategy definitions, signal research, seeded libraries, and audit reports are **not** in this repository.
- The public docs describe the shape of the system; the private repository holds the parts that would be worth stealing.
