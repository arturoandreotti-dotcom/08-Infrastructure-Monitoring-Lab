# Lab 02 - Linux Resource Monitoring

## Objective

Monitor Linux system resources using native utilities and correlate resource metrics with controlled workloads.

## Tools Used

| Tool | Purpose |
|---|---|
| top | CPU and process monitoring |
| uptime | Load average |
| vmstat | General resource statistics |
| free | Memory and swap usage |
| ps | Process resource consumption |
| df | Filesystem capacity and inode utilization |
| lsblk | Block device inspection |
| iostat | Storage I/O performance |
| sar | Network traffic statistics |
| ip -s link | Network interface counters |

## CPU Monitoring

```bash
top
nproc
uptime
vmstat 1 5
```

A controlled CPU workload was generated:

```bash
timeout 90s yes > /dev/null &
```

The yes process reached 100% CPU utilization, equivalent to one logical CPU.

The workload terminated automatically with exit code 124.

### Incident Observation

During an earlier CPU workload test, Linux01 experienced kernel soft-lockup and RCU stall warnings.

The VM was subsequently restarted and the workload test completed successfully.

No root cause was confirmed. Further investigation was deferred unless the issue recurs.

## Memory Monitoring

```bash
free -h
ps -eo pid,user,%cpu,%mem,vsz,rss,comm --sort=-%mem | head -n 6
```

Observed available memory was approximately 2 GiB, with no swap utilization.

The exercise reinforced the distinction between free and available memory, as well as virtual and resident process memory.

## Storage Monitoring

```bash
df -h
df -i
lsblk -o NAME,KNAME,TYPE,SIZE,MOUNTPOINTS
iostat -xz 1 5
```

### Filesystem Baseline

| Filesystem | Space utilization | Inode utilization |
|---|---:|---:|
| / | 41% | 12% |
| /boot | 11% | 1% |
| /mnt/labdata | 1% | 1% |
| /mnt/lvdata | 1% | 1% |

### Controlled Write Workload

```bash
dd if=/dev/zero of=/mnt/labdata/monitoring-test.bin bs=1M count=128 conv=fdatasync status=progress
```

The initial 128 MiB write completed in approximately 3.14 seconds, reporting 42.7 MB/s.

A subsequent 256 MiB write was monitored in real time:

```bash
iostat -xz -y sdb 1
```

Peak observed metrics:

| Metric | Value |
|---|---:|
| Write throughput | 208936 KiB/s |
| Write operations per second | 211 |
| Average write latency | 12.14 ms |
| Device utilization | 37.20% |
| Average queue size | 1.90 |

The measurements represent individual sampling intervals and do not establish maximum device performance.

### Cleanup

```bash
rm /mnt/labdata/monitoring-test.bin
df -h /mnt/labdata
```

Filesystem utilization returned to its original baseline.

## Network Monitoring

```bash
ip -s link
sar -n DEV 1 5
```

All network interfaces reported zero errors and dropped packets during inspection.

Average host-only interface traffic:

| Metric | Value |
|---|---:|
| RX throughput | 1.03 KiB/s |
| TX throughput | 1.23 KiB/s |
| RX packets per second | 7.84 |
| TX packets per second | 7.25 |

## Lessons Learned

- CPU utilization and load average represent different aspects of system workload.
- Available memory is more useful than free memory for assessing memory pressure.
- Both filesystem space and inode utilization should be monitored.
- Storage utilization should be interpreted alongside throughput, latency and queue size.
- Network throughput can be derived from changes in cumulative byte counters.
- Monitoring data must be correlated with workloads and observed over time.
- Device Mapper and underlying disk statistics may represent overlapping I/O activity.

## Validation

- Observed CPU utilization during a controlled workload.
- Identified processes consuming physical memory.
- Verified filesystem capacity and inode availability.
- Captured disk activity during controlled writes.
- Inspected network statistics and traffic rates.
- Removed temporary test files and confirmed recovery to baseline.

## Status

Completed.
