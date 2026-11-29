---
tags:
  - trigonometry
aliases:
  - "659790"
modified: 2026-11-28
---

The **law of cosines** generalizes the Pythagorean theorem to triangles that aren't right triangles: the square of one side equals the sum of the squares of the other two sides, minus a correction term that depends on the angle between them. When that angle is $90^\circ$, the correction term is zero and only the Pythagorean theorem is left. It is the tool of choice for solving a triangle when you know two sides and the angle between them, or all three sides. See also [[Laws of Sines and Cosines]].

>[!note] Law of Cosines
>$$
>\begin{aligned}
>a^2 &= b^2 + c^2 - 2bc \cos A, \\
>b^2 &= a^2 + c^2 - 2ac \cos B, \\
>c^2 &= a^2 + b^2 - 2ab \cos C.
>\end{aligned}
>$$

# Derivation from Squares on the Sides

Label a triangle so that side $a$ is opposite angle $A$, side $b$ is opposite angle $B$, and side $c$ is opposite angle $C.$ Draw a square on each side, and extend each altitude of the triangle across the square on the opposite side, splitting each square into two rectangles.

<span class="invert-hue">![[law-of-cosines-squares.png|560]]</span>

From the diagram, the rectangles come in pairs of equal area,

$$
\begin{aligned}
{\color{#3b7ddd} X} &= bc \cos A, \\
{\color{#e0443e} Y} &= ac \cos B, \\
{\color{#9b6fd1} Z} &= ab \cos C,
\end{aligned}
$$

and each square is made of two of them,

$$
\begin{aligned}
a^2 &= {\color{#e0443e} Y} + {\color{#9b6fd1} Z}, \\
b^2 &= {\color{#3b7ddd} X} + {\color{#9b6fd1} Z}, \\
c^2 &= {\color{#3b7ddd} X} + {\color{#e0443e} Y}.
\end{aligned}
$$

Adding the three squares counts each rectangle twice, so

$$
\begin{aligned}
a^2 + b^2 + c^2 &= 2{\color{#3b7ddd} X} + 2{\color{#e0443e} Y} + 2{\color{#9b6fd1} Z} \\
&= 2a^2 + 2bc \cos A \\
&= 2b^2 + 2ac \cos B \\
&= 2c^2 + 2ab \cos C.
\end{aligned}
$$

Hence,

$$
\begin{aligned}
a^2 &= b^2 + c^2 - 2bc \cos A, \\
b^2 &= a^2 + c^2 - 2ac \cos B, \\
c^2 &= a^2 + b^2 - 2ab \cos C.
\end{aligned}
$$
