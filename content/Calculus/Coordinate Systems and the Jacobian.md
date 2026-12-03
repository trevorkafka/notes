---
aliases:
  - "938341"
tags:
  - reference-sheets
  - calculus
  - multivariable-calculus
created: 2026-12-03
modified: 2026-12-03
draft: false
---
# The Jacobian

The **Jacobian** $J$ is the scale factor that converts a small volume $du\,dv\,dw$ in new coordinates into the actual volume $dV$ in $xyz$-space. Computing $J$ is the key step in changing variables in a multiple integral:

$$\iiint_E f\,dV = \iiint_D f\,|J|\,du\,dv\,dw$$

Here $E$ is the region in $xyz$-space, $D$ is the matching region in $uvw$-space, and $f$ is rewritten in terms of $u$, $v$, $w$. For example, $J = r$ in polar and cylindrical coordinates, and $J = \rho^2\sin\phi$ in spherical coordinates.

## Definition

For a change of variables $x = x(u,v,w)$, $y = y(u,v,w)$, $z = z(u,v,w)$, the Jacobian is the determinant

$$
J = \frac{\partial(x,y,z)}{\partial(u,v,w)} = \begin{vmatrix} \dfrac{\partial x}{\partial u} & \dfrac{\partial x}{\partial v} & \dfrac{\partial x}{\partial w} \\[1em] \dfrac{\partial y}{\partial u} & \dfrac{\partial y}{\partial v} & \dfrac{\partial y}{\partial w} \\[1em] \dfrac{\partial z}{\partial u} & \dfrac{\partial z}{\partial v} & \dfrac{\partial z}{\partial w} \end{vmatrix}
$$

$$
dV = |J|\,du\,dv\,dw
$$

In 2D:

$$
J = \frac{\partial(x,y)}{\partial(u,v)} = \begin{vmatrix} \dfrac{\partial x}{\partial u} & \dfrac{\partial x}{\partial v} \\[1em] \dfrac{\partial y}{\partial u} & \dfrac{\partial y}{\partial v} \end{vmatrix}
$$

$$
dA = |J|\,du\,dv
$$

## Why it works

Write the position as $\vec r(u,v,w) = \langle x, y, z \rangle$. The columns of $J$ are the tangent vectors $\frac{\partial \vec r}{\partial u}$, $\frac{\partial \vec r}{\partial v}$, $\frac{\partial \vec r}{\partial w}$.

1. **Edges.** Nudging one coordinate moves the point along a tangent vector:

   $$
   \vec r(u + du, v, w) - \vec r(u, v, w) \approx \frac{\partial \vec r}{\partial u}\,du
   $$

   So a tiny box in $uvw$-space maps to a tiny parallelepiped with edges $\frac{\partial \vec r}{\partial u}du$, $\frac{\partial \vec r}{\partial v}dv$, $\frac{\partial \vec r}{\partial w}dw$.
2. **Volume.** The determinant of a matrix whose columns are three vectors gives the volume of the parallelepiped they span (up to sign). Using the tangent vectors as columns (the $du$, $dv$, $dw$ factor out of each column):

   $$
   J = \det\begin{bmatrix} \vert & \vert & \vert \\ \dfrac{\partial \vec r}{\partial u} & \dfrac{\partial \vec r}{\partial v} & \dfrac{\partial \vec r}{\partial w} \\ \vert & \vert & \vert \end{bmatrix}
   $$

   $$
   dV = |J|\,du\,dv\,dw
   $$

In 2D, the same idea gives a parallelogram, whose area is $|J|\,du\,dv$.

<span class="invert-hue">![[jacobian-parallelepiped-spherical.png]]</span>

*Spherical coordinates: nudging $\rho$, $\phi$, $\theta$ sweeps out a small box (exaggerated) spanned by the three tangent vectors.*

## Worked example: spherical coordinates

**Goal:** compute $J$ for spherical coordinates, which gives the volume element $dV$.

$$\vec r = \langle \rho\sin\phi\cos\theta,\ \rho\sin\phi\sin\theta,\ \rho\cos\phi \rangle$$

**Tangent vectors** (columns of $J$):

