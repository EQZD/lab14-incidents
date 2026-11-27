# Checkout SLO Runbook

## SLO
99.5% successful checkouts over 30 days.

## Error Budget
0.5% = 216 minutes over 30 days.

## CheckoutFastBurn
Severity: page
Threshold: 14.4x
Windows: 1h and 5m

Actions:
1. Check Prometheus checkout error ratio.
2. Inspect shop and payments logs.
3. Correlate errors using request_id.
4. Check the payments deployment version.
5. Roll back if the deployment caused the incident.

## CheckoutSlowBurn
Severity: ticket
Threshold: 6x
Windows: 6h and 30m

Actions:
1. Check checkout error ratio.
2. Inspect payments logs.
3. Identify recurring payment failures.
4. Create an incident ticket.
5. Monitor the remaining error budget.
