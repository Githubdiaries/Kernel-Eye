# Kernel-Eye

[![Integration Tests](https://github.com/Githubdiaries/Kernel-Eye/actions/workflows/ci.yml/badge.svg)](https://github.com/Githubdiaries/Kernel-Eye/actions/workflows/ci.yml)

A containerized infrastructure monitoring system for real-time CPU and memory utilization using Prometheus, Node Exporter and Grafana, with automated dashboard provisioning and CI integration testing.

## Live Demo

[View Live Monitoring Dashboard](https://contentmouse1538.grafana.net/public-dashboards/9b1c17f8291b41afab30b0a5af338dc7)

No installation or login required. Live telemetry is available when the monitoring instance is online.

![Kernel-Eye Dashboard](./dashboard-preview.png)

## Tech Stack

| Technology | Purpose |
|---|---|
| Docker Compose | Container orchestration |
| Node Exporter v1.11.1 | System metric collection |
| Prometheus v3.11.2 | Time-series storage and PromQL queries |
| Grafana v12.4.2 | Dashboard visualization |
| Grafana Cloud | Remote metric storage and public visualization |
| GitHub Actions | Automated integration testing |

## Architecture

Node Exporter → Prometheus → Grafana

Prometheus → Remote Write → Grafana Cloud

## Features

- Real-time CPU and memory utilization monitoring.
- Automated Grafana datasource and dashboard provisioning.
- Metric collection at 15-second intervals.
- Reproducible Docker Compose deployment with pinned image versions.
- Automated end-to-end integration checks using GitHub Actions.
- Optional remote monitoring through Grafana Cloud.

## Getting Started

Prerequisites: Docker Engine or Docker Desktop with Docker Compose v2.

```bash
git clone https://github.com/Githubdiaries/Kernel-Eye.git
cd Kernel-Eye
docker compose up -d
```

Open the following services:

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Node Exporter | http://localhost:9100/metrics |

For a fresh Grafana installation, sign in using `admin/admin` and change the default password.

Navigate to **Dashboards → Kernel-Eye → System Performance Monitoring**.

The datasource and dashboard are automatically provisioned. Allow approximately 1–2 minutes for initial metric collection.

To stop the monitoring stack:

```bash
docker compose down
```

## CI/CD

GitHub Actions validates:

- Docker Compose configuration.
- Service startup and readiness.
- Prometheus scrape target availability.
- CPU and memory PromQL query results.
- Grafana datasource connectivity.
- Automatic dashboard provisioning.

## Repository Structure

```text
Kernel-Eye/
├── .github/
│   └── workflows/
│       └── ci.yml
├── grafana/
│   ├── dashboards/
│   │   └── kernel-eye.json
│   └── provisioning/
│       ├── datasources/
│       └── dashboards/
├── .gitignore
├── docker-compose.yml
├── prometheus.yml
├── dashboard.json
├── dashboard-preview.png
└── README.md
```

## Scope and Limitations

- Monitoring currently covers CPU and memory utilization.
- Docker Desktop metrics represent the Linux environment rather than guaranteed native Windows host metrics.
- Public dashboard telemetry depends on the monitoring instance being online.
- Cloud credentials and private deployment configurations are excluded from version control.
- The default deployment is intended for trusted local development environments, not production use.