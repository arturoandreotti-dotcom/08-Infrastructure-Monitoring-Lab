# Lab 06 - Grafana and Dashboard Development

## Objective

Deploy Grafana and create a custom infrastructure monitoring
dashboard using Prometheus and Node Exporter metrics.

## Environment

- Ubuntu Server 24.04 LTS
- Grafana OSS 13.4.1
- Prometheus
- Node Exporter
- Windows host
- SSH local port forwarding

## Architecture

~~~text
Linux01
  Node Exporter :9100
       |
  Prometheus :9090
       |
  Grafana :3000
       |
  SSH local port forwarding
       |
  Windows browser :13000
~~~

All three monitoring services listen on the Linux loopback interface.

## 1. Configure the Official Grafana Repository

Grafana was initially unavailable through the configured
Ubuntu repositories.

Verify prerequisite utilities:

~~~bash
command -v wget gpg
ls -ld /etc/apt/keyrings
~~~

Download the official repository signing key:

~~~bash
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
~~~

Inspect the key:

~~~bash
gpg --show-keys --with-fingerprint /etc/apt/keyrings/grafana.asc
~~~

The current signing key fingerprint was verified against
Grafana's official repository documentation.

~~~text
B53A E77B ADB6 30A6 8304 6005 963F A277 1045 8545
~~~

The key bundle also contained older keys and revocation certificates.

Configure the repository:

~~~bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
apt-cache policy grafana
~~~

## 2. Install Grafana

~~~bash
sudo apt-get install grafana --no-install-recommends
~~~

The available installation candidate was Grafana OSS 13.4.1.

## 3. Inspect and Configure the Service

~~~bash
systemctl is-active grafana-server
systemctl is-enabled grafana-server
systemctl cat grafana-server
~~~

Grafana initially remained inactive and disabled.

The service runs under the dedicated grafana user and group.

Inspect the environment configuration:

~~~bash
grep CONF_FILE /etc/default/grafana-server
~~~

Back up the application configuration:

~~~bash
sudo cp /etc/grafana/grafana.ini /etc/grafana/grafana.ini.bak
~~~

Modify the server listening address:

~~~ini
[server]
http_addr = 127.0.0.1
~~~

The default HTTP port of 3000 was retained.

Start and enable the service:

~~~bash
sudo systemctl enable --now grafana-server
~~~

Validate the service:

~~~bash
systemctl is-active grafana-server
systemctl is-enabled grafana-server
sudo ss -lntup | grep grafana
~~~

Verified that Grafana was active, enabled and listening on
127.0.0.1:3000.

## 4. Secure Browser Access

Create an SSH tunnel from the Windows host:

~~~powershell
ssh -N -L 13000:127.0.0.1:3000 linux01
~~~

Open:

~~~text
http://localhost:13000
~~~

The default Grafana administrator password was changed.

No credentials are included in this repository.

## 5. Configure the Prometheus Data Source

| Setting | Value |
|---|---|
| Name | Prometheus |
| URL | http://127.0.0.1:9090 |
| Authentication | None |
| Default data source | Yes |

The data source connection was successfully validated.

Grafana communicates directly with Prometheus on Linux01.

## 6. Dashboard Development

Dashboard name: Linux01 - Infrastructure Overview

### CPU Utilization

~~~promql
100 * (1 - avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
))
~~~

Visualization: Time series.

### Memory Utilization

~~~promql
100 * (
    1 - node_memory_MemAvailable_bytes
    / node_memory_MemTotal_bytes
)
~~~

Visualization: Time series.

### Root Filesystem Utilization

~~~promql
100 * (
    1 - node_filesystem_avail_bytes{mountpoint="/"}
    / node_filesystem_size_bytes{mountpoint="/"}
)
~~~

Visualization: Gauge.

The visualization thresholds were configured at 70% and 85%.

### Network Throughput

Receive traffic:

~~~promql
rate(node_network_receive_bytes_total{device="enp0s8"}[5m]) * 8
~~~

Transmit traffic:

~~~promql
rate(node_network_transmit_bytes_total{device="enp0s8"}[5m]) * 8
~~~

Visualization: Time series.

Custom legends distinguish RX and TX.

### Target Availability

~~~promql
up
~~~

Visualization: Stat.

Value mappings:

| Value | Display | Colour |
|---|---|---|
| 0 | DOWN | Red |
| 1 | UP | Green |

An instant query displays the latest recorded scrape status.

## 7. Dashboard Settings

- Relative time range: Last 1 hour
- Automatic refresh: 30 seconds
- Percentage panels: 0-100 range
- Network throughput: bits per second
- Custom legends and value mappings

## 8. Controlled Failure and Recovery Test

Stop Node Exporter while leaving Prometheus and Grafana running:

~~~bash
sudo systemctl stop prometheus-node-exporter
~~~

Observed results:

- Node Exporter status changed to DOWN.
- Prometheus remained UP.
- Infrastructure graphs developed gaps during the interruption.

Restore Node Exporter:

~~~bash
sudo systemctl start prometheus-node-exporter
~~~

Both targets subsequently returned to UP.

The test verified that the monitoring dashboard responds to
a real service interruption and subsequent recovery.

## 9. Dashboard Export

The dashboard was exported as a Grafana V2 Resource JSON file.

See:

[Dashboard configuration](../../configs/grafana/linux01-infrastructure-overview.json)

Importing into another Grafana installation may require
selecting or configuring its Prometheus data source.

## Lessons Learned

- Configuring an authenticated third-party APT repository.
- GPG signatures, fingerprints, key rotation and revocation.
- Inspecting systemd service configuration.
- Restricting application access to the loopback interface.
- Using SSH forwarding for private application access.
- Connecting Grafana to Prometheus.
- Creating visualizations using PromQL.
- Configuring units, legends, thresholds and value mappings.
- Validating service failure and recovery.
- Exporting reusable dashboard configuration.

## References

- https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/
- https://grafana.com/docs/grafana/latest/
- https://apt.grafana.com/

## Status

Completed.
