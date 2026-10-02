# Lab 4-1: Small Enterprise Lab (Packet Tracer)

**Goal:** One 3650 multilayer switch routing between 6 VLANs on 3 edge switches (West, Central, East). West Clinic PC must ping East Admin PC.
## Topology

| Device | Role | Uplink |
|---|---|---|
| 3650-24PS (Core-MLS) | Core / router for all VLANs | Gi1/0/1-3 (trunks) |
| West-SW (2960) | West edge | Gi0/1 -> 3650 Gi1/0/1 |
| Central-SW (2960) | Central edge | Gi0/1 -> 3650 Gi1/0/2 |
| East-SW (2960) | East edge | Gi0/1 -> 3650 Gi1/0/3 |

Clinic PCs -> edge switch **Fa0/1**. Admin PCs -> edge switch **Fa0/13**.

## VLAN / IP table

| VLAN | Name | Network | Gateway (3650) | PC IP |
|---|---|---|---|---|
| 100 | West-Clinic | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 |
| 110 | West-Admin | 192.168.11.0/24 | 192.168.11.1 | 192.168.11.10 |
| 200 | Central-Clinic | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10 |
| 210 | Central-Admin | 192.168.21.0/24 | 192.168.21.1 | 192.168.21.10 |
| 300 | East-Clinic | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 |
| 310 | East-Admin | 192.168.31.0/24 | 192.168.31.1 | 192.168.31.10 |
| 50 | Backbone (future) | 192.168.50.0/24 | - | - |

## 3650 config

```
enable
conf t
hostname Core-MLS
ip routing
vlan 100
 name West-Clinic
! ...repeat for 110, 200, 210, 300, 310, 50
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
! ...repeat for each VLAN
interface range gi1/0/1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
end
copy run start
```

## Edge switch config (West example)

```
enable
conf t
hostname West-SW
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
interface range fa0/1 - 12
 switchport mode access
 switchport access vlan 100
interface range fa0/13 - 24
 switchport mode access
 switchport access vlan 110
interface gi0/1
 switchport mode trunk
end
copy run start
```

Central = VLAN 200/210, East = VLAN 300/310.

## Command quick reference

| Command | What it does |
|---|---|
| `ip routing` | TODO: in my own words |
| `vlan <#>` / `name` | TODO |
| `interface vlan <#>` + `ip address` | TODO |
| `switchport trunk encapsulation dot1q` | TODO |
| `switchport mode trunk` | TODO |
| `switchport mode access` / `switchport access vlan` | TODO |
| `interface range` | TODO |
| `copy run start` | TODO |
| `show vlan brief` | TODO |
| `show interfaces trunk` | TODO |
| `show ip interface brief` | TODO |

## How it works (my words)

TODO: explain VLANs, access vs trunk ports, and why the 3650 is the gateway.

## Issues I ran into + fixes

- TODO: initial configuration dialog
- TODO: Admin PCs on wrong ports - how I found it and fixed it
- TODO: West Clinic couldn't ping East Admin - how I narrowed it down (10.1 -> 31.1 -> 31.10) and what fixed it

## Testing
- From West Clinic: `ping 192.168.31.10` -> replies = success
- Troubleshoot hop by hop: own gateway -> far gateway -> far PC
