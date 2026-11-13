# NAT / PAT Quick Reference

## 1. NAT Interfaces (needed for ALL NAT types)
Tell the router which side is private and which side is public:
```
interface Fa0/0          ! faces the private LAN
 ip nat inside
interface Fa0/1          ! faces the ISP / Internet
 ip nat outside
```
- NAT only translates traffic that crosses from an `inside` interface to an `outside` one.
- Most common mistake: forgetting one of these, which leaves the NAT table empty.

## 2. Static NAT (one-to-one)
Use it when an internal server must be reachable from outside on a fixed public IP.
```
ip nat inside source static <private IP> <public IP>
```
Example (Lab 6-3: Pub Web Server reachable from the BT server):
```
ip nat inside source static 192.168.7.20 219.93.144.80
```
- Outside users connect to 219.93.144.80, and the router forwards the traffic to 192.168.7.20.
- The mapping is permanent, so it shows in `show ip nat translations` even when there's no traffic (`---` in the Pro column).

## 3. PAT / NAT Overload (many-to-one)
Lets many private hosts share ONE public IP. Connections are told apart by port number.
```
ip nat pool <NAME> <start IP> <end IP> netmask <mask>
access-list 1 permit <private network> <wildcard>
ip nat inside source list 1 pool <NAME> overload
```
Example (two internal networks sharing 219.93.144.100):
```
ip nat pool champlain 219.93.144.100 219.93.144.100 netmask 255.255.255.0
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
ip nat inside source list 1 pool champlain overload
```
| Piece | Meaning |
|---|---|
| `ip nat pool` | The public IP(s) to translate to. Start = end means a pool of 1 IP. |
| `access-list 1 permit` | WHO is allowed to be translated. Add one line per network. Uses a wildcard mask (0.0.0.255 = /24). |
| `overload` | Turns NAT into PAT, so up to ~64,000 sessions share one IP using unique ports. |

Shortcut: to use the router's own outside IP instead of a pool:
`ip nat inside source list 1 interface Fa0/1 overload`

## 4. Verify / Troubleshoot
| Command | Use |
|---|---|
| `show ip nat translations` | NAT table: Inside local (private) maps to Inside global (public). Generate traffic (ping) first! |
| `show ip nat statistics` | Hits/misses, which interfaces are inside/outside |
| `show ip route` | Make sure the NAT router has routes BACK to the internal networks |
| `clear ip nat translation *` | Wipe dynamic entries |

Troubleshooting checklist:
- NAT table empty: check `ip nat inside`/`outside`, and that the ACL matches the host's network.
- Ping times out: check the NAT router's routes to internal LANs, and the gateways on the PCs.
- ICMP entries expire after about 60 seconds, so check the table right after pinging.
- The pool or static IP must be in the outside subnet but not already used by an interface.

## 5. Packet Tracer: Simulation Mode & Protocol Filters
Lets you watch packets move hop by hop and inspect them.
1. Click **Simulation** (bottom-right, next to Realtime).
2. **Edit Filters**: uncheck everything except the protocol you care about (e.g., **ICMP** or **HTTP**). This hides background noise like ARP, CDP and STP.
3. Generate traffic: ping from a PC, or use the **Add Simple PDU** (envelope) tool and click the source, then the destination.
4. Press **Capture/Forward** (step) or **Play** to move the packets.
5. Click an envelope or an Event List entry to open **PDU Information**. It shows the OSI layers in and out of each device.

NAT tip: step a ping through the NAT router and compare the IP header on the inbound side (source = 192.168.x.x) with the outbound side (source = public IP). That shows the translation happening.