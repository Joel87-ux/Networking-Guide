# VIRTUAL LOCAL AREA NETWORK

- A VLAN devides switched network into separate logical networks.
- VLANs can communicate through a router or a layer 3 switch that performs inter-VLAN routing.
- VLANs logically group switch ports.
- Each VLAN has its own broadcast domain.
- Each VLAN typically uses a separate IP subnet.
- Communication between VLANs requires Layer 3 routing.

## How Access ports and trunks differ

- Access port typically connects an end device
- A trunk port carries traffic for multiple VLANs over one connection. 

## How trunk identifies VLANS

An Ethernet frame can carry upto 802.1Q VLAN Tag,which identifies it's VLAN.


|**Access Port**|**Trunk port**|
|---|---|
|Usually carries one VLAN|Carries multiple VLANs|
|Commonly connects PCs|Commonly connects switches|
|Usually untagged|Usually uses VLAN tags|