# Patrick Isles

[![Rust](https://img.shields.io/badge/Rust-2021%20Edition-DEA584?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Linux / RHEL 9](https://img.shields.io/badge/Linux-RHEL%209%20%2F%20Internals-EE0000?style=flat-square&logo=redhat&logoColor=white)](https://www.redhat.com/)
[![RHCSA](https://img.shields.io/badge/RHCSA%20(EX200)-In%20Progress-0369A1?style=flat-square&logo=redhat&logoColor=white)](./patrick_isles_systems_resume.pdf)
[![SocketCAN](https://img.shields.io/badge/SocketCAN-AF__CAN%20%2F%20ISO--TP-1D4ED8?style=flat-square)](https://github.com/socketcan-rs/socketcan-rs/pull/108)
[![Prometheus](https://img.shields.io/badge/Observability-Prometheus%20%2F%20Grafana-E6522C?style=flat-square&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Location](https://img.shields.io/badge/Portland%2C%20OR-Open%20to%20Silicon%20Valley%20Relocation-475569?style=flat-square)]()
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/patrick-isles-78aba6232/)
[![Resume](https://img.shields.io/badge/Resume-PDF-0F172A?style=flat-square)](./patrick_isles_systems_resume.pdf)

**Linux Systems & Infrastructure Engineer | Rust & Python Automation | Hardware & Kernel Diagnostics**

Linux systems and infrastructure engineer combining enterprise IT hardware deployment (**Nike World Headquarters**) and high-volume data operations (**Epiq Systems**) with hands-on RHEL 9 administration (**RHCSA candidate**), low-level Rust diagnostics, and Python/Ansible automation. Trained in formal logic (B.A. Philosophy, Portland State University) and Electronic Engineering Technology (Portland Community College, 4.0 Term GPA), focused on deterministic root-cause troubleshooting, Linux internals, and observability across bare-metal and enterprise environments.

---

## Open-Source Contributions

### Submitted Upstream Pull Requests (Open)

* **[`oxidecomputer/humility` — PR #749](https://github.com/oxidecomputer/humility/pull/749)** *(targets #544)*: Implemented chunked QSPI flash `--read` operations across the 256-byte Hiffy scratch buffer limit, preventing `Fault(AccessOutOfBounds)` failures on larger flash reads.
* **[`socketcan-rs/socketcan-rs` — PR #108](https://github.com/socketcan-rs/socketcan-rs/pull/108)** *(targets #70)*: Implemented Linux kernel ISO-TP (`ISO 15765-2` / `CAN_ISOTP`) transport protocol sockets (`CanIsoTpSocket`) with `can_isotp_options`, `can_isotp_fc_options`, `can_isotp_ll_options`, synchronous `Read`/`Write`, and `tokio`/`smol` async runtime support.
* **[`socketcan-rs/socketcan-rs` — PR #107](https://github.com/socketcan-rs/socketcan-rs/pull/107)** *(targets #52)*: Added SAE J1939-21 29-bit extended CAN identifier bitfield decomposition and Parameter Group Number (PGN) parsing distinguishing PDU1 and PDU2 across the 18-bit PGN address space.
* **[`hkopenai/hk-finance-mcp-server` — PR #33](https://github.com/hkopenai/hk-finance-mcp-server/pull/33) & [PR #34](https://github.com/hkopenai/hk-finance-mcp-server/pull/34)** *(close #25, #26)*: Raised HKMA API client HTTP timeouts from 10s to 30s across remaining MCP tools and hardened live integration tests with timeout-retry handling and proper `unittest.SkipTest` propagation.

### Fork Prototypes & Local Reproducers

* **[`patrick-isles/crossbeam`](https://github.com/patrick-isles/crossbeam)** *(local prototype targeting `crossbeam-rs/crossbeam#398`)*: Lock-free single-block recycling in `crossbeam_queue::SegQueue` using a cache-padded `AtomicPtr` slot to eliminate steady-state heap allocation churn.
* **[`patrick-isles/rustix`](https://github.com/patrick-isles/rustix)** *(local prototype targeting `bytecodealliance/rustix#1730`)*: Infallible `page_size()` fallback probing alignment via `mmap`/`mprotect` when binaries run under Linux capabilities (`setcap`) or `AT_SECURE` on kernels older than 6.4.
* **[`patrick-isles/signal-hook`](https://github.com/patrick-isles/signal-hook)** *(local prototype targeting `tokio-rs/tokio#3520`)*: `SA_ONSTACK` default signal registration in `signal-hook-registry` plus `sigaltstack(2)` integration tests for foreign/Go host runtimes.

---

## Enterprise Linux, RHEL & Infrastructure Automation

| Repository | Stack & Scope | Summary |
|---|---|---|
| **[`rhel-node-engine`](https://github.com/patrick-isles/rhel-node-engine)** | RHEL 9, LVM2, XFS, `systemd`, SELinux, `auditd`, Kickstart | CIS-aligned node hardening suite with isolated LVM/XFS mounts (`nodev`, `nosuid`, `noexec`), `sd_notify` watchdog daemon under cgroups v2 limits, custom SELinux policy module (`node_agent.te`/`.fc`), and `auditd` escalation tracking. |
| **[`rhel-idm-engine`](https://github.com/patrick-isles/rhel-idm-engine)** | Kerberos V5, OpenLDAP (RFC 2307), SSSD, PAM/NSS | Centralized Linux identity and SSO realm (`ENTERPRISE.INFRA`) with AES-256 keytabs, SSSD identity/group resolution, HBAC policies, and offline LDB credential caching. |
| **[`ansible-linux-baseline`](https://github.com/patrick-isles/ansible-linux-baseline)** | Ansible, OpenSSH, UFW, NTP, `sysctl` | Idempotent multi-node hardening baseline configuring key-only SSH, default-deny firewall rules, time sync, and TCP SYN-flood protections. |
| **[`systemd-backup-pipeline`](https://github.com/patrick-isles/systemd-backup-pipeline)** | `systemd` Timers, POSIX Shell, SHA-256 | Zero-cron automated backup and retention pipeline driven by `systemd` timers with SHA-256 archive verification and `journald` logging. |
| **[`fail2ban-intrusion-defense`](https://github.com/patrick-isles/fail2ban-intrusion-defense)** | Fail2ban, UFW, `systemd-journald` | Dynamic IPS monitoring SSH/Nginx logs via `journald` with progressive ban escalations and UFW rule injection. |
| **[`nginx-ingress-reverse-proxy`](https://github.com/patrick-isles/nginx-ingress-reverse-proxy)** | Nginx, HTTP/1.1, WebSocket, KVM | Layer-7 reverse proxy routing virtual hosts and WebSocket upgrade streams with origin header preservation and reload checks. |
| **[`homelab-telemetry-stack`](https://github.com/patrick-isles/homelab-telemetry-stack)** | Docker Compose, Prometheus, Node Exporter, Grafana | Containerized host observability stack with provisioned Prometheus datasources, Grafana dashboards, and UFW/SSH hardening. |

---

## Linux Kernel, Hardware Telemetry & Protocol Engineering

| Repository | Stack & Interfaces | Summary |
|---|---|---|
| **[`nvme-sentinel-rs`](https://github.com/patrick-isles/nvme-sentinel-rs)** | Rust, `NVME_IOCTL_ADMIN_CMD`, PCIe `sysfs`, Prometheus | Decodes 512-byte NVMe SMART logs, endurance wear, temperature, and PCIe link width/speed/ASPM state (`:9108`). |
| **[`buddy-compact-sentinel`](https://github.com/patrick-isles/buddy-compact-sentinel)** | Rust, `/proc/buddyinfo`, `/proc/vmstat`, THP `sysfs` | Tracks Order-9 (2MB HugePage) external fragmentation and synchronous Direct Compaction stalls (`compact_stall`) (`:9115`). |
| **[`dirty-throttle-sentinel`](https://github.com/patrick-isles/dirty-throttle-sentinel)** | Rust, `/proc/sys/vm/`, `/proc/vmstat`, Prometheus | Computes VFS dirty-page writeback headroom prior to synchronous `TASK_UNINTERRUPTIBLE` (`D` state) write throttling (`:9110`). |
| **[`silicon-throttle-rs`](https://github.com/patrick-isles/silicon-throttle-rs)** | Rust, `cpufreq` / ACPI `sysfs`, Prometheus | Tracks CPU frequency scaling vs. max clock ratios (`f_max / f_cur`), thermal clamping, and cooling device state (`:9112`). |
| **[`blk-integrity-sentinel`](https://github.com/patrick-isles/blk-integrity-sentinel)** | Rust, `/sys/block/*/integrity/`, T10-PI | Audits Linux block-layer T10-PI (DIF/DIX) checksum and protection profiles to flag unprotected block volumes (`:9113`). |
| **[`rt-sched-sentinel`](https://github.com/patrick-isles/rt-sched-sentinel)** | Rust, POSIX RT (`SCHED_FIFO`/`SCHED_RR`), `/proc/[pid]/schedstat` | Monitors real-time task priority inversion risks and nanosecond runqueue wait latency (`run_delay`) (`:9111`). |
| **[`kmem-drain-rs`](https://github.com/patrick-isles/kmem-drain-rs)** | Rust, `/proc/sysvipc/shm`, `shmctl(IPC_RMID)`, `/proc/slabinfo` | Identifies unattached dead-PID SysV shared memory segments and tracks unreclaimable kernel slab growth (`SUnreclaim`) (`:9109`). |
| **[`smi-storm-sentinel`](https://github.com/patrick-isles/smi-storm-sentinel)** | Rust, x86_64 `RDTSC`, Prometheus | Micro-sampling timestamp counter loop detecting unexplained latency spikes consistent with BIOS/UEFI SMM preemption (`:9114`). |
| **[`g14-linux-stability-guide`](https://github.com/patrick-isles/g14-linux-stability-guide)** | POSIX Shell, Kernel Boot Params, `sysfs` | Root-cause diagnosis and remediation scripts (`verify.sh`, `fix-g14.sh`) resolving AMD Ryzen 6000 Linux idle lockups across C-states, PCIe ASPM, and NVMe APST. |
| **[`can-bus-rs`](https://github.com/patrick-isles/can-bus-rs)** | Rust, Linux SocketCAN (`AF_CAN`), SAE J1939 | Zero-allocation J1939 frame decoder, DM1 diagnostic trouble code parser, vehicle telemetry simulator, and Prometheus exporter (`:9107`). |
| **[`hkex-omd-rs`](https://github.com/patrick-isles/hkex-omd-rs)** | Rust, UDP Multicast, Binary Wire Protocol | Zero-allocation HKEX OMD-C multicast feed parser and cache-resident 10-level Market By Price (MBP) order book with microprice and OFI metrics. |
| **[`telemetry-rs`](https://github.com/patrick-isles/telemetry-rs)** | Rust, UART (`115200 8N1`), CRC-16-CCITT, DSP | Binary frame synchronization, CRC-16 validation, circular-buffer True RMS (`V_RMS`) / AC ripple calculation, terminal oscilloscope, and Prometheus exporter (`:9106`). |
| **[`taintguard`](https://github.com/patrick-isles/taintguard)** | Rust, Information-Flow Control (IFC), MCP | Deterministic taint-tracking security firewall enforcing information-flow policies for Model Context Protocol (MCP) agent tool calls. |
| **[`repograph`](https://github.com/patrick-isles/repograph)** | TypeScript, AST Analysis, MCP | Codebase dependency graph, PageRank centrality analyzer, Tarjan SCC cycle detector, and context packer with stdio MCP server. |

---

## Experimental Audio, Visual & Conceptual Projects

Separate from production infrastructure and kernel work, I also build procedural Web Audio/WebGL instruments and experimental bare-metal / conceptual Rust studies:

* **Web Audio & Shader Instruments:** [`excessus`](https://github.com/patrick-isles/excessus) ([Live](https://patrick-isles.github.io/excessus/)) • [`nachtwerk`](https://github.com/patrick-isles/nachtwerk) ([Live](https://patrick-isles.github.io/nachtwerk/)) • [`circumspice`](https://github.com/patrick-isles/circumspice) ([Live](https://patrick-isles.github.io/circumspice/) — procedural formant choir, FM bell synthesis, and `E(5,13)` / `E(7,11)` Euclidean polyrhythms)
* **Bare-Metal & Conceptual Studies:** [`bataille-fetch`](https://github.com/patrick-isles/bataille-fetch) • [`fas-ignem`](https://github.com/patrick-isles/fas-ignem) • [`dining-flagellants`](https://github.com/patrick-isles/dining-flagellants) • [`outer-dark`](https://github.com/patrick-isles/outer-dark)

---

## Background, Resume & Contact

### Experience
* **Epiq Systems** — *Data Operations & Verification Specialist* | Beaverton, OR (2022–2024): High-volume enterprise legal/financial dataset ingestion, schema anomaly investigation, and strict QA validation under tight SLAs.
* **Nike World Headquarters** — *IT Systems & Hardware Deployment Specialist* | Beaverton, OR (2021–2022): Campus-wide workstation/peripheral staging, hardware and local network diagnostics, and enterprise asset lifecycle management.

### Certifications & Education
* **Red Hat Certified System Administrator (RHCSA — EX200)** *(In Progress)*
* **Portland Community College** — *Electronic Engineering Technology (EET) & Computer Systems Track* | Presidents' List (4.0 Term GPA), Multiple Deans' List; Calculus I & II (MTH 251/252), Electric Circuit Analysis (EET 111), Linux Systems & Networking, Python Automation, Technical Writing (WR 227)
* **Portland State University** — *B.A. in Philosophy, Minor in History (March 2020)* | Study Abroad: Ruprecht-Karls-Universität Heidelberg, Germany; Formal Logic & Deductive Systems (PHL 324U), Epistemology & Philosophy of Language, Technical German (GER 101–301)

### Resume & Contact
* **Resume:** [`patrick_isles_systems_resume.pdf`](./patrick_isles_systems_resume.pdf)
* **Location:** Portland, OR (Open to Silicon Valley / Relocation)
* **Email:** `patrick.isles@pcc.edu`
* **LinkedIn:** [linkedin.com/in/patrick-isles-78aba6232](https://www.linkedin.com/in/patrick-isles-78aba6232/)
* **GitHub:** [@patrick-isles](https://github.com/patrick-isles)
