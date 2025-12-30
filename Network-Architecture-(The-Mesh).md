
## 1. Optical Inter-Satellite Links (OISL)

Literature Context:

Real SBDCs form a "geodesic mesh in the sky" using laser links (OISL). This offers lower latency than terrestrial fiber because light travels 50% faster in a vacuum ($n=1.0$) than in glass ($n \approx 1.5$).

Code Implementation:

Aether simulates this mesh via the neighbor_client logic in MeshSatellite.

- **Packet Forwarding:** If a command is not for `self.id`, it is forwarded to a neighbor. This mocks the routing logic required for the "Distributed Reliability" architecture where workloads are re-routed on failure.
    

## 2. Protocol Limitations (TCP vs. DTN)

Critical Caveat:

The Aether prototype uses gRPC (HTTP/2 over TCP).

- _Literature Reality:_ "The standard TCP/IP stack fails in the face of orbital latency... TCP interprets packet loss as congestion... throughput collapses".
    
- _Production Requirement:_ A real implementation must use **Delay/Disruption Tolerant Networking (DTN)** and the **Bundle Protocol (RFC 9171)**, utilizing "Store-and-Forward" custody transfer.
    

Aether's Partial Solution:

The SpaceBundle struct in shared/lib.rs mimics the DTN "Bundle" concept, wrapping the payload with metadata, even if the underlying transport is currently synchronous TCP.