# Quant Harness

> **Status: experimental.** This is a research prototype, not a product, and not an offer of a trading strategy. It runs against a Bitget demo account with `DEMO_ACTIVE_ORDERS=0` by default. Nothing here is investment advice, and there is no claim that the strategy is profitable.

A quant trading harness built like infrastructure rather than a script: two strategy loops on one account, a single append-only ledger, exchange reconciliation, and risk gating tied to evidence rather than conviction.

## What it does

- **Two loops, one book.** A core loop rebalances on a 4-hour horizon; a tactical loop manages short-horizon entries and exits. Both write into the same append-only P&L ledger, so attribution can be audited later instead of argued about.
- **Evidence-gated allocation.** Per-direction budget derives from confirmed fills, with a conservative deduction while the sample is small. Confirmed, estimated, and model trades are tracked separately and never blended.
- **Risk limits as code.** Total notional 3x, 1.5x per side, per-direction blocks, trial sizing, and replanning on stop-out.
- **Market intelligence as a module.** Funding, open interest, derivative metrics, and macro series are collected and cached; a mode switch (`observe` / `shadow` / `demo`) governs how much the model layer may influence orders.
- **Real operations.** Windows development, Ubuntu production with atomic release and automatic rollback, Docker Compose with per-cache volumes, and a Cloudflare container worker for observation-only runs.
- **Test gate.** A checkpoint snapshot is taken only when the whole test suite is green.

```text
        market data / news / macro
                    |
                    v
          +--------------------+
          |  intel + features  |
          +--------------------+
             |              |
             v              v
     +-------------+   +--------------+
     | core loop   |   | tactical loop|
     | (4h bars)   |   | (intraday)   |
     +-------------+   +--------------+
             |              |
             +------+-------+
                    v
          +--------------------+
          |  risk gate +       |
          |  allocation policy |
          +--------------------+
                    |
                    v
          +--------------------+
          |  broker / exchange |
          +--------------------+
                    |
                    v
          +--------------------+
          | append-only ledger |
          | + reconciliation   |
          +--------------------+
```

## What is public here, and what is not

- **Public:** architecture, ledger and risk design, operations documentation, and current status.
- **Private:** strategy definitions, signal research, seeded libraries, audit reports, and execution internals. Those stay in a private repository because they are the part with something real to lose.

If you want to discuss the implementation, the fastest route is to email or message me and I will walk through it.

## Repository map

| Path | Contents |
| --- | --- |
| `docs/ARCHITECTURE.md` | components, data flow, and the two-loop split |
| `docs/LEDGER_AND_RISK.md` | ledger schema, fill quality, reconciliation, allocation rules |
| `docs/OPERATIONS.md` | environments, single-writer rule, deploy and rollback, backups |
| `docs/STATUS.md` | what is implemented, what is being validated, what is next |

## Design principles

1. **One writer per account.** Exactly one executor is ever attached to an exchange account and a notification bot.
2. **Every number is traceable.** If a fill cannot be reconciled against the exchange, it does not count as evidence.
3. **Evidence before budget.** Allocation grows only on confirmed results, never on narrative.
4. **Fail closed.** Trial sizing, per-direction blocks, and observation modes exist so that mistakes cost little.
5. **The model is a module.** LLM reasoning can be swapped, disabled, or reduced to a shadow log without breaking the loop.
