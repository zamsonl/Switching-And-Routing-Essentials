# Packet Tracer – Switching & Routing Essentials (LAN_Lords)

## Overview
This project is a Cisco Packet Tracer LAN design assignment focused on switching and routing fundamentals, including segmentation and connectivity testing.

## Objectives
- Build a LAN topology with proper IP addressing
- Configure switching features (VLANs / trunking)
- Configure routing to enable inter-network communication
- Verify connectivity and troubleshoot issues

## Topology
![Topology](screenshots/topology.png)

## Key Configurations
### Switching
- VLANs created and assigned to access ports
- Trunk links between switches

Evidence:
- `show vlan brief`
- `show interfaces trunk`

### Routing
- Routing configured to allow communication between networks/VLANs
- Verified routing table

Evidence:
- `show ip route`

## Validation
- End-to-end connectivity tested with ping
- Troubleshooting performed where needed

Screenshots:
- `screenshots/ping_tests.png`

## How to Open
1. Install Cisco Packet Tracer
2. Download `LAN_Lords.pkt`
3. Open the file in Packet Tracer

## What I Learned
- VLAN segmentation and trunking
- Basic routing concepts and verification
- Network troubleshooting workflow (verify > isolate > fix > retest)
