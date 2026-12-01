# grafana-otel-example

Minimal local observability stack built with Docker Compose.

It runs Grafana, OpenTelemetry Collector, Prometheus, Loki, Tempo, and PostgreSQL with pre-provisioned Grafana datasources so you can ingest OTLP and StatsD telemetry and inspect metrics, logs, and traces locally.

The stack uses Docker named volumes so service data is preserved across container restarts and regular `docker compose down` / `docker compose up` cycles.

## Services

- Grafana for dashboards and exploration
- OpenTelemetry Collector as the OTLP ingestion entrypoint
- Prometheus for metrics storage and querying
- Loki for log storage and querying
- Tempo for trace storage and querying
- PostgreSQL as Grafana's application database

## Architecture

```mermaid
flowchart LR
  Client[OTLP client or app] -->|gRPC 4317 / HTTP 4318| OTel[OpenTelemetry Collector]
  StatsD[StatsD client] -->|UDP 8125| OTel
  OTel -->|metrics via OTLP HTTP| Prometheus
  OTel -->|logs| Loki
  OTel -->|traces| Tempo
  Grafana --> Prometheus
  Grafana --> Loki
  Grafana --> Tempo
  Grafana --> PostgreSQL
```

The collector accepts OTLP over gRPC on port `4317`, OTLP over HTTP on port `4318`, and StatsD over UDP on port `8125`.

Signal routing in this repo:

- traces -> Tempo
- logs -> Loki
- metrics from OTLP and StatsD -> Prometheus OTLP HTTP ingestion endpoint

### Collector processing

- Command line attributes (`process.command_args`, `process.command_line`, and `process.executable.path`) are removed from OTLP logs, traces, and metrics, because they may carry secrets.
- OTLP delta metrics are stamped with their arrival time and converted to cumulative, because Prometheus does not accept them as deltas. Cumulative metrics keep their own timestamps.
- OTLP cumulative metrics, including converted deltas, are sent to Prometheus every 5 seconds, keeping only the last point of each series. Gauges and summaries pass through.
- A delta series with no new points for 1 hour is forgotten and restarts from zero.

## Quick Start

Prerequisites:

- Docker Desktop or Docker Engine with Compose support

Start the stack:

```sh
docker compose up -d
```

Check status:

```sh
docker compose ps
```

Stop the running containers:

```sh
docker compose stop
```

`docker compose stop` stops the containers without removing them.

Remove containers and network:

```sh
docker compose down
```

`docker compose down` removes the containers and network, but keeps the named volumes and their data.

Remove containers and volumes:

```sh
docker compose down -v
```

Use `docker compose down -v` when you want to delete the persisted data together with the containers.

Recreate after changing Compose or config files:

```sh
docker compose up -d --force-recreate
```

## Local Endpoints

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Loki HTTP API: http://localhost:3100
- Tempo HTTP API: http://localhost:3200
- OTLP gRPC ingest: localhost:4317
- OTLP HTTP ingest: http://localhost:4318
- StatsD ingest: localhost:8125/udp
- Collector health check: http://localhost:13133
- PostgreSQL: localhost:5432

Grafana datasources are provisioned automatically from [config/grafana/provisioning/datasources/datasources.yml](./config/grafana/provisioning/datasources/datasources.yml).

## Sending Telemetry

Point your application or SDK at the collector instead of sending data directly to Grafana backends.

Typical telemetry endpoints:

- gRPC: `http://localhost:4317`
- HTTP: `http://localhost:4318`
- StatsD: `localhost:8125/udp`

Example environment variables for an app using OTLP:

```sh
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

StatsD clients can send UDP metrics to `localhost:8125`.

## Configuration Layout

- [docker-compose.yml](./docker-compose.yml): service definitions, ports, environment, and dependencies
- [config/otelcol.yml](./config/otelcol.yml): collector receivers, processors, exporters, and pipelines
- [config/prometheus.yml](./config/prometheus.yml): Prometheus OTLP ingestion and TSDB settings
- [config/loki.yml](./config/loki.yml): Loki storage and API settings
- [config/tempo.yml](./config/tempo.yml): Tempo receivers and local storage settings
- [config/grafana/provisioning/datasources/datasources.yml](./config/grafana/provisioning/datasources/datasources.yml): Grafana datasource provisioning

## Operational Notes

- Prometheus, Loki, Tempo, PostgreSQL, and Grafana have health checks, shown by `docker compose ps`.
- Grafana waits for PostgreSQL, Prometheus, Loki, and Tempo to be healthy before starting. The collector waits for Prometheus, Loki, and Tempo.
- Loki and Tempo report ready only about 15 seconds after their first readiness check, so a full start takes around 30 seconds.
- Config files under `config/` are bind-mounted read-only into containers.
- Prometheus, Loki, Tempo, PostgreSQL, and Grafana plugins use named Docker volumes so their data survives normal container recreation.
- If you change service names, ports, or internal endpoints, update every config file that references them.
- For `postgres:18+`, use the parent directory mount layout expected by the image when adding persistent storage.

## Troubleshooting

Inspect one service:

```sh
docker compose logs SERVICE
```

Examples:

```sh
docker compose logs grafana
docker compose logs postgres
docker compose logs otel-collector
```

If Grafana or the collector does not start, run `docker compose ps` and check the logs of any service that is not healthy.

If Grafana starts but telemetry does not appear:

- confirm the app is exporting to `localhost:4317` or `localhost:4318`
- confirm the collector is up and healthy
- check collector logs for exporter or pipeline errors
- verify Prometheus, Loki, and Tempo are reachable from Grafana

## Scope

This repository only contains the local observability stack. It does not include a sample instrumented application.