
# VLAN HomeLab

![[VLAN.png]]


## Topology

![[Pasted image 20261230183711.png]]


### Subnetting

#### Green

15.16.15.0/27

Subnet Mask: 255.255.255.224

NID -> 15.16.15.0
BID -> 15.16.15.31

Usable IPs -> 15.16.15.1 - 15.16.15.30

#### Blue

10.25.61.0/30

Subnet Mask: 255.255.255.252

NID -> 10.25.61.0
BID -> 10.25.61.3

Usable IPs -> 10.25.61.1 - 10.25.61.2

#### Cyan

172.16.25.0/29

Subnet Mask: 255.255.255.248

NID -> 172.16.25.0
BID -> 172.16.25.7

Usable IPs -> 172.16.25.1 - 172.16.25.6

#### Purple

192.168.60.0/25

Subnet Mask: 255.255.255.240

NID -> 192.168.60.0
BID -> 192.168.60.15

Usable IPs -> 192.168.60.1 - 192.168.60.14


### Commands

#### Switch 1

Creating VLANs
``` shell
vlan 113
name Cyan
exit

vlan 115
name Blue
exit

vlan 414
name Green
exit

vlan 501
name Purple
exit
```

Assigning Ports to VLANs
``` shell
interface fastEthernet 0/1
switchport mode access
switchport access vlan 414
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 115
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 501
exit

interface fastEthernet 0/4
switchport mode access
switchport access vlan 113
exit
```

#### Switch 2

Creating VLANs
``` shell
vlan 113
name Cyan
exit

vlan 115
name Blue
exit

vlan 414
name Green
exit

vlan 501
name Purple
exit
```

Assigning Ports to VLANs
``` shell
interface fastEthernet 0/1
switchport mode access
switchport access vlan 113
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 501
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 115
exit

interface fastEthernet 0/4
switchport mode access
switchport access vlan 414
exit
```

### Implementing VLAN Trunking

#### Switch 1

``` shell
interface fastEthernet 0/5
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 113, 115, 414, 501
exit
```

#### Switch 2

``` shell
interface fastEthernet 0/5
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 113, 115, 414, 501
exit
```

### Output:

VLAN Brief Table
``` shell
show vlan brief
```

#### Switch 1
![[Pasted image 20261230233233.png]]

#### Switch 2
![[Pasted image 20261230233314.png]]


Show Trunk Table
``` shell
show interfaces trunk
```

#### Switch 1
![[Pasted image 20261230233733.png]]

#### Switch 2
![[Pasted image 20261230233812.png]]


#### Pinging Within Department

##### Green

15.16.15.1 (Green 1) -> Switch -> Switch -> 15.16.15.2 (Green 2)

``` shell
ping 15.16.15.2
```

![[Pasted image 20261230234319.png]]

#### Ping Outside Department

##### Green -> Cyan

15.16.15.1 (Green 1) -> Switch -> Switch -> 172.16.25.2 (Cyan 2)

``` shell
ping 172.16.25.2
```

![[Pasted image 20261230234829.png]]

