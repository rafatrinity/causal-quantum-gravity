# Mathematical Definitions

## 1. Finite Causal Posets

### Definition 1.1 (Causal Poset)
A finite causal poset is a finite partially ordered set $(P, \leq)$ where $\leq$ is a reflexive, antisymmetric, transitive relation on the finite set $P$.

### Definition 1.2 (Hasse Diagram)
The Hasse diagram of a poset $(P, \leq)$ is the directed graph with vertex set $P$ and edge set $E = \{(x, y) \in P \times P : x \prec y\}$, where $x \prec y$ means $x \leq y$ and $x \neq y$ with no $z \in P$ such that $x \leq z \leq y$.

### Definition 1.3 (Causal Matrix)
For a finite poset $P = \{p_1, \ldots, p_n\}$, the causal (incidence) matrix $C \in \{0,1\}^{n \times n}$ is defined by:
$$C_{ij} = \begin{cases} 1 & \text{if } p_i \leq p_j \\ 0 & \text{otherwise} \end{cases}$$

## 2. Variational Formulation

### Definition 2.1 (Discrete Action)
Given a finite poset $P$, a discrete action functional $S[\phi]$ for fields $\phi: P \to \mathbb{R}$ (or a vector space) can be defined as a sum over comparable pairs:
$$S[\phi] = \sum_{x \leq y} L(\phi_x, \phi_y)$$

### Remark 2.2
The Euler-Lagrange equations derived from a discrete action are consistent with the causal structure of $P$.

## 3. Symplectic Structure

### Definition 3.1 (Symplectic Form)
Given the causal matrix $C$ and a Lagrangian, a symplectic form $\omega$ can be constructed on the space of fields over $P$. The retarded and advanced Green operators define the symplectic structure.

### Theorem 3.2 (Demonstrated)
For finite causal posets, the space of solutions to the Euler-Lagrange equations admits a well-defined symplectic form.

## 4. Green Operators

### Definition 4.1 (Green Operator)
Given the causal matrix $C$, the advanced ($G_A$), retarded ($G_R$), and Feynman ($G_F$) Green operators can be defined.

### Demonstrated
Green operators satisfy the expected causal support properties on finite posets.

## 5. Peierls Bracket

### Definition 5.1 (Peierls Bracket)
For functionals $F, G$ of the field configuration, the Peierls bracket is defined by:
$$\{F, G\} = \int_{P} \left( \frac{\delta F}{\delta \phi} G_R \frac{\delta G}{\delta \phi} - \frac{\delta G}{\delta \phi} G_R \frac{\delta F}{\delta \phi} \right) d\mu$$

### Demonstrated
The Peierls bracket yields a well-defined Poisson bracket on the algebra of functionals over $P$, consistent with the symplectic structure.

## 6. Sorkin-Johnston Algebraic Construction

### Definition 6.1 (SJ State)
A SJ state on a finite poset $P$ is defined via a density matrix constructed from the SJ algebra.

### Johnston Polynomial Ansatz
The Johnston polynomial ansatz attempts to construct SJ states from the causal matrix. This ansatz has been shown to work for specific cases but is **not** universal.

### Caveat
The SJ algebraic construction (positivity, CCR) does not by itself establish physical dynamics.
