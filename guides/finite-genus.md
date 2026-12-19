# How genus bounds curvature

[Proof map](../PROOF_MAP.md#finite-genus) · [Theorem 1.2, p. 3](../paper.pdf#page=3) · [Tangency and genus diagrams, p. 21](../paper.pdf#page=21)

The [stable proof](../PROOF_MAP.md#the-weighted-inequality) needs the weight because differentiating a radial cutoff can cost too much when many sheets cross the same annulus. With finite genus we can get directly to the shared removal criterion, $\int |A|^2\,d\mu<\infty$. The quantity we count now is the number of tangencies to stationary disks.

**Finite genus does not control the number of ends a priori.** Cutting out a small ball introduces new boundary curves whose total curvature may be hard to estimate. The draft keeps a single outer boundary $\Gamma$ and counts saddles on the punctured surface itself. No stability hypothesis enters this argument.

## Choose a substitute for the Gauss map

For an autonomous integrand, planes are stationary, so a tangency to a plane is detected by its normal. If the energy varies with position, the planes need to move. [Lemma 3.3, p. 19](../paper.pdf#page=19) constructs a family of height functions $u_e$, indexed by directions $e\in S^2$, whose level sets are stationary disks. Each function is normalized by $u_e(0)=0$.

At a point $x$, let $N_e(x)$ be the unit gradient direction of $u_e$. The map $e\mapsto N_e(x)$ is close to the identity in $C^1$ and has an inverse $\xi\mapsto E(x,\xi)$. For a choice of surface normal $n(x)$, the direction $E(x,n(x))$ records one of the two stationary leaves tangent to the surface at $x$.

For almost every $e$, the [regularity argument on pp. 19–20](../paper.pdf#page=19) makes the tangencies nondegenerate. A defining function of the tangent stationary leaf has intrinsic Hessian with zero $P$-trace there. With $P$ positive definite, a nonsingular such Hessian in two dimensions has negative determinant. Each tangency therefore contributes index $-1$. Generic directions also avoid interior tangencies at height zero.

## Bound the number of saddles using one outer boundary

Fix a generic $e$. Let $b_e$ count critical points on $\Gamma$ and $g_0$ bound the sum of the genera of disjoint compact subsurfaces. For either sign of $u_e$ write $u=\pm u_e$ and choose a positive regular level $t$. The region $S_t=\{u\ge t\}$ stays away from zero.

1. **Every piece reaches the outside.** A component of $\{u>t\}$ missing $\Gamma$ would have an interior maximum. A component of $\{u<t\}$ missing $\Gamma$ must accumulate at the puncture. The [disk barrier (3.5), p. 18](../paper.pdf#page=18) traps the value at zero between the extreme boundary values of that piece. They would all equal $t$, contrary to $u(0)=0$.
2. **The genus controls the closed cuts.** Cutting along the interior level circles gives at most $b_e$ pieces, by counting intervals on $\Gamma$. Form a graph with one vertex per piece and one edge per cut circle. Each independent cycle contributes a handle when compact collars and joining paths are glued back. The cycle rank is at most $g_0$, so at most $g_0+b_e$ cut circles occur. This count works even when a piece has many ends.
3. **Convert the count to an index bound.** There are at most $b_e$ additional boundary components of $S_t$ meeting $\Gamma$, so $\chi(S_t)\ge-3g_0-2b_e$. The projected normal field points outward along the cuts. A collar corrects its behavior on the fixed boundary at an index cost at most $b_e$. Poincaré–Hopf therefore gives at most $b_e-\chi(S_t)$ saddles.

Let $t$ decrease to zero through regular values and sum both signs. The [bound on p. 22](../paper.pdf#page=22) is $6(g_0+b_e)$.

## Integrate over directions

The area formula on the normal circle bundle of $\Gamma$ gives $\int_{S^2}b_e\,de<\infty$. The surface map $x\mapsto E(x,n(x))$ has differential $D_xE+D_\xi E\,A$. The second coefficient is uniformly invertible. Using [the determinant bound (2.9), p. 11](../paper.pdf#page=11), its absolute Jacobian satisfies

$$
\big|\operatorname{Jac}(E(\cdot,n(\cdot)))\big|\ge c|A|^2-C .
$$

The saddle count bounds the integral of the Jacobian by the area formula. [Proposition 3.1, p. 16](../paper.pdf#page=16) controls the constant error by finite area. This gives finite total curvature.

[Proposition 3.2, p. 18](../paper.pdf#page=18) finishes the proof. Curvature rescaled by the distance to the puncture tends to zero. The radial function yields annular ends, stationary disks fill them, and strong comparison rules out distinct tangent extensions through the same point.
