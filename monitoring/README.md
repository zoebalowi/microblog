# Monitoring (kmom04)

Configuration for Prometheus, Alertmanager and Grafana. It is used in kmom04 and runs locally with docker compose, on top of your own `docker-compose.yml` (it needs a service named `prod`):

```
docker compose -f docker-compose.yml -f monitoring/docker-compose.yml up -d --build prod node-exporter prometheus alertmanager grafana
```

- Prometheus: <http://localhost:9090>
- Alertmanager: <http://localhost:9093>
- Grafana: <http://localhost:3000> (`admin` / `admin`)

Put your own URL from <https://webhook.site> in `alertmanager.yml`. Instructions are in the course material for kmom04.

## What is monitored

- Any new HTTP 5xx response from Microblog triggers a critical alert.
- An unavailable `/metrics` target for one minute triggers a critical alert.
- A 5xx rate above 5% with enough request traffic, or a p95 latency above 1.5 seconds for five minutes, triggers a warning.
- The provisioned Grafana dashboard shows 5xx responses, request rates by status, and p95 latency.

The `POST /monitoring/test-error` endpoint is enabled only by this monitoring Compose overlay and intentionally returns HTTP 500.
