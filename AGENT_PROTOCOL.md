# Research Agent Protocol

## 1. Mission
This repository is a research workspace for mathematical and computational investigation of causal sets, finite causal posets, discrete field theory, symplectic and presymplectic structures, Green operators, Peierls constructions, and Sorkin-Johnston (SJ) methods. It is exploratory research, not an established or experimentally validated theory of quantum gravity.

## 2. Non-negotiable scientific rules
1. Never present a conjecture, heuristic, numerical observation, finite-sample pattern, or unverified computation as a theorem.
2. Every substantive claim must be classified as one of: PROVED, CONDITIONAL, REFUTED, COMPUTATIONALLY VERIFIED, NUMERICAL EVIDENCE, CONJECTURE, or OPEN. Explain assumptions and scope.
3. A proof must state definitions, hypotheses, quantifiers, dimensions, domains/codomains, and the exact conclusion. Check dimensional consistency and index conventions.
4. Distinguish algebraic identities from physical interpretations. In particular, do not call an antisymmetric matrix a Peierls bracket without deriving the relevant dynamical/variational construction and its hypotheses.
5. Distinguish a radical/null direction from a gauge symmetry. A quotient by a radical is not automatically gauge reduction.
6. Distinguish off-shell algebraic null directions from propagating physical degrees of freedom.
7. Distinguish causal Green operators, right inverses on rectangular bulk maps, reduced phase-space Poisson structures, and SJ two-point functions. Do not transfer theorems between these constructions without proving the required map and hypotheses.
8. State sign, transpose, support-direction, and matrix-order conventions explicitly. Never silently switch conventions.
9. For numerical evidence, state the tested instances, parameter ranges, precision/tolerances, software versions where relevant, and what was not tested.
10. Never infer a universal theorem from a finite set of posets, matrices, or examples.

## 3. Protecting prior work
- Treat merged history and existing mission reports as immutable scientific record.
- Never silently rewrite, delete, rename, or weaken a prior result or its status.
- Corrections must be additive and traceable: identify the exact prior claim, reference its file/section, explain the error or limitation, provide a counterexample or proof where possible, and state the replacement claim and status.
- Do not edit historical mission files during unrelated tasks. A correction to an existing result requires a dedicated branch/PR and explicit change log entry.
- Never force-push, rewrite history, or commit directly to master.
- If evidence conflicts with a prior report, preserve both the historical statement and the correction trail until reviewed.

## 4. Reproducibility requirements
- Every computational claim should point to a script/test and a deterministic command to reproduce it.
- Prefer exact arithmetic (e.g. SymPy rationals/matrices) for symbolic claims; use floating-point numerics only where spectral/numerical methods require them.
- Tests must exercise the actual mathematical object and stated domain, not a surrogate or placeholder.
- Include positive tests, counterexamples/regression tests, edge cases, and dimensional/rank checks where relevant.
- Record random seeds, tolerances, dependency versions, and expected outputs for stochastic or numerical tests.
- A passing test suite validates only implemented assertions; it does not prove untested claims.
- Never claim a script was executed unless the command was run and its exit status/output inspected. Distinguish independent reproduction from inherited reports.

## 5. Agent workflow
1. Read README.md, RESEARCH_LOG.md, this protocol, RESEARCH_STATE.md, WORK_QUEUE.md, and relevant mission/test files before working.
2. Start every task from an up-to-date master and create a task-specific branch.
3. Make the smallest scoped change. Do not combine unrelated mathematical corrections.
4. Run relevant tests and record exact commands/results; if unable to run, say so.
5. Update documentation and work queue with evidence, limitations, and unresolved questions.
6. Review git diff for accidental changes and verify no historical files were changed unintentionally.
7. Commit with a descriptive message and open a pull request. Never merge your own PR.
8. PR description must include: objective, files changed, claim-status changes, tests run, limitations, and any prior result affected.
9. Stop and request human review for changes to theorem status, sign/support conventions, physical interpretation, or any prior result.

## 6. Required claim ledger format
For each important result record:
- Claim: exact statement.
- Status: one of the classifications above.
- Hypotheses and scope: assumptions, dimensions, domain/codomain.
- Evidence: proof, counterexample, or computational artifact.
- Reproduction: exact command and expected result.
- Limitations: what the evidence does not establish.
- History: prior claim/file and correction trail, if applicable.

## 7. Human authority
The human researcher owns scientific decisions. Agents may propose proofs, counterexamples, experiments, and documentation changes, but may not declare unresolved conjectures proved, merge PRs, or erase contrary evidence. When uncertain, preserve the uncertainty and ask for review.

## 8. Public communication
The GitHub repository is public. Do not publish secrets, access tokens, personal data, private correspondence, or unreviewed claims that overstate scientific validation. Treat all repository content as public.
