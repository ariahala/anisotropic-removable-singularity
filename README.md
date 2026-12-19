> **AI disclosure.** We made extensive use of OpenAI's ChatGPT Astra 6.3 and Codex to generate this draft. We are sharing it for transparency and independent review. We will reorganize and rewrite the paper for clarity and formalize the proofs in Lean.

# Removable Singularities for Anisotropic Minimal Surfaces

Antonio De Rosa · Aria Halavati · Ling Wang

**[Interactive proof map](https://ariahala.github.io/projects/anisotropic-removability.html)** · [Paper (PDF, 94 pages)](paper.pdf) · [LaTeX](paper.tex) · [Reading guide and result index](PROOF_MAP.md)

A properly embedded anisotropic minimal surface can approach a puncture on many sheets. How can one prove that, near the missing point, the surface is actually **one embedded disk**?

The draft gives two answers. [Theorem 1.1](paper.pdf#page=2) assumes stability on a common punctured neighborhood. [Theorem 1.2](paper.pdf#page=3) assumes finite genus there and requires no stability. Neither assumes an area bound. The setting is a $C^4$ Riemannian three-manifold with a positive, uniformly elliptic $C^3$ integrand on unoriented two-planes. The surface is stationary without boundary in the punctured neighborhood, and the missing point lies in its closure.

## Why weight the sheets?

Suppose a stable puncture were nonremovable. Zoom in on successive annuli. Their rescaled areas can grow so fast that a radial cutoff costs too much in the stability inequality. The idea is to **give less weight to crowded sheets** and use the equation for their separation to control the cost of changing the weight.

Take two sheets a positive normal distance $h$ apart at distance $r$ from the puncture. In this model, the change

$$
r^\alpha \left(\frac{h}{r}\right)^{\alpha-\theta}
= r^\theta h^{\alpha-\theta},\qquad 0<\theta<\alpha<1,
$$

replaces part of a radial power by a power of the gap. Why does that help? In the linearized equation for $h$, testing the equation for $\log h$ against a density $w$ controls the weighted norm of $\nabla\log h$ by that of $\nabla\log w$ with leading constant **one**. Multiplying by $\alpha-\theta$ gives a coefficient strictly below one.

With many sheets, a single tiny gap can make a pair almost disappear from the weighted measure. [Try shrinking one gap](https://ariahala.github.io/files/papers/removable-singularities/guides/separation.html#gap-demo). The actual density $W$ uses the lengths of short normal intervals needed to collect enough weighted mass. The proof averages their logarithms and updates the density in small steps.

[![The stable proof. Two graphs suggest a weight. Counting nearby sheets preserves a strict inequality that forces a positive radial derivative, contradicting the geometric upper bound.](proof-map.svg)](PROOF_MAP.md#the-weighted-inequality)

## The inequality to look for

Let $\Gamma$ be the scaled logarithmic gradient of the final density with its angular correction, and $X$ the corrected radial gradient. The small parameter $\theta$ is the remaining radial exponent. In **one and the same weighted norm**, [Section 7.3](paper.pdf#page=69) gives

$$
\|\Gamma-\theta X\|\leq \alpha_1\|\Gamma\|+o(\theta),\qquad \alpha<\alpha_1<1.
$$

To see the point, ignore the error and square both sides. Since $\|X\|$ stays bounded below, $\Gamma$ must have a positive component along $X$ of size at least $c\theta$. Yet integration by parts and one turn on a sphere bound that same pairing above by $o(\theta)$. This contradiction rules out the puncture. [Figure 7.4](paper.pdf#page=71) draws the inequality as a disk.

## Reading paths

| Question | Guide | Paper |
| --- | --- | --- |
| What is $W$ and why average over several sheets? | [Work through one update](guides/separation.md) | [§6.2, p. 52](paper.pdf#page=52) |
| Why test the separation equation twice? | [From the cutoff cost to the contradiction](guides/stability.md) | [Figure 1.1, p. 8](paper.pdf#page=8) |
| Where does finite genus replace stability? | [Count saddles of stationary foliations](guides/finite-genus.md) | [§3.2, p. 17](paper.pdf#page=17) |
| How does removal give smooth min–max limits? | [Simon–Smith, compactness and widths](guides/applications.md) | [§8, p. 72](paper.pdf#page=72) |

[Corollary 8.1](paper.pdf#page=72) removes the extra integrand restrictions at the possible exceptional point in the [anisotropic Simon–Smith construction](https://ariahala.github.io/projects/anisotropic-genus.html#removability). [Theorem 8.4](paper.pdf#page=75) extends [smooth realization in the Weyl law project](https://ariahala.github.io/projects/anisotropic-weyl.html#realization) to general integrands satisfying the hypotheses above on closed connected three-manifolds. The surfaces realizing each width can carry integer multiplicities.

## Build and verify this draft

With TeX Live, including TikZ and CM-Super, run `latexmk -pdf -halt-on-error -outdir=build paper.tex`. The output goes to `build/paper.pdf`. The receipts below apply to the exact files committed here. A fresh PDF may have different metadata.

[SHA256SUMS](SHA256SUMS) covers the source, PDF, README, map and four guides. Run `sha256sum -c SHA256SUMS` in the repository root. OpenTimestamps receipts are available for the [source](paper.tex.ots), [PDF](paper.pdf.ots) and [manifest](SHA256SUMS.ots).

With the [OpenTimestamps client](https://github.com/opentimestamps/opentimestamps-client), inspect each receipt with `ots info`. A pending calendar attestation still needs a Bitcoin confirmation. Once a proof is available, upgrade the local receipt and verify it against the original file and a Bitcoin node.

```sh
for receipt in paper.tex.ots paper.pdf.ots SHA256SUMS.ots
do
  ots info "$receipt"
  ots upgrade "$receipt"
  ots verify "$receipt"
done
```
