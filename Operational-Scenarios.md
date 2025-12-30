
## Scenario 1: The "Malicious" Middleman

Description: A compromised satellite (simulating a supply-chain attack or rootkit) attempts to alter data passing through the mesh.

Literature Parallel: Simulates the "Zero Trust" requirement where "adversaries (via proximity operations)... can tamper with it"21.

Execution:

1. User runs `mission_control` option 2 (Compromised Network).
    
2. `SAT-001` (Relay) intercepts the packet for `SAT-002`.
    
3. Code: `cmd.encrypted_payload[0] ^= 0xFF;` (Corrupts data).
    
4. Result: `SAT-002` rejects the packet due to **Poly1305 tag mismatch** (Integrity Check).
    

## Scenario 2: Radiation Storm (SAA Passage)

Description: The satellite passes through the South Atlantic Anomaly, causing high rates of bit flips.

Literature Parallel: "Proton flux increases by orders of magnitude... error rates (bit flips) spike predictably"22.

Execution:

1. Ground Station uplinks "SIMULATE_RADIATION".
    
2. Code: `mem.simulate_bit_flip()` toggles a random bit in the heap.
    
3. **Watchdog Response:** The background thread detects the ECC mismatch and restores the data, logging `Integrity: CORRUPTION DETECTED & RESTORED`.