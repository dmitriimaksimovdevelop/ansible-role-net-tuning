# Ansible Role: net_tuning

Dynamic network performance tuning for Linux servers. Automatically configures RPS, RFS, XPS, ring buffers, NIC queues, and sysctl based on hardware detection.

## What it does

All parameters are computed dynamically from CPU count, NIC driver, and hardware capabilities:

| Feature | Formula | Effect |
|---|---|---|
| **RPS** | all CPUs bitmask | Distributes RX packet processing across all CPUs |
| **RFS** | `CPU * flows_per_cpu / num_queues` | Steers packets to the CPU running the application |
| **XPS** | groups (few queues) or 1:1 (many queues) | Distributes TX across CPUs |
| **NIC queues** | `min(max_hw, nproc)` | Maximizes hardware RSS queues |
| **Ring buffers** | `min(base * nproc, max_hw)` | Reduces packet drops during bursts |
| **busy_poll** | only supported drivers | Reduces socket read latency |
| **sysctl** | static values | tcp_fastopen, tcp_slow_start_after_idle |

## Interface detection

Only configures **physical PCI NICs that are UP**:
- Verifies PCI bus via `ethtool -i` (bus-info starts with `0000:`)
- Skips: VLANs, USB-ethernet (BMC/IPMI), virtual interfaces, DOWN ports
- busy_poll enabled only for drivers that support NAPI busy polling

## Supported NIC drivers

| Driver | NIC | busy_poll | Multi-queue |
|---|---|---|---|
| tg3 | Broadcom BCM5720 | no | no |
| r8169 | Realtek 8168 | no | no |
| igb | Intel I210/I211 | yes | yes (2-8 queues) |
| bnxt_en | Broadcom BCM575xx | yes | yes (up to 74 queues) |
| ixgbe | Intel 10GbE | yes | yes |
| i40e | Intel XL710 | yes | yes |
| ice | Intel E800 | yes | yes |
| mlx5_core | Mellanox ConnectX | yes | yes |
| ena | AWS ENA | yes | yes |

## Requirements

- Linux kernel 3.2+ (RPS/RFS support)
- `ethtool` installed
- `python3` installed (for bitmask calculation)
- Root/sudo access

## Role Variables

```yaml
# RPS/RFS flow table sizing
net_tuning_flows_per_cpu: 4096  # rps_sock_flow_entries = nproc * this value

# Ring buffer sizing
net_tuning_ring_buffer_base: 128  # ring_size = nproc * this value (capped at HW max)

# TCP sysctl
net_tuning_tcp_slow_start_after_idle: 0
net_tuning_tcp_fastopen: 3

# busy_poll (microseconds, only for supported drivers)
net_tuning_busy_poll: 50
net_tuning_busy_read: 50

# Drivers that support NAPI busy polling
net_tuning_busy_poll_drivers:
  - igb
  - ixgbe
  - i40e
  - ice
  - bnxt_en
  - mlx5_core
  - ena
```

## Example Playbook

```yaml
- hosts: servers
  become: true
  roles:
    - net_tuning
```

## Example results

```
8 CPU server (tg3):     rps=ff, rfs=16384/q, ring=1024, busy_poll=skip
20 CPU server (r8169):  rps=fffff, rfs=131072/q, ring=256(max), busy_poll=skip
32 CPU server (igb):    rps=ffffffff, rfs=65536/q, ring=4096, busy_poll=50
96 CPU server (bnxt_en): rps=96-bit, rfs=8192/q, ring=2047, busy_poll=50, queues=74
```

## Persistence

Settings are applied via a systemd oneshot service that runs on every boot. Sysctl values are persisted to `/etc/sysctl.d/`.

## License

MIT
