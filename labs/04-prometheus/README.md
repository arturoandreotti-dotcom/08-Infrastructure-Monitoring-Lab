# Lab 04 - Prometheus Installation and Configuration

## Objective

Deploy Prometheus, configure metrics collection and retention, secure network access and validate monitoring target availability.

## Installation

```bash
apt-cache policy prometheus
sudo apt install --no-install-recommends prometheus
```

| Parameter | Value |
|---|---|
| Package version | 2.45.3+ds-2ubuntu0.3 |
| Installation source | Ubuntu Noble Universe |
| Service account | prometheus |
| Additional disk space | 331 MB |

## Startup Configuration

Configuration file:

`/etc/default/prometheus`

```ini
ARGS="--web.listen-address=127.0.0.1:9090 --storage.tsdb.retention.time=7d --storage.tsdb.retention.size=1GB"
```

The original environment file was backed up before modification.

The service was restarted and its running arguments verified.

```bash
sudo systemctl restart prometheus
systemctl is-active prometheus
ps -ww -C prometheus -o pid,args
ss -lnt | grep ':9090'
```

## Scrape Configuration

Configuration file:

`/etc/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['127.0.0.1:9090']

  - job_name: node
    static_configs:
      - targets: ['127.0.0.1:9100']
```

The original configuration was backed up.

Unused Alertmanager configuration was removed and both targets were configured to use explicit loopback addresses.

## Configuration Validation and Reload

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl reload prometheus
systemctl is-active prometheus
ps -C prometheus -o pid
```

The configuration passed validation.

The service remained active with an unchanged PID, confirming that a full restart was unnecessary.

## Secure Web Access

Prometheus was configured to listen exclusively on localhost.

SSH local port forwarding was used from the Windows host:

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 19090:127.0.0.1:9090 linux01
```

Web interface:

`http://localhost:19090`

### Troubleshooting

The initial attempt to bind Windows port 9090 returned a permission denied error.

The local forwarding port was changed to 19090, resolving the issue without modifying the remote service or firewall.

The underlying cause of the Windows port restriction was not investigated further.

## Target Validation

```bash
promtool query instant http://127.0.0.1:9090 up
```

| Job | Target | Status |
|---|---|---|
| prometheus | 127.0.0.1:9090 | UP |
| node | 127.0.0.1:9100 | UP |

Both targets were also verified through the Prometheus web interface.

## Controlled Failure Simulation

Node Exporter was stopped to simulate a monitoring endpoint failure.

```bash
sudo systemctl stop prometheus-node-exporter
```

Expected and observed behaviour:

- Node Exporter target changed to DOWN.
- Prometheus target remained UP.
- The failed scrape reported a connection refused error.

## Recovery

```bash
sudo systemctl start prometheus-node-exporter
systemctl is-active prometheus-node-exporter
```

Both monitoring targets returned to UP after successful scraping resumed.

## Security

- Dedicated unprivileged service account.
- Loopback-only monitoring endpoints.
- Existing UFW configuration preserved.
- Encrypted web access through SSH local port forwarding.
- Configured time-based and size-based data retention.

## Status

Completed.
