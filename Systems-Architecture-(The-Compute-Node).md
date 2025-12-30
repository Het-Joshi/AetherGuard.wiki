
## 1. Radiation Hardening Strategy

Literature Context:

The orbital environment is filled with high-energy particles (Trapped Protons, Galactic Cosmic Rays) that cause Single Event Upsets (SEUs)—bit flips in memory7. Modern architectures like the Google Suncatcher or Starcloud favor "Rad-Hard by Process" over expensive "Rad-Hard by Design" chips, relying on software to detect and fix errors888.

Code Implementation:

Aether implements this via the ProtectedMemory struct in crates/satellite/src/memory.rs.

- **Reed-Solomon ECC:** The code uses Reed-Solomon encoding to add parity bytes to sensitive data. This mirrors the "ECC Memory" strategies used to mitigate SEUs9.
    
- **The Watchdog (Scrubber):** A dedicated thread in `main.rs` wakes up every 5 seconds to "scrub" memory.
    
    - _Real World Parallel:_ This aligns with the "scrubbing schedules" that must be designed to handle the South Atlantic Anomaly (SAA), where error rates spike every ~90 minutes.
        

Rust

```
// From crates/satellite/src/memory.rs
pub fn scrub(&mut self) -> (bool, String) {
    // ... decodes and corrects bit flips ...
    // Matches the "Continuous memory read/write" strategy 
}
```

## 2. Thermal & Power Constraints

Literature Context:

Heat rejection is the primary bottleneck in space. Systems utilize radiative cooling (Stefan-Boltzmann law) and often run chips hotter to minimize radiator mass (the "Hot Chip" strategy).

Code Caveat:

Aether currently mocks battery levels (battery_level: 92) in the GetTelemetry response.

- _Improvement:_ Future versions should model the **Dawn-Dusk Sun-Synchronous Orbit (SSO)** power profile, where power is continuous, versus equatorial orbits that require battery management during eclipses.
    