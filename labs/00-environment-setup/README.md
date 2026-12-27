# Lab 00 - Environment Setup

## Objective

Validate the existing Linux infrastructure and establish a recovery baseline before deploying monitoring services.

## Environment

Linux01 was reused from Project 07 - Linux Administration Lab.

The existing networking, storage, scheduled health reports, SSH authentication and firewall configuration were preserved.

## Resource Assessment

| Resource | Observed value |
|---|---|
| Operating system | Ubuntu Server 24.04.5 LTS |
| Kernel | Linux 6.8.0-163-generic |
| Logical CPUs | 2 |
| Total memory | 2.9 GiB |
| Available memory | 2.0 GiB |
| Swap utilization | 0 B |
| Root filesystem capacity | 19 GB |
| Root filesystem available | Approximately 11 GB |
| Root filesystem utilization | 41% |
| Failed systemd units | 0 |

## Inspection Commands

```bash
hostnamectl
nproc
uptime
free -h
df -h
lsblk -f
ip -br addr
ss -lnt
systemctl --failed
```

## Network Configuration

| Interface | IPv4 address | Purpose |
|---|---|---|
| enp0s3 | 10.0.2.15/24 | NAT |
| enp0s8 | 192.168.56.10/24 | Host-only |
| lo | 127.0.0.1/8 | Loopback |

- Default gateway: 10.0.2.2
- Configured IPv4 DNS servers: 1.1.1.1 and 8.8.8.8
- Windows host address: 192.168.56.1

## Network Validation

```bash
ip route
resolvectl status
ping -c 4 1.1.1.1
resolvectl query ubuntu.com
sudo ufw status verbose
```

| Test | Result |
|---|---|
| Default route | Passed |
| External IP connectivity | Passed |
| ICMP packet loss | 0% |
| DNS resolution | Passed |
| UFW configuration | Passed |

## Monitoring Port Planning

| Service | Port | Planned access |
|---|---|---|
| Grafana | 3000/TCP | Loopback and SSH tunnel |
| Prometheus | 9090/TCP | Loopback and SSH tunnel |
| Node Exporter | 9100/TCP | Loopback |

All three proposed monitoring ports were available during the initial inspection.

## Security Baseline

- UFW active.
- Incoming traffic denied by default.
- Outgoing traffic allowed by default.
- SSH restricted to the Windows host through the host-only interface.
- No monitoring ports exposed externally.

## Recovery Snapshot

A VirtualBox snapshot was created after gracefully shutting down Linux01.

Snapshot name:

`Project 08 - Pre-Monitoring Baseline`

Date: 2026-12-27

## Validation and Conclusion

The existing Linux01 environment has sufficient available resources for the initial single-node monitoring deployment.

Actual resource consumption will be measured after installation.

No monitoring software was installed and no existing infrastructure configuration was modified during this lab.

## Status

Completed.
