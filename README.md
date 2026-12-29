# Understanding the Riemann Hypothesis

**Volume I · The Alpöge–Claude Proof**

*Reconstructing the Original Breakthrough*

By **Mohamad Al-Zawahreh** · An independent Ark project

[**Read the book**](https://zenodo.org/records/25654200) · [**Download the PDF**](https://raw.githubusercontent.com/merchantmoh-debug/riemann-hypothesis-proof-explained/3f83e6e919e339d3c1d09bfa183575ff9574cbdb/volume-i.pdf) · [Illustrated reading map](https://github.com/merchantmoh-debug/riemann-hypothesis-proof-explained/blob/3f83e6e919e339d3c1d09bfa183575ff9574cbdb/reading-map.svg) · [Original announcement](https://alpo.ge/remark.pdf) · [Formal proof](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact)

When three researchers at UCLA set out to explain the Alpöge–Claude proof, they chose a mathematics graduate student who had passed qualifying exams as their reader. On [page 4 of their paper](https://arxiv.org/pdf/2612.13303v2#page=4), they described another audience in these words.

> “the general public, to whom such a proof cannot be explained”

**I wrote this book for the people in that sentence.**

The compact proof runs to about 76,000 lines of Lean, a language for computer-checked proofs. Volume I translates that argument into mathematics you can work through with a pencil. Its first fifteen chapters start with the ten primes up to 30 and take you all the way to the contradiction. The rest of the book develops the mathematics behind each step.

Among the accounts I studied, I found no other that combines this starting point with this reach. In one book you can go from school arithmetic through the whole argument in everyday language, then work through the detailed proofs for the Riemann zeta function and Dirichlet L-functions.

## Why you should care

There are **78,498** primes up to a million. The smooth curve on page 1 predicts **78,627**, rounded to the nearest whole number.

**It missed by 129.**

Now take the count out to a billion, then a trillion, then as far as you like. How badly can the prediction miss? Could everything we have counted so far give us a false sense of how closely the primes follow the curve?

In [1859](https://www.claymath.org/collections/riemanns-1859-manuscript/), Bernhard Riemann proposed that every nontrivial zero of his zeta function lies on a single vertical line, where the real part is exactly ½.

What does that have to do with primes? It is equivalent to a promise about the size of the error. Call the counting limit *x*. Go far enough and the prediction must be off by less than *x*<sup>0.500001</sup> in either direction. You can replace 0.500001 with **any fixed exponent above one half**. Each exponent gets its own starting point.

The surprise in this proof is that a question about the distribution of primes can be settled by measuring the volume of a box.

## How a box can rule out a zero

Try the calculation on page 37. How many times can you divide the product **1 × 2 × 3 × … × 10** by two and still have a whole number?

Five factors are even. Two of them, 4 and 8, supply a second two. One of them, 8, supplies a third. That gives **5 + 2 + 1 = 8**.

Now draw a rectangle one unit high. Make its base the length of that product, 3,628,800 units. Divide the base by two eight times. It is now 14,175 units long. The area shrank by a factor of **256**. Count the twos in 256 and you recover the eight you just counted in the product.

The real construction builds the edges of a high-dimensional box from derivatives. Products like the one you just divided appear naturally. The proof arranges the divisions so that the saving contains a weighted count of primes and their powers, repeated many times.

There is an immediate objection. Point every edge along the same line and the volume is zero. What could that possibly tell us?

On page 76 we begin showing why enough edges must point in independent directions. Then we measure the same volume a second way. The two estimates share an enormous term. When it cancels, what remains puts a ceiling on how far the weighted count can run ahead of its own prediction.

Suppose a zero of zeta has real part 0.60. Choose the weighted count to preserve that zero’s effect. Call the amount by which the count beats its prediction the **excess**.

| What we start with | What it forces for the same excess |
| --- | --- |
| The proposed zero | The excess must rise above *x*<sup>0.51</sup> at arbitrarily large values of *x*. |
| The arithmetic of the box | Beyond some point, the excess must stay at or below *x*<sup>0.51</sup>. |

Pick any starting point the arithmetic gives you. The zero would force another violation after it. Pages 143–147 show how the argument reaches a zero arbitrarily close to the line and returns to counting each prime once.

## What Ark contributed

Levent Alpöge developed the proof with Claude, Anthropic’s AI. I used Codex to reconstruct the argument from [the compact Lean edition](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact) by Luke Sernau, colleagues at Anthropic and Claude, and the companion accounts credited on page 1,844.

The test I care about is simple. When you ask *Why did we need that condition?* you should be able to change it, follow the consequences and find the exact step that breaks.

Try it on **page 142**. You need an upper bound. You have 99 rows, each worth −1. Can you round the number of rows up to 100? That gives −100, which is **below** −99. Write −99 = −100 + 1 instead. On **pages 1,824–1,825**, you can check how the proof accounts for every missing row before the common terms cancel in Theorem 532.1.

Reconstructing the calculations also exposed **five local errors** in the UCLA team’s [detailed exposition](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html). Two concern a count or a numerical bound. Three break individual steps as written. The underlying proof supplies the repairs.

Here is one you can check immediately. The text defines *a* ≥ *xb*, with *x* ≥ 1 and *b* > 0. [Proposition 3.A5, Step 1](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html#a-Data-exists_besselSystem) then uses 3*a* ≤ *b*. But the definition already gives 3*a* ≥ 3*b*. Page 385 shows which bound the proof needs, and page 501 uses it.

<details>
<summary><strong>Check all five findings against the two texts</strong></summary>

The linked passages are in Zhou Ziheng, Demetri Terzopoulos and Ying Nian Wu’s *Detailed Proof in Human Language* ([revision 82aa45e](https://github.com/JosephZZ/Understanding-the-Riemann-Hypothesis-Proof/blob/82aa45e4185429f4340ac6bca69b44f0d7262910/long_paper.md)). The page numbers refer to [Volume I](https://doi.org/10.5281/zenodo.25654200). These corrections concern the written explanations of steps in the formal proof.

**[Vacuum expansion, §2.2.1.1](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html#u-U0-3-2-1-1-1) · pp. 224–226.** Write Q for the norm of the translating parameter. The full set has size Q<sup>2fr</sup>. Substituting Q = N² gives N<sup>4fr</sup>. The text uses N<sup>2fr</sup> for the set. The larger count still fits because 4fr log N ≤ 4N²r when f ≤ N.

**[Proposition 3.A5](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html#a-Data-exists_besselSystem) · pp. 236, 385 and 501.** The order satisfies xb ≤ a ≤ 2xb. Step 1’s 3a ≤ b is impossible. Under the actual size conditions the needed estimate is r + k + 3a ≤ b³. It follows from r + k + 3a ≤ 6a ≤ 12xb ≤ b³.

**[Lemma 4.3.2.A12](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html#a-Data-classAut_eq_bot_of_le_chosenLevel) · p. 235.** The product of residue field sizes is g<sup>f</sup>. The proposed comparison with all characteristic coefficients requires log g > 8n<sub>m</sub> log 2, while log g ≤ 22x<sup>1/100</sup> and n<sub>m</sub> ≥ x<sup>11/2</sup>. Lemma 27.1 uses only the trace defect. Its norm is at most (2n)<sup>2f</sup>, small enough for the argument to work.

**[Proposition 2.3.A14](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html#a-Data-exists_indexDvd_fourierOp_pow) · pp. 733, 735 and 741.** Step 2 describes the translations as unipotent. Taking determinants in its displayed identity would then give det k = 1/N at a selected place over N, impossible for an integral matrix. The operator in Definition 2.3.D22 already includes the inverse diagonal needed here. Page 741 keeps that factor in the calculation.

**[Lemma 3.1.1.1.A105](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/long_paper.html#a-Size-hasMatSize_one_sub_inv) · pp. 430 and 438.** The group condition fixes selected entries. Step 1 treats whole columns as fixed. A middle column can still move. Two rounds of back substitution with an adjoint between them recover the bound. The same exposition gives the unit-scale argument earlier, at line 29,752.

</details>

## How I reconstructed the argument

**The Lean source was the primary reference throughout Volume I.** I worked directly from the statements and proofs in [a fixed revision of the compact edition](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src). I used the companion accounts to locate arguments, compare explanations and follow calculations across different presentations. Where the accounts differed, I went back to the formal source to check which assumptions the proof used and where it used them.

With Codex, I indexed **2,621 Lean declarations** and mapped corresponding passages across editions. I organized the mathematics into **119 arguments** for Volume I. For each one, I recorded a derivation and traced its prerequisites back to the mathematical results accepted as foundations for the book. The review covered **550 links** between arguments.

Could another reader recover the reasoning from those records? A separate Codex agent had access to the research notes and source texts, without the original research conversation. It traced six key connections in both directions, from assumptions to conclusions and back. The exercise passed after one focused clarification. A later, separate check tested whether a reader could recover a corrected calculation from the manuscript pages alone.

**I did not independently recompile the upstream Lean project.** A fresh build would test whether Lean accepts the formal proof in that environment. The reconstruction addressed a different question. Can a reader explain why a particular step works and identify what breaks when an assumption changes?

## Where to begin

| If you want to… | Start here |
| --- | --- |
| See the argument at a glance | [Illustrated reading map](https://github.com/merchantmoh-debug/riemann-hypothesis-proof-explained/blob/3f83e6e919e339d3c1d09bfa183575ff9574cbdb/reading-map.svg) |
| Start with school mathematics | Pages 1–147. Chapters 1–15 take you from counting primes to the contradiction. |
| Find the derivation behind a step | Pages 149–152. The four-page guide connects the questions to the proofs. |
| Check the exact theorem | Page 153, Theorem 16.1, and the [formal statements](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Statements.lean). Chapters 536–540 prove the equivalence with ordinary prime counting for zeta. |
| Trace the sources | See [how I reconstructed the argument](#how-i-reconstructed-the-argument) and the source notes on pages 2 and 1,844. |

## A gift to anyone who wants to understand

A computer can check a proof. How do we give someone sitting at a kitchen table the chance to understand why it works?

I wanted someone without a university affiliation, a graduate supervisor or years of specialist training to be able to sit down at home and follow one of the most extraordinary arguments in mathematics.

Building that route from school mathematics into the proof is one of my proudest achievements and the clearest demonstration I can give of why I built Ark.

[**Start on page one. All 1,844 pages are free.**](https://zenodo.org/records/25654200)

**Mohamad Al-Zawahreh** · Ark · Volume I · [First edition, 2026](https://github.com/merchantmoh-debug/riemann-hypothesis-proof-explained/releases/tag/v1.0.0) · [DOI 10.5281/zenodo.25654200](https://doi.org/10.5281/zenodo.25654200)

© 2026 Mohamad Al-Zawahreh. All rights reserved. Free to read and download.
