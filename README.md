# AIOps Real-World Labs (Kubernetes / Killer Coda)

You are right — this lab should be run in **Kubernetes (Killer Coda)**.  
This repo contains the Python AIOps scripts and now includes Kubernetes manifests under:

- `DAY-01/aiops-lab/k8s`

---

## What this lab does

1. Deploys **Prometheus**, **Grafana**, and **Node Exporter** in Kubernetes.
2. Pulls CPU metrics from Prometheus using `fetch_metrics.py`.
3. Trains anomaly model using `train_model.py`.
4. Runs real-time anomaly detection using `detect_anomalies.py`.
5. Sends anomaly alerts to Slack webhook.

---

## Step-by-step (Killer Coda Kubernetes)

## 1) Go to lab directory
**Purpose:** use correct paths.
```bash
cd /workspace/aiops-realworld-labs/DAY-01/aiops-lab
```

## 2) Validate Kubernetes access
**Purpose:** ensure your killer coda cluster is active.
```bash
kubectl cluster-info
kubectl get nodes -o wide
```

## 3) Deploy monitoring stack to Kubernetes
**Purpose:** start Prometheus, Grafana, Node Exporter.
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap-prometheus.yaml
kubectl apply -f k8s/node-exporter.yaml
kubectl apply -f k8s/prometheus.yaml
kubectl apply -f k8s/grafana.yaml
```

## 4) Verify workloads
**Purpose:** confirm all pods are healthy before running AIOps scripts.
```bash
kubectl get pods -n aiops-lab -o wide
kubectl get svc -n aiops-lab
```

## 5) Access Prometheus and Grafana locally
**Purpose:** UI access for query and dashboard validation.

Open separate terminals:
```bash
kubectl port-forward -n aiops-lab svc/prometheus 9090:9090
kubectl port-forward -n aiops-lab svc/grafana 3000:3000
```

Then open:
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/admin)

## 6) Configure Python scripts
**Purpose:** point scripts to local forwarded Prometheus and add Slack webhook.

Edit `scripts/config.ini`:
```ini
[monitoring]
prometheus_url = http://localhost:9090
query = 100 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100
slack_webhook = YOUR_SLACK_WEBHOOK_URL
```

## 7) Install Python dependencies
**Purpose:** required libs for data collection, ML, alerts.
```bash
python3 -m pip install --upgrade pip
python3 -m pip install -r scripts/requirements.txt
```

## 8) Run AIOps pipeline
**Purpose:** collect historical data, train model, run online detection.
```bash
cd scripts
python3 fetch_metrics.py
python3 train_model.py
python3 detect_anomalies.py
```

## 9) Configure Slack webhook (mandatory for alerts)
**Purpose:** receive anomaly notifications.

1. Go to https://api.slack.com/apps
2. Create app → Incoming Webhooks → Enable.
3. Add webhook to channel.
4. Copy webhook URL into `scripts/config.ini`.

Test:
```bash
python3 - <<'PY'
import requests
url = "PASTE_WEBHOOK_URL_HERE"
print(requests.post(url, json={"text":"AIOps webhook test"}, timeout=10).status_code)
PY
```

## 10) Generate load and validate anomaly
**Purpose:** test full end-to-end detection + Slack alert.
```bash
sudo apt-get update && sudo apt-get install -y stress-ng
stress-ng --cpu 2 --timeout 120s
```

---

## Best-practice changes and recommendations

- Added Kubernetes manifests for monitoring stack (`k8s/*.yaml`) to support Killer Coda workflows.
- Pinned container image versions in manifests instead of using `latest`.
- Use Kubernetes Secret for Slack webhook (production): do not keep webhook in plain text config.
- Run detection as Kubernetes CronJob/Deployment for continuous operation.
- Add persistent volumes for Prometheus and Grafana for production durability.

---

## Cleanup
```bash
kubectl delete namespace aiops-lab
```
