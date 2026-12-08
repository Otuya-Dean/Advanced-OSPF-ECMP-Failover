# Advanced Single-Area OSPF — ECMP, Asymmetric Routing and Failover

**Author:** Dean Otuya  
**Environment:** Cisco Packet Tracer  
**Protocol:** OSPFv2 — Area 0

## Project Overview

This hands-on networking project demonstrates the implementation and troubleshooting of a redundant six-router OSPF network. The lab explores equal-cost multipath (ECMP), directional interface costs, asymmetric routing, automatic failover and network recovery.

## Network Topology

![Network topology](Screenshots/01_Network_Topology.png)

The network contains six routers, two end devices and three alternative paths between R1 and R6:

- R1 → R2 → R6
- R1 → R3 → R6
- R1 → R4 → R5 → R6

## IP Addressing Scheme

| Router | Interface | IPv4 address | Prefix |
|---|---|---|---|
| R1 | G0/0 | 10.0.12.2 | /30 |
| R1 | G0/1 | 10.0.13.1 | /30 |
| R1 | G0/2 | 10.0.14.2 | /30 |
| R1 | VLAN1 | 192.168.10.1 | /24 |
| R2 | G0/1 | 10.0.12.1 | /30 |
| R2 | G0/0 | 10.0.26.2 | /30 |
| R3 | G0/0 | 10.0.13.2 | /30 |
| R3 | G0/1 | 10.0.36.2 | /30 |
| R4 | G0/0 | 10.0.14.1 | /30 |
| R4 | G0/1 | 10.0.45.1 | /30 |
| R5 | G0/0 | 10.0.45.2 | /30 |
| R5 | G0/1 | 10.0.56.1 | /30 |
| R6 | G0/0 | 10.0.36.1 | /30 |
| R6 | G0/1 | 10.0.26.1 | /30 |
| R6 | G0/2 | 10.0.56.2 | /30 |
| R6 | VLAN1 | 192.168.60.1 | /24 |

| End device | IP address | Default gateway |
|---|---|---|
| PC0 | 192.168.10.10/24 | 192.168.10.1 |
| PC1 | 192.168.60.10/24 | 192.168.60.1 |

## 1. OSPF Configuration and Neighbor Verification

OSPF process 1 was configured in Area 0, with unique router IDs and a consistent reference bandwidth of 10,000 Mbps. LAN-facing interfaces were configured as passive interfaces while their networks remained advertised.

Example configuration on R1:

```cisco
router ospf 1
 router-id 1.1.1.1
 passive-interface Vlan1
 auto-cost reference-bandwidth 10000
 network 10.0.14.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
```

R1 successfully established FULL adjacencies with R2, R3 and R4.

![OSPF configuration and neighbors](Screenshots/02_OSPF_Configuration_and_Neighbors.png)

## 2. OSPF Cost and ECMP

OSPF interface cost is calculated using reference bandwidth divided by interface bandwidth, unless manually overridden.

- Gigabit Ethernet: 10,000 / 1,000 = 10
- LAN SVI (100 Mbps): 10,000 / 100 = 100

| Path from R1 to destination LAN | Cumulative cost | Baseline selection |
|---|---:|---|
| R1 → R2 → R6 | 10 + 10 + 100 = 120 | Installed |
| R1 → R3 → R6 | 10 + 10 + 100 = 120 | Installed |
| R1 → R4 → R5 → R6 | 10 + 10 + 10 + 100 = 130 | Alternative |

R1 installed two equal-cost next hops for 192.168.60.0/24: 10.0.12.1 and 10.0.13.2, both with administrative distance 110 and metric 120.

![ECMP and interface cost](Screenshots/03_OSPF_ECMP_and_Interface_Cost.png)

## 3. Manual Cost Manipulation

The outgoing OSPF cost on R1 G0/1 was increased from 10 to 50:

```cisco
interface GigabitEthernet0/1
 ip ospf cost 50
```

The path through R3 increased to 160, leaving the route through R2 as the preferred path with metric 120. The alternative path through R4 and R5 retained metric 130.

![Manual cost manipulation](Screenshots/04_OSPF_Manual_Cost_Manipulation.png)

## 4. Asymmetric Routing and Connectivity

The outgoing cost on R6 G0/1 was also increased to 50, causing R6 to prefer R3 for return traffic.

- Forward: PC0 → R1 → R2 → R6 → PC1
- Reverse: PC1 → R6 → R3 → R1 → PC0

Traceroute verified the different paths. A ping from PC0 to PC1 returned four successful replies with 0% packet loss. Traceroute response addresses can belong to a different interface on the responding router; the interface assignments and routing table were checked to validate the path.

![Forward traceroute and ping](Screenshots/05A_Asymmetric_Routing_Forward.png)

![Reverse traceroute](Screenshots/05B_Asymmetric_Routing_Reverse.png)

## 5. Network Failover

With the manual costs still in place, the R1–R2 link was intentionally disabled:

```cisco
interface GigabitEthernet0/0
 shutdown
```

R1 detected the adjacency loss and reconverged to the alternative path through R4 and R5. The destination route changed to next hop 10.0.14.1 through G0/2 with metric 130.

![OSPF network failover](Screenshots/06_OSPF_Network_Failover.png)

## 6. Network Recovery

The failed interface was restored and the temporary cost overrides were removed.

On R1:

```cisco
interface GigabitEthernet0/0
 no shutdown
interface GigabitEthernet0/1
 no ip ospf cost
```

On R6:

```cisco
interface GigabitEthernet0/1
 no ip ospf cost
```

The R1–R2 adjacency returned to FULL, and both edge routers restored their equal-cost routes with metric 120.

![R1 recovery](Screenshots/07A_OSPF_Recovery_R1.png)

![R6 recovery](Screenshots/07B_OSPF_Recovery_R6.png)

## Verification Commands

```cisco
show ip interface brief
show running-config | section router ospf
show ip ospf neighbor
show ip ospf interface g0/1
show ip route ospf
show ip route 192.168.60.0
```

End-device testing used `ping` and `tracert`.

## Results

| Test | Outcome |
|---|---|
| OSPF neighbor formation | Passed |
| Equal-cost route installation | Passed |
| Manual cost manipulation | Passed |
| Asymmetric routing | Passed |
| End-to-end connectivity | Passed — 0% packet loss in verified test |
| Alternative route selection after link failure | Passed |
| Adjacency and ECMP recovery | Passed |

## Skills Demonstrated

- IPv4 addressing and subnetting
- Cisco IOS configuration and troubleshooting
- OSPFv2 single-area routing
- Reference bandwidth and cumulative metric calculation
- ECMP and directional path selection
- Routing redundancy, failover and reconvergence
- Connectivity validation and technical documentation

## Lab File

Open `Advanced_OSPF_ECMP_Failover.pkt` in Cisco Packet Tracer to explore the network and reproduce the tests.
