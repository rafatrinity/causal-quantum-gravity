# Variational Formulation on Finite Causal Posets

## Objective

Develop a variational principle for quantum field theory on finite causal posets.

## Discrete Action

Given a finite causal poset $(P, \leq)$ and a field $\phi: P \to \mathbb{R}$, we define a discrete action functional:

$$S[\phi] = \sum_{x \leq y} L(\phi_x, \phi_y)$$

where $L$ is a Lagrangian density defined on comparable pairs.

### Demonstrated

- The variational formulation is well-defined for any finite causal poset.
- The resulting Euler-Lagrange equations respect the causal order.

## Euler-Lagrange Equations

Varying the action with respect to $\phi_z$ yields:

$$\frac{\partial S}{\partial \phi_z} = 0$$

which gives equations consistent with the causal structure of $P$.

## Consistency with Causal Structure

### Demonstrated

The Euler-Lagrange equations derived from the discrete action are consistent with the partial order. Specifically, the field at any element $x \in P$ depends only on elements $y$ such that $y \leq x$ or $y \geq x$, respecting the causal structure.

## Connection to Symplectic Structure

The variational formulation provides the foundation for the symplectic structure (see `symplectic-structure.md`). The Euler-Lagrange equations define the space of classical solutions, on which a symplectic form can be constructed using the causal matrix and Green operators.

## Caveats

1. This formulation is established for finite causal posets only.
2. C4 is the validated worked example.
3. Extension to infinite posets remains an open question.
