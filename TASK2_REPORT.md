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
