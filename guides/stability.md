# How stability rules out a puncture

[Proof map](../PROOF_MAP.md#stable) · [Theorem 1.1, p. 2](../paper.pdf#page=2) · [The two tests, p. 8](../paper.pdf#page=8) · [The weight construction](separation.md)

A small gap $h$ between sheets serves two purposes. It tells us where to give the surface less weight. Its equation controls how fast that weight can change. On two graphs, $W=r^\theta h^{\alpha-\theta}$ has logarithmic derivative $\theta D\log r+(\alpha-\theta)D\log h$, with $D=r\nabla_\Sigma$. The [weight guide](separation.md) explains how to preserve this calculation when the nearest sheet changes.

**Read the final estimate first.** In the weighted norm, the derivative $\Gamma$ of the corrected log density and the corrected radial field $X$ satisfy

$$
\|\Gamma-\theta X\|\le\alpha_1\|\Gamma\|+o(\theta),\qquad \alpha_1<1.
$$

Subtracting the radial part makes the norm smaller to leading order. Thus the two fields must point in the same direction on average, provided $X$ stays large enough. Integration by parts will rule that out. [Sections 4 and 5 below](#4-the-second-test-forces-a-sign) give the details.

Why go to the trouble of constructing this weight? Try a purely radial test first.

## 1. Why the exponent lies between zero and one

In a chart centered at the puncture write $r=|x|$, let $\mu$ be Euclidean surface area and let $G$ incorporate the metric. In a Euclidean radial test the expression $(e\cdot n)(e\cdot D_nG)$ can have either sign. [Proposition 3.1, pp. 16–17](../paper.pdf#page=16) uses the Wulff gauge $\rho$ of the integrand frozen at zero. At a point whose level has outer normal $e$, use the field

$$
Y=\rho D_n G(x,e)=x+O(r^2).
$$

The level sets stay fixed while the support point in the test field uses the integrand at $x$. Convexity now gives a favorable sign at the inner cutoff. The outer cutoff sees only a compact annulus, so the estimate first gives finite area and then $\mu(B_r)\le C r^\sigma$ with $1<\sigma<2$.

Let $r_j=2^{-j}$. Measure the size of one rescaled annulus by

$$
a_j=r_j^{-2}\mu\{r_j/2<r\le r_j\},
\qquad \alpha=\limsup_{j\to\infty}\frac{\log(1+a_j)}{j\log 2}.
$$

The area bound gives $\alpha\le 2-\sigma<1$. To see why $\alpha=0$ suffices for removal, test [stability (2.7), p. 11](../paper.pdf#page=11) with $r^{s/2}$ times inner and outer cutoffs. The inner transition costs $O(2^{-sj}a_j)$, which tends to zero for every fixed $s>0$ when $\alpha=0$.

With a fixed outer cutoff $\zeta$, put $D_s=\int r^{s-2}\zeta^2\,d\mu$ and $P_s=\int r^s|A|^2\zeta^2\,d\mu$. The divergence of $r^{s-2}x^T$ and stability give, respectively,

$$
sD_s\le P_s+C,\qquad P_s\le Cs^2D_s+C.
$$

Absorb the quadratic term for small $s$, then let $s\downarrow0$. Finite total curvature gives removal by [Proposition 3.2, p. 18](../paper.pdf#page=18). Thus [Proposition 3.4, pp. 22–23](../paper.pdf#page=22) leaves a hypothetical nonremovable puncture with **$0<\alpha<1$**.

## 2. What the probability density must accomplish

Use $dm=r^{-2}d\mu$ and $D=r\nabla_\Sigma$. On each dyadic annulus the $dm$-mass lies between $a_j$ and $4a_j$. The definition of $\alpha$ lets the authors choose long bands in $-\log r$ on which a normalized, slowly cut off $r^\alpha\,dm$ has little mass at the ends. Directly replacing $\alpha$ by a much smaller $\theta$ can put most of the mass at the inner boundary.

[Section 6, p. 49](../paper.pdf#page=49) reduces the exponent in stages. Each stage discounts crowded sheets. A [worked example](separation.md) explains why the authors count mass on a normal interval and why the logarithmic Jacobi equation has leading constant one.

Two kinds of error must stay small.

- **Changes of measure.** Every earlier derivative estimate must hold in the measure used for the last test. [Lemma 6.3, p. 56](../paper.pdf#page=56) transfers the estimates from [Appendix A, p. 83](../paper.pdf#page=83) to the surface.
- **Small graphical disks.** Let $d_0$ be the intrinsic curvature radius capped at $r/100$ and $d=d_0/r$. A cutoff where $d$ is small can have $|D\chi|\le C/d$. Controlling its squared gradient calls for an integrable power strictly above two.

## 3. The first test protects the cutoffs

[Proposition 6.2, p. 53](../paper.pdf#page=53) states the inductive bound. Its proof is in [§7.1, pp. 61–64](../paper.pdf#page=61). Test the separation equations with an extra decreasing weight on corrected intrinsic distance levels. When minimizing rays meet, both outward fluxes enter with the same sign. The [flux inequality, p. 42](../paper.pdf#page=42) turns that sign into control of the inverse radius.

The final normalized measure $d\nu=f^2\,dm$ satisfies $\int d^{-2-\delta}\,d\nu\le C$ for some $\delta>0$ uniform in the last exponent. The extra power makes the contribution of the smallest radii vanish because

$$
\int_{\{d<\lambda\}} d^{-2}\,d\nu\le C\lambda^\delta.
$$

See [(6.6)–(6.7), p. 53](../paper.pdf#page=53) for the corresponding estimates **on the transition regions** before the new cutoff is imposed. [Figure 7.1, p. 62](../paper.pdf#page=62) shows where the preceding and current moment bounds enter the induction.

## 4. The second test forces a sign

[Section 7.3, p. 69](../paper.pdf#page=69) uses the final weight $W_N$, an angular correction $g$ and a cutoff $\chi$. In the notation of the draft,

$$
f^2=\frac{\chi^2 W_N e^{\theta g}}{\int\chi^2 W_N e^{\theta g}\,dm},
\qquad \Gamma=D\log(W_Ne^{\theta g}),\qquad X=D(\log r+g).
$$

The cutoff stays outside the logarithm. Its error in $2Df-f\Gamma$ is negligible. The norm and inner product below use the ellipticity tensor $P$ and **the same** probability measure $d\nu$. The count and the second test give

$$
\|\Gamma-\theta X\|\le\alpha_1\|\Gamma\|+o(\theta),\qquad \alpha<\alpha_1<1.
$$

To see the constant, let $B$ be the largest weighted mean square of the gap derivatives entering any one update, in the notation of [p. 70](../paper.pdf#page=70). The gap equations give $B\le\sqrt B\,\|\Gamma\|+o(\theta^4)$. Each step contributes at most its drop in exponent times $\sqrt B$, before the losses from averaging. All drops together give $\alpha-\theta$. The losses can be made small enough that the final coefficient is still below one.

The moment bound gives $\|X\|\le C$, so $\|\Gamma\|=O(\theta)$. Stability now gives $\|rA\|_{L^2(\nu)}=O(\theta)$. Radial divergence shows that the radial direction is almost tangent in the weighted mean, so $\|X\|\ge c>0$. Expanding the square forces [the lower bound (7.17), p. 71](../paper.pdf#page=71),

$$
2\theta\langle\Gamma,X\rangle
\ge (1-\alpha_1^2)\|\Gamma\|^2+\theta^2\|X\|^2-o(\theta^2).
$$

In particular, $\langle\Gamma,X\rangle\ge c_0\theta$. **Small weighted energy alone would lose this sign.**

## 5. Why going around the sphere matters

On a plane through zero, $\operatorname{div}(x/r^2)=0$ away from zero. The anisotropic correction makes $PX$ close to $aD\log r$ for a positive bounded $a$. Integrating by parts now differentiates $a$ through the changing normal. A size estimate for this error gives only $O(\theta)$, the same order as the lower bound.

[Lemma 7.1, pp. 65–69](../paper.pdf#page=65) follows the flow of $n\times x$ on a sphere for time $2\pi$. It may return on another sheet. For the separation $h_*$ to the returning sheet, the proof combines an $O(\theta)$ bound for $h_*/r$ and an $o(1)$ bound for $D\log h_*$ in weighted $L^2$ on the good region. Their product controls the normal discrepancy. The two angular comparisons in the paper are illustrated side by side in [Figure 7.2, p. 65](../paper.pdf#page=65).

After the remaining angular derivative is integrated by parts, [the calculation on pp. 71–72](../paper.pdf#page=71) gives

$$
\langle\Gamma,X\rangle=-2\int a\left(n\cdot\frac{x}{r}\right)^2\,d\nu+o(\theta)\le o(\theta).
$$

This contradicts the positive lower bound. On the extended disk an ordinary logarithmic cutoff passes stability across the point.
