# AI Data Center Fabric Network Lab

Hands-on lab for building an NVIDIA-aligned data center fabric: a BGP unnumbered
leaf-spine underlay, an EVPN/VXLAN overlay, and (next) RDMA over Converged Ethernet
(RoCE) between hosts. Built to prepare for the **NVIDIA-Certified Professional:
AI Networking (NCP-AIN)** exam and to practise current data center networking.

> Status: Phase 1 (underlay) ✅ · Phase 2 (EVPN/VXLAN L2 overlay) ✅ · Phase 3 (Soft-RoCE) ✅ · Phase 4 (RoCE QoS, tenant VRF) ⏳

## Environment

| Item | Detail |
|---|---|
| Emulator | PNETLab 8 (VMware Workstation) |
| Switches | NVIDIA Cumulus VX 5.12 (NVUE), 2 vCPU / 4 GB RAM each |
| Hosts | Ubuntu Server 24.04 LTS, 2 vCPU / 2 GB RAM each |

Vendor images are not included in this repository; only configuration and notes.

## Topology

```
     spine01 (AS 65199)        spine02 (AS 65199)
     lo 10.10.10.101           lo 10.10.10.102
       swp1   swp2               swp1   swp2
        |       \               /       |
        |        \_____   _____/        |
        |              \ /              |
        |         ______X______         |
        |        /             \        |
       swp1   swp2             swp1   swp2
     leaf01 (AS 65101)        leaf02 (AS 65102)
     lo 10.10.10.1            lo 10.10.10.2
     VTEP 10.10.10.1          VTEP 10.10.10.2
       swp3                     swp3
        |                        |
     host01 ens3              host02 ens3
     10.1.10.101/24           10.1.10.102/24
            VLAN 10  <->  VNI 10

Management: each host's ens4 -> Management (Cloud0), DHCP
```

## Phases

| Phase | Topic | Notes |
|---|---|---|
| 1 | BGP unnumbered underlay, ECMP | [docs/phase-1-2-underlay-evpn.md](docs/phase-1-2-underlay-evpn.md) |
| 2 | EVPN/VXLAN layer 2 overlay (VNI 10) | [docs/phase-1-2-underlay-evpn.md](docs/phase-1-2-underlay-evpn.md) |
| 3 | Soft-RoCE (rdma_rxe) RDMA tests | [docs/phase-3-soft-roce.md](docs/phase-3-soft-roce.md) |
| 4 | Tenant VRF / L3 VNI, RoCE QoS (PFC/ECN) | planned |
| 5 | Automation (Ansible/NVUE), lab-as-code | planned |

## References

- NVIDIA Cumulus Linux 5.12 documentation: BGP, EVPN basic configuration
- NVIDIA NCP-AIN exam page: topics and recommended reading
- RFC 7348 (VXLAN), RFC 7432 and RFC 8365 (EVPN)
