# Lab 2-1: Subnet Design

## Navigating Cisco Switch/Router Modes

| Mode | Prompt Example | How to Enter | How to Exit |
|---|---|---|---|
| User EXEC | `Switch>` | Default on login | `logout` |
| Privileged EXEC | `Switch#` | `enable` (from User EXEC) | `disable` |
| Global Configuration | `Switch(config)#` | `configure terminal` (from Priv. EXEC) | `exit` or `end` |
| Interface Configuration | `Switch(config-if)#` | `interface <type><number>` (from Global Config) | `exit` |
| VLAN Configuration | `Switch(config-vlan)#` | `vlan <number>` (from Global Config) | `exit` |
| Interface Range Config | `Switch(config-if-range)#` | `interface range <type><range>` | `exit` |

**How you know what mode you're in:** the prompt itself tells you — the more nested the configuration, the more it appends in parentheses (`(config)`, `(config-if)`, etc.). `Ctrl+Z` from any config sub-mode jumps straight back to Privileged EXEC.

## Creating VLANs on a Switch

\`\`\`
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name SALES
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name IT
Switch(config-vlan)# exit
Switch(config)# end
Switch# show vlan brief
\`\`\`

## Setting Access and Trunk Ports

**Access port** (one VLAN, for end devices like PCs):
\`\`\`
Switch(config)# interface fastethernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit
\`\`\`

**Trunk port** (carries multiple VLANs, used switch-to-switch or switch-to-router):
\`\`\`
Switch(config)# interface gigabitethernet0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
Switch(config-if)# exit
\`\`\`

Verify with:
\`\`\`
Switch# show interfaces trunk
Switch# show interfaces fastethernet0/1 switchport
\`\`\`

## Configuring Interfaces in Ranges

Apply the same config to many ports at once instead of repeating commands per interface:

\`\`\`
Switch(config)# interface range fastethernet0/1 - 24
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# exit
\`\`\`

Non-contiguous ports can be combined with commas:
\`\`\`
Switch(config)# interface range fastethernet0/1 - 12 , fastethernet0/15
\`\`\`