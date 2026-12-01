# Engineering standards — working index

These are the operational standards for Vautrin OS. The rationale and adoption
plan live in the shared CTO document `vautrin-engineering-standards-2026.md`;
this directory holds the parts that must live with the code.

## Non-negotiables

1. `main` is protected. Every change reaches it through a pull request.
2. Keep changes small: target under 400 changed lines and under two days on a
   branch. Split refactors from behaviour changes.
3. QA records an explicit pass/fail with evidence. The CTO independently tests,
   approves and merges. No auto-merge.
4. Every new tenant-scoped table ships with RLS and a cross-tenant test in the
   same change.
5. Database changes follow expand/contract. No destructive change in the same
   release that stops using the old shape.
6. Actions are pinned to commit SHAs; dependencies pass the audit gate; images
   are immutable, scanned and signed before production.
7. No secrets, real customer PII, or live provider calls in tests or logs.
8. User-visible behaviour ships with an alert or a dashboard that proves it is
   working.
9. A rollback path is written before the change is merged.
10. AI-assisted changes follow the same gates; "the agent wrote it" is not a
    review exemption.

## Documents

- [Change checklist](change-checklist.md) — definition of done and PR checks.
- [Migrations](migrations.md) — expand/contract, RLS, backfills, rollback.
- [Incident response](incident-response.md) — severities, on-call, postmortems.
- [SLOs](slos.md) — pilot service objectives, alerts and error budgets.

## Review flow

Backlog → Assign → Committed → Doing → QA → Done. A card does not move to QA
until the PR has passing local checks and a rollback note; it does not move to
Done until QA has recorded a pass and the CTO has merged.

## What is enforced automatically

- CI: lint, typecheck, unit, integration, build, security audit, RLS coverage,
  dependency review, Semgrep.
- Branch ruleset: PR required, one approval, conversation resolution, linear
  history, required status checks.
- Dependabot: grouped weekly updates for npm, Actions and container images.

The remaining standards are review discipline until their automation lands;
do not treat a green CI run as a substitute for QA and CTO review.
