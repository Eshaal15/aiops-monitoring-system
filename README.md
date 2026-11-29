# Intelligent AIOps Monitoring System

An AIOps learning project that combines machine learning, observability, containerization and Kubernetes to detect infrastructure anomalies, estimate incident risk and recommend remediation actions.

> **Note:** This project uses simulated infrastructure metrics and runs remediation in dry-run mode only. See [Limitations](#limitations).

## Overview

The system processes infrastructure metrics through an end-to-end AIOps pipeline:

```
Infrastructure Metrics (simulated)
        ↓
Isolation Forest Anomaly Detection
        ↓
LSTM Time-Series Prediction
        ↓
Incident Risk Scoring
        ↓
LOW / MEDIUM / HIGH Risk
        ↓
Remediation Decision
        ↓
DRY_RUN Action
```

The project shows how machine learning can be combined with monitoring and cloud-native tools for IT operations.

## Key Features

- Infrastructure metric generation and processing
- Isolation Forest anomaly detection
- LSTM-based infrastructure time-series prediction
- Heuristic incident-risk scoring
- LOW / MEDIUM / HIGH risk classification
- Prometheus metrics exporter
- Grafana monitoring dashboards
- ELK Stack integration
- Docker and Docker Compose
- Kubernetes deployment
- Remediation decision layer
- DRY_RUN remediation mode for safe testing

## Quick Start

```bash
git clone https://github.com/Eshaal15/aiops-monitoring-system.git
cd aiops-monitoring-system
cp .env.example .env
docker compose up -d
docker compose ps
```

## Screenshots

### Architecture

<img width="4000" height="1938" alt="image" src="https://github.com/user-attachments/assets/f92af170-a98e-4689-971e-87f111676e89" />

### Grafana dashboard (CPU, memory, anomalies, remediation actions)

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/318ff252-8f67-4961-971b-002672cc7568" />

### Kubernetes deployment (pod, deployment and service running)

<img width="1372" height="200" alt="image" src="https://github.com/user-attachments/assets/d284ec20-0af8-4465-853c-0f934f6831ff" />

### Kibana log search (pipeline logs in Elasticsearch)

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/6db38874-de2f-4e2f-ad66-96c7df5293a5" />

## Machine Learning

### Isolation Forest

The anomaly detection component analyzes these infrastructure features:

- CPU usage
- Memory usage
- Disk usage
- Network traffic
- Request rate

A representative pipeline run generated 1,000 metric records and detected 30 anomalies.

### LSTM

The LSTM model is used for infrastructure time-series prediction and contributes prediction risk to the incident-risk engine.

Model architecture:

```
LSTM(64)
    ↓
Dropout
    ↓
LSTM(32)
    ↓
Dropout
    ↓
Dense(32)
    ↓
Dense(5)
```

### Incident Risk

Incident risk combines:

- Anomaly signal: 60%
- LSTM prediction risk: 40%

Risk thresholds:

| Risk Level | Score |
|------------|-------|
| HIGH | >= 0.75 |
| MEDIUM | >= 0.40 |
| LOW | < 0.40 |

The risk engine uses these thresholds to classify observations and choose a remediation response.

## Remediation

The remediation layer converts risk decisions into recommended actions.

Current actions:

- `no_action`
- `restart_application`

Remediation runs in **DRY_RUN mode**. The system generates and records remediation decisions without restarting any real infrastructure.

A representative pipeline run generated:

- 950 `no_action` decisions
- 30 `restart_application` decisions

## Observability

### Prometheus

The application exposes these monitoring metrics:

- `aiops_cpu_usage_percent`
- `aiops_memory_usage_percent`
- `aiops_anomalies_detected_total`
- `aiops_remediation_actions_total`

### Grafana

Grafana visualizes the metrics collected by Prometheus.

### ELK Stack

Application logs are processed through:

```
AIOps Application
       ↓
   Logstash
       ↓
 Elasticsearch
       ↓
    Kibana
```

Kibana can be used to explore AIOps log data and visualize log activity by service and timestamp.

## Containerization

The project includes Docker and Docker Compose configurations for the AIOps application and the monitoring stack.

Services:

- AIOps application
- Prometheus
- Grafana
- Elasticsearch
- Logstash
- Kibana

Start the complete monitoring stack:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

## Kubernetes

The AIOps application is packaged as a Kubernetes Deployment with an associated Service.

The Kubernetes configuration is in:

```
k8s/
└── aiops-app.yaml
```

## Project Structure

```
aiops-monitoring-system/
├── k8s/
├── models/
├── monitoring/
├── src/
│   ├── data/
│   ├── anomaly_detection/
│   ├── prediction/
│   ├── monitoring/
│   └── remediation/
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── start.py
└── README.md
```

## Technologies

Python, Pandas, NumPy, Scikit-learn, TensorFlow / Keras, ONNX Runtime, Prometheus, Grafana, Elasticsearch, Logstash, Kibana, Docker, Docker Compose, Kubernetes, Git and GitHub.

## Limitations

- Uses simulated infrastructure metrics, not data from real production systems.
- Incident risk uses a heuristic weighting (60% anomaly signal, 40% LSTM prediction) and has not been tuned or validated.
- Remediation runs in DRY_RUN mode only: it records decisions and does not restart anything.
- Built as a learning project with AI-assisted guidance. It is not production-ready.

## Concepts Practiced

Machine learning, AIOps, observability, MLOps concepts, containerization, Kubernetes, monitoring, log analytics and automation.

## Author

Eshaal Khan: [github.com/Eshaal15](https://github.com/Eshaal15)
