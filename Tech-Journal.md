# **Tech Journal**

## **Lab 2-1**
### Subnet:
![](https://github.com/liamb8/networking/blob/master/subnet.JPG)

### Notes:
Adding VLANs to switches by using the VLAN database and putting in the number that corresponds to the VLAN for that certain subnet you want to use. By using access those on the same VLAN can only ping those within the same VLAN, unlike trunked ports that can access all other VLANs.

An easy way to change a large number of interfaces at once is **`(config)interface range FastEthernet 0/x-y`**

To change the specific interfaces to a certain VLAN you can use **`(config-if-range)switchport access vlan x`**

## **Lab 3-3**

### Creating DHCP Pools:
DHCP Pools are used for assigning IP Addresses and Subnet Masks to the proper hosts which are requesting to lease an IP Address on that specific subnet. To create a DHCP Pool follow the steps below. 

To use DHCP you need a server and then go into the services tab and turn it on.  
`Pool Name`  
`Default Gateway (Router Address for that VLAN)`  
`DNS (Leave at 0.0.0.0 if no DNS server)`  
`Start IP Address (Start at 20, 50, or 100)`  
`Subnet Mask (VLAN Subnet Mask)`  
`Maximum Users`  
`TFTP (leave at 0.0.0.0)`

### Using serverPool:
serverPool is used for the DHCP server own network subnet (MGMT). Same steps to set up as creating a DHCP Pool just instead you're using the Management network. 

### IP Helper Addresses:
IP Helper Addresses are used to help direct traffic to the DHCP server in order to receive an IP Address from it. Without this, any computer trying to use DHCP won't be able to find it's way to the DHCP Server and lease an IP Address. 

Command: `ip helper-address (DHCP Server IP)`

## **Lab 4-1**
Setting up a Small Enterprise Network with VLANs, DHCP, DNS. Using Single Distribution Area as the network layout. 

![](https://i.imgur.com/JIiICUd.png)
![](https://i.imgur.com/kwj4zEb.png)


