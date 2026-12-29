# Infrastructure Monitoring Lab

## Overview

A hands-on infrastructure monitoring project focused on deploying, operating, securing and troubleshooting a Linux-based monitoring stack.

This is Project 08 of my IT Infrastructure Portfolio.

## Objectives

- Understand monitoring and observability fundamentals.
- Monitor system resources and service availability.
- Deploy Prometheus and Node Exporter.
- Analyse time-series metrics using PromQL.
- Build Grafana dashboards and alert rules.
- Investigate and resolve infrastructure incidents.
- Implement secure monitoring access.

## Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 Home |
| Hypervisor | Oracle VirtualBox |
| Virtual machine | Linux01 |
| Guest OS | Ubuntu Server 24.04 LTS |
| CPU | 2 vCPUs |
| RAM | 3 GB |
| System disk | 40 GB |
| Secondary disk | 5 GB |
| Network | NAT and Host-Only |
| Host-only IP | 192.168.56.10 |

## Planned Monitoring Stack

| Technology | Purpose |
|---|---|
| Node Exporter | Linux system metrics |
| Prometheus | Metrics collection and storage |
| PromQL | Time-series queries |
| Grafana | Dashboards and alerting |
| systemd | Service management |
| journalctl | Log investigation |
| UFW and SSH | Secure monitoring access |

## Planned Architecture

```mermaid
flowchart TD
    W[Windows Host] -->|SSH Tunnel| G[Grafana]
    G -->|PromQL| P[Prometheus]
    P -->|Scrape Metrics| N[Node Exporter]
    N --> L[Linux01 System Resources]
    P --> T[Time-Series Database]
```

All monitoring components are initially hosted on Linux01.

## Lab Progress

| Lab | Topic | Status |
|---|---|---|
| 00 | [Environment Setup](labs/00-environment-setup/README.md) | Completed |
| 01 | [Monitoring and Observability Fundamentals](labs/01-monitoring-fundamentals/README.md) | Completed |
| 02 | [Linux Resource Monitoring](labs/02-linux-resource-monitoring/README.md) | Completed |
| 03 | [Node Exporter and Metrics Collection](labs/03-node-exporter/README.md) | Completed |
| 04 | [Prometheus Installation and Configuration](labs/04-prometheus/README.md) | Completed |
| 05 | [PromQL and Metrics Analysis](labs/05-promql/README.md) | Completed |
| 06 | [Grafana and Dashboard Development](labs/06-grafana/README.md) | Completed |
| 07 | Alerting and Threshold Management | Planned |
| 08 | Service Monitoring and Incident Response | Planned |
| 09 | Monitoring Security and Access Control | Planned |
| 10 | Integrated Final Challenge | Planned |

## Project Status

In progress.
