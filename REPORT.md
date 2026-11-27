# Task 2 — An SLO for checkout and a burn-rate alert

## SLO and error budget

The checkout SLO is **99.5% successful checkouts over 30 days**. The allowed error ratio is therefore 0.5%.

The error budget in time is:

`30 × 24 × 60 × 0.005 = 216 minutes` (3 hours 36 minutes).

## Recording rules and alerts

Prometheus recording rules calculate the checkout error ratio over 5 minutes, 30 minutes, 1 hour, and 6 hours. The numerator counts HTTP 5xx responses for `job="shop"` and `route="/api/checkout"`; the denominator counts all checkout requests.

Two multi-window burn-rate alerts were configured:

- **CheckoutFastBurn** — burn rate greater than 14.4 over both 1h and 5m windows; severity `page`.
- **CheckoutSlowBurn** — burn rate greater than 6 over both 6h and 30m windows; severity `ticket`.

The recording rules and alert rules passed `promtool check rules` (`SUCCESS: 8 rules found`). Prometheus configuration reload returned HTTP 200. The recording rule initially returned an empty vector when no 5xx series existed. The numerator was therefore changed to use `or vector(0)`, so a period with no checkout errors is represented as a zero error ratio. The resulting 5-minute recording rule returned `0` before the test deployment.

## Deployment and observation

The `payments` service was deployed with `APP_VERSION=1.1.0` and remained running during the observation period. Both Prometheus targets (`shop` and `payments`) reported `up = 1` during a subsequent check.

During the test, checkout errors increased and the burn-rate alerts fired. Observed values included:

| Measurement | Observed burn rate | Threshold |
|---|---:|---:|
| 5m window (earlier check) | 23.86× | 14.4× |
| 30m window | 17.93×, later 20.68× | 6× |
| 6h window | 12.13×, later 14.76× | 6× |

At the final alert-page check, both `CheckoutFastBurn` and `CheckoutSlowBurn` were in **FIRING** state. `ErrorsDetected` was also firing; `TargetDown` was inactive in that final screenshot. The observation lasted approximately 30–40 minutes after deployment.

The screenshots show the final alert states, but do not preserve an exact alert transition timestamp. The values above are query observations, not necessarily the exact burn-rate values at the instant each alert first fired.

## Interpretation

Alerting on burn rate is more useful than alerting whenever the instantaneous error ratio exceeds 0.5%. The 0.5% value is the long-term error-budget allowance over 30 days; a short spike above it does not by itself describe how quickly the monthly budget is being consumed. Burn rate expresses the speed of budget consumption relative to the SLO.

Two windows are used for each alert to require both a longer window and a shorter confirmation window to exceed the threshold. This helps detect sustained budget consumption while reducing alerts caused by brief spikes. The fast-burn alert uses shorter windows to detect urgent incidents; the slow-burn alert uses longer windows to detect less immediate but persistent degradation.

The fast-burn alert did not fire immediately after deployment because its two-window condition requires both the 1h and 5m burn rates to exceed 14.4× at the same evaluation. A short-window spike alone is insufficient. It was firing by the final observation screenshot.

## Evidence

The `screenshots/` directory contains the captured Prometheus and Grafana evidence. Key screenshots:

- `Screenshot_11.png` — recording rules and alert rules healthy after configuration.
- `Screenshot_12.png` — intermediate alert state during the deployment test.
- `Screenshot_14.png`–`Screenshot_19.png` — PromQL query results and burn-rate observations.
- `Screenshot_20.png` — rules health after the observation period.
- `Screenshot_21.png` — final Prometheus Alerts page showing `CheckoutFastBurn` and `CheckoutSlowBurn` firing.

# Task 1 — Search is slow

## Latency analysis

Prometheus metrics were used to compare request latency for `/api/search` and `/api/checkout`.

Observed latency values:

| Route | P50 latency | P95 latency |
|---|---:|---:|
| `/api/search` | 0.0424 s | 1.3806 s |
| `/api/checkout` | 0.0648 s | 0.0967 s |

The search endpoint had significantly higher P95 latency than checkout.

## Slow request analysis

The percentage of search requests taking longer than 500 ms was approximately 8.2%.

Slow requests were identified in Loki using:

```logql
{service="shop"} | json | path="/api/search" and duration_ms > 500


## Screenshots

### Task 1 — Search latency

Screenshots are stored in the `screenshots/` directory.

### Task 2 — SLO and burn-rate alerts

**Recording rules and configuration**

![Recording rules](screenshots/Screenshot_11.png)

**Intermediate alert state**

![Intermediate alerts](screenshots/Screenshot_12.png)

**Final burn-rate alerts**

![Final alerts](screenshots/Screenshot_21.png)

# Task 4 — Follow one checkout across two services

## Distributed request tracing

A checkout request was traced across the shop and payments services using a shared request ID.

Request ID: `9e2e00d8107f47ed`

The payments service running version `1.1.0` logged a UnionPay payment failure with HTTP status 500. The shop service logged the corresponding checkout failure with HTTP status 502.

The same request ID was used to find both events in Loki:

```logql
{service="payments"} |= "9e2e00d8107f47ed"

{service="shop"} | json | request_id="9e2e00d8107f47ed"

This demonstrates how a shared request ID can correlate a failed checkout across multiple services.


# Task 5 — The dashboard, as code

The ShopLab — RED dashboard is stored as JSON in `dashboards/shoplab.json` and provisioned by Grafana.

It contains five panels:
1. Request rate by service and route.
2. 5xx error ratio by service.
3. P95 latency by route.
4. Checkout error-budget burn rate with threshold levels at 6 and 14.4.
5. Error logs from shop and payments in Loki.

Keeping dashboards in Git provides version control, reproducibility, reviewability, and automatic recreation after restarting the stack.

The first row is intended for engineers monitoring request traffic, failures, and latency. The second row helps on-call engineers investigate SLO budget consumption and inspect error logs.

# Task 3 — Reducing alert noise

## Initial configuration
The initial Alertmanager configuration sent notifications to a single receiver with short grouping and repeat intervals.

Observed baseline: 106 FIRING notifications in the recent 30-minute log window.

## Improved alert rule
Replaced the generic ErrorsDetected alert with ServiceHighErrorRatio:
- Error ratio threshold: 5%.
- Minimum traffic: more than 20 requests in 5 minutes.
- Pending period: 2 minutes.
- Alerts grouped separately by service (job).
- Summary includes the affected service and error ratio.
- Added a runbook URL.

## Alertmanager improvements
- Separate pager and tickets receivers.
- Group alerts by alertname and job.
- Group wait: 30 seconds.
- Group interval: 5 minutes.
- Repeat interval: 4 hours.
- Added an inhibition rule to suppress checkout alerts when payments is down.

Observed after configuration: 96 FIRING notifications in the recent 30-minute log window.

The observed count decreased by 10 notifications (approximately 9.4%). This is an indicative comparison, not a controlled 15+15-minute experiment.

## Lessons learned
Alert fatigue makes important incidents harder to notice. Alerts should represent actionable conditions rather than every individual error. A single HTTP 500 from a search request is not necessarily a page-worthy incident; sustained error ratios with sufficient traffic are more useful signals.
