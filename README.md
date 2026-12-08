# Kernel-Eye

[![Integration Tests](https://github.com/Githubdiaries/Kernel-Eye/actions/workflows/ci.yml/badge.svg)](https://github.com/Githubdiaries/Kernel-Eye/actions/workflows/ci.yml)

A Docker Compose-based infrastructure monitoring prototype for exploring Prometheus, Node Exporter and Grafana. The included dashboard contains PromQL queries for CPU and memory utilization.

## Stack

- Docker Compose — service orchestration
- Node Exporter — system metrics
- Prometheus — metric scraping and storage
- Grafana — visualization

## Local setup

Prerequisites: Docker Engine and Docker Compose v2. The exporter is intended for a Linux environment; Docker Desktop may expose metrics from its Linux VM rather than the native host.

```bash
git clone https://github.com/Githubdiaries/Kernel-Eye.git
cd Kernel-Eye
docker compose up -d
docker compose ps
```

1. Open Prometheus at http://localhost:9090/targets and check that the node-exporter target is UP.
2. Open Grafana at http://localhost:3000 and sign in using the initial default credentials (admin/admin); change the password.
3. Add a Prometheus datasource with URL `http://prometheus:9090`.
4. Import `dashboard.json`. Edit both panels and select the newly configured datasource, replacing any stale datasource references.
5. Select a relative time range such as Last 15 minutes and allow sufficient time for metric collection. Check that both panels return data.

Stop the stack with `docker compose down`.

## Current scope and limitations

- CPU and memory queries are included; disk, network and load dashboards are not implemented.
- Grafana configuration and dashboard import are manual.
- The current exporter configuration does not guarantee complete host-level metrics.
- Container image versions are not pinned. Fresh deployment and end-to-end metric accuracy have not been independently verified.
- Published ports and default configuration are intended only for a trusted local development environment, not public exposure or production use.
- No automated tests or alerting rules are included.

## Repository structure

```text
Kernel-Eye/
├── docker-compose.yml
├── prometheus.yml
├── dashboard.json
└── README.md
```

## Prototype demonstration

The following historical screenshot was included during initial development. It does not establish reproducibility of the current configuration.

![Historical Grafana screenshot](https://github.com/user-attachments/assets/5d783190-bd04-4ea0-bde7-1a9eb86f0ac8)

## Planned improvements

- Configure host metric access and verify metric accuracy.
- Provision Grafana datasources and dashboards automatically.
- Pin tested container versions and restrict service exposure.
- Add deployment smoke tests and optional disk, network and load panels.
