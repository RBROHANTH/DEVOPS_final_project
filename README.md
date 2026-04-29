# Windows System Monitoring Stack
### Grafana · Prometheus · Windows Exporter

A local system monitoring setup that collects, stores, and visualizes Windows performance metrics in real time using an open-source observability stack.

---

## Overview

This project implements a full metrics pipeline on a local Windows machine:

- **Windows Exporter** collects system-level metrics from the OS and exposes them on port `9182`
- **Prometheus** scrapes those metrics at regular intervals and stores them in a time-series database
- **Grafana** queries Prometheus and renders the metrics into interactive dashboard panels

---

## Architecture

```
Windows OS (CPU · RAM · Disk · Network)
        │
        ▼
Windows Exporter  ──── exposes ────►  http://localhost:9182/metrics
        │
        ▼  (HTTP scrape every 15s)
  Prometheus TSDB  ──── stores ────►  http://localhost:9090
        │
        ▼  (PromQL queries)
      Grafana  ─────── displays ───►  http://localhost:3000
```

---

## Tech Stack

| Tool              | Version       | Purpose                            |
|-------------------|---------------|------------------------------------|
| Windows Exporter  | Latest        | Metric collection agent            |
| Prometheus        | Latest        | Time-series data storage & scraping|
| Grafana           | Latest        | Dashboard & visualization          |

---

## Prerequisites

- Windows 10 / Windows 11
- Administrator privileges (required for Windows Exporter service installation)
- Prometheus binary downloaded and extracted
- Grafana installed (via installer or zip)

---

## Installation & Setup

### Step 1 — Install Windows Exporter

1. Download the latest `.msi` from the [Windows Exporter releases page](https://github.com/prometheus-community/windows_exporter/releases)
2. Run the installer with the required collectors enabled:

```powershell
msiexec /i windows_exporter.msi ENABLED_COLLECTORS="cpu,memory,logical_disk,net,os"
```

3. Verify the service is running:

```powershell
Get-Service windows_exporter
```

4. Confirm metrics are being exposed:

```
http://localhost:9182/metrics
```

---

### Step 2 — Configure Prometheus

1. Download and extract Prometheus from [prometheus.io/download](https://prometheus.io/download/)
2. Edit `prometheus.yml` to add the Windows Exporter scrape job:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'windows_exporter'
    static_configs:
      - targets: ['localhost:9182']
```

3. Start Prometheus:

```powershell
.\prometheus.exe --config.file=prometheus.yml
```

4. Verify the target is up:

```
http://localhost:9090  →  Status → Targets → windows_exporter (UP)
```

---

### Step 3 — Configure Grafana

1. Download and install Grafana from [grafana.com/grafana/download](https://grafana.com/grafana/download/)
2. Start the Grafana service:

```powershell
net start grafana
```

3. Open Grafana in your browser:

```
http://localhost:3000
```

4. Login with default credentials:
   - **Username:** `admin`
   - **Password:** `admin` *(change this after first login)*

5. Add Prometheus as a Data Source:
   - Go to **Connections → Data Sources → Add new data source**
   - Select **Prometheus**
   - Set URL to `http://localhost:9090`
   - Click **Save & Test**

---

### Step 4 — Import the Dashboard

1. Go to **Dashboards → Import**
2. Enter the community dashboard ID: **`14694`** *(Windows Exporter Full)*
3. Select your Prometheus data source
4. Click **Import**

Your dashboard will now display live metrics.

---

## Ports Reference

| Component        | Port   | URL                              |
|------------------|--------|----------------------------------|
| Windows Exporter | `9182` | http://localhost:9182/metrics    |
| Prometheus       | `9090` | http://localhost:9090            |
| Grafana          | `3000` | http://localhost:3000            |

---

## Key Metrics Monitored

| Metric             | PromQL Query Example                                                                 |
|--------------------|--------------------------------------------------------------------------------------|
| CPU Usage (%)      | `100 - (avg by(instance)(rate(windows_cpu_time_total{mode="idle"}[1m])) * 100)`     |
| Memory Usage (%)   | `100 - ((windows_os_physical_memory_free_bytes / windows_cs_physical_memory_bytes) * 100)` |
| Disk Free Space    | `windows_logical_disk_free_bytes`                                                    |
| Network I/O        | `rate(windows_net_bytes_received_total[1m])`                                         |

---

## Project Structure

```
📁 monitoring-stack/
├── prometheus.yml          # Prometheus scrape configuration
├── README.md               # Project documentation
└── dashboards/
    └── windows-dashboard.json   # Exported Grafana dashboard (optional)
```

> **Tip:** To export your Grafana dashboard as JSON, go to the dashboard → **Share → Export → Save to file**, then place it in the `dashboards/` folder.

---

## Troubleshooting

| Issue                            | Fix                                                                 |
|----------------------------------|---------------------------------------------------------------------|
| Metrics not showing on `:9182`   | Check Windows Exporter service is running in Task Manager/Services  |
| Target shows DOWN in Prometheus  | Verify firewall is not blocking port `9182`                         |
| Grafana shows No Data            | Confirm Prometheus data source URL is correct (`http://localhost:9090`) |
| Grafana login fails              | Default credentials are `admin` / `admin`                           |

---

## License

This project uses open-source tools. Refer to the individual licenses of each component:

- [Windows Exporter — MIT License](https://github.com/prometheus-community/windows_exporter/blob/master/LICENSE)
- [Prometheus — Apache 2.0 License](https://github.com/prometheus/prometheus/blob/main/LICENSE)
- [Grafana — AGPL-3.0 License](https://github.com/grafana/grafana/blob/main/LICENSE)

---

## Author

> Project implemented as part of a system monitoring study.  
> Tool stack documented for academic/report purposes.
