# Monitoring Stack with Docker Compose

A containerized monitoring stack built with Docker Compose using Prometheus, Grafana, Node Exporter, and Nginx.

This project demonstrates metrics collection, monitoring, visualization, Docker networking, volumes, service communication, and observability fundamentals.

---

# Architecture

```mermaid
flowchart TD
    NE[Node Exporter]
    P[Prometheus]
    G[Grafana]
    U[User]

    NE --> P
    P --> G
    U --> G
```

---

# Monitoring Flow

```mermaid
sequenceDiagram
    participant NE as Node Exporter
    participant P as Prometheus
    participant G as Grafana
    participant U as User

    P->>NE: Scrape Metrics Every 15 Seconds
    NE-->>P: CPU / Memory / Disk Metrics

    G->>P: Query Metrics
    P-->>G: Time Series Data

    U->>G: Open Dashboard
    G-->>U: Visualization
```

---

# Services

| Service | Purpose | Port |
|----------|----------|----------|
| Nginx | Demo Web Server | 8081 |
| Node Exporter | Exposes System Metrics | 9100 |
| Prometheus | Collects and Stores Metrics | 9090 |
| Grafana | Visualizes Metrics | 3000 |

---

# Features

- Docker Compose
- Custom Docker Network
- Docker Volumes
- Prometheus Monitoring
- Grafana Dashboards
- Node Exporter Metrics
- Service Discovery
- Infrastructure Observability
- Metrics Visualization

---

# Project Structure

```text
Monitoring-Stack-with-Docker-Compose/
│
├── docker-compose.yml
├── README.md
│
├── prometheus/
│   └── prometheus.yml
│
└── screenshots/
    └── project-overview.png
```

---

# Project Overview

The image below demonstrates:

- Grafana Dashboard
- Prometheus Query Results
- Running Docker Containers
- Prometheus Targets Status

![Project Overview](screenshots/project-overview.png)

---

# How to Run

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Monitoring-Stack-with-Docker-Compose.git
cd Monitoring-Stack-with-Docker-Compose
```

Start the stack:

```bash
docker compose up -d
```

Access the services:

```text
Grafana:    http://localhost:3000
Prometheus: http://localhost:9090
Nginx:      http://localhost:8081
```

Default Grafana credentials:

```text
Username: admin
Password: admin
```

---

# Example Prometheus Queries

Check target availability:

```promql
up
```

Available memory:

```promql
node_memory_MemAvailable_bytes
```

CPU usage rate:

```promql
rate(node_cpu_seconds_total[5m])
```

---

# Technologies Used

- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Nginx

---

# What I Learned

This project helped me gain hands-on experience with:

- Infrastructure Monitoring
- Metrics Collection
- Time-Series Data
- Prometheus Configuration
- Grafana Dashboards
- Docker Networking
- Docker Volumes
- Service Discovery
- Observability Fundamentals