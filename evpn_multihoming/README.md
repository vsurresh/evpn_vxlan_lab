# EVPN Multihoming and ESI LAG

This folder has the lab files for the EVPN multihoming and ESI LAG [post](https://www.packetswitch.co.uk/evpn-multihoming-with-esi-lag-type-1-and-type-4-routes/).

![Lab Diagram](diagram.png)

## The Lab

- **Spines** - spine1 and spine2, in AS 65000.
- **Leafs** - leaf1, leaf2 and leaf3, in AS 65011, 65012 and 65013.
- **arista1** - An Arista switch connected to both leaf1 and leaf2 with a LAG. This is the multihomed device.
- **host6** (10.10.1.16) - Connected to arista1, in VLAN 10.
- **host4** (10.10.1.14) - Connected to leaf3, in VLAN 10. We use it to test connectivity to host6.

VLAN 10 is mapped to VNI 10010. The spines and leafs run vJunos-switch, arista1 runs Arista cEOS, and the hosts run Alpine Linux.

## ESI LAG

leaf1 and leaf2 use the following settings on `ae0`, the LAG towards arista1.

- **ESI** - `00:00:00:00:00:00:00:00:00:01`
- **Mode** - all-active
- **LACP system ID** - `00:00:00:00:00:01`

The `configs/` folder has the final configs for all the devices, including the ESI LAG config.
