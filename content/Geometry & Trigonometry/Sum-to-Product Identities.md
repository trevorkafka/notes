---
tags:
  - trigonometry
  - precalc
  - vectors
aliases:
  - "575256"
modified: 2026-11-28
---

The **sum-to-product identities** rewrite a sum or difference of two sines or two cosines, such as $\cos \alpha + \cos \beta$, as a product of sines and cosines of the half-sum $\frac{\alpha + \beta}{2}$ and the half-difference $\frac{\alpha - \beta}{2}$. They come in handy for simplifying expressions, solving trigonometric equations, and evaluating sums of waves (for example, explaining beats in physics). They are hard to memorize as a list of four formulas, but all four drop out of a single picture: add two unit vectors and look at where the sum points and how long it is. See also [[Trigonometric Identities]] and [[Dot Products]].

# Derivation from Vector Addition

Let $\mathbf a$ and $\mathbf b$ be unit vectors at angles $\alpha$ and $\beta$, respectively.

<span class="invert-hue">![[sum-to-product-vector-diagram.png|560]]</span>

From the diagram,

$$
\begin{aligned}
\mathbf a &= \bigl\langle \cos \alpha,\ \sin \alpha \bigr\rangle, \\
\mathbf b &= \bigl\langle \cos \beta,\ \sin \beta \bigr\rangle, \\
\color{#e0443e} \mathbf a + \mathbf b &\color{#e0443e}= 2 \cos \tfrac{\alpha - \beta}{2} \, \bigl\langle \cos \tfrac{\alpha + \beta}{2},\ \sin \tfrac{\alpha + \beta}{2} \bigr\rangle, \\
\color{#3b7ddd} \mathbf a - \mathbf b &\color{#3b7ddd}= 2 \sin \tfrac{\alpha - \beta}{2} \, \bigl\langle - \sin \tfrac{\alpha + \beta}{2},\ \cos \tfrac{\alpha + \beta}{2} \bigr\rangle.
\end{aligned}
$$

Hence,

>[!note] Sum-to-Product Identities
>$$
>\begin{aligned}
>\color{#e0443e} \cos \alpha + \cos \beta &\color{#e0443e}= 2 \cos \tfrac{\alpha - \beta}{2} \cos \tfrac{\alpha + \beta}{2}, \\
>\color{#e0443e} \sin \alpha + \sin \beta &\color{#e0443e}= 2 \cos \tfrac{\alpha - \beta}{2} \sin \tfrac{\alpha + \beta}{2}, \\
>\color{#3b7ddd} \cos \alpha - \cos \beta &\color{#3b7ddd}= -2 \sin \tfrac{\alpha - \beta}{2} \sin \tfrac{\alpha + \beta}{2}, \\
>\color{#3b7ddd} \sin \alpha - \sin \beta &\color{#3b7ddd}= 2 \sin \tfrac{\alpha - \beta}{2} \cos \tfrac{\alpha + \beta}{2}.
>\end{aligned}
>$$
