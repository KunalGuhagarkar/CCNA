# VLAN Practical

### Topology

![[Pasted image 20261230101308.png]]


### Cisco Packet Tracer Topology

![[Pasted image 20261230161039.png]]

Legend
![[Pasted image 20261230162402.png|365]]


### Commands

#### Switch 3560-24PS

User Mode
``` shell
enable
```

Privileged Mode
``` shell
configure terminal
```

Global Configuration

Creating VLANs
``` shell
vlan 2
name Boss
exit

vlan 3
name Site-Manager
exit

vlan 4
name IT-Dept
exit

vlan 5
name Admin
exit

vlan 6
name Product-Design
exit

vlan 7
name Floor-Mapping
exit

vlan 8
name HR-Dept
exit
```

Assigning Ports to VLAN
``` shell
interface fastEthernet 0/1
switchport mode access
switchport access vlan 2
exit

interface range fastEthernet 0/2, fastEthernet 0/11, fastEthernet 0/13
switchport mode access
switchport access vlan 3
exit

interface range fastEthernet 0/8, fastEthernet 0/3
switchport mode access
switchport access vlan 4
exit

interface fastEthernet 0/6
switchport mode access
switchport access vlan 5
exit

interface range fastEthernet 0/4, fastEthernet 0/12
switchport mode access
switchport access vlan 6
exit

interface range fastEthernet 0/5, fastEthernet 0/7
switchport mode access
switchport access vlan 7
exit

interface range fastEthernet 0/9, fastEthernet 0/10, fastEthernet 0/14
switchport mode access
switchport access vlan 8
exit
```

Show VLAN Table

If in any Configuration Mode
``` shell
do show vlan brief
```

If in Privileged Mode:
``` shell
show vlan brief
```
### Output

![[Pasted image 20261230165257.png]]

#### Testing Pinging within Department

192.168.48.11 (Fa0/4) -> 192.168.48.61 (Fa0/12)

Kunal -> Ritvik

Department: Product Design

Kunal's Laptop:
![[Pasted image 20261230165739.png]]

#### Testing Pinging to a different Department

192.168.48.11 (Fa0/4) -> 192.168.48.22 (Fa0/7)

Kunal (Product Design) -> Vikas (Floor Mapping)

Kunal's Laptop:
![[Pasted image 20261230170148.png]]

