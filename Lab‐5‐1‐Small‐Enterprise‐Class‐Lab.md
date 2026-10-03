# Lab 5-1: Small Enterprise-Class Lab (Packet Tracer)

**Goal:** Design and build a small enterprise network for a community healthcare facility: subnet 10.20.0.0/16, route between VLANs on a 3650, hand out IPs with DHCP, and resolve names with DNS.

## Subnet design

Rule: hosts needed + 2 (network + broadcast) -> pick the smallest block that fits. Assign the **biggest subnets first** so blocks line up with no gaps.

- 300 hosts -> /23 (255.255.254.0) = 510 usable
- 150 hosts -> /24 (255.255.255.0) = 254 usable

| VLAN | Name | Hosts | Network | Mask | Gateway | DHCP Pool |
|---|---|---|---|---|---|---|
| 1 | Default (Servers) | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 | 10.20.6.100 - .199 |
| 10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 | 10.20.0.10 - 10.20.1.53 |
| 20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 | 10.20.2.10 - 10.20.3.53 |
| 30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 | 10.20.4.10 - 10.20.5.53 |
| 40 | Counseling | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 | 10.20.7.10 - .159 |

Static servers: DHCP **10.20.6.2**, DNS **10.20.6.3**

## Topology

| Layer | Device | Connects to |
|---|---|---|
| Border | Hospital-Router (3650) | Gi1/0/1 North-Core, Gi1/0/2 South-Core, Gi1/0/3 Data-Center-Core |
| Core | North-Core (2960) | Fa0/1 Router, Fa0/2 North-Wing |
| Core | South-Core (2960) | Fa0/1 Router, Fa0/2 South-Wing, Fa0/3 Counseling |
| Core | Data-Center-Core (2960) | Fa0/1 Router, DHCP + DNS servers (VLAN 1 only) |
| Edge | North-Wing / South-Wing / Counseling (2960) | Fa0/1 trunk up to core |

Edge port plan (North/South Wing): Fa0/2-7 Clinic (6), Fa0/8-11 Visitor (4), Fa0/12-17 Office (6). Counseling: Fa0/2-24 VLAN 40.

## Router config (Hospital-Router)

```
ip routing
interface vlan 1
 ip address 10.20.6.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 10.20.0.1 255.255.254.0
 ip helper-address 10.20.6.2
 no shutdown
! same pattern for vlan 20, 30, 40
interface range gi1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface gi1/0/3
 switchport mode access
 switchport access vlan 1
```

- VLAN 1 is shut down by default on the router -> needs `no shutdown`
- Data-Center-Core link doesn't need a trunk since it only carries VLAN 1

## Edge switch config (North-Wing example)

```
vlan 10
 name CLINIC
! vlan 20 VISITOR, 30 OFFICE, 40 COUNSELING
interface fa0/1
 switchport mode trunk
interface range fa0/2 - 7
 switchport mode access
 switchport access vlan 10
interface range fa0/8 - 11
 switchport mode access
 switchport access vlan 20
interface range fa0/12 - 17
 switchport mode access
 switchport access vlan 30
```

## DHCP + DNS servers

- **DHCP (10.20.6.2):** Services -> DHCP On, one pool per VLAN (gateway, start IP, mask, max users). Put **10.20.6.3 as DNS** in every pool so clients get DNS automatically.
- **DNS (10.20.6.3):** Services -> DNS On, A records:
  - ns.twelve.com -> 10.20.6.3
  - dhcp.twelve.com -> 10.20.6.2

## Packet Tracer notes

- Set **Options -> Preferences -> Miscellaneous -> Auto File Backup = 1 minute**, then save once so it starts
- The 3650 ships with no power supply -> Physical tab, drag in AC-POWER-SUPPLY
- Switch-to-switch links show as dashed lines (crossover), which is correct
- Packet Tracer saves into **Cisco Packet Tracer 8.1.1/saves** by default, not Downloads

## Commands to check config and status

| Command | Use it to |
|---|---|
| `show cdp neighbors` | See which local port connects to which device (great for mapping cabling) |
| `show vlan brief` | See VLANs and which access ports are in each; trunk ports don't show up |
| `show interfaces trunk` | Confirm trunks are up and carrying the VLANs |
| `show ip interface brief` | Check VLAN interface IPs and up/down status |
| `ipconfig` (PC) | Confirm the PC got a DHCP address (169.254.x.x = DHCP failed) |
| `ping` (PC) | Test reachability across subnets |
| `nslookup <name>` (PC) | Test DNS resolution |

## Issues I ran into + fixes

- **Every command failed with "Invalid input" on South-Wing:** the prompt was `South-Wing>` (user mode), so `enable` never ran and nothing after it worked. Fix: type `enable` by itself, confirm the prompt shows `#`, then `conf t` and paste. Always check for `(config)#` before pasting.
- **Trunk command aborted on the router:** `interface range gi1/0/1 - 2` + `switchport trunk encapsulation dot1q` failed. The ports were already trunks from earlier work. Checked with `show interfaces trunk` and they were listed, so nothing else needed.
- **Couldn't find my .pkt file:** it was saved in the Packet Tracer saves folder, not Downloads.
- Put `ip helper-address` on the router VLAN interfaces up front this time, so no APIPA (169.254) problems like in Lab 3-3.

## Testing

- PC0 (North-Wing, Clinic) got **10.20.0.12** from DHCP
- PC0 -> PC2 (Counseling, 10.20.7.11): 4/4 replies (TTL 127 = went through the router)
- PC0 -> PC1 (South-Wing, 10.20.0.11): 4/4 replies
- `nslookup dhcp.twelve.com` -> 10.20.6.2, answered by DNS server 10.20.6.3
