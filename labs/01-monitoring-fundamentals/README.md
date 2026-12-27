# Lab 01 - Monitoring and Observability Fundamentals

## Objective

Understand infrastructure monitoring principles and the responsibilities of the components in the proposed monitoring stack.

## Concepts Covered

- Monitoring and observability.
- Metrics, logs and traces.
- Reactive and proactive monitoring.
- Performance baselines.
- Alert thresholds and evaluation duration.
- Alert fatigue.
- Availability and performance.
- SLIs, SLOs and SLAs.
- Pull-based metrics collection.

## Monitoring Architecture

```mermaid
flowchart TD
    A[Linux01] --> B[Node Exporter]
    C[Prometheus] -->|HTTP Scrape| B
    B -->|Metrics Response| C
    D[Grafana] -->|PromQL Query| C
    C -->|Query Results| D
```

| Component | Responsibility |
|---|---|
| Node Exporter | Expose Linux system metrics |
| Prometheus | Collect, store and query time-series metrics |
| Grafana | Visualize metrics and evaluate alerts |

## Scenario-Based Assessment

| Scenario | Conclusion |
|---|---|
| CPU utilization reaches 95% | Investigate resource consumption using tools such as top |
| Disk utilization rises from 60% to 90% | Generate a proactive alert before capacity is exhausted |
| Brief CPU spike | Consider sustained threshold conditions to reduce unnecessary alerts |
| Actual availability is 99.7%, SLO is 99.9%, SLA is 99.5% | SLO missed, SLA satisfied |
| Grafana service fails | Prometheus continues collecting metrics, but Grafana dashboards and Grafana-managed alerts become unavailable |

## Key Takeaways

- Monitoring provides continuous visibility into infrastructure health.
- Metrics and logs support incident investigations.
- Establishing baselines helps identify abnormal behaviour.
- Alert thresholds and durations should reflect operational requirements.
- Separating monitoring components allows independent operation.
- Hosting the monitoring stack on the monitored server creates a shared failure domain.

## Validation

Completed scenario-based exercises demonstrating understanding of monitoring fundamentals.

No infrastructure configuration changes were required for this lab.

## Status

Completed.
