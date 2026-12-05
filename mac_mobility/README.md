# EVPN MAC Mobility and Loop Detection

This folder has the lab files for the EVPN MAC mobility and loop detection post.

![Lab Diagram](diagram.png)

## The Lab

- **Spines** - spine1 (10.0.0.1) and spine2 (10.0.0.2), in AS 65000.
- **Leafs** - leaf1 (10.0.0.11), leaf2 (10.0.0.12) and leaf3 (10.0.0.13), in AS 65011, 65012 and 65013.
- **Hosts** - One host on each leaf, all in VLAN 10.
    - host1 (10.10.1.11) on leaf1
    - host2 (10.10.1.12) on leaf2
    - host3 (10.10.1.13) on leaf3
- **arista1** - Connected to leaf1 and leaf2 as two normal access ports in VLAN 10, with no LAG and no ESI. It's used to create a loop.

VLAN 10 is mapped to VNI 10010. The spines and leafs run vJunos-switch, arista1 runs Arista cEOS, and the hosts run Alpine Linux.

## Before You Start

arista1's Ethernet1 and Ethernet2 are shut down when the lab comes up, so there's no loop. To create the loop, bring them up on arista1.

```
configure
interface Ethernet1-2
   no shutdown
end
```

Shut them down again when you're done, as the loop keeps running until you do.

The `configs/` folder has the final configs for all the devices.