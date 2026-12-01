# Pull request

## What changed and why

<!-- One paragraph. Link the Plane task. -->

Task:

## Acceptance criteria

<!-- What must be true for this to be correct? -->

## Tests run

<!-- Exact commands and results. Include the agent that produced the change. -->

```
pnpm lint
pnpm typecheck
pnpm test
```

## Risk

- [ ] Security or authentication impact
- [ ] Tenant-isolation impact
- [ ] Database migration
- [ ] External provider or cost impact
- [ ] None of the above

Notes:

## Rollback

<!-- Previous image/commit, feature flag, forward-fix, or migration rollback. -->

## Not verified

<!-- What could not be checked locally or in staging? Be explicit. -->

## Review

- [ ] QA recorded an explicit pass/fail with evidence
- [ ] CTO independently tested the change
- [ ] No auto-merge

<!--
Agent-authored changes: state the agent and what it did not verify. "AI wrote it"
is not an exemption from review. Keep the change under ~400 lines excluding
lockfiles and generated code; split refactors from behaviour changes.
-->
