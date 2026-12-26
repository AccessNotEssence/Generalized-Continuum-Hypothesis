# OpenQASM 3 + Python Qiskit Quantum Exhibits (`quantum/`)

**Scheduled Implementation Phase:** Phase 2C  
**Architectural Reference:** [`../LANGUAGE_ALLOCATION.md`](../LANGUAGE_ALLOCATION.md)

## Planned Circuits, Scripts & Epistemic Boundaries

* `act5_gap_and_holography.qasm` — **`[Finite Toy Model]`**: OpenQASM 3 circuit implementing boundary stabilizer / XOR parity-check encoding that protects and reconstructs a bulk logical qubit across boundary erasures.
* `verify_act5_quantum.py` — **`[Finite Toy Model]`**: Local Qiskit simulation script verifying (1) exact finite-size spectral gap `Δ(g) = E₁(g) − E₀(g)` scaling and critical dip in a transverse-field Ising spin chain, and (2) holographic bulk parity recovery from the OpenQASM stabilizer circuit.
