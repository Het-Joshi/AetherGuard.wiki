
## 1. Hardware Root of Trust & Attestation

Literature Context:

Since operators cannot physically access orbital hardware, they rely on Remote Attestation. The satellite measures its boot chain (Firmware -> Kernel) into TPM PCRs and signs them. The Ground Station verifies this against "Golden Values" before releasing keys.

Code Implementation:

Aether implements a VirtualTPM in crates/satellite/src/tpm.rs.

- **PCR Simulation:** `pcr_0` represents the measurement of the kernel.
    
- **Attestation Handshake:** The `perform_attestation` RPC returns a hash signed by the satellite's `aik_secret`.
    
- _Real World Parallel:_ This simulates using a "Rad-Hard TPM" or "Software TPM" on an FPGA to prove system integrity18.
    

## 2. Encryption & Data Sovereignty

Literature Context:

Data at rest and in transit must be encrypted. Keys should never be stored on disk but held in volatile memory inside an HSM, instantly erased if tampering is detected.

**Code Implementation:**

- **Cipher:** Uses `ChaCha20Poly1305` (AEAD) for payload encryption.
    
- **Signatures:** Uses `Ed25519` for sender authentication.
    
- **Tamper Response:** The `malicious` logic in `main.rs` simulates what happens when integrity checks fail—the system rejects the packet.
    

Critical Security Flaw (Caveat):

The code currently hardcodes keys (GROUND_SECRET_BYTES) in lib.rs.

- _Fix:_ In production, these must be injected via a secure provisioning process or **Geofencing** logic, where keys are only available when over safe jurisdictions (e.g., NATO territory).