# Mission 07.2 R2–R3

## Overview

This document covers Results 2 and 3 of Mission 07.2, which extend the causal quantum gravity framework to the Sorkin-Johnston (SJ) algebraic construction and the analysis of quantum states on finite causal posets.

## R2: SJ Algebraic Construction on Finite Posets

### Result 2.1 (Demonstrated)
The SJ algebra can be constructed on any finite causal poset $P$ given a suitable state. The construction proceeds as follows:

1. Given a finite poset $P$ and its causal matrix $C$.
2. Define the Green operator $G = G_R - G_A$ from the causal matrix.
3. The SJ algebra is defined on the space of fields over $P$ using $G$.
4. A state is constructed as a density matrix in the SJ algebra.

### Caveat
The SJ construction is algebraic. Positivity and the canonical commutation relations (CCR) are satisfied, but this does not by itself establish physical dynamics.

## R3: Analysis of SJ States

### Result 3.1 (Numerical)
Computational tests on five small causal posets (including C4, the validated worked example) confirm:

- The SJ state can be explicitly computed for these posets.
- The positivity condition holds for the computed states.
- The CCR is satisfied in these specific cases.

### Result 3.2 (Numerical)
The Johnston polynomial ansatz produces valid SJ states for the tested small posets. However:

- **The Johnston polynomial ansatz is not universal.** It has been shown to fail for certain posets.
- Its validity is limited to specific classes of finite posets.

### Conjecture / Open Question
A general criterion for purity of SJ states remains to be proved. The relationship between the purity of SJ states and the causal structure of the underlying poset is not fully understood.

## Classification Summary

| Result | Status | Notes |
|---|---|---|
| SJ algebra construction | Demonstrated | For finite causal posets |
| Positivity of SJ state | Demonstrated for C4; Numerical for other small posets | Finite computational evidence only |
| CCR satisfaction | Demonstrated for C4; Numerical for other small posets | Finite computational evidence only |
| Johnston polynomial ansatz | Demonstrated for specific cases | Not universal |
| General purity criterion | Open | To be proved |

## Caveats

1. C4 is the validated worked example.
2. Tests on five small posets are finite computational evidence only.
3. The Johnston polynomial ansatz is not universal.
4. SJ algebraic positivity and CCR do not establish physical dynamics.
5. The general purity criterion remains to be proved.
6. The full Mission 07.2-R.3 script has not been independently audited in this chat.

## Next Steps

- Investigate conditions under which the Johnston polynomial ansatz extends beyond the currently tested posets.
- Develop a general purity criterion for SJ states.
- Explore the connection between the SJ algebraic structure and physical dynamics.
