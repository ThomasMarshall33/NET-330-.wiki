# Tech Journal Entry — Lab 2-1 Subnet Design

## Navigating modes on a Cisco switch/router

Cisco IOS has a series of nested modes, and you can always tell which one you're in by the prompt:

- **User EXEC mode** — prompt ends in `>` (e.g. `Switch>`). Very limited, mostly just `show` and basic commands.
- **Privileged EXEC mode** — reached by typing `enable` from user mode. Prompt ends in `#` (e.g. `Switch#`). Full visibility (show commands, etc.) but no config changes yet.
- **Global configuration mode** — reached by typing `configure terminal` from privileged EXEC. Prompt shows `(config)#`. This is where switch-wide settings and VLANs get created.
- **Interface configuration mode** — reached from global config with `interface fastEthernet0/1` (or whatever interface). Prompt shows `(config-if)#`. Settings here apply to that one port.
- **Interface range mode** — reached with `interface range fastEthernet0/4-12`. Prompt shows `(config-if-range)#`. Lets you configure many ports at once instead of one at a time.
- **VLAN configuration mode** — reached with `vlan 100` from global config. Prompt shows `(config-vlan)#`. Used to create/name VLANs.

`exit` backs out one level at a time; `end` jumps straight back to privileged EXEC from anywhere.

## Commands to create VLANs on a switch

```
enable
configure terminal
vlan 100
 name FacStaff
exit
```

Repeat the `vlan <number>` / `name <name>` / `exit` block for each VLAN needed. This has to be done on every switch that needs to know about that VLAN — trunking shares Layer 2 reachability, but each switch still needs the VLAN in its own local VLAN database.

## Setting access and trunk ports

**Access port** (connects a single end device — carries one VLAN only, untagged):

```
interface fastEthernet0/4
 switchport mode access
 switchport access vlan 100
```

**Trunk port** (connects two switches, or a switch to a router — carries multiple VLANs, tagged with 802.1Q):

```
interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

(The `encapsulation dot1q` line is only needed on switches that support more than one trunking encapsulation, like the 3560 — some switches, like the 2960, are dot1q-only and skip straight to `switchport mode trunk`.)

## Configuring interfaces in "ranges"

Instead of repeating the same commands on every port one at a time, `interface range` lets you configure a block of ports in one shot:

```
interface range fastEthernet0/4-12
 switchport mode access
 switchport access vlan 100
```

Everything entered while in `(config-if-range)#` mode applies to every port in that range simultaneously — much faster than configuring 9 ports individually, and it's how the VLAN 100 (Fa0/4-12), VLAN 110 (Fa0/13-20), and VLAN 130/140 (Fa0/21-24) port blocks were set up on each edge switch in this lab.

## Troubleshooting notes

Getting full connectivity working took significant debugging beyond just entering the base commands. Issues encountered and how they were resolved:

- **Pasting multi-line command blocks sometimes dropped the newline after a bare `exit`.** This caused the switch to merge `exit` with the next line (e.g. `exitvlan 110` instead of two separate commands), which meant the switch never actually left VLAN configuration mode. The result: only one VLAN got created, and every subsequent `name` command just kept renaming that same VLAN instead of creating new ones. Fix: entered commands one line at a time instead of pasting large blocks, and verified with `show vlan brief` afterward.

- **`ip routing` didn't take effect the first time it was entered as part of a larger pasted block**, for the same reason above. VLAN interfaces (SVIs) showed `up/up` with correct IP addresses in `show ip interface brief`, and `show ip route` even showed connected routes — but pings between VLANs still failed, because the interface being up is not the same as the switch actually being enabled to route between subnets. Re-entering `ip routing` on its own fixed it.

- **End devices weren't cabled to their switches at all initially.** No amount of correct VLAN/trunk/routing configuration matters without an actual physical (or simulated) link — this was caught by noticing no cable lines were drawn between PCs and their edge switches in the topology view, and confirmed by a device's IP configuration screen showing `Link: Down`.

- **The actual root cause of the final round of failures: devices were plugged into the wrong switch ports.** Even after every switch's VLAN, trunk, and routing configuration was verified correct via `show vlan brief`, `show interfaces trunk`, and `show ip route`, cross-VLAN pings still failed. Using Packet Tracer's Simulation mode and `show mac address-table`, it became clear that some PCs had been connected to leftover default ports (VLAN 1) instead of the ports actually assigned to VLAN 100/110/130/140 (e.g. Fa0/4-12 for FacStaff, Fa0/13-20 for Student). This is why devices could ping each other locally (both sitting on the same *wrong* VLAN) but could never reach the real gateway or cross-VLAN destinations — they were never actually on the intended VLAN in the first place. Fix: deleted and redrew the cables into the correct port ranges, then re-verified with `show mac address-table`.

**Takeaway:** a switch's VLAN/trunk/routing configuration can be textbook-correct and still produce zero connectivity if the underlying physical topology (or in this case, the simulated cabling) doesn't match what the configuration assumes. Verifying assumptions at every layer — cabling, VLAN membership, trunking, and routing — separately was what ultimately isolated the problem.