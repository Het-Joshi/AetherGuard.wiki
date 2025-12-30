
## Project Vision

**AetherGuard** is a high-fidelity simulator for a **Space-Based Datacenter (SBDC)** constellation. It models the unique challenges of deploying orbital compute clusters, specifically focusing on radiation resilience, mesh networking, and zero-trust security.

In the real world, SBDCs are driven by the "Core Arbitrage" of space: infinite radiative cooling, higher solar irradiance ($1,361 W/m^2$), and faster-than-fiber latency. Aether simulates the software stack required to manage these "kinematic entities" moving at 7.6 km/s2.

## The Gap: Simulation vs. Reality

This project serves as a Proof of Concept (PoC) for the "Software is the Key" strategy3. While hardware (solar, launch) is becoming commoditized, the orchestration software must handle the partitioning and hostility of the orbital environment.

|**Feature**|**Real-World SBDC Requirement**|**Aether Implementation**|**Analysis**|
|---|---|---|---|
|**Network**|Delay Tolerant Networking (DTN/BPv7)|gRPC (TCP/IP)|**Caveat:** TCP fails in space due to high RTT5. Aether uses TCP for simplicity but simulates mesh hops.|
|**Resilience**|Rad-Hard Hardware + Software Scrubbing|Software ECC + Watchdog|**Accurate:** Implements the "Software Scrubbing" strategy found in modern COTS deployments6.|
|**Security**|Hardware Root of Trust (TPM)|VirtualTPM (Software)|**Simulation:** Models the _logic_ of Remote Attestation without physical hardware.|

## The text I have compiled and will refer
[Space Datacenters: A Comprehensive Study Guide (v2.0)](https://github.com/user-attachments/files/24377456/Space.Datacenters_.Networks.Systems.Security.Study.Guide.pdf) <br>
[Orbital Compute Infrastructure: A Technical and Strategic Analysis](https://github.com/user-attachments/files/24377462/spaceDataCenters.pdf)


