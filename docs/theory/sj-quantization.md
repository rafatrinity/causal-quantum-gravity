# Sorkin-Johnston (SJ) Quantization

## Objective

Apply the Sorkin-Johnston (SJ) algebraic construction to finite causal posets and analyze the resulting quantum states.

## The SJ Construction

### Overview

The SJ construction provides a method to define a quantum state on a finite-dimensional Hilbert space associated with a causal poset. It generalizes the algebraic approach to quantum field theory to discrete spacetime.

### Construction Steps

1. Given a finite causal poset $(P, \leq)$ with causal matrix $C$.
2. Define the causal propagator $G = G_R - G_A$ from the Green operators.
3. Construct a positive sesquilinear form on the space of fields over $P$.
4. Complete the space to obtain a Hilbert space.
5. Define the SJ state as a density matrix on this Hilbert space.

### Demonstrated

- The SJ algebra can be constructed on a finite causal poset given a suitable state.
- The construction has been validated for the poset C4 and five small posets.

## Johnston Polynomial Ansatz

### Description

The Johnston polynomial ansatz is a method for constructing SJ states using polynomial functions of the causal matrix.

### Status

- **Demonstrated** for specific small posets (including C4).
- **Not Universal**: The Johnston polynomial ansatz is **not** a universal construction. It fails for certain posets.

## Positivity and CCR

### Positivity

- **Demonstrated**: The SJ state constructed for C4 is positive.
- **Numerical**: Computational checks on five small posets confirm positivity for these cases.

### Canonical Commutation Relations (CCR)

- **Demonstrated**: The CCR are satisfied for C4.
- **Numerical**: Computational checks on five small posets confirm CCR for these cases.

### Important Caveat

The SJ algebraic positivity and CCR do **not** by themselves establish physical dynamics. Additional structure is needed to connect the algebraic construction to dynamical laws.

## Purity Criterion

### Open Question

A general criterion for purity of SJ states remains to be proved. The relationship between the purity of SJ states and the causal structure of the underlying poset is not fully understood.

### Current Status

- Purity has been analyzed for C4 and specific small posets.
- No general criterion exists.

## Summary of Results

| Result | Status | Notes |
|---|---|---|
| SJ algebra construction | Demonstrated | For finite causal posets |
| Positivity (C4) | Demonstrated | Analytically verified |
| Positivity (5 small posets) | Numerical | Finite computational evidence |
| CCR (C4) | Demonstrated | Analytically verified |
| CCR (5 small posets) | Numerical | Finite computational evidence |
| Johnston polynomial ansatz | Demonstrated for specific cases | Not universal |
| General purity criterion | Open | To be proved |

## Caveats

1. C4 is the validated worked example.
2. Tests on five small posets are finite computational evidence only.
3. The Johnston polynomial ansatz is not universal.
4. SJ algebraic positivity and CCR do not establish physical dynamics.
5. The general purity criterion remains to be proved.
6. The full Mission 07.2-R.3 script has not been independently audited in this chat.
