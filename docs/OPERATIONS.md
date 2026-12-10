# Operations

## Environments and the single-writer rule

Exactly one executor may be attached to an exchange account and a notification bot at any time. Every environment below is configured so that a mistake in this rule shows up immediately rather than after two executors have both been trading.

| Environment | Role | Startup | Orders |
| --- | --- | --- | --- |
| Workstation (Windows) | develop, test, debug | manual scripts | `DEMO_ACTIVE_ORDERS=0` |
| Server (Ubuntu, systemd) | production loop | systemd unit, restarts on failure | single writer, orders enabled |
| Container (Cloudflare) | observation only | scheduled worker | impossible by design |
| Docker Compose | reproducible runs | `docker compose up` | disabled by default |

State, market caches, and databases live on the server disk. Code lives in an immutable release directory with a `current` symlink, so a deploy is a swap rather than an edit.

## Deploy and rollback

1. Run the full test suite locally. A release does not exist until the suite is green.
2. Send a slim code bundle to the server and install it into a new release directory.
3. Run a smoke check inside the new release, swap `current`, then run health checks.
4. If the new release fails its health check or restart-loops, roll back to the previous release automatically.
5. Manual rollback is a single command, with the release list available for choosing an older target.

Dependencies are hashed: an unchanged requirements file reuses the existing virtual environment, which is why deploys finish in seconds instead of minutes.

## Secrets

- Local secrets live in `.env`, which is git-ignored.
- Production secrets live in a root-owned environment file with `0600` permissions.
- Nothing secret is ever placed in a deployment bundle or a commit.
- `.env.example` documents every variable with empty values.

## Backups and recovery

- Databases are copied daily with the SQLite backup API, keeping the most recent seven sets per mode.
- Backups sit on the same disk, so provider snapshots or off-box copies cover disk loss.
- Recovery procedure: stop every executor, restore a verified copy, reconcile the last reflected orders and protective orders against the exchange, then start exactly one executor.

## Monitoring

- Heartbeat per loop, with alerting when it goes stale.
- Quote freshness and cache age checks.
- Reconciliation status per open trade.
- Daily ledger report as the first thing to read when anything looks wrong.

## Failure handling

The default posture is fail closed. If quotes go stale, the ledger cannot be reconciled, the intel layer misbehaves, or the model provider times out, new entries stop and the system keeps managing only what it already holds.
