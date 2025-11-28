# MinIO Cluster with Traefik, Prometheus, and Grafana

Docker Compose stack that runs a 4-node distributed MinIO cluster behind Traefik with Prometheus scraping and Grafana dashboards.

## Prerequisites
- Docker and Docker Compose v2
- Add host aliases (or adjust Traefik rules to match your DNS):
  - `127.0.0.1 minio.local minio-console.local grafana.local prometheus.local traefik.local`

## Configuration
- Credentials (override as needed before `docker compose up`):
  - `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` (default `minioadmin` / `minioadmin`)
  - `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` (default `admin` / `admin`)
- Data persistence: local folders under `./data/minio{1..4}` and Grafana data volume `grafana-data`.
- Grafana provisioning: Prometheus datasource and MinIO overview dashboard are preloaded.

## Run
```sh
docker compose up -d
```

Check status:
```sh
docker compose ps
```

## Verify and access
- Traefik dashboard: http://traefik.local/dashboard/
- MinIO API: http://minio.local
- MinIO console: http://minio-console.local (login with `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD`)
- Prometheus targets: http://prometheus.local/targets
- Grafana: http://grafana.local (login `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`)

Health checks:
```sh
curl -I http://minio.local/minio/health/live
```

## Optional: MinIO client quick test
```sh
mc alias set local http://minio.local "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"
mc mb local/testbucket
mc cp /etc/hosts local/testbucket/hosts-copy
mc ls local/testbucket
```

## Stop and clean
```sh
docker compose down
# remove volumes and data if you want a reset
docker compose down -v
```
