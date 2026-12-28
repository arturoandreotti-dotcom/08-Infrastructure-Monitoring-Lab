# Lab 03 - Node Exporter and Metrics Collection

## Objective

Deploy Node Exporter as a secure Linux metrics endpoint and understand the fundamentals of Prometheus-compatible metrics.

## Installation

```bash
apt-cache policy prometheus-node-exporter
sudo apt install --no-install-recommends prometheus-node-exporter
```

| Parameter | Value |
|---|---|
| Package version | 1.7.0-1ubuntu0.3 |
| Installation source | Ubuntu Noble Universe |
| Additional disk space | 14.1 MB |
| Service account | prometheus |
| Service name | prometheus-node-exporter |

## Service Inspection

```bash
systemctl is-active prometheus-node-exporter
systemctl is-enabled prometheus-node-exporter
systemctl cat prometheus-node-exporter
```

The package automatically enabled and started the systemd service.

The service runs under an unprivileged account.

## Secure Configuration

The default wildcard listening address was identified using:

```bash
ss -lnt | grep ':9100'
prometheus-node-exporter --help | grep -A 2 'web.listen-address'
```

The original environment configuration was backed up.

```bash
sudo cp /etc/default/prometheus-node-exporter /etc/default/prometheus-node-exporter.bak
```

The following argument was configured in `/etc/default/prometheus-node-exporter`:

```ini
ARGS="--web.listen-address=127.0.0.1:9100"
```

The service was restarted to apply the change.

```bash
sudo systemctl restart prometheus-node-exporter
systemctl is-active prometheus-node-exporter
ss -lnt | grep ':9100'
```

No additional firewall rules were required.

## Metrics Endpoint

```bash
curl -s http://127.0.0.1:9100/metrics
```

The endpoint successfully returned Prometheus-compatible metrics.

## Metric Validation

Available memory was compared with native Linux statistics.

```bash
curl -s http://127.0.0.1:9100/metrics | grep '^node_memory_MemAvailable_bytes'
free -b
```

| Source | Available memory (bytes) |
|---|---:|
| Node Exporter | 2143698944 |
| free | 2148122624 |

The observed difference was approximately 4.2 MiB, consistent with measurements taken at different times.

## Metric Types

- Gauge: current value that can increase or decrease.
- Counter: cumulative value that increases or stays unchanged between resets.

## Metric Labels

```text
node_cpu_seconds_total{cpu="0",mode="idle"} 13371.69
```

Labels distinguish individual CPUs, interfaces, devices and other metric dimensions.

A metric name and its complete label set identify a unique time series.

## Validation

| Check | Result |
|---|---|
| Package installed | Passed |
| Service active | Passed |
| Service enabled | Passed |
| Loopback binding | Passed |
| Metrics endpoint | Passed |
| Memory metric cross-validation | Passed |
| Existing UFW configuration preserved | Passed |

## Status

Completed.
