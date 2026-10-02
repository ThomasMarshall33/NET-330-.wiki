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
| `ip routing` | Turns on Layer 3 routing on the 3650 so it can route between VLANs |
| `vlan <#>` / `name` | Creates a VLAN and gives it a name |
| `interface vlan <#>` + `ip address` | Gives the 3650 an IP in that VLAN; this IP is the VLAN's default gateway |
| `switchport trunk encapsulation dot1q` | Sets the trunk tagging type; needed on the 3650 before trunk mode (2960 skips it) |
| `switchport mode trunk` | Makes the port a trunk that carries all VLANs over one cable |
| `switchport mode access` / `switchport access vlan <#>` | Makes the port an access port and puts it in one VLAN (where PCs plug in) |
| `interface range fa0/1 - 12` | Configures a group of ports at once |
| `no shutdown` | Turns an interface on |
| `copy run start` | Saves the running config so it survives a reboot |
| `show vlan brief` | Lists VLANs and which access ports are in each |
| `show interfaces trunk` | Shows which ports are trunking and which VLANs they carry |
| `show ip interface brief` | Shows interface IPs and up/down status |

## How it works (my words)

It starts with the 3650, which connects it all together. It has all the VLANs on it (East, West and Central). The trunk ports are the connection points from the edge switches to the 3650. The trunks carry all the VLANs over one cable, and each packet gets tagged with its VLAN number so the 3650 knows which network it came from.

On the edge switches, access ports put each PC into its VLAN based on which port it is plugged into (Fa0/1-12 = Clinic, Fa0/13-24 = Admin). The 3650 also routes between the VLANs: each VLAN interface (like 192.168.10.1) is the default gateway for that VLAN, so when West Clinic pings East Admin, the packet goes up the West trunk to the 3650, gets routed to VLAN 310, and comes down the East trunk.

## Issues I ran into + fixes

- **Initial configuration dialog:** a fresh switch asks "Would you like to enter the initial configuration dialog?" Answer `no` and configure from the CLI.
- **Admin PCs on the wrong ports:** Admin PCs couldn't reach their gateway because they were cabled to ports in the Clinic VLAN. Found it by checking which port each cable was on against `show vlan brief`. Fixed by moving Admin PCs to Fa0/13 (VLAN 110/210/310) and Clinic PCs to Fa0/1.
- **West Clinic couldn't ping East Admin:** narrowed it down hop by hop from West Clinic: `ping 192.168.10.1` (own gateway) worked, `ping 192.168.31.1` (East Admin gateway) worked, `ping 192.168.31.10` failed. So the 3650 routing was fine and the problem was on the East Admin side. Fix: the East Admin PC (PC5) was cabled to the wrong switch port, so it was not in VLAN 310. Moved the cable to Fa0/13 on East-SW and the ping worked.

## Testing
- From West Clinic: `ping 192.168.31.10` -> replies = success
- Troubleshoot hop by hop: own gateway -> far gateway -> far PC
