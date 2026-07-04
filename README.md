# Hyperbolic Toral Automorphisms

A short self-contained proof that every hyperbolic toral automorphism is chaotic on the
n-torus $\mathbb{T}^n$, in the sense of Devaney.

**[Read the full proof (PDF)](report.pdf)**

## Statement

Let $A$ be an integer matrix with $\det A = \pm 1$ and no eigenvalue on the unit circle
("hyperbolic"). The induced map $L_A([x]) = [Ax]$ on $\mathbb{T}^n = \mathbb{R}^n/\mathbb{Z}^n$
is a homeomorphism.

> **Theorem.** Every hyperbolic toral automorphism $L_A$ is chaotic on $\mathbb{T}^n$ in the
> sense of Devaney: its periodic points are dense, it is topologically transitive, and it
> depends sensitively on initial conditions.

## Proof structure

1. **Periodic points are dense** — every rational point of $\mathbb{T}^n$ is periodic under
   $L_A$, via a pigeonhole argument on the finite sets $\{[\alpha/k] : \alpha \in \mathbb{Z}^n\}$.
2. **A density criterion** — a linear subspace $V \subseteq \mathbb{R}^n$ projects densely
   onto $\mathbb{T}^n$ iff $V^\perp \cap \mathbb{Z}^n = \{0\}$, reducing the higher-dimensional
   case to Kronecker's theorem on lines.
3. **Stable/unstable manifolds are dense** — applying the criterion to the stable and
   unstable subspaces of $A$, using the adjoint identity to identify $(W^s)^\perp = W^u(A^T)$.
4. **Topological transitivity** — density of the unstable manifolds, combined with expansion
   of $A$ along $W^u$, is used to show every unstable disk eventually $\epsilon$-covers the
   torus.
5. **Conclusion** — periodic density and transitivity together imply sensitive dependence
   (Banks et al., 1992), so all three conditions of Devaney chaos hold.

## Context

A standalone pure-mathematics essay written during the *Technical Mathematics* program at
Linnaeus University. The proof draws on topological dynamics, linear algebra (the
hyperbolic splitting into stable/unstable subspaces), and a bit of number theory
(Kronecker's theorem, Q-linear independence). No code is associated with this project — it
is a written proof, typeset in LaTeX.

## Author

Jesper Bern Sanders
