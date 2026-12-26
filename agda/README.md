# Cubical Agda Proofs & `--js` Dynamic SVG Engine (`agda/`)

**Scheduled Implementation Phases:** Phase 2B (Core Proofs + SVGs `00–03`) & Phase 2C (SVGs `04–06`)  
**Architectural Reference:** [`../LANGUAGE_ALLOCATION.md`](../LANGUAGE_ALLOCATION.md)

## Planned Modules & Epistemic Boundaries

* `GCH/Act1_DistinctionDiagonal.agda` — **`[Established Theorem]`**: Spencer-Brown binary distinction involution algebra and constructive Cantor diagonal bit-flip producing the fugitive stream `r*` provably distinct from every row `f n`.
* `GCH/Act4_CubicalCohesion.agda` — **`[Established Theorem]`**: Cubical interval `I` path constructions, homotopy cohesion primitives, and pointed loop/suspension witnesses.
* `GCH/ClassicalHorizon.agda` — **`[Axiomatic Interface]`**: Parameterized module records isolating classical excluded-middle and continuum-cardinality horizon hypotheses.
* `Render/SVG.agda` & `Render/GenerateAll.agda` — **`[Conceptual Perspective]`**: Pure-functional typed SVG Combinator DSL compiled via `agda --js` to deterministically emit standalone animated exhibits `../assets/gch/00..06.svg`.
