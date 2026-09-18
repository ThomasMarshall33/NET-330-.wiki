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