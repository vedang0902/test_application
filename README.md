# PaymentPipeline

A synthetic payment-processing service that generates realistic transaction traffic and **intentionally injects bugs** (cascading fraud scores, partial commits, webhook retry storms, memory leaks, reconciliation drift, deadlocks). It exists as a test bed for building and exercising autonomous incident-detection/resolution workflows in **n8n**, with Prometheus/Alertmanager/Grafana wired up to surface the failures it produces.

## Stack

- **App**: FastAPI (`app/`), served by uvicorn, SQLite-backed (standing in for a mock Postgres pool)
- **Metrics**: `prometheus-client`, exposed on a separate port
- **Monitoring**: Prometheus → Alertmanager → (email + n8n webhook)
- **Dashboards**: Grafana
- **Frontend**: static dashboard (`frontend/`) served at `/`
- **Deploy targets**: Docker Compose (local), `k8s/` manifests, `infra/nginx/` reverse proxy config

## How it works

On startup (`app/main.py`), the app:
1. Starts a Prometheus metrics HTTP server
2. Seeds synthetic accounts into SQLite
3. Starts a reconciliation background task (runs every `RECON_INTERVAL` seconds)
4. Starts an autonomous transaction generator that continuously creates payments/refunds in the background

Bug behavior is tunable via environment variables (see `.env.example`), e.g. `PARTIAL_COMMIT_RATE`, `FRAUD_SCORE_BLEED`, `GEN_CACHE_MAX` (memory leak), `GEN_REFUND_RATE` (deadlock trigger), `WEBHOOK_STORM_THRESHOLD`.

When Prometheus alert rules fire, Alertmanager notifies both an email address and an n8n webhook (`N8N_WEBHOOK_URL`), which is where an automated incident-resolution flow can pick things up.

## Running locally

```bash
pip install -r requirements.txt
cp .env.example .env   # fill in N8N_WEBHOOK_URL / email settings if needed
python run.py
```

The app is available at `http://localhost:5000` (docs at `/docs`), metrics at `http://localhost:8000/metrics`.

### Full stack (app + Prometheus + Alertmanager + Grafana)

```bash
cp .env.example .env   # required: N8N_WEBHOOK_URL, ALERT_EMAIL_FROM/TO, GMAIL_APP_PASSWORD
docker-compose up -d
```

| Service      | URL                            |
|--------------|---------------------------------|
| App API      | http://localhost:5000           |
| API Docs     | http://localhost:5000/docs      |
| Prometheus   | http://localhost:9090           |
| Alertmanager | http://localhost:9093           |
| Grafana      | http://localhost:3000 (admin/admin) |

## API

| Prefix        | Purpose                                      |
|---------------|-----------------------------------------------|
| `/payments`   | Create/list payments                          |
| `/accounts`   | Account lookups                               |
| `/webhooks`   | Simulated gateway webhook delivery + status   |
| `/health`     | `/live`, `/ready`, full health status         |
| `/analytics`  | `/summary`, `/reconciliation`, `/fraud`, `/webhooks`, `/generator` stats |
| `/info`       | Service metadata                               |

## Project layout

```
app/
  main.py                FastAPI app, startup/shutdown, background tasks
  config.py              Env-driven settings (bug rates, thresholds, intervals)
  database.py            Mock Postgres-style pool backed by SQLite
  models.py / schemas.py Data models / API schemas
  routers/               payments, webhooks, health, analytics
  services/               payment_processor, fraud_detector, reconciliation,
                          transaction_generator, webhook_service
  middleware/            request logging
  metrics/               Prometheus metric definitions
frontend/                Static dashboard served at /
monitoring/              prometheus.yml, alert.rules.yml, alertmanager.yml
k8s/                     Kubernetes manifests
infra/nginx/             Reverse proxy config
scripts/seed.py          Manual DB seeding
tests/                   pytest suite (fraud, payments)
```

## Tests

```bash
pytest tests/
```

## Notes

- `workers=1` is intentional — several of the injected bugs rely on in-memory state that wouldn't be consistent across multiple worker processes.
- Never commit `.env` — it holds the n8n webhook URL and a Gmail app password.
