# Lab 03: Virtual Network Security, VPN, ExpressRoute, and Network Watcher

## Domain

Domain 2: Secure Networking

## Scenario

An Azure environment requires secure network segmentation, controlled routing, secure hybrid connectivity, and network security monitoring.

## Objectives

- Plan and implement NSGs, ASGs, and UDRs.
- Plan VNet peering, VPN Gateway, Virtual WAN, and secured virtual hub options.
- Plan ExpressRoute encryption.
- Configure resource firewall settings.
- Monitor network security using Network Watcher.

## Steps

### Step 1: Design Segmentation

1. Create or review VNets and subnets.
2. Define application, data, and management subnets.
3. Create NSG rules for allowed traffic.
4. Use ASGs where appropriate.

### Step 2: Configure Routing

1. Create a route table.
2. Add a UDR for inspection or next-hop routing.
3. Associate the route table with a subnet.
4. Review effective routes.

### Step 3: Plan Hybrid Connectivity

1. Compare VNet peering, VPN Gateway, and Virtual WAN.
2. Document point-to-site and site-to-site VPN security requirements.
3. Document secured virtual hub use cases.
4. Document ExpressRoute encryption considerations.

### Step 4: Use Network Watcher

1. Use IP flow verify.
2. Review effective security rules.
3. Review connection troubleshoot.
4. Enable or review flow logs where permitted.

## Deliverables

- Network segmentation diagram
- NSG, ASG, and UDR summary
- Hybrid connectivity recommendation
- Network Watcher validation evidence

## Cleanup

Delete temporary VNets, NSGs, ASGs, route tables, flow logs, and test resources where permitted.
