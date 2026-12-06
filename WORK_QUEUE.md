# Work Queue

## Active
### WQ-001 — Consolidate Mission 08.3 into Mission 08.3-R
Priority: Critical
Status: Pending
Branch suggestion: research/mission-08.3-R-corrections

Tasks:
- Recover and inspect the complete Mission 08.3 report and Python script from the active research artifacts.
- Preserve the original Mission 08.3 report; create a separate 08.3-R correction/audit document.
- Address the 12 correction points listed in RESEARCH_STATE.md.
- For every correction, record exact statement, assumptions, derivation/counterexample, status, and affected original section.
- Add regression tests for the two-chain support counterexample, rectangular right-inverse typing, doubled-action Hessian symmetry/inverse, restricted cut form on ker K, and SJ sign convention.
- Correct the frontier-bound hypotheses and explicitly mark nonempty-bulk saturation as OPEN unless a valid example is constructed.
- Execute all relevant tests and record versions, commands, outputs, tolerances, and limitations.
- Do not claim complete validation based only on passing implemented assertions.

Acceptance criteria:
- No conjecture or finite computational pattern is labeled as a theorem.
- Matrix dimensions and domains/codomains are explicit.
- Tests target the actual mathematical objects and counterexamples.
- Original claims remain traceable; corrections are additive.
- Report clearly distinguishes PROVED, CONDITIONAL, REFUTED, COMPUTATIONALLY VERIFIED, NUMERICAL EVIDENCE, CONJECTURE, and OPEN.

## Next
### WQ-002 — Reproducibility audit of Missions 07.2-R and 07.5-R
Priority: High
Status: Pending
- Locate the complete scripts and test fixtures for the cited mission results.
- Re-run from a clean environment.
- Check exact symbolic assertions separately from floating-point spectral calculations.
- Record Python/SymPy/NumPy/SciPy versions, tolerances, seeds, and test coverage.
- Identify claims not exercised by the scripts.

### WQ-003 — General SJ purity criterion
Priority: High
Status: Open
- State the precise hypotheses for the general purity criterion.
- Separate finite-dimensional algebraic sufficiency from physical/dynamical interpretation.
- Seek proof or counterexample; do not infer universality from the finite examples.

### WQ-004 — Physical dynamics beyond SJ positivity and CCR
Priority: Medium
Status: Open
- Identify additional assumptions needed to infer dynamics/physical content from SJ positivity and CCR.
- Keep algebraic state construction separate from dynamical interpretation.

## Backlog
- Expand exhaustive probes and regression coverage across small causal posets.
- Investigate a valid nonempty-bulk example saturating the frontier bound.
- Document explicit pairing/projection maps wherever rectangular bulk right inverses are compared.
- Maintain a claim ledger and update CHANGELOG.md only when substantive reviewed changes land.
