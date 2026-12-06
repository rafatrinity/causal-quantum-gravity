# Research Overview: Causal Quantum Gravity

## Scope

This project investigates a framework for quantum gravity using finite causal posets as the fundamental spacetime structure. The approach combines combinatorial topology with quantum field theoretic constructs.

## Core Objects

### Finite Causal Posets

A finite partially ordered set (poset) $(P, \leq)$ encodes causal relations between elementary events. The Hasse diagram provides a visual representation of these relations.

### Causal Matrices

The causal matrix $C$ for a poset $P$ is a square matrix indexed by elements of $P$, with entries $C_{xy} = 1$ if $x \leq y$ and $C_{xy} = 0$ otherwise. These matrices encode the full causal structure.

### Variational and Symplectic Structures

- **Demonstrated**: The variational formulation can be constructed on causal posets; the resulting Euler-Lagrange equations are consistent with the discrete causal structure.
- **Demonstrated**: A symplectic structure can be defined on the space of fields over a poset, using the causal matrix to construct a symplectic form.

### Green Operators

- **Demonstrated**: Green operators (advanced, retarded, and Feynman) can be defined on finite causal posets through the causal matrix.

### Peierls Bracket

- **Demonstrated**: The Peierls bracket provides a well-defined Poisson bracket on the space of functionals of fields over a causal poset, consistent with the symplectic structure.

### Sorkin-Johnston (SJ) Algebraic Construction

- **Demonstrated**: The SJ algebra can be constructed on a finite causal poset given a suitable state.
- **Numerical**: Computational checks on five small posets confirm the SJ construction for these specific cases.

## Key Caveats and Open Questions

1. **C4 as Worked Example**: The poset C4 is the validated worked example in this framework. All demonstrations are established for C4 and analogous small posets.

2. **Finite Computational Evidence Only**: Tests performed on five small causal posets constitute finite computational evidence. These do not constitute general proofs.

3. **Johnston Polynomial Ansatz**: The Johnston polynomial ansatz for constructing SJ states is demonstrated for specific cases but is **not** a universal construction.

4. **Physical Dynamics**: The SJ algebraic construction (positivity, CCR) does not by itself establish physical dynamics. Additional structure is needed to connect to dynamical laws.

5. **General Purity Criterion**: A general criterion for purity of SJ states remains to be proved.

6. **Mission 07.2-R.3**: The full Mission 07.2-R.3 script has not been independently audited in this chat.

## Directory Structure

| Directory / File | Purpose |
|---|---|
| `docs/` | Research documentation, mission summaries, mathematical definitions |
| `theory/` | Core theoretical formulations |
| `tests/` | Computational and consistency tests |
| `experiments/` | Numerical experiments |
| `papers/` | Draft papers and notes |
