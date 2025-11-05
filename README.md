# Monitoring Stack (Prometheus + Grafana + cAdvisor)

## Quick Start

```bash
# 1) Start the core stack (Prometheus, Grafana, cAdvisor)
docker compose up -d

# 2) (Optional) Start Node Exporter for host metrics
docker compose --profile node up -d

# 3) Open the UIs
#   Prometheus → http://localhost:9090
#   Grafana    → http://localhost:3000 (admin/admin)
#   cAdvisor   → http://localhost:8081
```

## Prerequisites
- Docker Desktop (macOS/Windows) or Docker Engine with Docker Compose plugin

## Run

```bash
docker compose up -d
```

Services:

- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000> (admin/admin)
- cAdvisor: <http://localhost:8081>

Grafana is pre-provisioned with a Prometheus data source.

## Node Exporter (optional)

Node Exporter is included behind the `node` profile. Start it with:

```bash
docker compose --profile node up -d
```

Note: On macOS, Docker Desktop limits host-level metrics. Container metrics via cAdvisor still work.

## Dashboards

This project pre-provisions:

- Node Exporter Full (ID 1860)
- Docker/Container Monitoring (ID 14282)
- Docker cAdvisor Overview (custom for Docker)

Find them in Grafana → Dashboards → Browse (General folder). If you don't see them immediately, refresh the page.

To import manually: Dashboards → Import → paste the dashboard ID from grafana.com.

### Using the cAdvisor/Docker dashboards

- Ensure the panel data source is `Prometheus`.
- Select variable `instance` = `cadvisor:8080` (internal service address on the Docker network).
- Select variable `service` (your docker compose service name) or choose `All`.

## Quick verification

- Prometheus Targets: <http://localhost:9090/targets> (should be UP for `prometheus`, `cadvisor`, and `node-exporter` if enabled)
- Explore (Grafana → Explore → Prometheus):

  - `rate(container_cpu_usage_seconds_total{image!=""}[5m])`
  - `container_memory_working_set_bytes{image!=""}`

## Operations

- Start/stop the stack:

```bash
docker compose up -d
docker compose down
```

- Run Node Exporter (optional):

```bash
docker compose --profile node up -d
```

- Reload Prometheus after editing `prometheus/prometheus.yml` (no restart required):

```bash
curl -X POST http://localhost:9090/-/reload
```

- Restart Grafana (e.g., after adding a dashboard JSON):

```bash
docker compose restart grafana
```

## Troubleshooting

- Docker daemon not running: start Docker Desktop, then run `docker compose up -d` again.
- cAdvisor port 8080 conflict: this project maps host port to `8081` → access cAdvisor at <http://localhost:8081> (internal remains 8080 for Prometheus).
- `node-exporter` shows DOWN in Prometheus: start the `node` profile or remove the `node-exporter` job from `prometheus.yml` if not needed.
- Dashboard shows "No data": ensure the data source is Prometheus and variables are populated. Some dashboards targeting Kubernetes won't work as-is on Docker Desktop.

## Notes for Linux

- Ensure your user can run Docker without sudo (optional but convenient):

  ```bash
  sudo usermod -aG docker "$USER"
  # log out and back in for group changes to take effect
  ```

- If Docker Compose v2 is not available as `docker compose`, install/update Docker Engine or use the packaged compose plugin.
- Firewalld/iptables may block published ports; open 3000, 8081, 9090 as needed.
- Systemd tips:
  - Enable Docker at boot: `sudo systemctl enable --now docker`
  - Check service status: `systemctl status docker`
