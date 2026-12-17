# Prom_Solark

> [!WARNING]
> **This project has been abandoned.** It should still work, but development has stopped because the primary author no longer uses it, having migrated to Solar Assistant.

Prometheus exporter for near real-time Sol-Ark solar telemetry using the PySolark client.

The exporter is intentionally focused on Prometheus-friendly current state rather than historical reporting. It polls Sol-Ark through PySolark, converts the most recent available plant, flow, and device status data into scrapeable gauges, and exposes them over HTTP for Prometheus.

Current priorities:
- plant realtime power and freshness
- battery SOC and directional flow visibility
- PV, grid, load, and battery power flow
- current usage breakdown from generation/use
- quick counts/status for batteries and inverters
- plant metadata that helps dashboard joins

## Metrics focus

Exporter health:
- `solark_exporter_up`
- `solark_exporter_last_success_timestamp_seconds`
- `solark_exporter_poll_duration_seconds`
- `solark_exporter_errors_total`

Plant and realtime status:
- `solark_plant_info`
- `solark_plant_status`
- `solark_plant_total_power_kw`
- `solark_plant_realtime_power_watts`
- `solark_plant_energy_today_kwh`
- `solark_plant_energy_month_kwh`
- `solark_plant_energy_year_kwh`
- `solark_plant_energy_total_kwh`
- `solark_plant_income_today`
- `solark_plant_efficiency_percent`
- `solark_plant_realtime_timestamp_seconds`
- `solark_plant_up`

Realtime flow and usage:
- `solark_battery_soc_percent`
- `solark_pv_power_watts`
- `solark_battery_power_watts`
- `solark_grid_power_watts`
- `solark_load_power_watts`
- `solark_generator_power_watts`
- `solark_microinverter_power_watts`
- `solark_flow_direction{direction=...}`
- `solark_usage_load_kw`
- `solark_usage_pv_kw`
- `solark_usage_battery_charge_kw`
- `solark_usage_grid_sell_kw`

Auxiliary status:
- `solark_contacts_updated_timestamp_seconds`
- `solark_plants_map_status`
- `solark_plants_map_latitude`
- `solark_plants_map_longitude`
- `solark_batteries_total`
- `solark_batteries_normal`
- `solark_batteries_warning`
- `solark_batteries_fault`
- `solark_batteries_offline`
- `solark_batteries_updated_timestamp_seconds`
- `solark_inverters_total`
- `solark_inverters_normal`
- `solark_inverters_warning`
- `solark_inverters_fault`
- `solark_inverters_offline`
- `solark_inverters_updated_timestamp_seconds`

## Environment variables

Required:
- `SOLARK_EMAIL` or `SOLARK_USERNAME`
- `SOLARK_PASSWORD`

Optional:
- `SOLARK_PLANT_ID` - **recommended** (set it in production). If omitted, the exporter selects the first accessible plant from `plants/map` and logs a warning; that order is not guaranteed, so an account that gains access to another plant could silently switch plants
- `POLL_INTERVAL_SECONDS` - default `60`
- `LISTEN_PORT` - default `10112`
- `LOG_LEVEL` - default `INFO`
- `SOLARK_TIMEOUT_SECONDS` - default `30`
- `PLANT_STALE_AFTER_SECONDS` - default `900`

## Operator status

`GET /status` is a read-only HTML page. `GET /status?format=json` returns the same fields for scripts.
Prometheus scrapes `/metrics` only; that output is unchanged.

The HTML chrome is the shared exporter stylesheet `STATUS_PAGE_CSS` in `app/status.py` (type, colors, white section cards, and definition-list spacing). Copy that block when aligning the other energy exporters.

On docker3 the page is `http://127.0.0.1:10112/status` via the lab SSH hop (no public listen).
The page never includes secrets, tokens, account emails, or plant coordinates. Shared logins can kick other sessions, so avoid restart loops while the exporter is backing off.

## Prometheus scrape config example

```yaml
- job_name: solark
  scrape_interval: 60s
  scrape_timeout: 15s
  static_configs:
    - targets:
        - 192.0.2.10:10112
      labels:
        site: home
        environment: prod
        role: energy
        service: solark
        source: cloud
```

## Docker Compose configuration notes

Use `docker-compose.yaml` when you want to self-build the exporter image from source.
Use `compose.yaml` when you want to deploy a pre-built image.

Both compose files read `SOLARK_EMAIL`, `SOLARK_PASSWORD` and `SOLARK_PLANT_ID` from the shell environment or a
`.env` file next to the compose file (`.env` is gitignored; never commit it).

The container is configured with:
- read-only root filesystem
- tmpfs for `/tmp`
- dropped Linux capabilities
- `no-new-privileges`

## Development

```bash
uv venv .venv
. .venv/bin/activate
uv pip install -r requirements-dev.txt
python -m pytest -q
ruff check . && ruff format --check .
python -m app.main
```

## Secret scanning

This repo uses a [gitleaks](https://github.com/gitleaks/gitleaks) pre-commit hook. After cloning, run:

```sh
pip install pre-commit  # or: uv tool install pre-commit
pre-commit install
```
