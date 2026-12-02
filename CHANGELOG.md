# Changelog

## 0.3.3 - 2026-12-02

### Changed
- Base image moved from the floating `python:3.12-slim` tag to `python:3.12.16-slim-trixie` (Debian 13), pinned by multi-arch index digest. The image build runs `apt-get upgrade` so Debian security fixes published after the base image (e.g. `apt`, `libzstd1`, `zlib1g`) are applied.

### Unchanged
- `/metrics`, Prometheus metric names, and the `/status` HTML/JSON fields.

## 0.3.2 - 2026-10-27

### Changed
- `GET /status` HTML uses the shared exporter status stylesheet (`STATUS_PAGE_CSS` in `app/status.py`) so the page matches the other energy exporters. Type is 16px Segoe UI / Helvetica / Arial, text `#1c1c1c` on `#f6f5f2`, with white section cards, a two-column grid, and definition lists (9rem label column, 0.28rem row padding). UP / DEGRADED / DOWN are `#146c2e` / `#8a5a00` / `#9b1c1c`.
- Section headings stay Overview, Error and hint, Series and process, Exporter extras, and Hints. The title stays `prom_solark · /status`.
- Solark plant extras, hints, the JSON payload, and Prometheus metrics are unchanged.

## 0.3.1 - 2026-10-27

### Added
- `GET /status` is a read-only HTML page for operators. `GET /status?format=json` returns the same fields.
  Overall state follows the shared helper rule: UP when the last success is within 2× the poll interval and
  there is no hard auth failure; DEGRADED when an upstream 5xx/timeout (or other non-auth failure) is backing
  off and the process is still polling; DOWN on auth failure or when there has been no success past the
  15 minute hard age cutoff.
- Sol-Ark extras: plant name, plant id, and today's energy (already fetched during the poll). DEGRADED and
  DOWN keep that last successful snapshot.
- Hints cover cred mounts, docker3 outbound, rate limits, TLS/DNS, empty daylight data, and that shared
  logins can kick other sessions. The HTML page notes localhost access on docker3 via the lab SSH hop.
- Status text redacts tokens, passwords, auth headers, tokenized URLs, and account emails.

### Notes
- `/metrics` is unchanged. No Prometheus metric renames.

## 0.3.0 - 2026-10-27

### Changed
- Dependency bump: `prometheus-client` 0.24.1 → 0.26.0.
- Minor version bump to 0.3.0.

## 0.2.2 - 2026-10-13

Requires PySolark 0.2.2 (`requirements.txt` pins `pysolark==0.2.2`). Uses `renew()` (refresh token first) and
`SolArkAuthError` (auth failures inside HTTP 200 envelopes).

### Fixed
- Startup no longer logs in before serving `/metrics`. The first login runs inside the poll loop with jittered
  exponential backoff (poll interval doubling up to 15 min), so a Sol-Ark outage no longer causes a
  crash/restart login storm. The main thread exits non-zero if the poll thread dies.
- HTTP retries apply only to GETs (429 with `Retry-After`, plus backoff). `POST /oauth/token` is never retried.
  Retries are done once, by PySolark; the exporter no longer stacks its own urllib3 retry on top (no double retry).
- Re-authentication after an auth error happens on the next (backed-off) iteration instead of immediately.
- Sol-Ark API errors are logged as code/message only (no payloads).

### Changed
- `solark_exporter_up` is explicitly set to 0 before `/metrics` is served (no metric name/label change).
- A warning is logged when the plant is auto-selected because `SOLARK_PLANT_ID` is unset.
- pytest moved out of `requirements.txt` (and the Docker image) into `requirements-dev.txt` / the `dev` extra.
- Module logger in `app.main`; ruff config added and the codebase formatted with `ruff format`.
- README: TEST-NET placeholder instead of a LAN IP; `SOLARK_PLANT_ID` documented as recommended.
- `pyproject.toml` version updated from the stale `0.1.0` (latest tag is `v0.2.0`).
