# Lab 3-3: DHCP Server in Packet Tracer

**Goal:** Set up a DHCP server (DHCP-01) on the Mgmt VLAN so every PC/laptop on every VLAN gets its IP automatically, using `ip helper-address` on East-Core-Switch-01 to relay requests.

## My addressing (from Lab 2-1 subnet table)

| VLAN | Name | Subnet | Gateway (East-Core) | Mask |
|---|---|---|---|---|
| 1 | Management | 10.34.100.0/24 | 10.34.100.1 | 255.255.255.0 |
| 100 | FacStaff | 10.34.1.0/24 | 10.34.1.1 | 255.255.255.0 |
| 110 | Student | 10.34.2.0/23 | 10.34.2.1 | 255.255.254.0 |
| 130 | Lab1 | 10.34.12.0/26 | 10.34.12.1 | 255.255.255.192 |
| 140 | Lab2 | 10.34.12.64/26 | 10.34.12.65 | 255.255.255.192 |

**DHCP-01 server:** 10.34.100.2 / 255.255.255.0, gateway 10.34.100.1, plugged into East-Core-Switch-01 Fa0/3 (VLAN 1)

## Setting up the DHCP server

1. Server needs a **static** IP first (Desktop -> IP Configuration)
2. Config tab -> Display Name = DHCP-01
3. Services tab -> DHCP -> Service **On**
4. Interface = FastEthernet0

## Creating pools

- Type a Pool Name, fill in Default Gateway, Start IP, Subnet Mask, Max Users -> click **Add**
- To change an existing pool: click it in the list, edit, click **Save**
- DNS and TFTP left at 0.0.0.0
- Start IPs set high (.100 / .20 / .80) so they don't overlap static devices

| Pool | Gateway | Start IP | Mask | Max Users |
|---|---|---|---|---|
| serverPool (VLAN 1) | 10.34.100.1 | 10.34.100.100 | 255.255.255.0 | 50 |
| facstaff | 10.34.1.1 | 10.34.1.100 | 255.255.255.0 | 150 |
| student | 10.34.2.1 | 10.34.2.100 | 255.255.254.0 | 400 |
| lab1 | 10.34.12.1 | 10.34.12.20 | 255.255.255.192 | 40 |
| lab2 | 10.34.12.65 | 10.34.12.80 | 255.255.255.192 | 40 |

## Working with serverPool

- serverPool is the default pool and **can't be deleted**, only edited
- Used it for VLAN 1 (Management): changed start address to .100 and clicked **Save** (not Add)
- Tested it by plugging a PC into East-Core-Switch-01 Fa0/4 (VLAN 1) and setting it to DHCP -> got 10.34.100.100

## ip helper-address (DHCP relay)

DHCP requests are broadcasts, and broadcasts don't cross a router. The helper address tells the router (East-Core-Switch-01) to forward DHCP requests from each VLAN to the DHCP server.

```
enable
conf t
interface vlan 100
 ip helper-address 10.34.100.2
interface vlan 110
 ip helper-address 10.34.100.2
interface vlan 130
 ip helper-address 10.34.100.2
interface vlan 140
 ip helper-address 10.34.100.2
end
copy run start
```

VLAN 1 doesn't need it because the server is on VLAN 1 already.

## Issues I ran into + fixes

- **Opened the wrong .pkt file:** my NET-330-works.pkt file showed Vlan1 as unassigned and had no server. That was my Lab 2-1 file, not my Lab Prep. The Lab Prep work was in NET-330-Module3-Subnet_starter-file.pkt.
- **Server subnet mask was wrong:** DHCP-01 had 255.0.0.0 instead of 255.255.255.0. Fixed it to match the Management /24.
- **PCs got 169.254.x.x (APIPA) / "DHCP failed":** the ip helper-address lines weren't on East-Core yet, so DHCP requests from VLAN 100 never reached the server. After adding them, the PCs got addresses on their next retry.
- **`show run interface vlan 100` gives "Invalid input" in Packet Tracer:** PT doesn't support it. Use `show running-config` and scroll instead.

## Testing

- Switched all 15 PCs/laptops to DHCP (Desktop -> IP Configuration -> DHCP)
- From FacStaff-01, pinged the server (10.34.100.2), a Student laptop (10.34.2.100), Lab1 (10.34.12.20), and Lab2-01 (10.34.12.80): all replied
- 169.254.x.x address = DHCP failed -> check helper-address, port VLAN, and that the DHCP service is On
