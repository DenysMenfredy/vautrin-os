# Service level objectives — pilot baseline

These are starting objectives for the concierge pilot, not contractual SLAs.
Review them after the first two weeks with real traffic.

## Objectives

| Service | SLI | Objective | Window |
|---|---|---|---|
| API availability | Successful requests / total, excluding 4xx | 99.5% | 30 days |
| API latency | p95 request duration | < 300 ms | 7 days |
| Inbound SMS processing | Webhook accepted and persisted / received | 99.5% | 7 days |
| Outbound SMS delivery | Delivered / accepted by provider | 98% | 7 days |
| Workflow execution | Runs reaching a terminal success state / started | 99% | 7 days |
| Emergency/handoff alert | Alert delivered to on-call | < 60 s p95 | 7 days |
| Booking correctness | Bookings with a valid slot and no double booking | 100% | per release |

## Alerts

Alert on user-visible symptoms and burn rate, not every internal cause.

- API 5xx rate above 2% for 5 minutes.
- p95 latency above 1 s for 10 minutes.
- Queue depth growing for 15 minutes, or oldest job older than 10 minutes.
- Workflow failure rate above 2% for 15 minutes.
- SMS send failure or undelivered rate above 3% for 15 minutes.
- Handoff or emergency alert unacknowledged after 15 minutes.
- Database connections above 80% of pool, or replication/storage alarm.
- OpenAI/provider error rate above 5% or spend above the daily cap.

Every alert links to a runbook and names an owner. A page that nobody can act
on is removed or downgraded.

## Error budget

- 99.5% availability over 30 days allows about 3.6 hours of unavailability.
- When more than 50% of the budget is consumed, freeze feature work and fix
  reliability.
- When the budget is exhausted, only reliability and security changes ship
  until the window resets.

## Instrumentation

- OpenTelemetry traces with HTTP, database, queue and provider spans.
- RED metrics per endpoint and per queue; USE metrics for the host.
- Correlation IDs propagated from webhook to workflow to provider call.
- Structured logs with tenant, request, workflow and provider identifiers, no
  PII or secrets.
- Dashboards: API, queues, SMS, calendar, AI usage/cost, handoff backlog.

Until OpenTelemetry is instrumented, the existing structured logs, health
probes and Terraform uptime/error alerts are the minimum evidence; they do not
replace the objectives above.
