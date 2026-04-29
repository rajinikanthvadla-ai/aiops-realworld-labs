# AIOps Real-World Labs

This repository contains hands-on AIOps labs focused on **CPU anomaly detection** with Prometheus, Grafana, and a Python ML pipeline.

> Primary lab path: `DAY-01/aiops-lab`

---

## 1) What this lab does (end-to-end flow)

The lab implements a practical monitoring + anomaly detection loop:

1. **Node Exporter** exposes host/system metrics on port `9100`.
2. **Prometheus** scrapes those metrics and stores time-series data on `9090`.
3. **Python data collection script** (`fetch_metrics.py`) queries Prometheus and writes CPU history to `cpu_metrics.csv`.
4. **Model training script** (`train_model.py`) trains an Isolation Forest model and saves it as `aiops_model.joblib`.
5. **Detection script** (`detect_anomalies.py`) polls current CPU, predicts anomaly/normal, and sends Slack alerts for anomalies.
6. **Grafana** provides dashboards on `3000`.

---

## 2) Repository structure

- `DAY-01/aiops-lab/docker-compose.yml` → starts Prometheus, Grafana, Node Exporter.
- `DAY-01/aiops-lab/config/prometheus.yml` → Prometheus scrape config.
- `DAY-01/aiops-lab/scripts/fetch_metrics.py` → fetches historical CPU metrics.
- `DAY-01/aiops-lab/scripts/train_model.py` → trains anomaly model.
- `DAY-01/aiops-lab/scripts/detect_anomalies.py` → real-time anomaly detection + Slack alerting.
- `DAY-01/aiops-lab/scripts/config.ini` → Prometheus query + Slack webhook configuration.

---

## 3) Step-by-step setup (Killer Coda friendly)

These steps are written so you can run them exactly in a fresh Linux lab environment (including Killer Coda).

### Step 0 — Open the lab folder
**Why:** all compose, config, and scripts are in this directory.

```bash
cd /workspace/aiops-realworld-labs/DAY-01/aiops-lab
```

### Step 1 — Verify tools are available
**Why:** Docker runs the monitoring stack; Python runs the ML pipeline.

```bash
docker --version
docker compose version || docker-compose --version
python3 --version
pip3 --version
```

If Docker is not running, start/enable it in your environment (Killer Coda usually provides it preconfigured).

### Step 2 — Install Python dependencies
**Why:** scripts need `pandas`, `scikit-learn`, `requests`, and `joblib`.

```bash
python3 -m pip install --upgrade pip
python3 -m pip install -r scripts/requirements.txt
```

### Step 3 — Start Prometheus + Grafana + Node Exporter
**Why:** data must exist in Prometheus before model training/detection.

```bash
docker compose up -d
# fallback for older environments
# docker-compose up -d
```

### Step 4 — Confirm containers are healthy
**Why:** scripts fail if Prometheus / exporter are unavailable.

```bash
docker compose ps
curl -s http://localhost:9090/-/healthy
curl -s http://localhost:9100/metrics | head
curl -s http://localhost:3000/api/health
```

### Step 5 — Configure script settings
**Why:** scripts read `scripts/config.ini` for Prometheus URL, query, and Slack webhook.

Open file:
```bash
nano scripts/config.ini
```

Recommended for local execution (from host shell):
```ini
[monitoring]
prometheus_url = http://localhost:9090
query = 100 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100
slack_webhook = YOUR_SLACK_WEBHOOK_URL
```

> Note: `http://prometheus:9090` works when called from another container on the same Docker network. From your host shell, `http://localhost:9090` is safer.

### Step 6 — Collect historical CPU data
**Why:** model training requires baseline historical values.

```bash
cd scripts
python3 fetch_metrics.py
```

Expected output includes a success message and creation of `cpu_metrics.csv`.

### Step 7 — Train anomaly model
**Why:** detector needs a trained model artifact.

```bash
python3 train_model.py
```

Expected artifact: `aiops_model.joblib`.

### Step 8 — Configure Slack incoming webhook
**Why:** anomaly notifications are sent to Slack via webhook.

1. In Slack, create/select a channel for alerts.
2. Go to: `https://api.slack.com/apps`.
3. Create a new app (From scratch).
4. Open **Incoming Webhooks** and enable it.
5. Click **Add New Webhook to Workspace**.
6. Select your alert channel and allow permissions.
7. Copy webhook URL.
8. Put URL into `scripts/config.ini` value for `slack_webhook`.

Quick validation:
```bash
python3 - <<'PY'
import requests
url = "PASTE_WEBHOOK_URL_HERE"
r = requests.post(url, json={"text":"✅ Test message from AIOps lab"}, timeout=10)
print(r.status_code, r.text)
PY
```

### Step 9 — Run real-time anomaly detection loop
**Why:** this is the main AIOps runtime process.

```bash
python3 detect_anomalies.py
```

It checks CPU every 30 seconds and:
- prints normal/anomaly state,
- sends Slack alert only for anomalies.

### Step 10 — Generate CPU load to test alerts
**Why:** validate that anomaly detection + Slack integration actually works.

Install stress tool (if needed):
```bash
sudo apt-get update && sudo apt-get install -y stress-ng
```

Generate artificial CPU spikes:
```bash
stress-ng --cpu 2 --timeout 120s
```

Watch detector terminal + Slack channel for anomaly alerts.

### Step 11 — Access dashboards
**Why:** observe metrics visually and validate scrape/query behavior.

- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000` (default `admin/admin`)

Grafana datasource setup:
- URL from browser to host: `http://localhost:9090`
- If configuring from inside Grafana container networking: `http://prometheus:9090`

Import dashboard suggestion:
- Dashboard ID `1860` (Node Exporter Full)

### Step 12 — Stop the lab
**Why:** free resources when done.

```bash
cd ..
docker compose down
```

---

## 4) Execution order summary (must follow)

1. Start containers
2. Validate health
3. Update `config.ini`
4. Run `fetch_metrics.py`
5. Run `train_model.py`
6. Run `detect_anomalies.py`
7. Run `stress-ng` to test anomalies

---

## 5) Best-practice recommendations for production hardening

Current lab is great for learning, but for production consider:

- **Run detector as a service** (systemd/Kubernetes Cron/Deployment) instead of manual terminal process.
- **Use secrets management** for Slack webhook (Vault/K8s Secret/env var), not plain text file.
- **Pin and scan container images** (avoid `:latest` tags).
- **Persist Prometheus and Grafana data** with volumes.
- **Add retries/backoff and structured logging** in Python scripts.
- **Add CI checks** (lint, unit tests, integration smoke tests).
- **Use Alertmanager** for robust alert routing (Slack, email, PagerDuty).
- **Improve model lifecycle** (scheduled retraining, drift checks, model versioning).

---

## 6) Troubleshooting

- No data in CSV:
  ```bash
  curl -G 'http://localhost:9090/api/v1/query' --data-urlencode 'query=up'
  ```
- Prometheus target down: check `http://localhost:9090/targets`
- Grafana login issue: reset admin password from container if needed.
- Slack not receiving alerts: recheck webhook URL and channel permissions.

