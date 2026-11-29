---
tags:
  - trigonometry
  - precalc
aliases:
  - "561964"
modified: 2026-11-28
---

The **sum and difference formulas** express $\sin(\alpha \pm \beta)$ and $\cos(\alpha \pm \beta)$ in terms of the sines and cosines of $\alpha$ and $\beta$ themselves. They are the parent identities behind the double-angle and half-angle formulas, and they let you find exact values such as $\cos 75^\circ = \cos(45^\circ + 30^\circ)$. They can be read straight off a simple picture: tilt a right triangle inside a rectangle and compare opposite sides of the rectangle. See also [[Trigonometric Identities]].

>[!note] Sum and Difference Formulas
>$$
>\begin{aligned}
>\sin(\alpha + \beta) &= \sin \alpha \cos \beta + \cos \alpha \sin \beta, \\
>\sin(\alpha - \beta) &= \sin \alpha \cos \beta - \cos \alpha \sin \beta, \\
>\cos(\alpha + \beta) &= \cos \alpha \cos \beta - \sin \alpha \sin \beta, \\
>\cos(\alpha - \beta) &= \cos \alpha \cos \beta + \sin \alpha \sin \beta.
>\end{aligned}
>$$

# Derivation from a Rectangle

## Sum Formulas

Take a right triangle with hypotenuse $1$ and angle $\beta$, so that its legs are $\cos \beta$ and $\sin \beta.$ Tilt it up by an angle $\alpha$ and enclose it in a level rectangle.

<span class="invert-hue">![[angle-sum-rectangle-diagram.png|560]]</span>

From the diagram, opposite sides of the rectangle have equal length, so

$$
\begin{aligned}
\color{#e0443e} \sin(\alpha + \beta) &\color{#e0443e}= \sin \alpha \cos \beta + \cos \alpha \sin \beta, &&\text{(left side = right side)} \\
\color{#3b7ddd} \cos(\alpha + \beta) &\color{#3b7ddd}= \cos \alpha \cos \beta - \sin \alpha \sin \beta. &&\text{(top side = bottom side)}
\end{aligned}
$$

## Difference Formulas

Now use the same picture, but measure angles from the vertical side of the rectangle. The right triangle still has angle $\beta$, so its legs are still $\cos \beta$ and $\sin \beta.$ This time, let $\alpha$ be the angle between the vertical side and the leg $\cos \beta$. This is a different angle than the $\alpha$ in the first diagram, and it puts the hypotenuse at an angle $\alpha - \beta$ from the vertical.

<span class="invert-hue">![[angle-difference-rectangle-diagram.png|560]]</span>

From the diagram, opposite sides of the rectangle have equal length, so

$$
\begin{aligned}
\color{#e0443e} \sin(\alpha - \beta) &\color{#e0443e}= \sin \alpha \cos \beta - \cos \alpha \sin \beta, &&\text{(top side = bottom side)} \\
\color{#3b7ddd} \cos(\alpha - \beta) &\color{#3b7ddd}= \cos \alpha \cos \beta + \sin \alpha \sin \beta. &&\text{(left side = right side)}
\end{aligned}
$$

Hence,

$$
\begin{aligned}
\color{#e0443e} \sin(\alpha + \beta) &\color{#e0443e}= \sin \alpha \cos \beta + \cos \alpha \sin \beta, \\
\color{#e0443e} \sin(\alpha - \beta) &\color{#e0443e}= \sin \alpha \cos \beta - \cos \alpha \sin \beta, \\
\color{#3b7ddd} \cos(\alpha + \beta) &\color{#3b7ddd}= \cos \alpha \cos \beta - \sin \alpha \sin \beta, \\
\color{#3b7ddd} \cos(\alpha - \beta) &\color{#3b7ddd}= \cos \alpha \cos \beta + \sin \alpha \sin \beta.
\end{aligned}
$$

# Example

>[!example] Computing $\cos 75^\circ$ Exactly
>Since $75^\circ = 45^\circ + 30^\circ$, and the sines and cosines of $45^\circ$ and $30^\circ$ are known, use the cosine sum formula.
>$$
>\begin{aligned}
>\cos 75^\circ &= \cos(45^\circ + 30^\circ) \\
>&= \cos 45^\circ \cos 30^\circ - \sin 45^\circ \sin 30^\circ \\
>&= \frac{\sqrt{2}}{2} \cdot \frac{\sqrt{3}}{2} - \frac{\sqrt{2}}{2} \cdot \frac{1}{2} \\
>&= \boxed{\frac{\sqrt{6} - \sqrt{2}}{4}}.
>\end{aligned}
>$$
>As a check, $\frac{\sqrt{6} - \sqrt{2}}{4} \approx 0.2588$, which matches $\cos 75^\circ \approx 0.2588.$
