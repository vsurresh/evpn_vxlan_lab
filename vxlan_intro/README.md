# VXLAN Introduction

This folder has the lab files for the first [post](https://www.packetswitch.co.uk/evpn-vxlan-introduction/) in the series, an introduction to VXLAN.

![Lab Diagram](diagram.png)

## The Lab

- **switch1** - A VTEP, with its loopback 10.0.0.2. host1 and host3 are connected to it.
- **switch2** - Sits in the middle and only routes between switch1 and switch3. It doesn't know anything about VXLAN.
- **switch3** - A VTEP, with its loopback 10.0.0.3. host2 is connected to it.
- **Hosts** - host1 (10.10.1.11), host2 (10.10.1.12) and host3 (10.10.1.13), all in the same subnet.

The links between the switches are Layer 3, and the underlay uses eBGP to advertise the loopbacks. switch1 and switch3 use static VXLAN to carry the Layer 2 traffic between the hosts over the Layer 3 network. All three switches run vJunos-switch, and the hosts run Alpine Linux.

The `configs/` folder has the final configs for all the devices, including the VLAN to VNI mapping.