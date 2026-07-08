Multi-Router WAN Topology — OSPF/EIGRP Routing Simulation

A Cisco Packet Tracer network design implementing a multi-router Wide Area Network with dynamic routing via OSPF and EIGRP, built as part of a university networking coursework project.
🌐 Topology Overview

The network models a multi-site WAN interconnecting several routers across serial/WAN links, with dynamic routing protocols handling path selection, convergence, and (where applicable) route redistribution between routing domains.

⚙️ Key Configuration Components

ComponentDetailsRouting ProtocolsOSPF (link-state) and EIGRP (advanced distance-vector)WAN LinksSerial interfaces connecting routers across sitesAddressingSubnetted IP scheme across all router interfaces and LAN segmentsConvergenceDynamic route learning and failover testing between protocolsRedistribution(if applicable) Mutual redistribution between OSPF and EIGRP domains

🧠 Concepts Demonstrated


Link-state routing (OSPF) — area design, DR/BDR election, cost-based path selection
Distance-vector routing (EIGRP) — DUAL algorithm, feasible successors, AS configuration
Route redistribution — bridging routing domains running different protocols
Subnetting & IP addressing — VLSM-based address planning across a multi-router network
Network troubleshooting — verifying routing tables, adjacency states, and end-to-end reachability via ping/traceroute in Packet Tracer's simulation mode


🧩 Skills Demonstrated

Network Design & Architecture · Dynamic Routing Protocols (OSPF/EIGRP) · Route Redistribution · Subnetting & VLSM · WAN Design · Network Troubleshooting · Cisco IOS Configuration

🛠️ Tools

Cisco Packet Tracer

📄 Files


TOPOLOGY.pkt — Complete Packet Tracer project file (open in Cisco Packet Tracer to view/interact with the topology, device configs, and simulation)



Coursework project — Computer Networks, UET Lahore.
