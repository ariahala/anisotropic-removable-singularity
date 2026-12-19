# How a sheet separation enters the weight

[Proof map](../PROOF_MAP.md#stable) · [Stable argument](stability.md) · [One update, Figure 6.1](../paper.pdf#page=52) · [Averages on a line](../paper.pdf#page=83)

Take a small disk of the surface as the lower graph. Another disk sits a positive normal distance $h$ above it. If the gap is one hundredth of the distance $r$ to the puncture, multiplying by $(h/r)^{1/2}$ gives this patch one tenth of its old mass. A gap ten times smaller discounts it further. This is the basic operation in the construction.

## The two-sheet calculation

Write $dm=r^{-2}d\mu$ for area in rescaled units, $W$ for the amount of weight per unit of $dm$, and $D=r\nabla_\Sigma$. On a pair of graphs try the model weight

$$
W=r^\alpha(h/r)^{\alpha-\theta},\qquad 0<\theta<\alpha<1.
$$

Put $\Gamma=D\log W$, $X=D\log r$ and $Y=D\log h$ for this calculation. Direct differentiation gives

$$
\Gamma-\theta X=(\alpha-\theta)Y .
$$

**What do we gain?** If the weighted size of $Y$ is at most that of $\Gamma$, then

$$
\|\Gamma-\theta X\|\le(\alpha-\theta)\|\Gamma\|.
$$

This already gives $(1-\alpha+\theta)\|\Gamma\|\le\theta\|X\|$. Even better, squaring forces $\Gamma$ to have a positive component along $X$ whenever $X$ has positive norm. That sign leads to the contradiction in [the final test](stability.md#4-the-second-test-forces-a-sign). The calculation here leaves out cutoffs and errors.

## Where the constant one comes from

Write $P$ for the ellipticity tensor and $\langle u,v\rangle_P=\langle u,Pv\rangle$. Suppose the height solves the linearized equation $\operatorname{div}_\Sigma(P\nabla h)+qh=0$. Dividing by $h$ and using the product rule gives

$$
-\operatorname{div}_\Sigma(P\nabla\log h)
=q+|\nabla\log h|_P^2.
$$

For a compactly supported weight $w=\phi^2$, put $Q=r^2q$ and integrate by parts. The exact model identity is

$$
\int w\bigl(|Y|_P^2+Q\bigr)\,dm
=\int w\langle D\log w,Y\rangle_P\,dm .
$$

The logarithm is taken where $w>0$. If $Q\ge0$, Cauchy–Schwarz and division by $\|Y\|$ when nonzero give

$$
\|Y\|_{L^2_P(w\,dm)}\le\|D\log w\|_{L^2_P(w\,dm)}.
$$

Both factors use exactly the same tensor and weight. Losing a factor of two here would leave us unable to conclude the contraction for $\alpha$ close to one. In the paper $Q\ge-Cr^2$, which adds a lower order term. [Lemma 2.1, p. 11](../paper.pdf#page=11) estimates the Jacobi error for actual stationary graphs. See also [(6.2), p. 51](../paper.pdf#page=51).

## Why count other sheets?

The nearest sheet can change as we move along a graph. There is also a problem with how much mass the nearest-gap rule can leave far from the close pairs.

Imagine a transverse line meeting $N$ pairs of parallel disks, with spacing $\varepsilon$ within each pair, and one isolated disk. Start with equal masses, use $r$ as the unit of length, and cap a missing neighbor’s distance at $T$. Multiplication by the $\delta$-th power of the nearest gap assigns the pairs total mass proportional to $2N\varepsilon^\delta$. The isolated disk gets $T^\delta$. For fixed $N$ and $\delta>0$, almost all normalized mass can land on the isolated disk as $\varepsilon$ tends to zero. There the cap contributes no derivative.

This example illustrates a difficulty with the weighting rule. It is a local arrangement of disks, with no assertion of a singularity. Counting weighted mass lets an interval expand past a tiny gap if the pair alone is insufficient to reach the threshold.

[Move the nearest sheet and compare the two rules](https://ariahala.github.io/files/papers/removable-singularities/guides/separation.html#gap-demo).

## One update in Section 6

**1. Find the graphs.** [Theorem 4.1, p. 26](../paper.pdf#page=26) gives graphs of a definite size near a one-sided stationary comparison disk, even with area as large as $\tau^{-b}$ at height $\tau$ for fixed $b>0$. [Lemma 6.1, p. 50](../paper.pdf#page=50) applies this at the curvature scale. The nearby sheets have comparable graphical radii. This is what lets one differentiate a normal height as the center moves.

**2. Enlarge an interval.** With current exponent $\theta$ and density $W$, measure signed heights in units of $r(x)$ and assign mass $W(y)$ to every intersection $y$, including $x$. For $1/4\le u\le3/4$ let

$$
I_t=[-ut,(1-u)t],\qquad \sigma_x(t)=\sum_{y\in I_t}W(y).
$$

Stop when $\sigma_x(t)t^\theta\ge e^{-v}$, or at the cap $T$ if no crossing occurs. Write $t_*$ for this length. Formula [(6.4), p. 52](../paper.pdf#page=52) averages $\log t_*$ over $u$ and a smooth range of thresholds $v$. Up to a constant absorbed in normalization,

$$
W_{\mathrm{new}}\ \propto\ W\exp\!\big(c\theta\,\operatorname{avg}\log t_*\big),
\qquad \theta_{\mathrm{new}}=(1-c)\theta.
$$

**3. Differentiate the crossing.** There are two ways to reach the threshold before the cap.

| How the crossing happens | Contribution for this choice of $u,v$ |
| --- | --- |
| Between arrivals, the count is constant in $t$. | $t_*^{c\theta}=e^{-cv}\sigma_x(t_*)^{-c}$. Differentiating the mass gives an average of the old logarithmic derivatives. |
| A sheet enters and the count jumps. | On the positive side $t_*=h_y/((1-u)r)$, so $D\log t_*=D\log h_y-D\log r$. The negative side has $u$ in place of $1-u$. |

At the cap the length is locally constant. The corresponding remainder is controlled by [(6.12), p. 56](../paper.pdf#page=56). [Figure 6.2, p. 55](../paper.pdf#page=55) shows a switch in the order of entry. The main switching term in [(6.9), p. 55](../paper.pdf#page=55) has a favorable sign because it contains a squared difference of the separation gradients.

## Why the appendix matters

Write $Z_i=D\log W_i-\theta_iD\log r$. With the small errors and cap term suppressed, [(6.8), p. 54](../paper.pdf#page=54) reads

$$
Z_i=(I-cH_i)Z_{i-1}+c\theta_{i-1}\mathcal Y_i.
$$

Here $H_i$ comes from the changing mass inside an interval and $\mathcal Y_i$ collects the entering sheets. Each update has traded a little of the radial derivative for the logarithmic derivatives of gaps. The coefficients add to $\sum_i c\theta_{i-1}=\alpha-\theta_N$. To preserve the strict margin below one we need to control the product of the old operators **in the last measure**.

[Theorem A.1, p. 84](../paper.pdf#page=84) gives the line estimate $\|I-cH\|\le1+Cc/J+C_Jc^2$ and a separate bound for the mixed term. Choose the averaging width $J$ large, then the step size $c$ small. [Lemma 6.3, p. 56](../paper.pdf#page=56) transfers these estimates from parallel lines to moving normals. With the moment bound from the first test, [the iteration on p. 70](../paper.pdf#page=70) keeps the total coefficient below one. This yields the [strict lower bound for the radial pairing](stability.md#4-the-second-test-forces-a-sign).
