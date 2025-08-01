# Expose Kafka KRaft metrics using Prometheus, Grafana and JMX Exporter

[![Build Status](https://img.shields.io/badge/status-manual-yellow.svg)]()

## Overview

This repository contains a minimal, production-minded setup to extract JMX metrics from an Apache Kafka cluster running in **KRaft** mode using the **Prometheus JMX Exporter**, scrape them with **Prometheus**, and visualize them in **Grafana**.

## Repository structure

- `kafka_kraft_metrics.yml` – configuration for the `jmx_prometheus_javaagent` that exposes Kafka metrics.  
- `grafana_dashboard.json` – Grafana dashboard JSON (importable).  
- `assets` – visual previews.
- `README.md` – this documentation.

## Quickstart

### 1. Clone the repository

```bash
git clone https://github.com/SimonaCatanoiu/JMX-Exporter-Kafka.git
cd JMX-Exporter-Kafka
```

### 2. Install JMX Exporter

```bash
wget https://github.com/prometheus/jmx_exporter/releases/download/1.3.0/jmx_prometheus_javaagent-1.3.0.jar
sudo mkdir /opt/kafka/jmx_exporter
sudo mv jmx_prometheus_javaagent-1.3.0.jar /opt/kafka/jmx_exporter/
sudo chown kafka:kafka jmx_prometheus_javaagent-1.3.0.jar
```

### 3. Prepare the JMX exporter config

Copy the `kafka_kraft_metrics.yml` from the repo into the agent directory and ensure permissions:

```bash
sudo cp kafka_kraft_metrics.yml /opt/kafka/jmx_exporter/
sudo chown kafka:kafka /opt/kafka/jmx_exporter/kafka_kraft_metrics.yml
```

### 4. Update KAKFA_OPTIONS

Change the `KAFKA_OPTIONS` by adding the following:
```ini
KAFKA_OPTS=javaagent:-<path_to_jar>=<expose_port>:<path_to_jmx_config_yml>
```
Then restart your Kafka service.

Example: If using Systemd unit for Kafka,create or update `/etc/systemd/system/kafka.service` file and change the `KAFKA_OPTIONS` with the following:

```ini
Environment="KAFKA_OPTS=-javaagent:/opt/kafka/jmx_exporter/jmx_prometheus_javaagent-1.3.0.jar=7071:/opt/kafka/jmx_exporter/kafka_kraft_metrics.yml"
```

Reload and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable kafka.service
sudo systemctl start kafka.service
sudo systemctl status kafka.service
```

Validate the exporter:

```bash
curl http://localhost:7071/metrics | head -n 30
```

### 5. Prometheus configuration

Add or update your `prometheus.yml` with the Kafka JMX exporter targets:

```yaml
global:
  scrape_interval: 1m
  evaluation_interval: 1m
  scrape_timeout: 30s

scrape_configs:
  - job_name: 'kafka-jmx-exporter'
    static_configs:
      - targets: ['kafka_vm1_ip:7071']
        labels:
          instance: 'kafka01'
      - targets: ['kafka_vm2_ip:7071']
        labels:
          instance: 'kafka02'
      - targets: ['kafka_vm3_ip:7071']
        labels:
          instance: 'kafka03'
```

Replace `kafka_vmX_ip` with real IPs or DNS names.

### 6. Import Grafana dashboard

1. Open Grafana → **Import**.  
2. Upload `grafana_dashboard.json`.  
   - The JSON contains a fixed `"uid"`. Modify it with your Prometheus UUID.  
3. Select the Prometheus data source and import.  

### 7. Dashboard Preview

```markdown
![Grafana Dashboard](https://github.com/SimonaCatanoiu/JMX-Exporter-Kafka.git/assets/Grafana_dashboard.png)
```

## 8. Troubleshooting

- **No metrics at `/metrics`**:  
  - Confirm Kafka JVM started with `-javaagent` in `ps aux | grep kafka`.  
  - Ensure the path to the YAML is absolute and readable by the `kafka` user.  
- **Prometheus cannot scrape**:  
  - Verify target appears in Prometheus UI and is `UP`.  
  - Check firewall/port access to port `7071`.  
- **Grafana shows empty panels**:  
  - Confirm the Prometheus data source is correct and queries return timeseries in Grafana Explore.
 
## 9. Credits

- Based on [grafana-kafka-dashboard](https://grafana.com/grafana/dashboards/18276-kafka-dashboard/)

---

## 10. Contributions

Issues, improvements, and pull requests are welcomed!
