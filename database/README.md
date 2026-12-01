# database/

Authoritative database lifecycle assets (DATABASE_FRAMEWORK_SPEC.md section 5.1).

| Path | Purpose |
| --- | --- |
| `database.manifest.json` | Module identity, engine, prefix, lifecycle defaults, paths |
| `contract/schema.yaml` | Canonical schema contract (table inventory, ownership) |
| `contract/prefix-registry.json` | Registered table prefixes |
| `contract/table-registry.json` | Per-table owner, compliance level, lifecycle status |
| `ddl/baseline/postgres/` | Full initialization DDL |
| `ddl/generated/` | Engine DDL emitted by `sdkwork-db` (never authored by hand) |
| `migrations/postgres/` | Post-GA deltas only |
| `seeds/` | Seed manifest, common fixtures and locale bundles |
| `drift/policy.yaml` | Drift detection policy |
| `fixtures/` | Deterministic test data |

Module: `edu` | prefix: `edu_` | service code: `EDU` | role: `authoritative-server`.

## Initialization state

This module is in **initialization state** for greenfield deployments:

1. **Baseline** — `database/ddl/baseline/{engine}/0001_edu_baseline.sql` contains the full DDL snapshot.
2. **Migrations** — `database/migrations/{engine}/` is reserved for post-GA incremental schema changes only. It is intentionally empty at initialization.
3. **Drift** — run `pnpm db:drift:check` before release.

## Commands

```bash
pnpm run db:validate
pnpm run db:materialize:contract
pnpm run db:plan
pnpm run db:init
pnpm run db:migrate
pnpm run db:seed
pnpm run db:status
pnpm run db:drift:check
```