$$
\begin{aligned}
\frac{\partial \vec r}{\partial \rho} &= \langle \sin\phi\cos\theta,\ \sin\phi\sin\theta,\ \cos\phi \rangle \\
\frac{\partial \vec r}{\partial \phi} &= \langle \rho\cos\phi\cos\theta,\ \rho\cos\phi\sin\theta,\ -\rho\sin\phi \rangle \\
\frac{\partial \vec r}{\partial \theta} &= \langle -\rho\sin\phi\sin\theta,\ \rho\sin\phi\cos\theta,\ 0 \rangle
\end{aligned}
$$

| Vector | Length |
|---|---|
| $\partial \vec r / \partial \rho$ | $1$ |
| $\partial \vec r / \partial \phi$ | $\rho$ |
| $\partial \vec r / \partial \theta$ | $\rho\sin\phi$ |

**Determinant:** $J$ equals the following (expand along the bottom row):

$$
\begin{vmatrix} \sin\phi\cos\theta & \rho\cos\phi\cos\theta & -\rho\sin\phi\sin\theta \\ \sin\phi\sin\theta & \rho\cos\phi\sin\theta & \rho\sin\phi\cos\theta \\ \cos\phi & -\rho\sin\phi & 0 \end{vmatrix}
$$

$$
\begin{aligned}
J &= \cos\phi\,(\rho^2\sin\phi\cos\phi) + \rho\sin\phi\,(\rho\sin^2\phi) \\
&= \rho^2\sin\phi\,(\cos^2\phi + \sin^2\phi) \\
&= \rho^2\sin\phi
\end{aligned}
$$

$$
dV = \rho^2\sin\phi\,d\rho\,d\phi\,d\theta
$$

**Shortcut:** the three tangent vectors are mutually perpendicular, so the box's volume is just the product of the lengths: $1 \cdot \rho \cdot \rho\sin\phi = \rho^2\sin\phi$.

**Check:** volume of a ball of radius $R$:

$$
\begin{aligned}
\int_0^{2\pi}\!\!\int_0^{\pi}\!\!\int_0^{R} \rho^2\sin\phi\,d\rho\,d\phi\,d\theta &= \frac{R^3}{3}\cdot 2 \cdot 2\pi \\
&= \frac{4}{3}\pi R^3 \checkmark
\end{aligned}
$$

---

# Polar Coordinates

<span class="invert">![[polar-coordinates-diagram.png]]</span>

- **To Cartesian**
  - $x = r\cos\theta$
  - $y = r\sin\theta$
- **From Cartesian**
  - $r^2 = x^2 + y^2$
  - $\tan\theta = y/x$ (choose $\theta$ in the quadrant of $(x,y)$)
- **Domain**
  - $r \ge 0$
  - $0 \le \theta < 2\pi$
- **Area element:** $dA = r\,dr\,d\theta$
- **Jacobian:** $J = r$

---

# Cylindrical Coordinates

<span class="invert">![[cylindrical-coordinates-diagram.png]]</span>

- **To Cartesian**
  - $x = r\cos\theta$
  - $y = r\sin\theta$
  - $z = z$
- **From Cartesian**
  - $r^2 = x^2 + y^2$
  - $\tan\theta = y/x$
- **Domain**
  - $r \ge 0$
  - $0 \le \theta < 2\pi$
  - $-\infty < z < \infty$
- **Volume element:** $dV = r\,dz\,dr\,d\theta$
- **Jacobian:** $J = r$

---

# Spherical Coordinates

<span class="invert">![[spherical-coordinates-diagram.png]]</span>

- **To Cartesian**
  - $x = \rho\sin\phi\cos\theta$
  - $y = \rho\sin\phi\sin\theta$
  - $z = \rho\cos\phi$
- **From Cartesian**
  - $\rho^2 = x^2 + y^2 + z^2$
  - $\cos\phi = z/\rho$
  - $\tan\theta = y/x$
- **Domain**
  - $\rho \ge 0$
  - $0 \le \phi \le \pi$
  - $0 \le \theta < 2\pi$
- **Volume element**
  - $dV = \rho^2\sin\phi\,d\rho\,d\phi\,d\theta$
- **Jacobian:** $J = \rho^2\sin\phi$
- **Link to cylindrical:** $r = \rho\sin\phi$ (distance from the $z$-axis)
