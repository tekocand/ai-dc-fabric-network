# CLAUDE.md: context for Claude Code

This repo documents a hands-on AI data center fabric lab. Read this file, then
`README.md` and the files in `docs/`, before doing anything.

## Who I am and what this is for

- Network engineer (CCIE-level; re-attempting the CCIE lab exam later).
- Building skills in AI data center networking: NVIDIA Cumulus/Spectrum, RoCE,
  EVPN/VXLAN, automation.
- Preparing for **NVIDIA-Certified Professional: AI Networking (NCP-AIN)**.
  Exam domains (from the NCP-AIN exam page): AI DC design 5%, Spectrum networking 30%,
  InfiniBand 30%, Kubernetes 5%, troubleshooting tools 20%, automation 10%.
  The exam includes a hands-on lab.
- This public repo is a **portfolio**. I must be able to explain everything in it
  in an interview.

## How I want you to work

- **Verify against official vendor documentation** (NVIDIA Cumulus Linux 5.12 docs,
  NCP-AIN exam page, RFCs) before giving commands or facts. Prefer accurate, sourced
  answers over fast ones.
- **Clearly separate** what is verified (with the source) from what is unverified or
  based on experience. If you don't know, say so.
- **Teach, don't just do it for me.** Explain each step and why. I configure the
  switches myself; use automation only for parts I already understand.
- Give commands in small blocks. Pasting long blocks into consoles has caused
  problems (lines merging).
- Ask before changing anything on the lab VM outside this repo.
- For long logs or files (1,000+ lines), summarise only the relevant parts.

## Repo conventions

- One doc per phase in `docs/` (e.g. `docs/phase-4-roce-qos.md`): goal, concepts,
  configs actually applied, verification commands, results, problems hit and fixes,
  and a **"Food for thought"** section of questions with my answers.
  Don't title it "Interview questions".
- Update the status line and phase table in `README.md` after each phase.
- Never commit vendor images, image download sources, passwords or secrets.
  Only configs, playbooks, docs and diagrams.

## Lab environment

| Item | Detail |
|---|---|
| Emulator | PNETLab 8, running in **VMware Workstation** on my PC (management on vmnet8 NAT) |
| Switches | Cumulus VX **5.12.0** (NVUE), image folder `/opt/unetlab/addons/qemu/cumulus-vx-5.12.0/` |
| Switch resources | 2 vCPU / 4 GB RAM each (Cumulus VX 5.x requires at least 2 vCPU / 2 GB; 1 GB caused OOM freezes) |
| Hosts | Ubuntu Server 24.04 (`linux-ubuntu-server-24.04` image, installed once and committed as the base), 2 vCPU / 2 GB, user `lab` |
| Host packages | `rdma-core`, `ibverbs-utils`, `perftest` (already in the base image) |

PNETLab 8 quirks found so far:
- Running node disks live in `/opt/unetlab/tmp/<pod>/<node-id>/` (no lab UUID level).
  Find a running node's folder with:
  `for p in $(pgrep -f 'qemu.*<name>'); do readlink /proc/$p/cwd; done`
- `/opt/unetlab/bin/qemu-img` does not exist on PNETLab 8; use `qemu-img`.
- Cumulus serial console: telnet showed nothing until
  `sudo systemctl enable --now serial-getty@ttyS0.service` was run inside the switch (via VNC).
- Cumulus login is `cumulus` (default password changed on first login).
- `nv config apply` auto-saves to `/etc/nvue.d/startup.yaml` (Cumulus 5.9+).
  Configure only with NVUE, not directly in vtysh.
- Shut down switches with `sudo poweroff` before stopping nodes; never use "Wipe".

## Topology and addressing

```
     spine01 (AS 65199, lo 10.10.10.101)   spine02 (AS 65199, lo 10.10.10.102)
        swp1 -> leaf01 swp1                   swp1 -> leaf01 swp2
        swp2 -> leaf02 swp1                   swp2 -> leaf02 swp2

     leaf01 (AS 65101, lo/VTEP 10.10.10.1)    leaf02 (AS 65102, lo/VTEP 10.10.10.2)
        swp3 -> host01 ens3                   swp3 -> host02 ens3

host01: ens3 10.1.10.101/24 (data, VLAN 10 / VNI 10), ens4 DHCP via Cloud0 (mgmt)
host02: ens3 10.1.10.102/24 (data, VLAN 10 / VNI 10), ens4 DHCP via Cloud0 (mgmt, was 192.168.81.132)
```

Host netplan: `/etc/netplan/01-lab.yaml` (mode 600). No gateway on ens3; default
route comes from ens4.

## Progress

| Phase | Status | Notes |
|---|---|---|
| 1. BGP unnumbered underlay, ECMP | ✅ done | `docs/phase-1-2-underlay-evpn.md` |
| 2. EVPN/VXLAN L2 overlay (VLAN 10 / VNI 10) | ✅ done, host01 <-> host02 ping works | same doc |
| 3. Soft-RoCE RDMA tests | ✅ done | `docs/phase-3-soft-roce.md` |
| 4. RoCE QoS (PFC/ECN) + tenant VRF / L3 VNI | ⏳ next | |
| 5. Automation (Ansible/NVUE), lab-as-code (maybe containerlab on a separate VM) | planned | |
| Later options | ideas | EVPN multihoming (ESI-LAG) for a dual-homed host, rail-optimized backend fabric (v2) |

Phase 3 details to remember:
- Soft-RoCE device: `sudo rdma link add rxe0 type rxe netdev ens3` (not persistent;
  re-run after reboot).
- RoCEv2 IPv4 GID index is **1** on both hosts.
- Tests: `ibv_rc_pingpong -d rxe0 -g 1 [server-ip]`, `ib_write_bw -d rxe0 -x 1 [server-ip]`.
- Results: ~74 Mbit/s ping-pong, 9.85 MB/s average write bandwidth, RDMA MTU 1024
  (software RDMA in nested VMs; not representative of real performance).

## Next phase (4): plan

1. **RoCE QoS on Cumulus VX**: PFC and ECN configuration and verification with NVUE.
   Look up the exact commands for Cumulus Linux 5.12 in NVIDIA's docs first. Check
   which QoS features Cumulus VX actually supports, since virtual switches lack some
   hardware features, and say clearly what can't be demonstrated in VX.
2. **Tenant VRF with L3 VNI** (symmetric EVPN routing / multi-tenancy). The NCP-AIN exam
   lists "Configure multi-tenancy BGP-EVPN to isolate tenant workloads". Note: an L3 VNI
   must not use the same ID as an L2 VNI.
3. Check the fabric MTU (`nv show interface swp1`); VXLAN adds about 50 bytes.
4. Write `docs/phase-4-*.md` in the same style and update `README.md`.

## Reaching the lab from Claude Code

Claude Code must run on the PC that hosts VMware (or be able to SSH into the PNETLab VM
and the hosts' ens4 addresses on the vmnet8 network). Ask me for the current IPs; they
come from DHCP.

## Separate, don't touch

My CCIE lab runs on a different PNETLab instance on Google Cloud. It is not part of
this repo.
