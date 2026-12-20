# OSPF Routing and Switching Lab

A practical GNS3 network simulation project focused on OSPF-based routing, switching concepts, and network troubleshooting.

## Topics Covered

- OSPF (Open Shortest Path First)
- GNS3 network simulation
- Computer networking fundamentals
- Routing and switching
- Network troubleshooting and connectivity validation

## Lab Topology

The project includes:

- 9 FRRouting (FRR 8.2.2) router nodes
- 9 VPCS end hosts
- 21 network links
- A multi-router OSPF topology for studying dynamic routing behavior

## Requirements

- GNS3 2.2.61 or a compatible release
- GNS3 VM or local compute configured for QEMU
- FRRouting 8.2.2 appliance/image
- VPCS, included with GNS3

> The repository archive contains the topology and project files. The FRR QEMU base image is not bundled because it is too large for GitHub web uploads; install or import the FRR 8.2.2 image separately in GNS3 before starting the routers.

## How to Use

1. Download `ospf-routing-and-switching-lab.gns3project` from this repository.
2. Open GNS3.
3. Import the project using **File → Import portable project**.
4. Ensure the FRR 8.2.2 QEMU image is available in the local GNS3 installation.
5. Start the nodes and verify OSPF neighbor relationships and route propagation.

## Suggested Verification

After starting the topology, use the router consoles to inspect:

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface
```

Use the VPCS nodes with `ping` and `trace` to validate end-to-end connectivity and troubleshoot routing behavior.

## Project Structure

- `ospf-routing-and-switching-lab.gns3project` — portable GNS3 project archive
- `README.md` — project overview and usage instructions

## License

This project is provided for educational and lab practice purposes.
