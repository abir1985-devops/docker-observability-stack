# Docker Observability Stack (Prometheus + Grafana)

This project provides a minimal monitoring stack for Docker services using:

- Prometheus (collects metrics)
- Grafana (dashboards)
- Blackbox Exporter (checks HTTP uptime)
- cAdvisor (container CPU/RAM metrics)

It monitors a running backend API **without requiring app metrics**, by checking the `/health` endpoint.

---

## What this project monitors

### 1) API Uptime (HTTP)
- Checks: http://82.165.138.175:3000/health
- Result: Up/Down over time + response status

### 2) Container metrics
- CPU usage
- Memory usage
- Container restarts (visible from exporter metrics)

---

## How it works (architecture)

- Prometheus **scrapes** exporters on a schedule.
- Blackbox Exporter performs HTTP checks and exposes results as metrics.
- cAdvisor exposes Docker container resource usage as metrics.
- Grafana reads Prometheus data and displays dashboards.

---

## Run (on a VPS with Docker)

This stack is designed to run on a Linux server using Docker Compose.
