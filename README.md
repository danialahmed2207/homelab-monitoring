# 🐳 Homelab Monitoring Stack

<div align="center">

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)]()
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)]()
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)]()
[![Loki](https://img.shields.io/badge/Loki-Logs-yellow)]()

</div>

## 📸 Dashboard Preview

> Dashboard zeigt: CPU Usage, Memory Usage, Disk Usage, Network Traffic, Container Memory

---

## 🏗️ Stack Architektur

```
┌─────────────────────────────────────────────────────────┐
│                  Monitoring Stack                        │
│                                                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │  Prometheus │◄───│ Node Exporter│    │  cAdvisor   │ │
│  │  (Metrics)  │    │ (Host Stats) │    │(Container)  │ │
│  └──────┬──────┘    └─────────────┘    └─────────────┘ │
│         │                                                │
│         ▼                                                │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Grafana   │◄───│    Loki     │◄───│  Promtail   │ │
│  │(Visualize)  │    │  (Log Agg.) │    │(Log Collect)│ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
│         ▲                                                │
│         │                                                │
│  ┌─────────────┐                                         │
│  │ Alertmanager│                                         │
│  │ (Alerts)    │                                         │
│  └─────────────┘                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 📦 Enthaltene Services

| Service | Port | Beschreibung |
|---------|------|-------------|
| **Prometheus** | 9090 | Metriken-Sammlung & Storage |
| **Grafana** | 3000 | Visualisierung & Dashboards |
| **Node Exporter** | 9100 | Host-Metriken (CPU, RAM, Disk) |
| **cAdvisor** | 8080 | Container-Metriken |
| **Alertmanager** | 9093 | Alert-Routing & Benachrichtigungen |
| **Loki** | 3100 | Log-Aggregation |
| **Promtail** | 9080 | Log-Collector |

---

## 🚀 Quick Start

### 1. Voraussetzungen

```bash
# Docker & Docker Compose installieren
docker --version
docker compose --version
```

### 2. Stack starten

```bash
# Repository klonen
git clone https://github.com/danialahmed2207/homelab-monitoring.git
cd homelab-monitoring

# Monitoring Stack starten
docker compose up -d

# Status prüfen
docker compose ps
```

### 3. Dashboards öffnen

| Service | URL | Login |
|---------|-----|-------|
| **Grafana** | http://localhost:3000 | admin / admin123 |
| **Prometheus** | http://localhost:9090 | - |
| **Alertmanager** | http://localhost:9093 | - |

### 4. Alerts konfigurieren (optional)

Editiere `alertmanager/alertmanager.yml` und füge deine E-Mail oder Slack-Webhook hinzu.

---

## 📊 Pre-configured Alerts

| Alert | Trigger | Schwere |
|-------|---------|---------|
| **HighCPUUsage** | CPU > 80% für 5 Min. | ⚠️ Warning |
| **HighMemoryUsage** | RAM > 85% für 5 Min. | ⚠️ Warning |
| **HighDiskUsage** | Disk < 15% frei für 5 Min. | 🔴 Critical |
| **ContainerDown** | Container nicht erreichbar | 🔴 Critical |

---

## 📁 Projektstruktur

```
.
├── docker-compose.yml          # Stack Definition
├── prometheus/
│   ├── prometheus.yml          # Scraping Konfiguration
│   └── alerts.yml              # Alert Rules
├── alertmanager/
│   └── alertmanager.yml        # Notification Routing
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/        # Data Source Config
│   │   └── dashboards/         # Dashboard Provider
│   └── dashboards/
│       └── homelab-dashboard.json
├── loki/
│   └── loki-config.yml         # Log Aggregation Config
├── promtail/
│   └── promtail-config.yml     # Log Collector Config
└── README.md
```

---

## 🎯 Was ich gelernt habe

- Prometheus Metrics & PromQL Queries
- Grafana Dashboard Erstellung
- Docker Compose für Multi-Service Stacks
- Log Aggregation mit Loki & Promtail
- Alert Routing mit Alertmanager
- Container Monitoring mit cAdvisor
- System Monitoring Best Practices

---

<div align="center">

Made with 🐳 by **Danial Ahmed** | Cloud Engineer & DevOps

</div>
