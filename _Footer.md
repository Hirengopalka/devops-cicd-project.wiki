Excellent — here’s your **fourth Wiki page** for your GitHub project.
Title it exactly as:

## 📈 **Prometheus & Grafana Monitoring Setup**

Paste this entire content into your new Wiki page 👇

---

### 🎯 **Objective**

This section explains how to integrate **Prometheus** and **Grafana** into your DevOps CI/CD project for **real-time monitoring, alerting, and visualization** of application and infrastructure metrics.

---

### 🧰 **Tools Used**

* **Prometheus** – Metrics collection and time-series database
* **Grafana** – Visualization and dashboards
* **Node Exporter** – Exposes system metrics (CPU, memory, disk, network)
* **cAdvisor** – Exposes container-level metrics

---

### 🧱 **1️⃣ Prometheus Setup (Docker-Based)**

**prometheus.yml**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['localhost:8080']
```

---

**Run Prometheus using Docker:**

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

Access Prometheus UI:
👉 `http://<server-ip>:9090`

---

### 🧩 **2️⃣ Node Exporter Setup (Host Metrics)**

Run Node Exporter on the same host:

```bash
docker run -d \
  --name node_exporter \
  -p 9100:9100 \
  prom/node-exporter
```

Metrics will be available at:
👉 `http://<server-ip>:9100/metrics`

---

### 🧩 **3️⃣ cAdvisor Setup (Container Metrics)**

Run cAdvisor:

```bash
docker run -d \
  --name=cadvisor \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:rw \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=8080:8080 \
  --detach \
  gcr.io/cadvisor/cadvisor:latest
```

View container metrics at:
👉 `http://<server-ip>:8080/metrics`

---

### 📊 **4️⃣ Grafana Setup**

Run Grafana container:

```bash
docker run -d \
  --name=grafana \
  -p 3000:3000 \
  grafana/grafana
```

Login:

* Username: `admin`
* Password: `admin`
* URL: `http://<server-ip>:3000`

---

### 🔗 **5️⃣ Connect Prometheus to Grafana**

1. In Grafana, go to **Configuration → Data Sources → Add data source**
2. Choose **Prometheus**
3. URL: `http://prometheus:9090` (if using Docker network)
   or `http://<host-ip>:9090` (if separate containers)
4. Click **Save & Test**

---

### 📈 **6️⃣ Import Dashboards**

Grafana has many ready dashboards:

* **Node Exporter Dashboard ID:** `1860`
* **Docker / cAdvisor Dashboard ID:** `893`

Steps:

1. Go to **+ → Import**
2. Enter dashboard ID (e.g., 1860)
3. Choose Prometheus as data source
4. Click **Import**

Now you’ll see CPU, memory, disk, and container metrics in real time.

---

### 🚨 **7️⃣ Alert Integration with Jenkins**

You can set up alerts if a container or host goes down.

**Prometheus Alertmanager Example:**

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: 'jenkins_alert'

receivers:
  - name: 'jenkins_alert'
    webhook_configs:
      - url: 'http://jenkins:8080/generic-webhook-trigger/invoke'
```

> This triggers Jenkins when an alert fires (e.g., to restart a failed container).

---

### 🧠 **8️⃣ Verify Monitoring Setup**

1. Check Prometheus targets:
   `http://<server-ip>:9090/targets`
2. Open Grafana dashboard:
   `http://<server-ip>:3000`
3. Validate Node Exporter and cAdvisor metrics are visible.
4. Trigger a load test or stop a container → verify alerting behavior.



