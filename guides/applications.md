# From punctured balls to min–max limits

[Proof map](../PROOF_MAP.md) · [Section 8, p. 72](../paper.pdf#page=72) · [Simon–Smith](#simon-smith) · [Compactness](#compactness) · [Widths](#widths)

The [weighted estimate](../PROOF_MAP.md#the-weighted-inequality) does one local job in these arguments. Once we have regular, stable sheets in a punctured ball, it rules out a singularity at the center. In Simon–Smith theory the issue is the possible exceptional point. For widths the challenge comes earlier, when one has to prove regularity in the annuli.

Every use of [Theorem 1.1, p. 2](../paper.pdf#page=2) in this section requires a smooth, properly embedded, stationary support in a punctured ball, with **all components stable in that same ball**. Keep two meanings of weight separate here. A positive integer multiplicity just multiplies a component’s variations. The auxiliary density $W$ constructed from the gaps is used inside the proof of removal. One can therefore apply the theorem to the support counted once. The punctured extension is a connected disk with its center removed, so it carries a single multiplicity. A point has zero mass for the resulting integral two-varifold.

## Simon-Smith

[Corollary 8.1, pp. 72–73](../paper.pdf#page=72) concerns the original saturated collection of generalized one-parameter families on a closed three-manifold. The width is positive and the number of singular points in each exceptional slice is uniformly bounded. The construction provides a stationary integral limit smooth away from at most one point. If that point belongs to the support, the step to check is stability in a common punctured neighborhood.

[Corollary 8.2, p. 73](../paper.pdf#page=73) explains a way to verify this step. Every compactly supported variation in the punctured ball fits in one relatively compact concentric annulus. Suppose a variation there has negative second variation at the limit. On a short time interval the second derivative of the energy stays strictly negative, uniformly for sufficiently close approximants. Choose the sign of the flow separately for each approximant to start with a nonpositive first derivative. The energy then drops by a fixed amount without an initial rise. This contradicts almost minimization. The approximating sequence may depend on the annulus.

**Relation to the earlier paper.** [Theorem 2.5 of the Simon–Smith paper, p. 11](https://ariahala.github.io/files/papers/anisotropic_Meeks_Simon_Yau.pdf#page=11) used two alternative conditions on the integrand in its [removal step](https://ariahala.github.io/projects/anisotropic-genus.html#removability). Theorem 1.1 here covers the positive uniformly elliptic $C^3$ integrands of the draft without either additional condition. Corollary 8.1 keeps the prescribed family and obtains a smooth limit. The [genus estimate with multiplicities](https://ariahala.github.io/projects/anisotropic-genus.html#lifting) also needs a lifting argument.

## Compactness

[Corollary 8.3, pp. 73–74](../paper.pdf#page=73) assumes a uniform bound on mass and a bound $I$ on the number of pairwise separated unstable regions. An index bound is one way to ensure the latter.

Choose a maximal collection of shrinking, separated unstable regions along a subsequence. Their limiting centers form a set of at most $I$ points. Away from the centers, sufficiently small fixed balls are eventually stable. [Lemma 4.3, p. 31](../paper.pdf#page=31) bounds a power of curvature above two, so curvature blow-up on such a ball would violate the integral bound. Ordered graphical convergence with multiplicity follows locally. At each center, stability passes to the limit on fixed annuli, and Theorem 1.1 removes the puncture when it lies in the support.

The limiting support is smooth everywhere. The conclusion about local $C^{2,\gamma}$ convergence with multiplicity excludes up to $I$ points. A zero limit is allowed.

## Widths

[Theorem 8.4, p. 75](../paper.pdf#page=75) allows a sequence of homotopy classes with parameter complexes in subdivisions of a fixed cube. Their widths tend to $L\in(0,\infty)$. The theorem produces a stationary varifold of energy $L$ carried by finitely many disjoint connected, closed, embedded anisotropic minimal surfaces with positive integer multiplicities.

Follow the proof in dependency order.

1. **Select the limit.** [Lemma 8.5, pp. 75–77](../paper.pdf#page=75) uses pull-tight and a combinatorial deformation to choose a stationary limit almost minimizing in every sufficiently small concentric annulus about each point. The fixed ambient cube bounds the number of neighboring vertices. Interpolation on a slightly larger annulus passes from small steps in mass to small steps in flat norm.
2. **Construct replacements.** In [the proof of Theorem 8.4, pp. 81–82](../paper.pdf#page=81), minimize the endpoint energy among admissible chains supported in a compact subset of an annulus. The resulting cycles minimize on small balls and are stable in the interior. Two-dimensional minimizing regularity and local compactness give a replacement of equal energy. Almost minimization survives, so one can repeat the construction.
3. **Match the sheets.** [Lemma 8.7, pp. 78–81](../paper.pdf#page=78) uses a third replacement in a thin lens to compare two overlapping replacements. At the edge, a known sheet on one side and a narrow wedge on the other give a local quadratic mass bound by [Lemma 8.6, p. 77](../paper.pdf#page=77). The boundary flux calculation identifies normals and multiplicities. Unique continuation and barriers identify the original support. See [Figure 8.2, p. 79](../paper.pdf#page=79).
4. **Fill the centers.** Varying the annulus gives smooth support on the punctured ball. Almost minimization rules out destabilizing variations there. Theorem 1.1 completes the extension.
5. **Pass to a width.** A constant sequence of classes covers a fixed positive width. For the $p$-width, restrict nearly optimal sweepouts to their $p$-skeleta and realize their parameter spaces in a fixed cube of dimension $2p+1$. The nonzero pullback of the $p$-th power of the canonical cohomology class survives. The resulting class widths converge to $\omega_p^2(N,F)$ by [the argument on p. 82](../paper.pdf#page=82).

**Relation to the Weyl law paper.** [Theorem 1.4, pp. 3–4](https://ariahala.github.io/files/papers/Anisotropic-Weyl.pdf#page=3) treats [smooth realization](https://ariahala.github.io/projects/anisotropic-weyl.html#realization) for smooth energies sufficiently close to area in ambient dimensions three through six. Theorem 8.4 here removes the closeness hypothesis for closed connected **three-manifolds** under the draft’s regularity and ellipticity assumptions. The comparison concerns realization of widths. The Weyl asymptotic and Grassmannian equidistribution are separate statements.
