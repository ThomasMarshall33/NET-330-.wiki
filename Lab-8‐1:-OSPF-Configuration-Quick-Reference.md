# Lab 8-1: OSPF Configuration Quick Reference

## What OSPF does
OSPF is a link-state routing protocol. Each router shares the networks it is directly connected to, and every router builds its own routing table from that. No static routes needed.

- Routes learned through OSPF show as **`O`** in `show ip route`
- Default admin distance: **110**
- All routers in these labs use **area 0** (the backbone)

## Step 1 – Figure out which port goes where
Don't guess interface names. Bring the ports up, then ask CDP:
```
enable
conf t
interface range g0/0 - 2
 no shutdown
end
show cdp neighbors
```
- The **Local Intrfce** column is my port. **Device ID** is who's on the other end.
- CDP only sees a neighbor once **both ends** are `no shutdown`. Wait about 60 seconds.
- Packet Tracer: Options → Preferences → **Always Show Port Labels** puts port names on the diagram.
- `show ip interface brief` lists every port with its IP and up/down status.

## Step 2 – Address the interfaces
```
conf t
hostname <MyName-RouterName>
interface g0/0
 ip address 10.1.1.21 255.255.255.252
 no shutdown
```
- Router-to-router links are **/30** (255.255.255.252), which gives 2 usable IPs.
- The "router acting as gateway" gets the **first** usable IP, and the other router gets the second.
- LAN side: the router gets `.1` and is the PCs' default gateway.
- **Serial links:** the end with the clock icon is DCE and needs `clock rate 64000`.

## Step 3 – Turn on OSPF
```
router ospf 1
 network <network-address> <wildcard-mask> area 0
```
Add one `network` line for **every directly connected network** on that router.

### Wildcard mask = 255.255.255.255 − subnet mask
| Subnet mask | CIDR | Wildcard |
|---|---|---|
| 255.255.255.0 | /24 | 0.0.0.255 |
| 255.255.255.248 | /29 | 0.0.0.7 |
| 255.255.255.252 | /30 | 0.0.0.3 |

Example (DataCenter router with 3 links):
```
router ospf 1
 network 10.1.1.0 0.0.0.7 area 0
 network 10.1.1.20 0.0.0.3 area 0
 network 10.1.1.32 0.0.0.3 area 0
end
wr
```

## Multi-layer switch (3560) – used in 9-1
On an MLS the IP goes on the **VLAN**, not on the physical port.
```
ip routing                      ! turn routing ON (needed on an MLS)
vlan 5
 name Users
interface fa0/2
 switchport mode access
 switchport access vlan 5       ! put the port in the VLAN
interface vlan 5
 ip address 172.16.5.1 255.255.255.0   ! SVI = gateway for that VLAN
 no shutdown
router ospf 1
 network 172.16.5.0 0.0.0.255 area 0
```

## Step 4 – Hosts
PC → Desktop → IP Configuration → **Static**: IP, mask, and gateway (the router's LAN IP).

## Verify
| Command | Look for |
|---|---|
| `show ip ospf neighbor` | Each neighbor in **FULL** state |
| `show ip route` | `O` routes to the remote networks |
| log message | `%OSPF-5-ADJCHG ... LOADING to FULL` |
| `ping` from a PC | Replies. The first one timing out is normal (ARP). |

## Troubleshooting (things that actually broke)
- **Ping times out but routers look fine:** run `ipconfig` on the PC. Mine was **0.0.0.0** because I hadn't set the IP yet.
- **Routes missing right after config:** OSPF needs time. Wait 30–60 seconds and run `show ip route` again.
- **Ping fails partway:** ping one hop at a time (gateway → next router → remote LAN → remote PC). The first failure shows where the break is.
- **Red triangles on links:** that interface is still shut down or has no IP.
- **`% Invalid input` on `conf t`:** I was at the `>` prompt. Type `enable` first.
- **`--More--` in output:** press **Space**. `terminal length 0` doesn't work in this Packet Tracer version.
- **MLS VLAN routes missing:** check `show run | include ip routing`.