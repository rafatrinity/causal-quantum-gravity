# Causal Propagators on Finite Causal Posets

## Objective

Define and study Green operators (propagators) on finite causal posets, including advanced, retarded, and Feynman propagators.

## Green Operators

### Retarded Green Operator

The retarded Green operator $G_R$ is defined from the causal matrix $C$ of a finite poset $P$:

$$G_R = C^{-1} \quad \text{(where invertible)}$$

More precisely, the retarded Green operator maps source functions to solutions of the field equations with causal support.

### Advanced Green Operator

The advanced Green operator $G_A$ is similarly defined, with support in the past of the source.

### Difference: Causal Propagator

The causal propagator (commutator function) is:

$$G = G_R - G_A$$

This operator plays a central role in the symplectic structure and Peierls bracket.

### Feynman Propagator

The Feynman propagator $G_F$ is defined by:

$$G_F = \frac{1}{2}(G_R + G_A) + \frac{i}{2} G$$

or equivalently via the time-ordered product in the context of the SJ construction.

## Demonstrated Results

- **Demonstrated**: Green operators (advanced, retarded, and Feynman) can be defined on finite causal posets through the causal matrix.
- **Demonstrated**: Green operators satisfy the expected causal support properties.
- **Demonstrated**: The causal propagator $G = G_R - G_A$ is non-degenerate on the space of solutions, providing the symplectic form.

## Connection to Other Structures

### Symplectic Structure

The causal propagator $G$ defines the symplectic form on the space of solutions (see `symplectic-structure.md`).

### Peierls Bracket

The Peierls bracket is constructed using the causal propagator $G$:

$$\{F, G\} = \int_{P} \left( \frac{\delta F}{\delta \phi} G \frac{\delta G}{\delta \phi} \right) d\mu$$

### Sorkin-Johnston Construction

The Feynman propagator is used in the construction of the SJ state (see `sj-quantization.md`).

## Caveats

1. All results are for finite causal posets.
2. C4 is the validated worked example.
3. Tests on five small posets are finite computational evidence only.
4. Extension to infinite posets remains an open question.
