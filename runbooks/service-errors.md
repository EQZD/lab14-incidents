# Service Error Ratio Runbook

1. Check the affected service and 5xx ratio in Prometheus.
2. Inspect recent service logs in Loki.
3. Correlate requests using request_id.
4. Check recent deployments and upstream dependencies.
5. Roll back or mitigate if a deployment caused sustained errors.
