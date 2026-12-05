# Phase 3: RDMA over Converged Ethernet (Soft-RoCE)

## Goal

Run real RDMA traffic (RoCEv2) between host01 and host02 across the EVPN/VXLAN
fabric from phases 1–2, and understand the RDMA building blocks that AI clusters
rely on.

Result: RDMA ping (`ibv_rc_pingpong`) and RDMA write bandwidth test (`ib_write_bw`)
both succeeded between `10.1.10.101` and `10.1.10.102`. ✅

## What is RDMA?

RDMA (Remote Direct Memory Access) lets one host read or write the memory of another
host directly, without involving the remote operating system or CPU in the data path.

| Idea | Meaning |
|---|---|
| Kernel bypass | The application hands work straight to the NIC; the OS is not in the data path |
| Zero-copy | Data moves from application memory to the wire and into remote application memory without extra copies |
| CPU offload | The NIC handles transport work (ordering, acknowledgements, retransmission) |

Analogy: TCP is a parcel passed through two receptions that repack and unpack it.
RDMA is having a keycard to one specific locker in the other building: the courier
(the NIC) puts the parcel straight into it.

### Building blocks (seen in the test output)

| Concept | In my output | What it is |
|---|---|---|
| Memory Region, RKey, VAddr | `RKey 0x00047b VAddr 0x007d70cab7c000` | Memory registered with the NIC; the remote side needs the RKey ("keycard") and address ("locker") to access it |
| Queue Pair (QP) | `QPN 0x0013` / `QPN 0x0012` | A send queue + receive queue pair; RDMA's equivalent of a connection/socket |
| Completion Queue | (internal) | Where the NIC reports finished work requests |
| PSN | `PSN 0x16879d` | Packet sequence number, for ordering and loss detection |
| Connection type RC | `Connection type : RC` | Reliable Connected: reliable, ordered, one-to-one |
| GID | `::ffff:10.1.10.101` | The RDMA address; for RoCEv2 it is built from the IP address |

### Two kinds of operation

- **Send/Receive (two-sided)**, `ibv_rc_pingpong`: the receiver must post a receive
  buffer first; both sides take part.
- **RDMA Write (one-sided)**, `ib_write_bw`: host02 wrote directly into host01's
  registered memory using host01's RKey and address. host01's CPU and kernel did not
  handle the data.

### RoCEv2 on the wire

`Transport type: IB` + `Link type: Ethernet` = InfiniBand's transport layer carried
over Ethernet. RoCEv2 puts it inside UDP/IP (UDP destination port 4791), which makes
it routable, and in this lab it is then carried inside VXLAN:

```
host02 memory -> rxe0 -> [IB transport | UDP 4791 | IP 10.1.10.102 -> .101]
  -> leaf02 encapsulates: [VXLAN VNI 10 | UDP 4789 | IP 10.10.10.2 -> .1]
  -> spine routes outer IP -> leaf01 decapsulates
  -> host01 rxe0 -> written directly into host01 memory
```

## Setup (both hosts)

Ubuntu Server 24.04 with `rdma-core`, `ibverbs-utils`, `perftest`.

```bash
sudo modprobe rdma_rxe
sudo rdma link add rxe0 type rxe netdev ens3     # data NIC, not the mgmt NIC
rdma link                                         # rxe0/1 state ACTIVE netdev ens3
ibv_devinfo -d rxe0                               # PORT_ACTIVE, link_layer Ethernet
```

`rdma link add` does not persist across reboots; re-run it after a restart.

### Finding the GID index

```bash
for i in $(ls /sys/class/infiniband/rxe0/ports/1/gids/); do
  g=$(cat /sys/class/infiniband/rxe0/ports/1/gids/$i 2>/dev/null)
  t=$(cat /sys/class/infiniband/rxe0/ports/1/gid_attrs/types/$i 2>/dev/null)
  [ "$g" != "0000:0000:0000:0000:0000:0000:0000:0000" ] && echo "index $i  $g  $t"
done
```

```
index 0  fe80:0000:0000:0000:5282:93ff:fe00:0500  RoCE v2   <- IPv6 link-local
index 1  0000:0000:0000:0000:0000:ffff:0a01:0a65  RoCE v2   <- 10.1.10.101 (0a.01.0a.65)
```

Index 1 (the IPv4-mapped GID) is the one to use.

## Tests and results

```bash
# RDMA ping: host01 (server), then host02 (client)
ibv_rc_pingpong -d rxe0 -g 1
ibv_rc_pingpong -d rxe0 -g 1 10.1.10.101

# RDMA write bandwidth: host01 (server), then host02 (client)
ib_write_bw -d rxe0 -x 1
ib_write_bw -d rxe0 -x 1 10.1.10.101
```

| Test | Result |
|---|---|
| `ibv_rc_pingpong` | 8,192,000 bytes in 0.88 s = 74.08 Mbit/s, ~885 µs per iteration |
| `ib_write_bw` (65,536-byte messages, 5,000 iterations) | peak 32.15 MB/s, average 9.85 MB/s |
| RDMA MTU | 1024 bytes (largest RDMA MTU that fits in the 1500-byte Ethernet MTU) |

These numbers are not representative of real RDMA performance: this is software
RDMA (Soft-RoCE) in nested VMs with two layers of encapsulation. Production AI
fabrics run 400–800 Gb/s per port with microsecond-level latency. The point of
this phase is the concepts and the packet path.

## Problems I hit

| Symptom | Cause | Fix |
|---|---|---|
| `ibv_rc_pingpong` used the `fe80::` GID | Passed the GID value to `-g`; it expects the index | `-g 1` |
| Server seemed stuck | Without a server IP, the tool runs as server and waits for the client | Leave it running, start the client |

## Why this matters for AI clusters

- Distributed training splits a model across many GPUs, which constantly exchange
  data (collective operations such as all-reduce).
- With RDMA (and GPUDirect RDMA), NICs read and write GPU memory directly, keeping
  CPUs and extra copies out of the path.
- The whole job waits for the slowest transfer, so consistent low latency matters
  as much as bandwidth.
- RoCE expects a (nearly) lossless network, which is why AI fabrics use PFC and ECN.
  That is the next phase.

## Food for thought

**1. Which two values let host02 write into host01's memory?**
The RKey and the virtual address (VAddr) of host01's registered memory region.

**2. Why didn't host01's CPU handle the data during `ib_write_bw`?**
RDMA Write is one-sided. host01's application registered the memory and shared the
RKey/address once, at setup. After that, host01's NIC receives the RDMA write packets,
checks the RKey and permissions, and writes the data straight into that memory. No
receive buffer is posted, no kernel network stack runs, and no application code runs
on host01 for each transfer.

**3. What does "Transport type: IB, Link type: Ethernet" mean?**
The InfiniBand transport layer is carried over Ethernet: that is RoCE. With RoCEv2
it is inside UDP/IP (port 4791), so it can be routed and, here, carried through VXLAN.

**4. Why does a dropped packet hurt RoCE more than TCP?**
TCP was built for networks that drop packets: it has congestion control and selective
retransmission. RoCE's reliable transport assumes loss is rare, and many NICs recover
by retransmitting a whole run of packets from the lost one onwards (go-back-N). On top
of that, in AI training every GPU waits for the slowest flow, so one drop can stall
the whole job. That is why AI fabrics prevent drops with PFC and ECN.

**5. Why is RoCEv2 routable but RoCEv1 isn't?**
RoCEv1 uses its own Ethertype directly on Ethernet, so it only works inside one layer 2
domain. RoCEv2 runs inside UDP/IP, so normal IP routing (and ECMP) can carry it.
