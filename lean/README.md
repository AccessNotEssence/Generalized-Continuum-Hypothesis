# Lean 4 Formalization Workspace (`lean/`)

**Scheduled Implementation Phase:** Phase 2B  
**Architectural Reference:** [`../LANGUAGE_ALLOCATION.md`](../LANGUAGE_ALLOCATION.md)

## Planned Modules & Epistemic Boundaries

* `GCH/Act1_CantorDedekind.lean` — **`[Established Theorem]`**: Machine-checked proof of Cantor's Theorem (no surjection `X → Set X`, cardinality jump `|X| < |P(X)|`) and Dedekind-infinity via proper injective self-embeddings (`ℕ` witness).
* `GCH/Act4_CantorSet.lean` — **`[Established Theorem]`**: Ternary symbolic model of the Cantor set (`ℕ → Bool` / `{0, 2}^ℕ`), middle-third IFS contraction invariance, and uncountability proof.
* `GCH/ClassicalHorizon.lean` — **`[Axiomatic Interface]`**: Quarantined record interfaces encapsulating the Continuum Hypothesis (`CH : 2^ℵ₀ = ℵ₁`) versus forcing-axiom saturation (`2^ℵ₀ = ℵ₂`) without polluting global axioms.
