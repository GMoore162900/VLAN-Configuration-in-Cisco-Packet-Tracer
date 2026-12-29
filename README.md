# Basic VLAN Configuration in Cisco Packet Tracer

This project demonstrates basic VLAN segmentation and inter-VLAN routing in Cisco Packet Tracer for a small company with three departments:

| Department | VLAN | Network | PCs | Default gateway |
|---|---:|---|---|---|
| Human Resources | 10 | `192.168.10.0/24` | PC0, PC1 | `192.168.10.1` |
| Information Technology | 20 | `192.168.20.0/24` | PC2, PC3 | `192.168.20.1` |
| Sales | 30 | `192.168.30.0/24` | PC4, PC5 | `192.168.30.1` |

## Network topology

![VLAN network topology](<VLAN Topology.png>)

The included [Packet Tracer file](<VLAN Configuration.pkt>) contains the completed topology.

## 1. Create the VLANs

Configure VLANs 10, 20, and 30 on the switch:

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name HR
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name IT
Switch(config-vlan)# exit

Switch(config)# vlan 30
Switch(config-vlan)# name Sales
Switch(config-vlan)# exit
```

## 2. Assign switch ports to VLANs

Assign the PC-facing interfaces to the appropriate access VLAN:

```cisco
Switch(config)# interface range fa0/1-2
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10

Switch(config)# interface range fa0/3-4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20

Switch(config)# interface range fa0/5-6
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
```

## 3. Verify VLAN configuration

Run the following command:

```cisco
Switch# do show vlan brief
```

Expected output:

```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/7, Fa0/8, Fa0/9, Fa0/10,
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14,
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18,
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22,
                                                Fa0/23, Fa0/24, Gig0/1, Gig0/2
10   HR                               active    Fa0/1, Fa0/2
20   IT                               active    Fa0/3, Fa0/4
30   Sales                            active    Fa0/5, Fa0/6
1002 fddi-default                    active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 fddinet-default                  active
```

### Same-VLAN test

Open the command prompt on PC0 and ping PC1:

```text
ping 192.168.10.3
```

The ping should succeed because both PCs belong to VLAN 10. A ping to an address in another VLAN, such as `192.168.20.2`, will initially fail because a Layer 2 switch separates the VLANs into different broadcast domains and cannot route traffic between them.

## 4. Configure trunking

Connect the switch to a Cisco 1841 router and configure the switch uplink (`Fa0/7`) as a trunk:

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# interface fa0/7
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
```

Trunk mode allows the uplink to carry traffic for multiple VLANs over one physical link.

## 5. Configure router-on-a-stick

Create one subinterface for each VLAN on the router:

```cisco
Router> enable
Router# configure terminal

Router(config)# interface fa0/0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# interface fa0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface fa0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface fa0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit
```

## 6. Configure default gateways

Set each PC's default gateway to the matching router subinterface:

| PCs | Default gateway |
|---|---|
| PC0, PC1 | `192.168.10.1` |
| PC2, PC3 | `192.168.20.1` |
| PC4, PC5 | `192.168.30.1` |

## 7. Verify inter-VLAN routing

Verify the trunk on the switch:

```cisco
Switch# show interfaces trunk
```

The output should show `Fa0/7` as a trunk using IEEE 802.1Q encapsulation and list VLANs 1, 10, 20, and 30.

Verify the router subinterfaces:

```cisco
Router# show ip interface brief
```

Expected output:

```text
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        unassigned      YES unset  up                    up
FastEthernet0/0.10     192.168.10.1    YES manual up                    up
FastEthernet0/0.20     192.168.20.1    YES manual up                    up
FastEthernet0/0.30     192.168.30.1    YES manual up                    up
FastEthernet0/1        unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

## 8. Test communication between VLANs

From PC0:

1. Ping PC1 with `ping 192.168.10.3`.
2. Ping PC2 with `ping 192.168.20.2`.

The first ping stays within VLAN 10 and succeeds. The second ping crosses VLAN boundaries: the router receives the packet on the VLAN 10 subinterface, routes it to VLAN 20, and forwards it to PC2. A successful response confirms that inter-VLAN routing is working.
