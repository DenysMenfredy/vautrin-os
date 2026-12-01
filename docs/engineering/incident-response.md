# Incident response

The pilot is operator-assisted. A human must be reachable when the platform
fails, a handoff is missed, or an emergency message needs escalation.

## Severities

| Severity | Definition | Response |
|---|---|---|
| Sev1 | Tenant data exposed across tenants, auth bypass, total outage, or a missed life-safety escalation | Immediate page; CTO and Founder; freeze changes; public/internal comms |
| Sev2 | A shop cannot take or book work, SMS delivery broadly failing, admin console unavailable | Respond within 30 minutes; workaround first |
| Sev3 | Degraded feature, single-tenant issue, noisy alert | Respond same business day |
| Sev4 | Cosmetic or documentation issue | Normal backlog |

## Roles

- **Incident lead** — CTO by default; coordinates, decides, communicates.
- **Operator** — the shop contact; reports symptoms and confirms recovery.
- **Scribe** — timeline, actions, decisions. Can be the PM.
- **Founder/CEO** — informed for Sev1/Sev2; approves customer communication.

One person can hold more than one role during the pilot, but the lead must be
named in the incident channel.

## First 15 minutes

1. Acknowledge the alert and open an incident channel/thread.
2. State impact in one sentence: who is affected, what they cannot do.
3. Stop the bleeding: roll back the last deploy, disable the feature flag, or
   route traffic to the manual process.
4. Preserve evidence: logs, trace IDs, failing request, deploy SHA.
5. Communicate the first update to affected operators with a next-update time.

Do not debug in production without a rollback path.

## Communication

- Internal: incident thread, updates every 30 minutes for Sev1, hourly for Sev2.
- Operator: plain language, what works, what does not, workaround, next update.
- Never include customer PII, credentials or another tenant's data.
- Founder approves any external statement.

## Recovery

- Confirm the fix with a real user path, not only a health check.
- Record the deploy SHA, migration state and data impact.
- Re-enable automation only after a monitored period.
- Close the incident with a written summary and follow-up owners.

## Postmortem

Blameless, within five days for Sev1/Sev2. Include:

- timeline in UTC and local shop time;
- customer impact and duration;
- detection: what alerted, what was missed;
- root cause and contributing factors;
- what worked and what did not;
- action items with owner and date;
- whether the same failure can occur in another tenant.

## Drills

Before the pilot and quarterly:

- restore a deleted booking/lead from PITR into staging;
- roll back to the previous image digest;
- flush Redis and confirm queued work reconciles;
- disable the SMS provider and confirm retries/handoff;
- page the on-call contact and measure acknowledgment.

Record date, operator, duration, data loss and follow-ups. An undrilled
recovery path is not a recovery path.
