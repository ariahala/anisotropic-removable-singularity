# Proof map · How sheet separation becomes a weight

[Paper](paper.pdf) · [Source](paper.tex) · [Build the weight](#building-the-weight) · [The key inequality](#the-weighted-inequality) · [Finite genus](#finite-genus) · [Simon–Smith](#simon-smith) · [Compactness](#compactness) · [Widths](#widths) · [Results by number](#results-by-number)

Picture two nearby pieces of a stationary surface. One is a small positive normal graph over the other. Call the distance between them $h$, and the distance to the puncture $r$. **Give less weight to a sheet where $h/r$ is small.** That helps with crowding. The reason to use this particular quantity is that we also know an equation for $h$. It will control the cost of differentiating the weight.

This is the idea behind the [stable theorem](paper.pdf#page=2). There is also an [independent proof under finite genus](#finite-genus) that counts saddles and needs no stability.

[![From two nearby sheets to the weight, the weighted inequality and the contradiction.](proof-map.svg)](proof-map.svg)

## Stable

[Theorem 1.1, p. 2](paper.pdf#page=2) assumes that all components are stable in one common punctured neighborhood. The goal is to show that the surface extends through the missing point as one embedded disk.

### Building the weight

**What is $W$?** Rescale every annulus to unit size. In these units area is measured by $dm=r^{-2}d\mu$, where $\mu$ is Euclidean surface area in the chart. Giving a region weight $W$ means counting it with mass $\int W\,dm$. The proof uses the square root of the final density as a stability test, after a correction and cutoffs.

**Why change it?** Suppose the puncture cannot be filled. Then the rescaled annular areas have a growth exponent $0<\alpha<1$ by [Proposition 3.4, p. 22](paper.pdf#page=22). We can start with roughly $W_0=r^\alpha$ on selected bands of annuli. We want a much smaller exponent $\theta$ so the radial derivative costs little. Switching directly to $r^\theta$ can concentrate the mass at the inner cutoff.

**Try it on two graphs.** Multiply by a power of their relative separation. With $D=r\nabla_\Sigma$ the calculation is

$$
W=r^\alpha(h/r)^{\alpha-\theta}=r^\theta h^{\alpha-\theta},
\qquad
D\log W=\theta D\log r+(\alpha-\theta)D\log h .
$$

We traded part of the radial derivative for a derivative of the gap. To first order $h$ solves the Jacobi equation. Testing the equation for $\log h$ with $W$ bounds the weighted norm of $D\log h$ by that of $D\log W$ with **leading constant one**. The factor $\alpha-\theta$ is strictly less than one. That gives room to absorb this new term.

**Why go beyond the nearest gap?** The nearest neighbor can switch. Even a very close pair may have little of the current mass, so its spacing alone tells us little about how much mass is nearby. [Section 6, pp. 51–52](paper.pdf#page=51) replaces that single gap by a length determined by a count.

1. Grow a short interval on the normal through $x$, measuring its length $t$ in units of $r(x)$. Count each sheet it meets, including $x$, with its current mass $W(y)$. Call the sum $\sigma_x(t)$.
2. With current exponent $\beta$, stop when $t^\beta\sigma_x(t)$ reaches a chosen threshold, or at a cap. A more crowded interval can reach the same threshold sooner.
3. Average the logarithm of this stopping length over thresholds and positions of $x$ in the interval. Call the exponential of the average $L$. Lower $\beta$ to $\beta'$ and multiply $W$ by $L^{\beta-\beta'}$, up to normalization. Repeat until the exponent is $\theta$.

When a sheet entering the interval triggers the stop, the derivative of its gap reappears. Between arrivals we differentiate the mass already inside. [Work through both cases](guides/separation.md).

### The weighted inequality

Let $W_N$ be the resulting density. The last test uses $d\nu=f^2\,dm$, where $f^2$ is the normalized product of $W_N$, a squared cutoff and an angular correction $e^{\theta g}$. Write

$$
\Gamma=D\log(W_Ne^{\theta g}),\qquad X=D(\log r+g).
$$

Thus $\Gamma$ is the derivative of the corrected log density before cutting off, and $\theta X$ is its radial part with the same correction. The actual estimate on [p. 70](paper.pdf#page=70) gives

$$
\|\Gamma-\theta X\|\le\alpha_1\|\Gamma\|+o(\theta),\qquad \alpha<\alpha_1<1.
$$

Both norms use $\|V\|^2=\int\langle V,PV\rangle\,d\nu$ with the ellipticity tensor $P$. **The part coming from the gaps is strictly smaller in this norm than the whole derivative, up to a vanishing error.** Every step must be estimated with the same final weight. The decrements of the exponent add up to $\alpha-\theta$. [Appendix A, p. 83](paper.pdf#page=83) controls the losses from averaging so the coefficient stays below one.

### What the estimate rules out

The inequality forces $\|\Gamma\|=O(\theta)$. Stability then gives small weighted curvature, and radial divergence shows that the radial direction is almost tangent. In particular $\|X\|$ stays bounded below. Squaring the inequality now forces a **positive** average derivative in the corrected radial direction. Integration by parts gives an incompatible upper bound. Together they would imply

$$
c_0\theta\ \le\ \langle\Gamma,X\rangle_{P,\nu}\ \le\ o(\theta).
$$

This is impossible for small $\theta$. It rules out the growth required by a nonremovable stable puncture. The extended disk is stable as well.

**Where does the work go?** The first test of the gap equations makes the cutoff errors small where the sheets can only be graphed on tiny disks. The second test gives the inequality above. For the upper bound, an error of order $\theta$ could still hide the positive derivative. Following the surface once around a sphere improves that error to $o(\theta)$, even if the path returns on a different sheet.

[See the two tests](guides/stability.md) · [Figure 1.1, p. 8](paper.pdf#page=8) · [The sign in Figure 7.4, p. 71](paper.pdf#page=71)

## Where the proofs meet

Both theorems concern a properly embedded, boundaryless stationary surface accumulating at a point $p$ in a punctured neighborhood in a three-manifold. The metric is $C^4$. The $C^3$ integrand is positive and uniformly elliptic on **unoriented** two-planes. See [the hypotheses on p. 2](paper.pdf#page=2) and the [oriented counterexample on p. 82](paper.pdf#page=82). Both conclusions give a single embedded disk of class $C^{2,\gamma}$ for every $0<\gamma<1$.

[Proposition 3.1, p. 16](paper.pdf#page=16) gives both routes their first estimate. A radial test field adapted to the Wulff shape gives finite area and $\mu(B_r)\le C r^\sigma$ for some $1<\sigma<2$. The exponent suffices to pass stationarity across $p$. A stability cutoff costs two derivatives, so this estimate alone leaves a gap.

[Proposition 3.2, p. 18](paper.pdf#page=18) supplies a common removal criterion. If the total curvature $\int |A|^2\,d\mu$ is finite, rescaled curvature tends to zero, and barriers extend the ends by stationary disks. Embeddedness and comparison leave a single disk. The stable argument uses this criterion to restrict what a counterexample could look like. The genus argument verifies it directly.

## Finite genus

[Theorem 1.2, p. 3](paper.pdf#page=3) assumes finite genus near $p$ and allows infinitely many ends a priori. The argument needs no stability. Perturbed height functions have stationary levels. For a generic direction all interior tangencies are saddles. A barrier at the puncture, the topology of level circles and Poincaré–Hopf bound their number using only the genus and a fixed outer boundary. Integrating over directions yields finite total curvature.

[Follow the count](guides/finite-genus.md) · [Figures 3.2 and 3.3, p. 21](paper.pdf#page=21)

## Simon-Smith

[Corollary 8.1, p. 72](paper.pdf#page=72) uses Theorem 1.1 at the possible exceptional point of a Simon–Smith limit. This extends the [earlier removal step](https://ariahala.github.io/projects/anisotropic-genus.html#removability) beyond its two alternative conditions on the integrand. A genus bound with multiplicities requires a separate lifting argument.

## Compactness

[Corollary 8.3, p. 73](paper.pdf#page=73) assumes bounded mass and at most $I$ separated regions of instability. Stability on fixed annuli passes to the limit. The limit has smooth support even where the convergence can fail to be graphical. At most $I$ points need to be excluded from the convergence assertion.

## Widths

[Theorem 8.4, p. 75](paper.pdf#page=75) realizes every anisotropic $p$-width of a closed connected three-manifold under the paper’s hypotheses. Replacements give regularity in annuli. Theorem 1.1 fills the centers. This extends the [smooth realization result in the Weyl law project](https://ariahala.github.io/projects/anisotropic-weyl.html#realization) in ambient dimension three.

[Read the applications together](guides/applications.md)

## Results by number

The links give the first page of each statement. If the PDF viewer opens at the beginning, use the displayed page number.

| Result | Role in the argument |
| --- | --- |
| [Theorem 1.1, p. 2](paper.pdf#page=2) · [Theorem 1.2, p. 3](paper.pdf#page=3) | Alternative local criteria for removal. |
| [Lemma 2.1, p. 11](paper.pdf#page=11) · [Lemma 2.2, p. 13](paper.pdf#page=13) | Jacobi error for a normal gap and an integral bound for its logarithmic derivative. |
| [Lemma 2.3, p. 14](paper.pdf#page=14) | A covering on the local curvature scale and control of curvature derivatives. |
| [Proposition 3.1, p. 16](paper.pdf#page=16) · [Proposition 3.2, p. 18](paper.pdf#page=18) | Area growth and removal under finite total curvature. |
| [Lemma 3.3, p. 19](paper.pdf#page=19) | Stationary disk foliations for the tangency count. |
| [Proposition 3.4, p. 22](paper.pdf#page=22) | Restricts annular growth under stability. |
| [Proposition 3.5, p. 23](paper.pdf#page=23) · [Lemma 3.6, p. 23](paper.pdf#page=23) | A shorter route if a curvature growth bound is already available. |
| [Theorem 4.1, p. 26](paper.pdf#page=26) · [Lemma 4.2, p. 30](paper.pdf#page=30) | One-sided graphical control and its thin-slab input. |
| [Lemma 4.3, p. 31](paper.pdf#page=31) · [Lemma 4.4, p. 32](paper.pdf#page=32) | Curvature integrability above exponent two and a small-radius tail bound. |
| [Corollary 4.5, p. 33](paper.pdf#page=33) · [Proposition 4.6, p. 33](paper.pdf#page=33) | Inverse-radius integrability and height-weighted estimates. |
| [Proposition 5.1, p. 42](paper.pdf#page=42) · [Lemma 5.2, p. 43](paper.pdf#page=43) | Intrinsic radial flux and angular control along intrinsic levels. |
| [Lemma 6.1, p. 50](paper.pdf#page=50) | Nearby sheets have comparable curvature radii and a common graph domain. |
| [Proposition 6.2, p. 53](paper.pdf#page=53) · [Lemma 6.3, p. 56](paper.pdf#page=56) | Propagation of the inverse-radius moment and estimates for the averages. The induction closes in [§7.1, p. 61](paper.pdf#page=61). |
| [Lemma 7.1, p. 65](paper.pdf#page=65) · [§7.3, p. 69](paper.pdf#page=69) | Angular cancellation on spheres and the final contradiction. |
| [Corollary 8.1, p. 72](paper.pdf#page=72) · [Corollary 8.2, p. 73](paper.pdf#page=73) | Simon–Smith limits and the passage from annuli to a punctured ball. |
| [Corollary 8.3, p. 73](paper.pdf#page=73) | Compactness with multiplicity away from finitely many points. |
| [Theorem 8.4, p. 75](paper.pdf#page=75) · [Lemma 8.5, p. 75](paper.pdf#page=75) | Multiparameter min–max and selection of a stationary limit almost minimizing in small annuli. |
| [Lemma 8.6, p. 77](paper.pdf#page=77) · [Lemma 8.7, p. 78](paper.pdf#page=78) | Area control at a wedge and regularity from overlapping replacements. |
| [Remark 8.8, p. 82](paper.pdf#page=82) | A nonremovable union of two stable components for an oriented energy. |
| [Theorem A.1, p. 84](paper.pdf#page=84) · [Lemma A.2, p. 87](paper.pdf#page=87) | Weighted operator bounds and cancellation at the endpoints of intervals. |
| [Lemma A.3, p. 89](paper.pdf#page=89) · [Lemma A.4, p. 91](paper.pdf#page=91) | Exceptional scales and control as masses and distances vary. |
