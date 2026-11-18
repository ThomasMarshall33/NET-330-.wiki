# Lab 9-2: BGP Configuration Quick Reference

## What BGP does
BGP routes **between** organizations. Each organization is an **Autonomous System (AS)** with its own number. Inside an AS you use an IGP like OSPF. Between ASes you use BGP.

- Routes learned through BGP show as **`B`** in `show ip route`
- eBGP admin distance: **20** (iBGP is 200)
- BGP does **not** discover neighbors automatically. You name every peer by hand.

| AS | Organization | Router |
|---|---|---|
| 3033 | Foster 202 Co. | BTV-Router (edge) |
| 1010 | Vermont ISP | Vermont-ISP |
| 2054 | Pacific ISP | Pacific-ISP |
| 34908 | Partner Co. | Partner-Co |
| 5132 | Customer Co. | Customer-Co |

## Step 1: Interfaces first
BGP only works between peers that can already reach each other. Set up and test every link before starting BGP.
```
interface fa0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
interface se0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 64000            ! only on the DCE end (clock icon)
 no shutdown
```
Use `show ip interface brief` to check port names. Ping the router across each link before moving on.

## Step 2: Start BGP with your AS number
```
router bgp <MY-AS>
```

## Step 3: Name each peer
```
neighbor <peer's IP on our shared link> remote-as <PEER's AS>
```
- The IP is the **other** router's address on the link between you.
- `remote-as` is **their** AS, not yours.
- Add one line per directly connected router in a different AS.

## Step 4: Advertise your networks
```
network <network address> mask <SUBNET mask>
```
- BGP uses a **real subnet mask**. OSPF uses a wildcard, so don't mix them up.
  - OSPF: `network 10.15.6.0 0.0.0.255 area 0`
  - BGP: `network 10.15.6.0 mask 255.255.255.0`
- The network must **already be in the routing table** (usually connected). Otherwise BGP won't advertise it.

### Example: Pacific ISP (AS 2054), with three peers
```
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010     ! Vermont ISP
 neighbor 192.168.3.2 remote-as 34908    ! Partner Co
 neighbor 192.168.4.2 remote-as 5132     ! Customer Co
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
```

### Example: stub site (Customer Co, AS 5132)
```
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
```

## Step 5: Connect OSPF and BGP at the edge router
The edge router (BTV-Router) runs **both** protocols, so it has to pass routes each way.

```
ip route 0.0.0.0 0.0.0.0 192.168.2.1     ! 1. default route toward the ISP

router ospf 1
 default-information originate           ! 2. share that default with the OSPF routers

router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1                     ! 3. advertise all internal (OSPF) networks into BGP
```

| Command | Direction | Why |
|---|---|---|
| `ip route 0.0.0.0 0.0.0.0 <ISP>` | Edge router to outside | Anything unknown goes to the ISP |
| `default-information originate` | Edge router to inside | Internal routers learn `O*E2 0.0.0.0` and send outside traffic to the edge |
| `redistribute ospf 1` | Inside to outside | The rest of the world learns the 172.16.x.x networks, so replies can find their way back |

Without `redistribute`, traffic can **leave** but replies can't **return**. Without `default-information originate`, internal routers have no route out.

## Verify
| Command | Look for |
|---|---|
| `show ip bgp summary` | Every neighbor shows a **number** (prefixes received) in the last column. `Active` or `Idle` means it isn't up. |
| `show ip bgp` | The BGP table: every prefix and the AS path to reach it |
| `show ip route` | `B` routes to other ASes. On the edge router you should also see `S* 0.0.0.0/0`. |
| log message | `%BGP-5-ADJCHANGE: neighbor x.x.x.x Up` |
| `ping` across ASes | e.g. Customer PC to 172.16.6.2 (DataCenter) |

## Troubleshooting
- **BGP is slow.** Give it 1–2 minutes after configuring before you decide it's broken.
- **Neighbor stuck in Active or Idle:** the peer IP or `remote-as` is wrong, or the link can't ping. Test with `ping <peer IP>`.
- **`%BGP-3-NOTIFICATION ... 6/0 (unsupported)`:** this happens in Packet Tracer while sessions come up. It's harmless if the neighbor goes back to Up.
- **Network not showing up on other routers:** check the `network` mask. It must exactly match the route in `show ip route`.
- **Ping goes out but no reply:** missing `redistribute ospf 1` (the outside can't find you) or missing `default-information originate` (the inside can't get out).
- **PC can't ping anything:** `ipconfig`. Check the static IP and gateway.
- **`--More--`:** press Space. `terminal length 0` doesn't work in this Packet Tracer version.
- Add a `hostname` to every router so screenshots show which device is which.