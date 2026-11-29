---
tags:
  - trigonometry
  - precalc
aliases:
  - "717600"
modified: 2026-11-28
---

The **product-to-sum identities** rewrite a product of two sines or cosines, such as $\cos \alpha \cos \beta$, as a sum or difference of sines or cosines of $\alpha + \beta$ and $\alpha - \beta.$ They come in handy for integrating products of trigonometric functions, simplifying expressions, and showing that the product of two waves is a sum of waves at the sum and difference frequencies. They are the [[Sum-to-Product Identities]] read in reverse. See also [[Trigonometric Identities]].

>[!note] Product-to-Sum Identities
>$$
>\begin{aligned}
>\cos \alpha \cos \beta &= \tfrac{1}{2} \bigl[ \cos(\alpha - \beta) + \cos(\alpha + \beta) \bigr], \\
>\sin \alpha \sin \beta &= \tfrac{1}{2} \bigl[ \cos(\alpha - \beta) - \cos(\alpha + \beta) \bigr], \\
>\sin \alpha \cos \beta &= \tfrac{1}{2} \bigl[ \sin(\alpha + \beta) + \sin(\alpha - \beta) \bigr], \\
>\cos \alpha \sin \beta &= \tfrac{1}{2} \bigl[ \sin(\alpha + \beta) - \sin(\alpha - \beta) \bigr].
>\end{aligned}
>$$

# Derivation from the Sum-to-Product Identities

Start from the [[Sum-to-Product Identities]],

$$
\begin{aligned}
\cos x + \cos y &= 2 \cos \tfrac{x - y}{2} \cos \tfrac{x + y}{2}, \\
\sin x + \sin y &= 2 \cos \tfrac{x - y}{2} \sin \tfrac{x + y}{2}, \\
\cos x - \cos y &= -2 \sin \tfrac{x - y}{2} \sin \tfrac{x + y}{2}, \\
\sin x - \sin y &= 2 \sin \tfrac{x - y}{2} \cos \tfrac{x + y}{2},
\end{aligned}
$$

and let $x = \alpha + \beta$ and $y = \alpha - \beta$, so that $\frac{x + y}{2} = \alpha$ and $\frac{x - y}{2} = \beta.$ This gives

$$
\begin{aligned}
\cos(\alpha + \beta) + \cos(\alpha - \beta) &= 2 \cos \beta \cos \alpha, \\
\sin(\alpha + \beta) + \sin(\alpha - \beta) &= 2 \cos \beta \sin \alpha, \\
\cos(\alpha + \beta) - \cos(\alpha - \beta) &= -2 \sin \beta \sin \alpha, \\
\sin(\alpha + \beta) - \sin(\alpha - \beta) &= 2 \sin \beta \cos \alpha.
\end{aligned}
$$

Now divide each equation by $2$ and read it from right to left.

Hence,

$$
\begin{aligned}
\cos \alpha \cos \beta &= \tfrac{1}{2} \bigl[ \cos(\alpha - \beta) + \cos(\alpha + \beta) \bigr], \\
\sin \alpha \sin \beta &= \tfrac{1}{2} \bigl[ \cos(\alpha - \beta) - \cos(\alpha + \beta) \bigr], \\
\sin \alpha \cos \beta &= \tfrac{1}{2} \bigl[ \sin(\alpha + \beta) + \sin(\alpha - \beta) \bigr], \\
\cos \alpha \sin \beta &= \tfrac{1}{2} \bigl[ \sin(\alpha + \beta) - \sin(\alpha - \beta) \bigr].
\end{aligned}
$$
