# IP Addressing Plan

## 1. Overview

This document defines the IPv4 addressing plan for the Enterprise Infrastructure Automation & DevOps Lab.

The network consists of three FRRouting routers deployed using Containerlab and Docker.

The addressing design separates management, loopback, and transit networks.

## 2. Management Network

- Network: 172.20.20.0/24
- Gateway: 172.20.20.1
- Docker network: clab
- Address allocation: Docker IPAM

| Router | Interface | IP Address |
|--------|-----------|------------|
| R1     | eth0      | 172.20.20.2/24 |
| R2     | eth0      | 172.20.20.3/24 |
| R3     | eth0      | 172.20.20.4/24 |

## 3. Loopback Addressing

Address pool: 10.0.0.0/24

| Router | Interface | IP Address |
|--------|-----------|------------|
| R1     | lo        | 10.0.0.1/32 |
| R2     | lo        | 10.0.0.2/32 |
| R3     | lo        | 10.0.0.3/32 |

Loopback addresses will also be used as OSPF Router IDs.

## 4. Transit Network Addressing

Address pool: 10.0.1.0/24

Point-to-point links use /30 subnets.

| Link  | Router | Interface | IP Address  |
|-------|--------|-----------|-------------|
| R1-R2 | R1     | eth1      | 10.0.1.1/30 |
| R1-R2 | R2     | eth1      | 10.0.1.2/30 |
| R2-R3 | R2     | eth2      | 10.0.1.5/30 |
| R2-R3 | R3     | eth1      | 10.0.1.6/30 |

## 5. Subnet Allocation

| Link  | Network     | Broadcast |
|-------|-------------|-----------|
| R1-R2 | 10.0.1.0/30 | 10.0.1.3  |
| R2-R3 | 10.0.1.4/30 | 10.0.1.7  |

## 6. Address Conflict Validation

The following existing networks were checked:

- Docker Default Bridge: 172.17.0.0/16
- Containerlab Management: 172.20.20.0/24
- WSL2 Network: 172.28.224.0/20
- Existing local address: 10.255.255.254/32

Validation commands:

```bash
docker network ls
docker network inspect clab
docker network inspect bridge
ip -4 route show table all
```

Result: No overlapping address ranges were identified within the inspected networks.

## 7. Routing Design

- Routing protocol: OSPFv2
- OSPF Area: 0
- Router IDs: Loopback IPv4 addresses

## 8. Implementation Status

- [x] Network topology deployed
- [x] IP addressing plan designed
- [x] Initial IP conflict validation
- [ ] Loopback configuration
- [ ] Transit interface configuration
- [ ] Direct connectivity verification
- [ ] OSPF configuration
- [ ] End-to-end connectivity verification
