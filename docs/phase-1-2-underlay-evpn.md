# Phase 1 & 2: BGP Unnumbered Underlay + EVPN/VXLAN Overlay

## Goal

Stretch one layer 2 segment (VLAN 10) between two racks over a routed leaf-spine
fabric, without spanning tree, using EVPN as the control plane for VXLAN.

Result: `host01 (10.1.10.101)` pings `host02 (10.1.10.102)` across the fabric. ✅

## How it fits together

| Layer | In this lab | Job |
|---|---|---|
| Underlay | eBGP unnumbered leaf <-> spine, loopbacks advertised | Make VTEP loopbacks reachable, ECMP over both spines |
| Overlay control plane | EVPN (`l2vpn-evpn` address family) on the same BGP sessions | Tell each VTEP which MACs/VNIs live behind which VTEP |
| Overlay data plane | VXLAN, VLAN 10 <-> VNI 10 on the leaves | Carry the hosts' Ethernet frames across the IP fabric |

- **The hosts don't know VXLAN exists.** They send normal Ethernet frames. The
  leaves are the VTEPs: they encapsulate on the way in and decapsulate on the way out.
- **The spines are not VTEPs.** They route on the outer IP header only and relay
  EVPN routes between the leaves, like a P router in an MPLS network.
- **EVPN reuses the underlay BGP sessions.** Enabling the `l2vpn-evpn` address
  family was enough; no new peerings were needed.

### Life of a ping (host01 -> host02)

1. host01 ARPs for 10.1.10.102. leaf01 already knows host02's MAC/IP from an
   EVPN type-2 route, so ARP suppression lets leaf01 answer locally.
2. host01 sends the ICMP frame to host02's MAC. leaf01 finds that MAC behind VTEP
   10.10.10.2 in VNI 10.
3. leaf01 encapsulates: original frame -> VXLAN header (VNI 10) -> UDP (4789) ->
   outer IP 10.10.10.1 -> 10.10.10.2.
4. A spine routes the packet on the outer IP only (one of two ECMP paths).
5. leaf02 decapsulates and delivers the original frame on swp3 to host02.

## Configuration (NVUE)

### Underlay: leaf01 (leaf02: `.2`, AS 65102)

```bash
nv set system hostname leaf01
nv set interface lo ip address 10.10.10.1/32
nv set router bgp autonomous-system 65101
nv set router bgp router-id 10.10.10.1
nv set vrf default router bgp neighbor swp1 remote-as external
nv set vrf default router bgp neighbor swp2 remote-as external
nv set vrf default router bgp address-family ipv4-unicast network 10.10.10.1/32
nv config apply
```

### Underlay: spine01 (spine02: `.102`, same AS 65199)

```bash
nv set system hostname spine01
nv set interface lo ip address 10.10.10.101/32
nv set router bgp autonomous-system 65199
nv set router bgp router-id 10.10.10.101
nv set vrf default router bgp neighbor swp1 remote-as external
nv set vrf default router bgp neighbor swp2 remote-as external
nv set vrf default router bgp address-family ipv4-unicast network 10.10.10.101/32
nv config apply
```

### Overlay: leaf01 (leaf02: VXLAN source `10.10.10.2`)

```bash
nv set evpn enable on
nv set vrf default router bgp address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp1 address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp2 address-family l2vpn-evpn enable on
nv set nve vxlan source address 10.10.10.1
nv set bridge domain br_default vlan 10 vni 10
nv set interface swp3 bridge domain br_default access 10
nv config apply
```

### Overlay: spines (EVPN route exchange only, no VXLAN)

```bash
nv set vrf default router bgp address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp1 address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp2 address-family l2vpn-evpn enable on
nv config apply
```

### Hosts: netplan (host02 uses `10.1.10.102/24`)

```yaml
network:
  version: 2
  ethernets:
    ens3:                      # data NIC -> leaf swp3 (VLAN 10)
      addresses: [10.1.10.101/24]
    ens4:                      # mgmt NIC -> Cloud0
      dhcp4: true
```

