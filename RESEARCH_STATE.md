# Research State

## Repository status
- Repository: rafatrinity/causal-quantum-gravity
- Default branch: master
- Visibility: public (verified in GitHub UI on 2026-12-06)
- Research status: exploratory mathematical/computational framework; not a validated physical theory.
- Governance files introduced on branch chore/research-governance-and-state.

## Last state documented in the repository
The latest mission report currently present in the repository is Mission 07.5-R, documented in docs/missions/07.5-R-audit-and-corrections.md. Its status is described there as mathematically substantially approved, with explicit caveats. Mission 08.3 and 08.3-R files are not yet present in the repository at the time this state file is created.

## Results and limitations inherited from repository reports
- Mission 07.3: symmetric cut presymplectic structure and rank-bound results are documented; examples of causal incompatibility are not universal theorems.
- Mission 07.4: the BD matrix/operator and branching-poset analysis is documented. The doubled-action Hessian result does not by itself establish physical ghosts or Ostrogradsky instabilities.
- Mission 07.5: reduced phase-space and SJ constructions are distinguished from causal Green/Peierls constructions. Purity requires compatibility conditions including J^2 = -I.
- Mission 07.5-R: corrected causal support conventions and strict-support classifications; empty bulk is NOT_APPLICABLE; non-uniqueness of rectangular right inverses prevents treating G_R-G_A as automatically canonical/skew; the C4/Ksym counterexample and 18 finite experiments are documented as examples/evidence, not universal theorems.
- Repository reports retain caveats about tolerances, regression tests, exhaustive probes, general purity criteria, and the distinction between SJ positivity/CCR and physical dynamics. See the mission reports and RESEARCH_LOG.md for exact scope.

## Current research work known from the active research conversation (not yet committed to this repository)
The active research conversation has progressed beyond the repository's latest committed mission report to Mission 08.3. This is a conversation-level status, not yet a repository-verified or committed report. The following Mission 08.3 audit corrections are pending consolidation into a dedicated 08.3-R report:
1. A.1 one-sided support condition must be globally one-sided; per-entry union of retarded or advanced support is false. Counterexample: two-element chain with G=[[2,1],[1,2]] and K=G^{-1}=(1/3)[[2,-1],[-1,2]].
2. Rectangular bulk right inverses are not covered by a square symmetric no-go; Y4/Lambda4 examples have causal right inverses.
3. For doubled action S=psi^T B phi, Hessian H=[[0,B^T],[B,0]] is symmetric; if B is invertible, H is invertible and its inverse is symmetric. B^{-1}-(B^T)^{-1} is algebraically skew but is not automatically a Peierls bracket.
4. The expression G_A=G_R^T is dimensionally invalid for a rectangular bulk right inverse unless explicit pairing/projection maps are supplied.
5. Omega=P_A H-H P_A is an algebraic cut commutator, not by itself a Dirac reduction; invertible B gives only the trivial full Euler-Lagrange solution.
6. Quotient by radical is standard; radical is not automatically gauge. Conditions previously called C.2 are sufficient for full cut-form nullity, not necessary for radical after restricting to the solution space. If S parametrizes the solution space, the restricted radical condition is S^T Omega_Sigma S z=0.
7. The decoupled-mode example has not established a propagating oscillator; classify it as an off-shell null direction/algebraically decoupled mode.
8. The gauge code tested a zero matrix rather than the actual cut form restricted to ker K.
9. The cut-rank identity/min-cut bound is correct; conservation across cuts holds when membership changes only among bulk elements and isolated assignment is fixed. The frontier bound requires no isolated vertices and existence of interior cuts. A saturation example for nonempty bulk remains open.
10. The SJ W Hermiticity, positivity, CCR, rank, Schur-complement quotient metric, and finite-spectrum polynomial functional-calculus proof were reported as valid, subject to exact hypotheses.
11. The definite SJ complex-structure sign was reversed: if J=2 Delta^{-1} S, then Delta J=2S>0, not -Delta J=2S>0; alternatively reverse J convention consistently.
12. The Python code embedded in the Mission 08.3 consolidation report executed with return code 0 and all implemented assertions passed, but tests are incomplete and do not establish untested claims.

Do not describe the above Mission 08.3 items as repository-verified: the relevant report/code is not yet committed here. Treat them as conversation-provided research notes pending independent repository integration and review.

## Immediate scientific priority
Prepare Mission 08.3-R as a dedicated correction/audit report. Correct support-direction quantifiers, dimensional typing of rectangular maps, Peierls interpretation, cut-form versus Dirac reduction, radical versus gauge language, decoupled-mode classification, gauge-code test target, frontier-bound hypotheses, and SJ sign convention. Expand regression tests to test the actual restricted cut form on ker K and the stated counterexamples. Preserve all original Mission 08.3 claims in the correction trail rather than silently replacing them.

## Verification status
- Repository inspection was performed through GitHub UI.
- No Mission 08.3-R file has yet been added.
- No code/tests have been run as part of this governance setup.
- This document is a navigation/state summary, not a new mathematical proof or independent audit.
