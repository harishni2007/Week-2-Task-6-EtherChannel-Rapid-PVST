# Week 2 – Task 6 EtherChannel and Rapid PVST+ Configuration

## Project Description
This project demonstrates the implementation of EtherChannel using LACP and Rapid PVST+ in Cisco Packet Tracer. The network consists of two switches and six PCs divided into three VLANs.

The main purpose is to improve network redundancy, simplify link management and enable communication between devices belonging to the same VLAN across different switches.

## Objectives
- Implement VLANs 10, 20 and 30.
- Configure Rapid PVST+.
- Configure the Root Bridge.
- Enable PortFast and BPDU Guard.
- Configure EtherChannel using LACP.
- Configure trunking between switches.
- Verify connectivity using ping tests.

## Technologies Used
- Cisco Packet Tracer
- VLAN
- EtherChannel
- LACP
- Rapid PVST+
- IEEE 802.1Q Trunking

## Network Topology
- 2 Cisco switches
- 6 PCs
- 3 VLANs
- 2 physical Gigabit Ethernet links combined into Port-channel1.

## VLAN Details

| VLAN | Connected PCs |
|---|---|
| VLAN 10 | PC0 and PC2 |
| VLAN 20 | PC1 and PC3 |
| VLAN 30 | PC4 and PC5 |

## Implementation
1. Created and configured three VLANs on both switches.
2. Assigned PC access ports to the appropriate VLANs.
3. Enabled Rapid PVST+.
4. Configured Switch0 as the Root Bridge.
5. Enabled PortFast and BPDU Guard on access ports.
6. Configured EtherChannel using LACP active mode.
7. Configured Port-channel1 as an 802.1Q trunk.
8. Verified trunk status and VLAN forwarding.
9. Performed connectivity tests between PCs.

## Testing Results

| Connectivity Test | Result |
|---|---|
| PC0 to PC2 – VLAN 10 | Successful |
| PC1 to PC3 – VLAN 20 | Successful |
| PC4 to PC5 – VLAN 30 | Successful |

All connectivity tests were successful.

## Learning Outcomes
- Understanding VLAN-based network segmentation.
- Learning EtherChannel and LACP configuration.
- Understanding Rapid PVST+ and Root Bridge selection.
- Learning network redundancy and trunk configuration.
- Performing network connectivity verification.

## Conclusion
This project provided practical experience in configuring EtherChannel, LACP, Rapid PVST+ and VLAN trunking. The successful ping tests confirmed communication between the corresponding VLAN devices across both switches.

**Software:** Cisco Packet Tracer
