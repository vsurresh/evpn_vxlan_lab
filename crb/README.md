# EVPN Centrally Routed Bridging (CRB)

This folder has the lab files for the EVPN centrally routed bridging (CRB) post.

![Lab Diagram](diagram.png)

## The Lab

- **Spines** - spine1 (10.0.0.1) and spine2 (10.0.0.2), in AS 65000. The spines are VTEPs as well, and they route between VLAN 10 and VLAN 20.
- **Leafs** - leaf1 (10.0.0.11), leaf2 (10.0.0.12) and leaf3 (10.0.0.13), in AS 65011, 65012 and 65013. Each leaf is connected to both spines. The leafs only do Layer 2 and have no IRB interfaces.
- **VLAN 10 hosts** (10.10.1.0/24)
    - host1 (10.10.1.11) on leaf1
    - host3 (10.10.1.13) on leaf3
- **VLAN 20 hosts** (10.10.2.0/24)
    - host2 (10.10.2.12) on leaf2
    - host4 (10.10.2.14) on leaf3

The links between the spines and the leafs are Layer 3, and the underlay uses eBGP to advertise the loopbacks. The overlay uses eBGP EVPN sessions between the loopbacks. The spines and leafs run vJunos-switch, and the hosts run Alpine Linux.

## VLANs and Gateways

| VLAN | VNI | Route target | Gateway (virtual) | spine1 IRB | spine2 IRB |
| --- | --- | --- | --- | --- | --- |
| 10 | 10010 | `target:10:10` | 10.10.1.1 | 10.10.1.2 | 10.10.1.3 |
| 20 | 10020 | `target:20:20` | 10.10.2.1 | 10.10.2.2 | 10.10.2.3 |

Each VNI has its own route target under `vni-options`. All the devices also have `target:1:1` under `switch-options`.

Both spines share the virtual gateway address for each VLAN, so either spine can route traffic from the hosts.

## Before You Start

When the lab comes up, the spines only pass EVPN routes between the leafs and are not VTEPs yet. The spine VTEP, VLAN and IRB config is in the `configs/` folder, so you will need to apply it to the spines yourself.

The `configs/` folder has the final configs for all the devices.
