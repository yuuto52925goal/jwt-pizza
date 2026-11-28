# Incident: 2026-11-28 15-11-34

## Summary

Between 15:11 and 15:21 UTC on 2026-11-28, every JWT Pizza customer who tried to order a pizza received an error and no pizza was made. The event was triggered by chaos injected by the JWT Pizza Factory, which began rejecting all order requests with the message `chaos monkey`. The event was detected by Grafana alerting (`Pizza failures (chaos)`) and the on-call engineer was paged through Grafana OnCall (IRM) by SMS and email. The engineer found the factory's `reportUrl` in the factory error logs and reported the problem to the factory, which ended the chaos at about 15:20 UTC. This high-severity incident affected 100% of pizza orders for about 9 minutes. Browsing the menu and logging in were not affected.

## Detection

This incident was detected when the Grafana alert **Pizza failures (chaos)** fired at 15:14:10 UTC. Grafana OnCall created an alert group at 15:14:40 UTC, and the on-call engineer was paged by SMS (15:14:42) and email (15:14:47) through the `JWT Pizza` escalation chain. A second alert, **HTTP 500 errors**, fired at 15:15:10 UTC for the same root cause.

Monitoring in place before the incident (all routed to the `JWT Pizza DevOps Contact` IRM integration):

| Alert | Condition |
| --- | --- |
| Pizza failures (chaos) | more than 3 failed pizza orders in 5 minutes, pending 1m |
| Pizza latency high | average factory latency over 10s, pending 5m |
| Service not reporting | no service metrics for 5 minutes |
| HTTP 500 errors | more than 2 HTTP 500 responses in 5 minutes (Loki), pending 2m |

Simulated traffic (`generatePizzaTraffic.sh`) ran continuously against `https://pizza-service.deck-network.com` during the testing window.

Time to detection was about 2.5 minutes (first failure 15:11:34, alert firing 15:14:10). Most of that time was spent waiting for more than 3 failures to accumulate, followed by the 1 minute pending period. Alerting on the failure ratio (failed / attempted orders) with a shorter pending period would cut detection time roughly in half when traffic is low, without paging on the single expected oversized order every 5 minutes.

## Impact

For about 9 minutes between 15:11:34 UTC and 15:20:56 UTC on 2026-11-28, no pizza orders could be completed.

During that window, 13 of 13 order attempts (100%) failed, and customers received `500 Failed to fulfill order at factory`. Pizzas sold dropped to 0 and no revenue was recorded. Order latency was not affected, because the factory rejected requests immediately. Other endpoints (menu, login, franchise) kept working normally. No support tickets were raised, since the traffic was simulated.

## Timeline

All times are UTC.

- _2026-11-27 ~04:40_ - Chaos initiated from the JWT Pizza Factory vendor dashboard (scheduled by the factory for the next day's 8:00-15:00 MST window)
- _15:11:34_ - First failed order; the factory responded `{"message":"chaos monkey","reportUrl":...}`
- _15:14:10_ - Grafana alert **Pizza failures (chaos)** fired
- _15:14:40_ - OnCall alert group #3 created; SMS sent at 15:14:42 and email at 15:14:47
- _15:15:10_ - Grafana alert **HTTP 500 errors** fired (same root cause); OnCall alert group #4 created at 15:15:42 and SMS sent
- _15:16:52_ - Alert group #3 (Pizza failures) acknowledged by the on-call engineer
- _~15:18_ - Root cause identified from the `Factory errors` log panel: the factory was returning `chaos monkey` with a `reportUrl`
- _~15:20_ - On-call engineer opened the `reportUrl` to report the problem to the factory
- _15:20:05_ - Last failed order
- _15:20:50_ - Alert group #4 (HTTP 500) escalated to the Important step (phone call), because it had not been acknowledged
- _15:20:56_ - First successful order after the fix; the service recovered
- _15:21:08_ - Alert group #4 (HTTP 500) acknowledged
- _15:24:41_ - Alert group #3 (Pizza failures) resolved automatically after the 5 minute window cleared
- _15:25:42_ - Alert group #4 (HTTP 500) resolved automatically; incident over

## Response

After receiving an SMS page at 15:14:42 UTC, the on-call engineer (yuuto52925goal) acknowledged the alert in Grafana IRM at 15:16:52 UTC, 2 minutes after the page. The engineer investigated with the Pizza Dashboard and the `Factory errors` log panel. The dashboard showed pizzas sold dropping to 0 while latency stayed normal, which pointed to the factory rejecting orders rather than the service being slow or down.

The main obstacle was locating the `reportUrl`, which is nested inside the `resBody` of the factory error log entry. The second alert group (HTTP 500) was not acknowledged right away, so it escalated to a phone call at 15:20:50 UTC.

## Root cause

The JWT Pizza Factory, a third-party dependency, intentionally injected a failure (chaos testing) and rejected every order with:

```json
{ "message": "chaos monkey", "reportUrl": "https://pizza-factory.cs329.click/api/support/<vendor>/report/8qcjpjm3" }
```

JWT Pizza depends entirely on the factory to fulfill orders. It has no fallback or retry, so every factory rejection became a failed customer order and an HTTP 500.

## Resolution

The on-call engineer opened the `reportUrl` returned by the factory, which reported the problem to the factory and ended the chaos at about 15:20 UTC. Recovery was confirmed when:

- the factory logs showed successful responses (`jwt` returned) from 15:20:56 UTC,
- the Pizzas sold metric returned to its normal rate, and
- the `Pizza failures (chaos)` alert resolved at 15:24:41 UTC.

Time to mitigation after acknowledgement was about 4 minutes. It could be cut in half with a playbook entry for the alert that says "check the Factory errors panel and follow `reportUrl`", and by showing `reportUrl` as its own field in the log panel.

## Prevention

This is the first incident with this root cause. The same failure (the factory rejecting orders) would happen again with any factory outage, because JWT Pizza has no fallback for its single dependency on the factory.

## Action items

1. Add a playbook entry linked from the `Pizza failures (chaos)` alert: check the `Factory errors` panel, find `resBody.reportUrl`, and report the problem to the factory.
2. Extract `reportUrl` into its own column in the `Factory errors` log panel so that it can be clicked directly.
3. Group the `Pizza failures` and `HTTP 500 errors` alerts into one OnCall alert group (or acknowledge both together), so that one root cause pages once and does not escalate to a phone call.
4. Change the failure alert to use a failure ratio instead of a raw count, to cut detection time.

## Alerting changes made

Changes made before the incident:

- Added `Pizza latency high`, `Service not reporting`, and `HTTP 500 errors` alerts routed to OnCall.
- Raised the `Pizza failures (chaos)` threshold from 2 to 3 failures per 5 minutes, to avoid false pages from the traffic generator's intentional oversized order.
- Added an `overnight` mute timing (22:00-07:30 America/Denver) on the OnCall alerts.
- Added a `Factory errors` log panel to the Pizza Dashboard.

The existing alerts detected the chaos, so no alerting changes were required after the incident.