No gateway on the data NIC: VLAN 10 is a stretched layer 2 segment, and the
default route comes from the management NIC.

## Verification

```bash
sudo vtysh -c "show bgp summary"                          # underlay sessions
sudo vtysh -c "show ip route bgp"                         # remote loopback via both spines (ECMP)
sudo vtysh -c "show bgp l2vpn evpn summary"               # EVPN sessions
sudo vtysh -c "show evpn vni"                             # VNI 10 and remote VTEP
sudo vtysh -c "show bgp l2vpn evpn route type macip"      # type-2 routes
sudo vtysh -c "show bgp l2vpn evpn route type multicast"  # type-3 routes
sudo tcpdump -ni swp1 udp port 4789 -c 5                  # on a spine: VXLAN on the wire
```

## Problems I hit and how I fixed them

| Symptom | Cause | Fix |
|---|---|---|
| Cumulus VX froze; console showed `Out of memory: Killed process` | Node created with too little RAM. NVIDIA docs: Cumulus VX 5.0+ requires 2 GB RAM and 2 vCPUs | Set 2 vCPU / 4 GB per switch |
| Telnet console blank, VNC works | No login prompt on the serial port | `sudo systemctl enable --now serial-getty@ttyS0.service` |
| BGP Established but leaf-to-leaf loopback ping failed | Both leaves configured with AS 65101. eBGP loop prevention: leaf02 rejected routes with its own AS in the AS path | Unique ASN per leaf (65101 / 65102) |

## Food for thought

**1. Why don't the spines need VXLAN configuration?**
They only route on the outer IP header between VTEP loopbacks and never look
inside the packet, like a P router in MPLS. For EVPN they relay routes between
leaves but install no VXLAN forwarding state.

**2. What do EVPN route types 2 and 3 do?**
Type-3 (inclusive multicast) tells other VTEPs "I have this VNI", which builds the
list of VTEPs to send BUM traffic to. Type-2 (MAC/IP) advertises which MAC (and IP)
addresses are behind a VTEP.

**3. Why does EVPN scale better than flood-and-learn VXLAN?**
Plain VXLAN has no control plane and learns MACs by flooding traffic. EVPN learns
MACs and IPs through BGP instead, so:
- less flooding across the fabric (and ARP suppression on top);
- BGP is proven at very large scale, with incremental updates and route policy;
- route distinguishers and route targets give multi-tenancy;
- MAC moves are handled by the control plane.

**4. How does ARP suppression work?**
The local VTEP answers ARP requests on behalf of remote hosts it has learned through
EVPN type-2 routes, so the ARP broadcast doesn't cross the fabric. If the VTEP has
no entry yet, the ARP request is flooded as BUM traffic to the VTEPs in the VNI's
flood list (built from type-3 routes). BGP tells the VTEP *where* to send it; the
ARP packet itself still travels in the data plane over VXLAN.

**5. Why does VXLAN need a larger underlay MTU?**
VXLAN adds about 50 bytes (outer Ethernet, IP, UDP and VXLAN headers), so a
1500-byte host frame needs more than 1500 bytes on fabric links. Fabrics normally
use jumbo frames (about 9216) on switch links.

**6. Underlay vs overlay: what breaks if each fails?**
- Underlay failure: VTEP loopbacks become unreachable, so tunnels fail. In this
  design EVPN rides on the same BGP sessions, so losing a leaf-spine session
  removes both underlay and EVPN routes over that path; ECMP via the other spine
  keeps traffic flowing.
- Overlay failure (EVPN not enabled, VNI mismatch, wrong VXLAN source): the
  loopbacks still ping, but hosts can't reach each other.
- Troubleshooting order: loopback ping -> BGP sessions -> EVPN sessions -> VNI and
  remote VTEP -> MAC table.
