## Goal: Practice the "right way" to use AI for learning on a technical topic (wireless routing protocols) — attempt first, then use AI to probe and deepen.

# 1: Phase 1: Build Foundation (you first)

# Wireless Routing Protocol Scenario: Small Office Mesh Network
## Objective:To design a small wireless network connecting several offices and meeting rooms without relying on a wired backbone, allowing devices to communicate efficiently.

Network Devices (6 devices)

Router A Main Office Router (Internet Gateway)
Justification: This router connects the office network to the Internet and serves as the primary gateway for all other devices. Placing it centrally ensures minimal hops for traffic leaving the mesh.

Router B Meeting Room 1
Justification: Provides stable wireless coverage for devices used during meetings and collaboration. Positioned close to other routers for strong mesh links.

Router C Meeting Room 2
Justification: Extends wireless coverage to a second meeting area, maintaining redundancy in routing paths.

Router D Reception Area
Justification: Ensures visitors and reception staff have Internet access and adds an alternative path to the main router if another router fails.

Router E Break Room
Justification: Provides coverage for high-traffic, casual areas. Its placement ensures continuous mesh connectivity with Router D and Router C.

Laptop or IoT Devices
Justification: Connect wirelessly to the nearest router, demonstrating real-world end-device integration with the mesh.


Routing Protocol Choice
Chosen Protocol: OLSR (Optimized Link State Routing)
Justification: OLSR is proactive, maintaining updated routing tables at all times.


## Configuration Steps

Assign IP addresses to all routers (either static or via DHCP) to ensure proper routing.
Enable wireless mesh mode on all routers to allow direct communication between neighboring routers.
Install and configure OLSR:
Enable neighbor detection.
Configure periodic routing updates.
Connect end devices to the nearest router for Internet and internal network access.
Test connectivity:
Ping between routers to verify mesh links.
Verify Internet access through Router A.

# Phase 2: Strategic AI Use
Test your understanding, explore edge cases with targeted questions, then validate.

## Test your understanding
I asked questions like:
What happens if a router fails?
What is the difference between OLSR and AODV?
Why is OLSR good for a small office?
This helped me confirm that OLSR is suitable because it keeps routes updated and reduces delay in a stable network.

## Explore edge cases with targeted questions
Router failure: If Router D fails, traffic reroutes automatically through other routers.
More devices added: The network can scale, but routing updates may increase.
High traffic: The routing works, but bandwidth and signal strength also matter.

## Validation
After checking these cases, I confirmed:
The mesh design is reliable.
OLSR fits a small office environment.
The network meets the 5–10 device requirement.

# Phase 3: Real Application
## Design a small smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles). Decide protocols, justify choices, list failure points, then refine with AI feedback.

# Smart City Network Design

1. ### Network Devices
1,000 IoT sensors (air quality, parking, temperature)
50 smart traffic lights
10 emergency vehicles
Goal: Reliable, scalable, and low-latency communication.

2. ### Protocol Choices & Justification
IoT Sensors → LoRaWAN
Long-range, low power
Supports large numbers of devices
Best for small data packets
Suitable for 1,000 city-wide sensors

Traffic Lights → Wireless Mesh (OLSR)
Proactive routing = low delay
Fixed locations = stable network
Automatic rerouting if one node fails
✔ Good for real-time traffic coordination

Emergency Vehicles → 5G + AODV (backup)
5G supports mobility and high bandwidth
AODV enables temporary vehicle-to-vehicle communication
✔ Ensures reliable communication during emergencies

3. ### Failure Points
Gateway failure (sensors lose connection)
Multiple mesh node failure (traffic routing disruption)
Network congestion
Power outages
Cybersecurity attacks

4. ### Refinement After AI Feedback
Add multiple LoRa gateways (redundancy)
Add backup power for traffic lights
Use encryption and authentication
Add edge computing to reduce cloud dependency

### Summary
LoRaWAN for scalable IoT sensors
Mesh (OLSR) for stable traffic lights
5G + AODV for mobile emergency vehicle
Added redundancy, security, and backup systems
This design balances scalability, reliability, and low latency for a smart city.

# Reflection:

## % human judgment vs. AI contribution
% Human Judgment vs. AI Contribution.
Human Judgment (80%): The design choices, like selecting LoRaWAN for IoT sensors or 5G for emergency vehicles, were based on my understanding of each protocol's strengths.
AI Contribution (20%): AI helped me refine my ideas, test edge cases, and ensure I didn’t overlook any important aspects (like adding redundancy or security).

## Could you defend decisions without AI?
Yes, I could.I understood the why behind each choice, such as why LoRaWAN is great for long-range and low power, and why 5G works for mobile vehicles.
AI helped me double-check and improve my explanations, but I could explain everything on my own.

## What will you still remember in 6 months?
What Will You Still Remember in 6 Months?
The importance of choosing the right protocol for different devices (e.g., low-power for IoT sensors, high-speed for emergency vehicles).
How to think about failure points and redundancy when designing systems.
The difference between proactive vs. reactive routing.

## Did AI make you sharper, or think for you?
AI made me sharper, not just think for me.
It challenged me to refine my choices and think about potential issues like scalability, security, and network failure.
It didn’t replace my thinking but helped improve my decision-making process.
