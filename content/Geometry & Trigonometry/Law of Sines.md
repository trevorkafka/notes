---
tags:
  - trigonometry
aliases:
  - "694945"
modified: 2026-11-28
---

The **law of sines** says that in any triangle, each side divided by the sine of its opposite angle gives the same number. It is the tool of choice for solving a triangle when you know two angles and a side, or two sides and an angle opposite one of them. It comes from computing the triangle's area three times, once with each side as the base, and the common ratio turns out to be the diameter of the circle through the triangle's three vertices. See also [[Laws of Sines and Cosines]].

>[!note] Law of Sines
>$$
>\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = d,
>$$
>where $d$ is the diameter of the circle that passes through $A$, $B$, and $C.$

# Derivation from the Area of a Triangle

Label a triangle so that side $a$ is opposite angle $A$, side $b$ is opposite angle $B$, and side $c$ is opposite angle $C.$ Draw the altitude to each side in turn.

<span class="invert-hue">![[law-of-sines-three-altitudes.png|650]]</span>

From the diagram, the area of the triangle is

$$
\text{Area} = \frac{1}{2} b \, {\color{#e0443e} c \sin A} = \frac{1}{2} c \, {\color{#e0443e} a \sin B} = \frac{1}{2} a \, {\color{#e0443e} b \sin C}.
$$

Dividing through by $\frac{1}{2} abc$ gives

$$
\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c}.
$$

Hence,

$$
\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}.
$$

# The Common Ratio Is the Diameter

Draw the circle through $A$, $B$, and $C$, with center $O$ and diameter $d.$ Let $A'$ be the point on the circle directly opposite $B$, so that $A'B$ is a diameter.

<span class="invert-hue">![[law-of-sines-circumscribed-circle.png|450]]</span>

From the diagram, the angles at $A$ and $A'$ both subtend the same arc $BC$, so by the inscribed angle theorem, $\angle A' = \angle A.$ Also, $\angle A'CB$ subtends the semicircle cut off by the diameter $A'B$, so it is a right angle. Using the law of sines in triangle $A'BC$,

$$
\frac{a}{\sin A} = \frac{a}{\sin A'} = \frac{d}{\sin 90^\circ} = d.
$$

The same argument with $B$ or $C$ in place of $A$ gives $\frac{b}{\sin B} = d$ and $\frac{c}{\sin C} = d.$

Hence,

$$
\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = d.
$$
