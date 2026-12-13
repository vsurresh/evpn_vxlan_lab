# Understanding VXLAN and EVPN

This folder has the lab files for the third [post](https://www.packetswitch.co.uk/vxlan-in-detail-and-introducing-evpn/) in the series, **Understanding VXLAN and EVPN**

![Lab Diagram](diagram.png)

## The Lab

- **Spines** - spine1 (10.0.0.1) and spine2 (10.0.0.2), in AS 65000.
- **Leafs** - leaf1 (10.0.0.11), leaf2 (10.0.0.12) and leaf3 (10.0.0.13), in AS 65011, 65012 and 65013. Each leaf is connected to both spines.
- **VLAN 10 hosts** (10.10.1.0/24)
    - host1 (10.10.1.11) on leaf1
    - host3 (10.10.1.13) on leaf2
    - host4 (10.10.1.14) on leaf3
- **VLAN 20 hosts** (10.10.2.0/24)
    - host2 (10.10.2.12) on leaf1
    - host5 (10.10.2.15) on leaf3

The links between the spines and the leafs are Layer 3, and the underlay uses eBGP to advertise the loopbacks.

The `configs/` folder has the final configs for all the devices, including the VLAN to VNI mapping.