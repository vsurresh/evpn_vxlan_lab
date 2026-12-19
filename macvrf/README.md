# EVPN MAC-VRF

This folder has the lab files for the EVPN MAC-VRF post. There are two labs, each in its own folder with its own topology file and configs.

- [`vlan_based`](#vlan-based) - Two tenants using the same VLAN ID, kept separate with a VLAN-based MAC-VRF for each.
- [`vlan_aware`](#vlan-aware) - A VLAN-aware MAC-VRF carrying two VLANs, next to a VLAN-based one.

In both labs, the spines are spine1 (10.0.0.1) and spine2 (10.0.0.2), in AS 65000, and each leaf is connected to both spines. The underlay uses eBGP to advertise the loopbacks, and the overlay uses eBGP EVPN sessions between the loopbacks. The spines and leafs run vJunos-switch, and the hosts run Alpine Linux.

Both labs use the same management IP range, so run one at a time. Go into the folder for the lab you want and run `netlab up` from there.

## VLAN-Based

![VLAN-Based Lab Diagram](vlan_based/diagram.png)

- **Leafs** - leaf1 (10.0.0.11), leaf2 (10.0.0.12), leaf3 (10.0.0.13) and leaf4 (10.0.0.14), in AS 65011, 65012, 65013 and 65014.
- **Hosts** - One host on each leaf, all in VLAN 10 and the 10.10.1.0/24 subnet.
    - host1 (10.10.1.11) on leaf1
    - host2 (10.10.1.12) on leaf2
    - host3 (10.10.1.13) on leaf3
    - host4 (10.10.1.14) on leaf4

Both tenants use VLAN 10, but each one has its own VNI and route target, so host1 and host2 can't reach host3 and host4.

| MAC-VRF | Leafs | VLAN | VNI | Route target |
| --- | --- | --- | --- | --- |
| tenant-a | leaf1, leaf2 | 10 | 10010 | `target:10:10` |
| tenant-b | leaf3, leaf4 | 10 | 10020 | `target:20:20` |

When the lab comes up, EVPN runs in the default switch instance and there are no MAC-VRFs yet. The MAC-VRF config is in the `configs/` folder, so you will need to apply it to the leafs yourself.

## VLAN-Aware

![VLAN-Aware Lab Diagram](vlan_aware/diagram.png)

- **Leafs** - leaf1 (10.0.0.11), leaf2 (10.0.0.12) and leaf3 (10.0.0.13), in AS 65011, 65012 and 65013.
- **tenant-a hosts** - In both VLAN 10 (10.10.1.0/24) and VLAN 20 (10.10.2.0/24).
    - host1 (10.10.1.11 and 10.10.2.11) on leaf1
    - host3 (10.10.1.13 and 10.10.2.13) on leaf2
- **tenant-b hosts** - In VLAN 30 (10.10.3.0/24).
    - host2 (10.10.3.12) on leaf1
    - host4 (10.10.3.14) on leaf2
    - host5 (10.10.3.15) on leaf3

The hosts send tagged frames, so the leaf ports towards them are trunks.

| MAC-VRF | Service type | Leafs | VLAN to VNI | Route target |
| --- | --- | --- | --- | --- |
| tenant-a | vlan-aware | leaf1, leaf2 | 10 to 10010, 20 to 10020 | `target:10:10` |
| tenant-b | vlan-based | leaf1, leaf2, leaf3 | 30 to 10030 | `target:30:30` |

The MAC-VRFs are part of the topology file here, so they are already in place when the lab comes up.

The `configs/` folder in each lab has the final configs for all the devices.
