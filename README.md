# Prometheus and Grafana Availability Lab

A Compose-based local observability lab with scrape monitoring, an availability alert rule, and a provisioned Grafana dashboard.

This is a personal learning/demo project, not an implementation from a previous employer. It is designed to be reviewed, run, and extended independently.

## Architecture and how it works

Prometheus scrapes its own and Grafana metrics endpoints. The up metric exposes scrape success, and the alert becomes firing after a sustained failure. Grafana reads Prometheus and visualizes availability and scrape latency.

## Quick start

Requires Docker Compose.

```bash
read -rsp 'Grafana local admin password: ' GRAFANA_ADMIN_PASSWORD; echo
export GRAFANA_ADMIN_PASSWORD
docker compose up -d
# Open http://localhost:9090 (Prometheus) and http://localhost:3000 (Grafana).
docker compose stop grafana
# Wait for at least one minute and review Prometheus Alerts.
docker compose start grafana
docker compose down
unset GRAFANA_ADMIN_PASSWORD
```

## Troubleshooting and limitations

The up metric indicates scrape health, not an end-user SLO. Alertmanager and external notification delivery are not included. Images are pinned demo versions, not a claim of production readiness. Review target status, logs, and network connectivity if scraping fails.

## Interview discussion

Explain what you validated, what you changed, how you would diagnose a failure, and what additional controls would be required before a production rollout. Never claim a production deployment based on this demo alone.
