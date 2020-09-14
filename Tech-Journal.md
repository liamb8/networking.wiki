# **Tech Journal**

## **Lab 1-2**

## **Lab 2-1**
### Subnet:
![](https://github.com/liamb8/networking/blob/master/subnet.JPG)

### Notes:
Adding VLANs to switches by using the VLAN database and putting in the number that corresponds to the VLAN for that certain subnet you want to use. By using access those on the same VLAN can only ping those within the same VLAN, unlike trunked ports that can access all other VLANs.

An easy way to change a large number of interfaces at once is **`(config)interface range FastEthernet 0/x-y`**

To change the specific interfaces to a certain VLAN you can use **`(config-if-range)switchport access vlan x`**





