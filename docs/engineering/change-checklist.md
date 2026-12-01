# Change checklist

Use this for every pull request. It is deliberately short; the PR template
carries the same questions.

## Before opening the PR

- [ ] The change does one thing and is under ~400 changed lines, excluding
      lockfiles and generated code. If larger, the PR says why it cannot be
      split.
- [ ] The branch is under two days old, or a draft PR explains the delay.
- [ ] Acceptance criteria are written in the task and copied into the PR.
- [ ] Tests cover the new behaviour: unit for logic, integration for
      persistence, contract for API shape, E2E for the critical path.
- [ ] Tenant isolation is tested when a new query or table is involved.
- [ ] Security impact is considered: auth, input validation, secrets, logs,
      provider callbacks, prompt injection.
- [ ] Migration, if any, follows [migrations.md](migrations.md).
- [ ] Observability: a log, metric or alert proves the change works.
- [ ] Rollback is written: previous image, feature flag, forward-fix or
      migration rollback.

## Definition of done

- Acceptance criteria met.
- Tests pass locally; QA records an explicit pass/fail with commands and
  results.
- The CTO independently runs the critical subset and approves.
- Tenant isolation verified where relevant.
- Migration included and reversible or forward-fixable.
- API contracts and OpenAPI updated when the boundary changes.
- Documentation updated when behaviour or architecture changes.
- Alert/dashboard exists for operational behaviour.
- No secrets, credentials or real customer data in the diff, tests, fixtures
  or logs.

## Risk flags

A PR that touches any of these needs a named reviewer and a rollback note:

- authentication, authorization, sessions, invitations;
- row-level security, tenant context, migrations;
- platform administration;
- external providers, webhooks, credentials, spend;
- AI tools, prompts, safety or escalation;
- deployment workflows or infrastructure.

## Agent-authored changes

State the agent, what it changed, what it ran, and what it could not verify.
Generated code gets extra scrutiny on auth, crypto, SQL, shell, file paths,
regex and anything that handles tenant data.
