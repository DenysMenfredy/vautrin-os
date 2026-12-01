# Database migrations

Vautrin OS uses versioned Prisma migrations. Migrations are reviewed like code:
they run against production data and a mistake is expensive.

## Expand / contract

A breaking schema change takes at least two releases.

1. **Expand** — add the new column, table or index without removing the old
   shape. The old code must keep working.
2. **Migrate** — backfill in bounded batches, dual-write where needed, and
   verify counts. Backfills are separate from the schema change when the table
   is large.
3. **Switch** — deploy code that reads and writes only the new shape. Keep the
   old shape for one full deploy cycle.
4. **Contract** — remove the old column, index or table in a later release,
   after confirming nothing reads it.

Never drop or rename a column in the same release that stops using it. Never
rename a table in one step.

## Required for every migration PR

- [ ] The migration is additive or expand/contract, with the contract step
      scheduled separately.
- [ ] Lock time and table size are considered. `ALTER TABLE` on a large table
      can block writes; use concurrent index creation where applicable.
- [ ] Backfill is batched, resumable and idempotent.
- [ ] Every new table with `tenant_id` has `ENABLE` + `FORCE` RLS, `USING` and
      `WITH CHECK` policies, and a cross-tenant test.
- [ ] The RLS coverage check passes (`node scripts/check-rls-coverage.mjs`).
- [ ] New indexes match a real query and access pattern; no speculative
      indexes.
- [ ] The rollback or forward-fix is written in the PR.
- [ ] The change has been applied to a disposable database and the application
      booted against it.

## Production rules

- Migrations run as the migration role, never the runtime role.
- The runtime role remains `NOBYPASSRLS` and is not the table owner.
- Take a backup or confirm PITR before a risky migration.
- No manual schema edits in production. No `db push`.
- A failed migration is fixed forward unless the rollback is proven.

## Data

- Synthetic data only in tests. No production PII in fixtures.
- Test data factories live with the test package, not as ad hoc SQL.
- Destructive test cleanup is scoped to the test tenant.
