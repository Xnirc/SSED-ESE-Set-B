# Online Food Ordering System — SSED ESE Set B (Q1 & Q2)

**Student:** Aman Yadav  
**University Roll No:** `202401100400029`  
**Docker Hub:** [`xnirc`](https://hub.docker.com/u/xnirc)  
**Fork Repository:** `https://github.com/Xnirc/SSED-ESE-Set-B`  
**Upstream Repository:** `https://github.com/atindeRR/SSED-ESE-Set-B`

---

## 1. Project Overview

This repository completes **Q1 (Containerization & Kubernetes Deployment — 50 Marks)** and **Q2 (Performance Monitoring, Dashboarding & Alerting — 50 Marks)** for the **Online Food Ordering System ("Campus Eats")** practical examination.

Users can browse the demo menu (`Margherita Pizza`, `Veg Burger`, `Pasta Alfredo`), submit demo orders, and monitor real-time HTTP request rates, P95 latency, 5xx errors, and Kubernetes Pod readiness via **Prometheus** and **Grafana**.

---

## 2. Architecture

```text
Browser / Client
       │
       │  http://localhost:8088 (port-forward) or NodePort :30088
       ▼
┌──────────────────────────────────────────────────────────┐
│  Namespace: food-ordering                                │
│                                                          │
│  ┌────────────────────┐      /api/* & /actuator/*        │
│  │  frontend (Nginx)  │─────────────────────────────────┐│
│  │  Angular 18 SPA    │                                 ││
│  └────────────────────┘                                 ▼│
│                                              ┌────────────────────┐
│                                              │ backend (ClusterIP)│
│                                              │ Spring Boot 3.3.5  │
│                                              │ /api/menu, /orders │
│                                              │ /health            │
│                                              │ /actuator/prometheus
│                                              └─────────┬──────────┘
│                                                        │ JDBC :3306
│                                                        ▼
│                                              ┌────────────────────┐
│                                              │  mysql (ClusterIP) │
│                                              │  MySQL 8.0 + PVC   │
│                                              └────────────────────┘
└──────────────────────────────────────────────────────────┘
       ▲                                                 ▲
       │ ServiceMonitor (/actuator/prometheus, 15s)      │ kube-state-metrics
       │                                                 │
┌──────┴─────────────────────────────────────────────────┴─┐
│  Namespace: monitoring (kube-prometheus-stack)           │
│                                                          │
│  Prometheus ──► Grafana Dashboard & Alerting             │
│                 "Food Ordering Application Performance"  │
│                 Alert: "Food Ordering High API Latency"  │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Technology Stack

- **Frontend:** Angular 18 (`@angular/core` 18.2.0), Nginx 1.27 Alpine
- **Backend:** Java 17, Spring Boot 3.3.5, Spring Web, Spring Data JDBC, Spring Boot Actuator, Micrometer Prometheus Registry
- **Database:** MySQL 8.0 with `PersistentVolumeClaim` (`rancher.io/local-path` StorageClass)
- **Containerization:** Docker multi-stage builds (`node:20-alpine` -> `nginx:1.27-alpine`, `maven:3.9-eclipse-temurin-17-alpine` -> `eclipse-temurin:17-jre-alpine`)
- **Orchestration:** Kubernetes (`kind` cluster `ssed-lab`, Kubernetes v1.31.4)
- **Monitoring & Alerting:** Prometheus (`kube-prometheus-stack`), `kube-state-metrics`, Grafana

---

## 4. Prerequisites

- Docker Desktop / Docker Engine (`29.8.2` verified)
- `kubectl` and a Kubernetes cluster (`kind` v1.31.4 `ssed-lab` verified; Minikube also supported)
- `kube-prometheus-stack` (Prometheus, Grafana, `kube-state-metrics`) in `monitoring` namespace, or standalone Prometheus/Grafana using `prometheus/` configs
- Git & Docker Hub account (`xnirc`)

---

## 5. Repository Structure

```text
SSED-ESE-Set-B/
├── .env.example
├── docker-compose.yml
├── README.md
├── backend/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── java/edu/lab/food/
│       │   ├── FoodApiApplication.java
│       │   └── MenuController.java
│       └── resources/
│           └── application.properties
├── frontend/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── angular.json
│   ├── nginx.conf
│   ├── package.json
│   ├── tsconfig.app.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.html
│       ├── main.ts
│       └── styles.css
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── mysql-secret.yaml
│   ├── mysql-pvc.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── ingress.yaml
│   └── kustomization.yaml
├── prometheus/
│   ├── prometheus.yml
│   ├── servicemonitor.yaml
│   └── grafana/
│       ├── dashboard-configmap.yaml
│       ├── dashboards/
│       │   └── food-ordering-dashboard.json
│       └── provisioning/
│           ├── alerting/
│           │   └── food-ordering-alerts.yaml
│           ├── dashboards/
│           │   └── dashboards.yaml
│           └── datasources/
│               └── prometheus.yaml
└── evidence/
    ├── 01-frontend-ui.png
    ├── 02-prometheus-target-up.png
    ├── 03-prometheus-queries.png
    ├── 04-grafana-dashboard.png
    ├── 05-grafana-alert-rule.png
    ├── alerting-verification.txt
    ├── api-verification.txt
    ├── k8s-verification.txt
    └── prometheus-verification.txt
```

---

## 6. Docker Build Commands

```bash
# Build backend image (multi-stage Maven + Temurin 17 JRE)
docker build -t xnirc/food-ordering-backend:v1 -t xnirc/food-ordering-backend:latest ./backend

# Build frontend image (multi-stage Node 20 Angular build + Nginx 1.27)
docker build -t xnirc/food-ordering-frontend:v1 -t xnirc/food-ordering-frontend:latest ./frontend
```

---

## 7. Docker Push Commands

Published Docker Hub images:
- Backend: `docker.io/xnirc/food-ordering-backend:v1` (`latest`)
- Frontend: `docker.io/xnirc/food-ordering-frontend:v1` (`latest`)

```bash
docker login
docker push xnirc/food-ordering-backend:v1
docker push xnirc/food-ordering-backend:latest
docker push xnirc/food-ordering-frontend:v1
docker push xnirc/food-ordering-frontend:latest
```

---

## 8. Kubernetes Deployment Commands

If using a local `kind` cluster (`ssed-lab`), preload the built images into the node first (optional if pulling directly from Docker Hub):

```bash
kind load docker-image xnirc/food-ordering-backend:v1 --name ssed-lab
kind load docker-image xnirc/food-ordering-frontend:v1 --name ssed-lab
```

Deploy the application stack in namespace `food-ordering`:

```bash
kubectl apply -k k8s/
```

Or apply individually in order:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/mysql-secret.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/mysql-pvc.yaml
kubectl apply -f k8s/mysql-deployment.yaml
kubectl apply -f k8s/mysql-service.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml
kubectl apply -f k8s/ingress.yaml
```

Deploy Prometheus `ServiceMonitor` and Grafana Dashboard ConfigMap:

```bash
kubectl apply -f prometheus/servicemonitor.yaml
kubectl apply -f prometheus/grafana/dashboard-configmap.yaml
```

Verify rollout:

```bash
kubectl get namespaces
kubectl get pods -n food-ordering -o wide
kubectl get deployments -n food-ordering
kubectl get services -n food-ordering
kubectl get pvc -n food-ordering
kubectl describe pods -n food-ordering
```

---

## 9. Application Access URL

- **Kubernetes Service (`NodePort`):** `frontend` exposes port `80:30088/TCP` (`k8s/frontend-service.yaml`).
- **Local `port-forward` Access URL (used on `kind`):**
  ```bash
  kubectl port-forward -n food-ordering svc/frontend 8088:80
  ```
  Open in browser: **`http://localhost:8088`**
- **Ingress:** `k8s/ingress.yaml` defines `food-ordering-ingress` (`ingressClassName: nginx`) routing `/api` -> `backend:8080` and `/` -> `frontend:80` for clusters with an NGINX Ingress Controller installed.

---

## 10. API Testing Commands

With `kubectl port-forward -n food-ordering svc/frontend 8088:80` running:

```bash
# 1. Menu retrieval (through frontend Nginx -> backend:8080)
curl -s http://127.0.0.1:8088/api/menu

# 2. Submit demo order
curl -s -X POST http://127.0.0.1:8088/api/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'

# 3. Prometheus metrics endpoint (through frontend Nginx /actuator proxy)
curl -s http://127.0.0.1:8088/actuator/prometheus | head -n 30

# 4. Backend health and DB connectivity (inside cluster)
kubectl exec -n food-ordering deploy/frontend -- wget -qO- http://backend:8080/health
kubectl exec -n food-ordering deploy/frontend -- wget -qO- http://backend:8080/actuator/health
```

Verified responses (saved in [evidence/api-verification.txt](evidence/api-verification.txt)):
- `GET /health` -> `{"status":"ok"}`
- `GET /actuator/health` -> `{"status":"UP","components":{"db":{"status":"UP","details":{"database":"MySQL","validationQuery":"isValid()"}},...}}`
- `GET /api/menu` -> `[{"name":"Margherita Pizza","id":1,"price":249},{"name":"Veg Burger","id":2,"price":129},{"name":"Pasta Alfredo","id":3,"price":199}]`
- `POST /api/orders` -> `{"message":"Demo order received","items":[{"id":1,"name":"Margherita Pizza","price":249}],"orderId":"FOOD-1797584289750"}`

---

## 11. Prometheus Access URL

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9091:9090
```

- **Prometheus UI:** `http://localhost:9091`
- **Targets Page:** `http://localhost:9091/targets` -> `serviceMonitor/food-ordering/food-ordering-backend/0` (`http://10.244.0.20:8080/actuator/prometheus`) is **`UP`**.
- **Standalone Scrape Config:** [prometheus/prometheus.yml](prometheus/prometheus.yml) targets `backend.food-ordering.svc.cluster.local:8080` at `/actuator/prometheus` with a `15s` scrape interval.

---

## 12. Grafana Access URL

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3033:80
```

- **Grafana UI:** `http://localhost:3033`
- **Username:** `admin`
- **Retrieve Password from Kubernetes Secret:**
  ```bash
  kubectl get secret -n monitoring monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d
  ```
  (On Windows PowerShell: `[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl get secret -n monitoring monitoring-grafana -o jsonpath='{.data.admin-password}')))`)

---

## 13. PromQL Queries and Explanations

All queries were executed against live scraped metrics from `food-ordering` (outputs recorded in [evidence/prometheus-verification.txt](evidence/prometheus-verification.txt)):

1. **HTTP Request Rate**
   ```promql
   sum(rate(http_server_requests_seconds_count{namespace="food-ordering"}[5m]))
   ```
   - **Meaning:** Calculates the per-second rate of all HTTP requests handled by the Spring Boot backend across the last 5 minutes, summed across all URIs, methods, and status codes.
   - **Observed Output:** `0.1765 req/s` during baseline verification and `0.5088 req/s` during load testing.

2. **95th Percentile HTTP Response Latency**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket{namespace="food-ordering"}[5m])
     )
   )
   ```
   - **Meaning:** Aggregates Micrometer histogram buckets (`le` upper bounds) over a 5-minute rate window and estimates the 95th percentile response time in seconds (95% of requests completed faster than this value). Enabled via `management.metrics.distribution.percentiles-histogram.http.server.requests=true`.
   - **Observed Output:** `0.0758s` (~75.8 ms) during normal traffic; `1.7559s` during controlled slow-traffic testing.

3. **HTTP 5xx Error Rate**
   ```promql
   sum(rate(http_server_requests_seconds_count{namespace="food-ordering",status=~"5.."}[5m]))
   ```
   - **Meaning:** Measures the per-second rate of HTTP server-side `5xx` error responses over a 5-minute window.
   - **Observed Output:** Empty vector (`0 req/s` when plotted with `or vector(0)` in Grafana) because all requests succeeded without 5xx errors.

4. **Backend Pod Availability / Readiness (`kube-state-metrics`)**
   ```promql
   sum(kube_pod_status_ready{namespace="food-ordering",pod=~"backend-.*",condition="true"})
   ```
   - **Meaning:** Reports the count of `backend` Pods in the `food-ordering` namespace currently reporting `Ready=True`.
   - **Observed Output:** `1`.

---

## 14. Dashboard Details

- **Dashboard Title:** `Food Ordering Application Performance` (`uid: food-ordering-perf`)
- **Exported JSON:** [prometheus/grafana/dashboards/food-ordering-dashboard.json](prometheus/grafana/dashboards/food-ordering-dashboard.json)
- **Kubernetes Provisioning ConfigMap:** [prometheus/grafana/dashboard-configmap.yaml](prometheus/grafana/dashboard-configmap.yaml) (labeled `grafana_dashboard: "1"` for automatic Grafana sidecar loading)
- **File-based Provisioning:** [prometheus/grafana/provisioning/datasources/prometheus.yaml](prometheus/grafana/provisioning/datasources/prometheus.yaml) and [prometheus/grafana/provisioning/dashboards/dashboards.yaml](prometheus/grafana/provisioning/dashboards/dashboards.yaml)

| Panel | Visualization | Unit | PromQL |
|---|---|---|---|
| HTTP Request Rate | Time series | `reqps` | `sum(rate(http_server_requests_seconds_count{namespace="food-ordering"}[5m]))` |
| HTTP Response Latency (P95) | Time series (1s red threshold) | `s` | `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{namespace="food-ordering"}[5m])))` |
| HTTP 5xx Error Rate | Time series | `reqps` | `sum(rate(http_server_requests_seconds_count{namespace="food-ordering",status=~"5.."}[5m])) or vector(0)` |
| Backend Pod Availability / Readiness | Stat (area sparkline) | `short` | `sum(kube_pod_status_ready{namespace="food-ordering",pod=~"backend-.*",condition="true"})` |

---

## 15. Alert Configuration

- **Rule Name:** `Food Ordering High API Latency` (`uid: fg7mpgyd4a51cb`)
- **Folder / Group:** `Food Ordering Monitoring` / `food-ordering-alerts`
- **Provisioning File:** [prometheus/grafana/provisioning/alerting/food-ordering-alerts.yaml](prometheus/grafana/provisioning/alerting/food-ordering-alerts.yaml)
- **Query (with Minimum Traffic Guard):**
  ```promql
  histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{namespace="food-ordering"}[2m])))
  and
  (sum(rate(http_server_requests_seconds_count{namespace="food-ordering"}[2m])) > 0.05)
  ```
- **Threshold Condition:** `> 1` second
- **Evaluation Interval:** `10s`
- **Pending Period (`for`):** `2m` (2 consecutive minutes)
- **No Data State:** `OK` (prevents false alerts when there is no traffic or request rate is `<= 0.05 req/s`)
- **Labels:** `app=food-ordering-backend`, `namespace=food-ordering`, `severity=warning`
- **Controlled Latency Demonstration:**
  `GET /api/menu` supports an optional `delayMs` query parameter (default `0`, capped at `5000ms`) so normal API behavior is unchanged while controlled latency tests can simulate slow responses:
  ```bash
  # Sustained ~0.5 req/s with 1.6s response delay for ~165 seconds
  for i in $(seq 1 80); do curl -s "http://127.0.0.1:8088/api/menu?delayMs=1600" >/dev/null; sleep 0.5; done
  ```
  - At `08:49:40Z`, P95 rose to `1.73s` -> rule entered **`Pending`**.
  - After 2 consecutive minutes (`08:51:40Z`), rule transitioned to **`Firing` (`Alerting`)** (captured in [evidence/alerting-verification.txt](evidence/alerting-verification.txt)).
  - After stopping slow traffic, P95 dropped back to `~0.021s` and the rule recovered to **`Normal`** ([evidence/05-grafana-alert-rule.png](evidence/05-grafana-alert-rule.png)).

---

## 16. Troubleshooting

1. **MySQL 8 `Public Key Retrieval is not allowed`:** Ensure `SPRING_DATASOURCE_URL` includes `?useSSL=false&allowPublicKeyRetrieval=true` (configured in `k8s/configmap.yaml`).
2. **Backend starts before MySQL is ready:** `k8s/backend-deployment.yaml` includes a `wait-for-mysql` `initContainer` polling `mysql.food-ordering.svc.cluster.local:3306` before launching Spring Boot.
3. **Missing `http_server_requests_seconds_bucket` metrics:** Spring Boot does not emit histogram buckets by default; `management.metrics.distribution.percentiles-histogram.http.server.requests=true` in `backend/src/main/resources/application.properties` enables them.
4. **Angular 18 build output path:** `@angular-devkit/build-angular:application` outputs static assets to `dist/food-ui/browser`, which `frontend/Dockerfile` copies to `/usr/share/nginx/html`.
5. **No Ingress Controller on `kind`:** `k8s/ingress.yaml` is provided for clusters with NGINX Ingress; use `NodePort 30088` or `kubectl port-forward -n food-ordering svc/frontend 8088:80` on clusters without an IngressClass.

---

## 17. Complete Verification Checklist

### Q1 — Containerization & Kubernetes (50 Marks)
- [x] Multi-stage Dockerfiles for Angular (`frontend/Dockerfile`) and Spring Boot (`backend/Dockerfile`)
- [x] Built and pushed `xnirc/food-ordering-frontend:v1` and `xnirc/food-ordering-backend:v1` to Docker Hub
- [x] Namespace `food-ordering` created
- [x] ConfigMap (`food-ordering-config`) and Secret (`mysql-secret`) created without real production credentials
- [x] MySQL `PersistentVolumeClaim` (`mysql-pvc`, `2Gi`, `Bound`) and MySQL Deployment + ClusterIP Service
- [x] Backend Deployment (`initContainer` DB wait, CPU/memory requests & limits, `/health` liveness & readiness probes, MySQL Service DNS) + ClusterIP Service
- [x] Frontend Deployment (CPU/memory requests & limits) + NodePort (`30088`) + Ingress manifest (`k8s/ingress.yaml`) + `kustomization.yaml`
- [x] Verified all Pods `1/1 Running`, MySQL connectivity (`/actuator/health` `db: UP`), `GET /api/menu`, `POST /api/orders`, and Angular UI order flow

### Q2 — Prometheus & Grafana Monitoring (50 Marks)
- [x] Verified `/actuator/prometheus` exposes `http_server_requests_seconds_bucket` and `http_server_requests_seconds_count`
- [x] Updated `prometheus/prometheus.yml` and applied `prometheus/servicemonitor.yaml`
- [x] Verified Prometheus target `serviceMonitor/food-ordering/food-ordering-backend/0` is **`UP`**
- [x] Executed and documented all PromQL queries (HTTP Request Rate, P95 Latency, 5xx Error Rate, Backend Pod Readiness)
- [x] Provisioned and exported Grafana dashboard `Food Ordering Application Performance` (`prometheus/grafana/dashboards/food-ordering-dashboard.json`)
- [x] Configured Grafana alert rule `Food Ordering High API Latency` (`P95 > 1s`, `for: 2m`, `10s` interval, minimum traffic `> 0.05 req/s`) and verified `Normal` -> `Pending` -> `Firing` -> `Normal`

### Evidence Files
- [evidence/01-frontend-ui.png](evidence/01-frontend-ui.png) — Angular UI with menu & live order confirmation (`FOOD-1797583959019`)
- [evidence/02-prometheus-target-up.png](evidence/02-prometheus-target-up.png) — Prometheus target `UP`
- [evidence/03-prometheus-queries.png](evidence/03-prometheus-queries.png) — Prometheus Graph showing P95 Latency and HTTP Request Rate
- [evidence/04-grafana-dashboard.png](evidence/04-grafana-dashboard.png) — Grafana dashboard with all 4 panels populated
- [evidence/05-grafana-alert-rule.png](evidence/05-grafana-alert-rule.png) — Grafana alert rule configuration & instance state
- [evidence/k8s-verification.txt](evidence/k8s-verification.txt) — Kubernetes namespace, pods, deployments, services, PVC, and `kubectl describe` output
- [evidence/api-verification.txt](evidence/api-verification.txt) — `/health`, `/actuator/health`, `/api/menu`, `/api/orders`, and `/actuator/prometheus` outputs
- [evidence/prometheus-verification.txt](evidence/prometheus-verification.txt) — Prometheus target JSON & PromQL query results
- [evidence/alerting-verification.txt](evidence/alerting-verification.txt) — Grafana alert rule JSON showing `firing` (`Alerting`) state during controlled latency test
