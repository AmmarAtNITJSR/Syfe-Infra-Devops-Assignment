# Monitoring Helm Chart

This Helm chart deploys the **kube-prometheus-stack** (Prometheus and Grafana) and configures it to monitor the WordPress application deployed in the `wordpress` namespace.

## Prerequisites

- Kubernetes cluster (v1.20+)
- Helm 3.x installed
- The WordPress application deployed in the `wordpress` namespace.

## Architecture

This chart uses the `kube-prometheus-stack` as a dependency, which includes:

- **Prometheus:** For time-series data collection and storage.
- **Grafana:** For visualization and dashboarding.
- **Alertmanager:** For handling alerts.
- **Exporters:** For collecting metrics from Kubernetes components.

The chart adds a custom scrape configuration to Prometheus to monitor the Nginx (OpenResty) service's `/nginx_status` endpoint.

## Installation

### Step 1: Add the Prometheus Community Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### Step 2: Install the Monitoring Chart

```bash
# Install the chart in a dedicated namespace (e.g., monitoring)
helm install monitoring-release . -n monitoring --create-namespace
```

### Step 3: Verify the Deployment

```bash
# Check the status of the deployment
kubectl get all -n monitoring

# Check the Prometheus and Grafana pods
kubectl get pods -n monitoring -l app.kubernetes.io/name=prometheus
kubectl get pods -n monitoring -l app.kubernetes.io/name=grafana
```

## Accessing Grafana

The Grafana service is exposed as a `LoadBalancer` by default.

1. **Get the External IP:**

```bash
kubectl get svc -n monitoring monitoring-release-grafana
```

2. **Access Grafana:**

Open your browser to `http://<EXTERNAL-IP>`.

- **Username:** `admin`
- **Password:** `prom-grafana-admin` (or the value set in `values.yaml`)

## Monitoring Details

### Pod CPU Utilization

The `kube-prometheus-stack` automatically monitors Pod CPU utilization through the Kubelet/cAdvisor metrics. You can visualize this data in Grafana using the pre-built Kubernetes dashboards.

### Nginx Metrics

The Prometheus configuration includes a custom job to scrape the Nginx service in the `wordpress` namespace.

- **Scraped Endpoint:** `http://nginx-service:80/nginx_status`
- **Available Metrics (from stub_status):**
    - `nginx_connections_active`
    - `nginx_connections_reading`
    - `nginx_connections_writing`
    - `nginx_connections_waiting`

**Note on Total Request Count and 5xx Requests:**

The basic Nginx `stub_status` module does **not** expose metrics for total request count or 5xx errors. To fulfill this requirement, a dedicated Nginx Prometheus Exporter (or a custom Lua module in OpenResty) would be required. The provided solution sets up the infrastructure for scraping and includes a placeholder alert rule for 5xx errors, assuming a proper exporter would be integrated in a production environment.

## Cleanup

To delete the monitoring deployment:

```bash
helm uninstall monitoring-release -n monitoring
```

To delete the namespace and all associated resources:

```bash
kubectl delete namespace monitoring
```
