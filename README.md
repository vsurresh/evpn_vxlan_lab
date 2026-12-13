# EVPN/VXLAN Series

This repo has the lab files for my EVPN/VXLAN blog series. Each part of the series has its own folder, with the netlab topology file and a `configs/` folder containing the device configs I used in that post

- Introduction to EVPN/VXLAN - https://www.packetswitch.co.uk/evpn-vxlan-introduction/
- VXLAN in Data Centres - https://www.packetswitch.co.uk/vxlan-in-data-centres/
- VXLAN in Detail and Introducing EVPN - https://www.packetswitch.co.uk/vxlan-in-detail-and-introducing-evpn/
- EVPN multihoming - https://www.packetswitch.co.uk/evpn-multihoming-with-esi-lag-type-1-and-type-4-routes/

## netlab

All the labs are built with netlab, which runs on top of containerlab. netlab lets me describe the whole lab in a single YAML file, and it creates the basic config for us, such as the interface addresses, the underlay and the VLANs. If you are new to netlab, you can read my post on it here.

[netlab - The Fastest Way to Build Network Labs](https://www.packetswitch.co.uk/netlab-the-fastest-way-to-build-network-labs/)

## Before You Start

You will need to make two small changes to the topology files before running them.

- **Docker images** - Update the image names to match the ones you have on your machine. I use vJunos-switch for the spines and leafs, Arista cEOS for normal layer 2 switching and Alpine Linux for the hosts.
- **Management IP range** - Change the management IP range if it clashes with a network you already use.

Once that's done, go into the folder for the part you want and start the lab.

```bash
netlab up
```

When you are finished, you can remove the lab with the following command.

```bash
netlab down --cleanup
```
