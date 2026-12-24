# Observability Stack

This folder provides a ready-to-run Prometheus + Grafana setup for TeleForge metrics.

## What is included

- `docker-compose.yml` for the ingress and sender services, RabbitMQ, Redis, Prometheus and Grafana
- Prometheus scrape configuration in `prometheus/prometheus.yml`
- PrometheusRule examples in `prometheus/prometheus-rule-examples.yaml`
- Grafana datasource and dashboard provisioning in `grafana/provisioning/`
- Prebuilt dashboards in `grafana/dashboards/`

## Start stack

From the repository root, set `BOT_TOKEN` in your environment, then run

```bash
docker compose -f infrastructure/docker-compose.yml up --build -d
```

Prometheus scrapes `ingress:9464/metrics/` and `sender:9465/metrics/` on the Compose network.
Check both on the [targets page](http://localhost:9090/targets).

## Endpoints

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/admin)

## Monitor a bot running on the host instead

Run only `prometheus` and `grafana` to leave port 9464 free. Enable metrics on an interface
reachable from Docker and restrict access to the monitoring network.

```csharp
builder.Services.AddTelegramObservability(options =>
{
    options.EnablePrometheusExporter = true;
    options.PrometheusUriPrefixes = ["http://+:9464/"];
});
```

In `prometheus/prometheus.yml`, replace the two Compose targets with `host.docker.internal:9464`
and set `metrics_path: /metrics`. On Linux, add `host.docker.internal:host-gateway` under
`extra_hosts` on the Prometheus service if your Docker installation does not define that name.

## Dashboards

- `telegram-overview.json`
- `messaging-pipeline.json`
- `routing-consumer.json`

Dashboards are provisioned automatically at Grafana startup.

## Alert Rules

`prometheus/prometheus-rule-examples.yaml` provides Kubernetes `PrometheusRule` examples for:

- high messaging retry rate
- circuit breaker rejection spikes
- routing failure ratio above threshold
