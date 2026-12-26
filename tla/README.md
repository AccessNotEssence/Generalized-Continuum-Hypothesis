# TLA+ State-Machine Models (`tla/`)

**Scheduled Implementation Phase:** Phase 2C  
**Architectural Reference:** [`../LANGUAGE_ALLOCATION.md`](../LANGUAGE_ALLOCATION.md)

## Planned Specifications & Epistemic Boundaries

* `Act3_FiniteForcing.tla` (& `.cfg`) — **`[Finite Toy Model]`**: Exhaustively model-checked finite forcing partial order `(ℙ, ≤)` illustrating upward-closed filter compatibility, incompatible binary branching conditions, and generic intersection with every dense set `D` in a finite ground collection.
* `Act5_CausalSet.tla` (& `.cfg`) — **`[Finite Toy Model]`**: Locally finite Causal Set `(C, ≼)` sequential birth dynamics verifying strict partial-order invariants (irreflexivity/acyclicity, transitivity) and finite Alexandrov causal-diamond intervals.
