Basic VLAN Configuration



I created a network topology in Cisco Packet Tracer for a basic company that has three departments:

\- Human Resources

\- Information Technology

\- Sales



Each department is equipped with two PCs that all have their own IP Addresses.



HR IPs following the format of 192.168.10.0

IT IPs following the format of 192.168.20.0

Sales IPs following the format of 192.168.30.0



I then configured each of the VLANs for these departments using the switches CLI.



For the HR VLAN I used the following commands:

\#Switch(config)#vlan 10

\#Switch(config-vlan)#name hr



For the IT VLAN I used the following commands:

\#Switch(config)#vlan 20

\#Switch(config-vlan)#name it



For the Sales VLAN I used the following commands:

\#Switch(config)#vlan 30

\#Switch(config-vlan)#name sales



After configuring the VLANs for each department I then needed to assign each device to their respective VLAN



For HR the interface range is between fa0/1-2, so within the switch's CLI I used the following commands:

\#Switch(config-vlan)#interface range fa0/1-2

\#Switch(config-if-range)#switchport mode access

\#Switch(config-if-range)#switchport access vlan 10



The IT interface range is between fa0/3-4, so I used the following commands:

\#Switch(config-vlan)#interface range fa0/3-4

\#Switch(config-if-range)#switchport mode access

\#Switch(config-if-range)#switchport access vlan 20



The Sales interface is between fa0/5-6, so I used the following commands:

\#Switch(config-vlan)#interface range fa0/5-6

\#Switch(config-if-range)#switchport mode access

\#Switch(config-if-range)#switchport access vlan 30

To verify that all VLANs are active and have the appropriate connections I used the command: #do show vlan brief

Which returned:



VLAN Name                             Status    Ports

\---- -------------------------------- --------- -------------------------------

1    default                          active    Fa0/7, Fa0/8, Fa0/9, Fa0/10

&#x20;                                               Fa0/11, Fa0/12, Fa0/13, Fa0/14

&#x20;                                               Fa0/15, Fa0/16, Fa0/17, Fa0/18

&#x20;                                               Fa0/19, Fa0/20, Fa0/21, Fa0/22

&#x20;                                               Fa0/23, Fa0/24, Gig0/1, Gig0/2

10   hr                               active    Fa0/1, Fa0/2

20   it                               active    Fa0/3, Fa0/4

30   sales                            active    Fa0/5, Fa0/6

1002 fddi-default                     active

1003 token-ring-default               active

1004 fddinet-default                  active

1005 trnet-default                    active



For a practical test open one of the PCs(for example PC0) and

open the command prompt and ping IP address 192.168.10.3

The ping is successful because both PCs are under the same VLAN i.e. VLAN 10

However if you were to ping a an IP address outside of the VLAN for example 192.168.20.2 the ping will be unsuccessful and the request will fail.



This happens because even though all PCs are connected to the same physical switch, VLANs create separate broadcast domains and a layer 2 switch cannot route traffic between different VLANs. This where inter-VLAN routing becomes necessary.



In order to enable routing between all VLANs we need a layer 3 device (for this lab a Cisco 1841 router) and configure a Router on a stick method



After connecting The switch to the router, we need to configure the switch port as a Trunk Port.



In the switch's CLI use the following commands:

\#configure terminal

\#interface fa0/7

\#switchport mode trunk



By enabling Trunk mode this interface can now carry traffic from multiple VLANs over a single physical link



Now to configure the router on it CLI use the following commands:

enable

\#configure terminal

\#interface fa0/0                 # to configure the physical interface

\#no shutdown                     # the state should change to up

\#exit

\#interface fa0/0.10

\#encapsulation dot1Q 10

\#ip address 192.168.10.1 255.255.255.0

\#interface fa0/0.20

\#encapsulation dot1Q 20

\#ip address 192.168.20.1 255.255.255.0

\#interface fa0/0.30

\#encapsulation dot1Q 30

\#ip address 192.168.30.1 255.255.255.0



Once this done Configure every PC with their correct default gateways.

192.168.10.1 for PC0 and PC1

192.168.20.1 for PC2 and PC3

192.168.30.1 for PC4 and PC5



To verify use the following command:

\#show interfaces trunk

and it will return:

Port        Mode         Encapsulation  Status        Native vlan

Fa0/7       on           802.1q         trunking      1



Port        Vlans allowed on trunk

Fa0/7       1-1005



Port        Vlans allowed and active in management domain

Fa0/7       1,10,20,30



Port        Vlans in spanning tree forwarding state and not pruned

Fa0/7       1,10,20,30



This ensures that the port is in trunk mode and is managing each VLAN



Next go to the router's CLI and use the following command:

\#show ip interface brief

And it will return:

Interface              IP-Address      OK? Method Status                Protocol 

FastEthernet0/0        unassigned      YES unset  up                    up 

FastEthernet0/0.10     192.168.10.1    YES manual up                    up 

FastEthernet0/0.20     192.168.20.1    YES manual up                    up 

FastEthernet0/0.30     192.168.30.1    YES manual up                    up 

FastEthernet0/1        unassigned      YES unset  administratively down down 

Vlan1                  unassigned      YES unset  administratively down down



This ensures that each sub interface is up and has their correct gateways



For the final test go to one of the PCs for example PC0 and first ping 192.268.10.3 which is PC1

The ping is successful because they both are on the same VLAN

Now ping 192.168.20.2 which is PC2

This time the request is successful because the router receives the packet from VLAN 10 routes it to VLAN 20 then forwards it to the destination.



This confirms that inter-VLAN routing is working and communication between VLANs is happening.



