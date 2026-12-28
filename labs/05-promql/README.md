# Lab 05 - PromQL and Metrics Analysis

## Objective

Query, filter, transform and aggregate infrastructure metrics
collected by Prometheus and Node Exporter.

## Environment

- Ubuntu Server 24.04 LTS
- Prometheus
- Node Exporter
- Two virtual CPUs
- 15-second scrape interval
- Web interface accessed through SSH local port forwarding

## 1. Metric Selection and Label Filtering

Verify monitored targets:

~~~promql
up
~~~

Select only Node Exporter:

~~~promql
up{job="node"}
~~~

A value of 1 indicates a successful scrape.
A value of 0 indicates a failed scrape.

## 2. Memory Monitoring

Available memory in GiB:

~~~promql
node_memory_MemAvailable_bytes / 1024^3
~~~

Available memory percentage:

~~~promql
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
~~~

Used memory percentage:

~~~promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
~~~

Observed memory usage was approximately 35% during the initial test.

## 3. Historical Samples and Range Vectors

Retrieve samples from the previous five minutes:

~~~promql
node_memory_MemAvailable_bytes[5m]
~~~

Calculate average available memory over five minutes:

~~~promql
avg_over_time(node_memory_MemAvailable_bytes[5m]) / 1024^3
~~~

Historical memory usage was also visualized using the Prometheus
graph interface.

## 4. Network Monitoring

Receive throughput in bytes per second:

~~~promql
rate(node_network_receive_bytes_total{device="enp0s8"}[5m])
~~~

Transmit throughput in bits per second:

~~~promql
rate(node_network_transmit_bytes_total{device="enp0s8"}[5m]) * 8
~~~

Aggregate transmit throughput across interfaces:

~~~promql
sum(rate(node_network_transmit_bytes_total[5m])) * 8
~~~

Aggregate transmit throughput per monitored instance:

~~~promql
sum by (instance) (
    rate(node_network_transmit_bytes_total[5m])
) * 8
~~~

These queries demonstrated counter rates, unit conversion,
aggregation and label preservation.

## 5. CPU Monitoring

Retrieve cumulative idle CPU time:

~~~promql
node_cpu_seconds_total{mode="idle"}
~~~

Calculate the idle fraction for each CPU:

~~~promql
rate(node_cpu_seconds_total{mode="idle"}[5m])
~~~

Calculate overall non-idle CPU percentage:

~~~promql
avg by (instance) (
    1 - rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100
~~~

The observed non-idle fraction was approximately 0.0533,
equivalent to 5.33%.

Non-idle time includes CPU modes such as I/O wait.

## 6. Filesystem Monitoring

Available root filesystem capacity in GiB:

~~~promql
node_filesystem_avail_bytes{mountpoint="/"} / 1024^3
~~~

Percentage of filesystem capacity unavailable to normal users:

~~~promql
100 * (
    1 - node_filesystem_avail_bytes{mountpoint="/"}
    / node_filesystem_size_bytes{mountpoint="/"}
)
~~~

Observed results:

- Available capacity: approximately 10.17 GiB
- Unavailable capacity: approximately 45.12%

Unavailable capacity can include reserved filesystem blocks.

## 7. Threshold Comparisons

Test a filesystem threshold:

~~~promql
100 * (
    1 - node_filesystem_avail_bytes{mountpoint="/"}
    / node_filesystem_size_bytes{mountpoint="/"}
) > 80
~~~

Result: no matching time series.

Repeat with a lower test threshold:

~~~promql
100 * (
    1 - node_filesystem_avail_bytes{mountpoint="/"}
    / node_filesystem_size_bytes{mountpoint="/"}
) > 40
~~~

Result: approximately 45.13%.

This verified that comparison operators filter time series by default.

No actual alerting rule was configured during this lab.

## Lessons Learned

- Gauges represent values that can increase or decrease.
- Counters normally increase until reset.
- rate() calculates average counter increase per second.
- Unit conversions depend on the underlying metric.
- Aggregation combines multiple time series.
- Grouping preserves selected labels.
- Comparison operators can form the basis of alerting expressions.
- Empty results and zero-valued results have different meanings.

## Result

Successfully queried and analyzed CPU, memory, filesystem and
network metrics using PromQL.

These expressions provide the foundation for Grafana dashboards
and subsequent alerting rules.

## Status

Completed.
