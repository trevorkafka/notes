---
tags:
  - trigonometry
  - algebra-2
  - precalc
  - reference-sheets
aliases:
  - "815291"
modified: 2026-11-28
---

See also [[Hyperbolic Identities]].

Let $\theta$ (theta), $\alpha$ (alpha), and $\beta$ (beta) be arbitrary angles (see [[Greek letters]]).
# Basic Relationships

$$
\begin{align*}
\tan \theta &= \frac{\sin \theta}{\cos \theta} = \frac{1}{\cot \theta} &\text{(tangent)} \\[0.5em]
\cot \theta &= \frac{\cos \theta}{\sin \theta} = \frac{1}{\tan \theta} &\text{(cotangent)} \\[0.5em]
\sec \theta &= \frac{1}{\cos \theta} &\text{(secant)} \\[0.5em]
\csc \theta &= \frac{1}{\sin \theta} &\text{(cosecant)}
\end{align*}
$$
# Pythagorean Identities
$$
\begin{gather*}
\sin^2 \theta + \cos^2 \theta = 1 \\
\tan^2 \theta + 1 = \sec^2 \theta \\
\cot^2 \theta + 1 = \csc^2 \theta
\end{gather*}
$$

# Odd/Even Identities
$$
\begin{align*}
&\sin (-\theta) &&= - \sin \theta \\
&\cos (-\theta) &&= \cos \theta \\
&\tan (-\theta) &&= - \tan \theta \\
&\sec (-\theta) &&= \sec \theta \\
&\csc (-\theta) &&= - \csc \theta \\
&\cot (-\theta) &&= - \cot \theta
&\end{align*}
$$

# Cofunction (Complement) Identities

$$
\begin{align*}
\sin( 90^\circ - \theta ) = \cos \theta \\
\cos( 90^\circ - \theta ) = \sin \theta \\
\tan( 90^\circ - \theta ) = \cot \theta \\
\cot( 90^\circ - \theta ) = \tan \theta \\
\sec( 90^\circ - \theta ) = \csc \theta \\
\csc( 90^\circ - \theta ) = \sec \theta
\end{align*}
$$
# Sum and Difference Formulas

$$
\begin{align*}
\sin(\alpha \pm \beta) &= \sin \alpha \cos \beta \pm \cos \alpha \sin \beta \\
\cos(\alpha \pm \beta) &= \cos \alpha \cos \beta \mp \sin \alpha \sin \beta \\[0.5em]
\tan(\alpha \pm \beta) &= \frac{\tan \alpha \pm \tan \beta}{1 \mp \tan \alpha \tan \beta}
\end{align*}
$$

>[!note]- 
>The notation $\mp$ indicates that the sign here is taken to be opposite to the sign of $\pm$. For clarity, the formulas above really are a condensed version of the following six formulas.
>$$
>\begin{cases}
>\sin (\alpha + \beta) = \sin \alpha \cos \beta + \cos \alpha \sin \beta \\
>\sin (\alpha - \beta) = \sin \alpha \cos \beta - \cos \alpha \sin \beta \\
>\cos (\alpha + \beta) = \cos \alpha \cos \beta - \sin \alpha \sin \beta \\
>\cos (\alpha - \beta) = \cos \alpha \cos \beta + \sin \alpha \sin \beta \\[0.5em]
>\tan(\alpha + \beta) = \dfrac{\tan \alpha + \tan \beta}{1 - \tan \alpha \tan \beta} \\[0.5em]
>\tan(\alpha - \beta) = \dfrac{\tan \alpha - \tan \beta}{1 + \tan \alpha \tan \beta}
>\end{cases}
>$$

See [[Sum and Difference Formulas]] for a derivation of the sine and cosine formulas using a rectangle.

# Double-Angle Formulas
$$
\begin{align*}
\sin 2 \theta &= 2 \sin \theta \cos \theta \\
\cos 2 \theta &= \cos^2 \theta - \sin ^2 \theta \\
&= 1 - 2 \sin^2 \theta \\
&= 2 \cos^2 \theta - 1 \\[0.5em]
\tan2\theta &= \frac{2 \tan \theta}{1 - \tan^2 \theta}
\end{align*}
$$

# Half-Angle Formulas
$$
\begin{gather*}
\sin \frac{\theta}{2} = \pm \sqrt{\frac{1 - \cos \theta}{2}} \\[0.5em]
\cos \frac{\theta}{2} = \pm \sqrt{\frac{1 + \cos \theta}{2}} \\[0.5em]
\tan \frac{\theta}{2} = \pm \sqrt{\frac{1 - \cos \theta}{1 + \cos \theta}}
\end{gather*}
$$

# Sum-to-Product Identities
$$
\begin{align*}
\cos \alpha + \cos \beta &= 2 \cos \frac{\alpha - \beta}{2} \cos \frac{\alpha + \beta}{2} \\[0.5em]
\sin \alpha + \sin \beta &= 2 \cos \frac{\alpha - \beta}{2} \sin \frac{\alpha + \beta}{2} \\[0.5em]
\cos \alpha - \cos \beta &= -2 \sin \frac{\alpha - \beta}{2} \sin \frac{\alpha + \beta}{2} \\[0.5em]
\sin \alpha - \sin \beta &= 2 \sin \frac{\alpha - \beta}{2} \cos \frac{\alpha + \beta}{2}
\end{align*}
$$

See [[Sum-to-Product Identities]] for a derivation of these identities using vector addition and subtraction.

# Product-to-Sum Identities
$$
\begin{align*}
\cos \alpha \cos \beta &= \frac{1}{2} \bigl[ \cos(\alpha - \beta) + \cos(\alpha + \beta) \bigr] \\[0.5em]
\sin \alpha \sin \beta &= \frac{1}{2} \bigl[ \cos(\alpha - \beta) - \cos(\alpha + \beta) \bigr] \\[0.5em]
\sin \alpha \cos \beta &= \frac{1}{2} \bigl[ \sin(\alpha + \beta) + \sin(\alpha - \beta) \bigr] \\[0.5em]
\cos \alpha \sin \beta &= \frac{1}{2} \bigl[ \sin(\alpha + \beta) - \sin(\alpha - \beta) \bigr]
\end{align*}
$$

See [[Product-to-Sum Identities]] for a derivation of these identities from the sum-to-product identities.
