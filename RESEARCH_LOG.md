# Research Log

## Scope

This repository documents research on a framework for quantum gravity based on finite causal posets, causal matrices/Hasse diagrams, variational and symplectic structures, Green operators, the Peierls bracket, and the Sorkin-Johnston algebraic construction.

## Structure

- `docs/` — Research planning, mathematical definitions, mission summaries.
- `theory/` — Core theoretical frameworks and formulations.
- `tests/` — Computational and consistency tests.
- `experiments/` — Numerical experiments on small causal posets.
- `papers/` — Draft papers and related writing.

## Status Legend

- **Demonstrated**: Proven or analytically worked out results.
- **Numerical**: Finite computational evidence (not general proofs).
- **Conjecture / Open**: Plausible but unproven statements or open questions.

## Caveats

1. C4 is the validated worked example.
2. Tests on five small posets are finite computational evidence only.
3. Johnston polynomial ansatz is not universal.
4. SJ algebraic positivity and CCR do not by themselves establish physical dynamics.
5. The general purity criterion remains to be proved.
6. The full Mission 07.2-R.3 script has not been independently audited in this chat.

## Mission Updates (07.3 through 07.5-R)

### Mission 07.3 — Symmetric Cut Presymplectic Structure
- **Document**: [`docs/missions/07.3-symmetric-cut-presymplectic-structure.md`](docs/missions/07.3-symmetric-cut-presymplectic-structure.md)
- **Status**: Substantially documented.
- **Key results**: Definition of Omega_sigma = P_A K - K P_A as skew presymplectic form conserved on ker K_bulk; Green identity A|B cross term; rank bound rank(omega) ≤ 2·min_cut rank(K_AB) ≤ 2·min(|min P|, |max P|) under no-isolated-vertices and interior-cut assumptions; proof uses A = min(P), B = P \ min(P) and A = P \ max(P), B = max(P), NOT min/max as a partition; quotient by radical yields symplectic space; sign convention for theta/omega must be stated consistently; unequal min/max generally forces degeneracy under hypotheses; equality between Im Delta and solution space is not universal; D5/R7/P10 causal incompatibilities are observed examples, not a universal theorem; empty bulk (L2,2) is NOT_APPLICABLE, not failure.

### Mission 07.4 — BD Operator and Branching Posets
- **Document**: [`docs/missions/07.4-bd-operator-and-branching-posets.md`](docs/missions/07.4-bd-operator-and-branching-posets.md)
- **Status**: Substantially documented.
- **Key results**: BD matrix triangular with nonzero diagonal has causal inverse; inverse support contained in causal cone but not necessarily nonzero on every causal pair; BD operator nonsymmetric with nonzero cover couplings, hence not Hessian of real single-field quadratic action; symmetrized cut form theorem and rank bound; doubled action Hessian [[0, B^T],[B,0]] has signature (n,n) but does not by itself establish physical ghosts/Ostrogradsky; doubled symmetric invertible Hessian has symmetric inverse and zero antisymmetric Peierls part; refutation of blanket claims that symmetric operators cannot admit strict propagators; D4/D5 provide nondegenerate enlargement examples; rank(Delta) is choice-dependent when solver-selected free parameters exist.

### Mission 07.5 — Reduced Phase Space and SJ
- **Document**: [`docs/missions/07.5-reduced-phase-space-and-sj.md`](docs/missions/07.5-reduced-phase-space-and-sj.md)
- **Status**: Substantially documented.
- **Key results**: Distinguish causal Green/Peierls from reduced phase-space Poisson and SJ constructions; for symmetric K, Omega_sigma = P_A K - K P_A conserved on solution space; quotient radical yields symplectic space, Pi = Omega_bar^{-1}; observable map R yields Delta_eff = R^T Pi R; natural observable subspace E_nat = (ker omega_sigma)^perp yields surjective map to physical dual; SJ construction for positive metric M with A = M^{-1/2}(i Delta_eff)M^{-1/2}, W_M = M^{1/2} A_+ M^{1/2}; positivity/Hermiticity/CCR and rank-half-Delta under nondegeneracy; purity requires compatible J^2 = -I; quotient metric descent with Schur complement Mbar = M11 - M10 M00^{-1} M01 positive; analytic proof of SJ cut-independence on quotient.

### Mission 07.5-R — Audit and Corrections
- **Document**: [`docs/missions/07.5-R-audit-and-corrections.md`](docs/missions/07.5-R-audit-and-corrections.md)
- **Status**: **Mathematically substantially approved** (with caveats below).
- **Key results**: Causal support directions corrected for C_ij = 1 iff e_i ≺ e_j; corrected D5/R7/B6 strict-support statuses; empty bulk = NOT_APPLICABLE; Peierls difference G_R - G_A not canonical/automatically skew on bulk when right inverses nonunique; D4 example unique with both differences zero; C4/Ksym cut counterexample with explicit matrices showing unequal SJ states under independent local metrics; 18 experiments (6 posets × 3 symmetric operators) support examples, not universal theorem; code uses SymPy exact algebra + NumPy/SciPy spectral numerics; no claim of independent execution of full script; caveats on tolerances, regression tests, and exhaustive probes.

### Overall Project Status

- Mission 07.5-R is marked as **mathematically substantially approved** in this audit pass.
- The project **remains exploratory** and is **not a validated physical theory**.
- The repository remains **private** pending final documentation and reproducibility review.
