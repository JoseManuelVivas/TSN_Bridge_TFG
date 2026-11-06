# TSN_Bridge_TFG

**User-space TSN bridge on AF_XDP with an IEEE 802.1Qbv Time-Aware Shaper**

Bachelor's thesis (TFG) · Computer Engineering · University of Zaragoza · Computer Architecture Group of Zaragoza (gaZ) · 2026

This project is a Linux Ethernet bridge that runs entirely in user space on top of **AF_XDP** and implements the **Time-Aware Shaper (TAS, IEEE 802.1Qbv)** from the Time-Sensitive Networking (TSN) family of standards.

Emulating TAS in Mininet usually means using `taprio`, which needs multi-queue interfaces that Mininet's `veth` pairs do not provide, so previous approaches had to **patch and rebuild the kernel**. This bridge does the shaping in user space instead, so it runs on a **stock Linux kernel** in any Mininet topology, which makes TSN experiments much easier to reproduce.

![Bridge architecture](img/architecture.png)

## Key results

Measured on a chain of 3 bridges (`H1 - BR1 - BR2 - BR3 - H2`) in Mininet, with two traffic classes separated by VLAN/PCP and a 10 ms GCL cycle (7 ms critical, 3 ms best-effort).

| Metric | Result |
| --- | --- |
| Per-hop forwarding latency (median, XDP timestamps) | ~135 µs |
| Mean end-to-end RTT, critical vs best-effort | 2.7 ms vs 16.0 ms |
| p99 RTT of critical traffic, free-running vs GCL-synchronised sender | 3.0 ms → 144 µs (≈21×) |
| Loss with the synchronised sender | 0 / 1,000 packets |

![RTT CDF: critical vs best-effort traffic](img/rtt_cdf.png)

Aligning the sender with the opening of the critical window removes almost all of the waiting time at the gates:

![RTT CDF: synchronised vs free-running sender](img/synced_vs_unsynced.png)

## How it works

- **Kernel plane (eBPF/XDP).** A minimal XDP program on each interface redirects every frame to its AF_XDP socket through an `XSKMAP`. For ICMP packets it also records an arrival timestamp (`bpf_ktime_get_ns`) in a `BPF_MAP_TYPE_RINGBUF`, which is how per-hop latency is measured.
- **User plane (C).** One process manages the AF_XDP sockets, the RX/TX rings and the UMEM. Received frames are classified by the PCP field of their 802.1Q tag into 8 software queues.
- **TAS / GCL.** A dedicated thread runs the Gate Control List as a cyclic executive on `CLOCK_TAI`, opening and closing each queue's gate with microsecond precision. Frames whose window has closed are dropped rather than sent late. The GCL, the VLANs and the per-bridge cycle offsets are configured in `scripts/usecase.xml`.
- **Dual UMEM.** Sharing one UMEM between two `veth` interfaces fails with `EFAULT`, since shared-UMEM mode is meant for queues of the same device. Each interface therefore has its own UMEM, and forwarding copies the frame between them.
- **Per-hop measurement.** All bridges share the host's `CLOCK_MONOTONIC`, so XDP timestamps from different bridges can be compared directly without clock synchronisation.

## Requirements

- Linux kernel 5.4 or later (5.15+ recommended for better XDP support). Developed and tested on Ubuntu with kernel 6.17.
- Libraries: `libelf`, `zlib`, `libbpf`, `libxdp`.
- Tools: `clang`, `llvm`, `gcc`, `make`, `mininet`.

On Ubuntu/Debian:

```bash
sudo apt update && sudo apt install -y clang llvm libelf-dev libpcap-dev gcc-multilib build-essential libbpf-dev libxdp-dev mininet
```

## Build

```bash
make
```

## Run

```bash
# 1. Start the Mininet topology
sudo python3 scripts/usecase.py

# 2. Start one bridge per switch (one terminal each, inside Mininet)
#    s1: sudo build/af_xdp_user s1-eth1 s1-eth2
#    s2: sudo build/af_xdp_user s2-eth1 s2-eth2
#    s3: sudo build/af_xdp_user s3-eth1 s3-eth2

# 3. End-to-end latency analysis
python3 scripts/analyze_latency.py /tmp/vlan100.txt /tmp/vlan101.txt

# 4. Per-hop latency analysis (XDP timestamps)
python3 scripts/analyze_hops.py /tmp/ts_s1-eth1.csv /tmp/ts_s2-eth1.csv /tmp/ts_s3-eth1.csv
```

## Limitations

- `veth` interfaces have no native XDP driver, so XDP runs in generic (SKB) mode and AF_XDP in copy mode. On a NIC with native XDP and zero-copy support (e.g. `i40e`, `mlx5`), forwarding latency should be noticeably lower.
- The dispatcher sends frames as fast as the system allows and does not model a physical link rate.
- Guard bands are not implemented yet, and the use case only uses 2 of the 8 queues.
- All bridges share one host clock. A distributed deployment would need gPTP (IEEE 802.1AS).

## Future work

Zero-copy mode on real NICs, guard bands, more traffic classes, automatic GCL synthesis (e.g. with the gaZ group's ILP-based scheduler), gPTP synchronisation, and other TSN mechanisms such as frame preemption (802.1Qbu) and per-stream filtering (802.1Qci).

## Thesis

The full thesis (in Spanish) is *Bridge software TSN con AF_XDP para emulación determinista en entornos virtualizados*, supervised by Juan Segarra Flor and Alex Gracia Rodríguez (University of Zaragoza, 2026).

## Author

José Manuel Vivas Pozuelo · [LinkedIn](https://linkedin.com/in/jose-manuel-vivas-pozuelo)
