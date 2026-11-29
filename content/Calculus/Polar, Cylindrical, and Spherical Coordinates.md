---
aliases:
  - "746371"
tags:
  - reference-sheets
  - calculus
  - multivariable-calculus
created: 2026-11-29
modified: 2026-11-29
draft: false
---

# Polar Coordinates

<div class="cs-fig"><svg viewBox="0 0 360 290" class="cs-svg" role="img" xmlns="http://www.w3.org/2000/svg"><line x1="26.0" y1="240.0" x2="332.0" y2="240.0" class="cs-axis"/><polygon points="332.0,240.0 323.0,244.1 323.0,235.9" class="cs-axis-head"/><line x1="50.0" y1="264.0" x2="50.0" y2="30.0" class="cs-axis"/><polygon points="50.0,30.0 54.0,39.0 46.0,39.0" class="cs-axis-head"/><text x="340.0" y="246.0" class="cs-lab" text-anchor="start"><tspan font-style="italic">x</tspan></text><text x="50.0" y="22.0" class="cs-lab" text-anchor="middle"><tspan font-style="italic">y</tspan></text><line x1="220.1" y1="97.3" x2="220.1" y2="240.0" class="cs-dash"/><line x1="220.1" y1="97.3" x2="50.0" y2="97.3" class="cs-dash"/><text x="220.1" y="262.0" class="cs-lab" text-anchor="middle"><tspan font-style="italic">x</tspan></text><text x="40.0" y="103.3" class="cs-lab" text-anchor="end"><tspan font-style="italic">y</tspan></text><line x1="50.0" y1="240.0" x2="220.1" y2="97.3" class="cs-main"/><text x="123.0" y="158.7" class="cs-lab-main" text-anchor="end"><tspan font-style="italic">r</tspan></text><polyline points="116.0,240.0 116.0,238.5 115.9,236.9 115.8,235.4 115.7,233.9 115.6,232.3 115.4,230.8 115.1,229.3 114.9,227.8 114.6,226.3 114.2,224.8 113.8,223.3 113.4,221.8 113.0,220.3 112.5,218.9 112.0,217.4 111.5,216.0 110.9,214.6 110.3,213.2 109.7,211.8 109.0,210.4 108.3,209.0 107.5,207.7 106.8,206.3 106.0,205.0 105.1,203.7 104.3,202.5 103.4,201.2 102.5,200.0 101.5,198.8" class="cs-angle"/><polygon points="100.6,197.6 108.4,201.6 102.7,206.1" class="cs-angle-head"/><text x="126.1" y="218.3" class="cs-lab-ang" text-anchor="middle">θ</text><circle cx="220.1" cy="97.3" r="4.5" class="cs-dot"/><text x="228.1" y="87.3" class="cs-lab" text-anchor="start">(<tspan font-style="italic">x</tspan>, <tspan font-style="italic">y</tspan>) = (<tspan font-style="italic">r</tspan>, θ)</text><text x="42.0" y="260.0" class="cs-lab" text-anchor="end"><tspan font-style="italic">O</tspan></text></svg></div>

**Conversions**

$$
x = r\cos\theta, \qquad y = r\sin\theta
$$

$$
r^2 = x^2 + y^2, \qquad \tan\theta = \frac{y}{x}
$$

Choose $\theta$ in the quadrant of $(x, y)$.

**Domain**

$$
r \ge 0, \qquad 0 \le \theta < 2\pi
$$

**Area element**

$$
dA = r\, dr\, d\theta
$$

# Cylindrical Coordinates

<div class="cs-fig"><svg viewBox="0 0 400 345" class="cs-svg" role="img" xmlns="http://www.w3.org/2000/svg"><polyline points="101.3,290.8 111.5,291.9 122.1,292.7 133.0,293.2 144.2,293.4 155.6,293.2 167.2,292.7 178.9,291.8 190.6,290.6 202.3,289.1 214.0,287.3 225.6,285.2 236.9,282.8 248.1,280.1 259.0,277.2 269.5,274.0 279.7,270.5 289.4,266.9 298.6,263.0 307.3,259.0 315.4,254.7 322.9,250.4 329.8,245.9 336.0,241.3 341.5,236.6 346.2,231.9 350.2,227.1 353.4,222.4 355.8,217.6 357.4,212.9 358.2,208.2 358.1,203.6 357.3,199.2 355.6,194.8 353.1,190.6 349.8,186.6 345.8,182.7 341.0,179.1 335.4,175.6 329.2,172.5 322.2,169.5 314.6,166.9 306.5,164.5 297.7,162.4 288.4,160.7 278.7,159.2 268.5,158.1 257.9,157.3 247.0,156.8 235.8,156.6 224.4,156.8 212.8,157.3 201.1,158.2 189.4,159.4 177.7,160.9 166.0,162.7 154.4,164.8 143.1,167.2 131.9,169.9 121.0,172.8 110.5,176.0 100.3,179.5 90.6,183.1 81.4,187.0 72.7,191.0 64.6,195.3 57.1,199.6 50.2,204.1 44.0,208.7 38.5,213.4 33.8,218.1 29.8,222.9 26.6,227.6 24.2,232.4 22.6,237.1 21.8,241.8 21.9,246.4 22.7,250.8 24.4,255.2 26.9,259.4 30.2,263.4 34.2,267.3 39.0,270.9 44.6,274.4 50.8,277.5 57.8,280.5 65.4,283.1 73.5,285.5 82.3,287.6 91.6,289.3 101.3,290.8" class="cs-faint"/><line x1="190.0" y1="225.0" x2="67.2" y2="316.1" class="cs-axis"/><polygon points="67.2,316.1 72.1,307.5 76.9,314.0" class="cs-axis-head"/><line x1="190.0" y1="225.0" x2="388.0" y2="250.7" class="cs-axis"/><polygon points="388.0,250.7 378.6,253.6 379.6,245.6" class="cs-axis-head"/><line x1="190.0" y1="225.0" x2="190.0" y2="32.5" class="cs-axis"/><polygon points="190.0,32.5 194.1,41.5 185.9,41.5" class="cs-axis-head"/><text x="61.2" y="336.1" class="cs-lab" text-anchor="middle"><tspan font-style="italic">x</tspan></text><text x="392.0" y="272.7" class="cs-lab" text-anchor="middle"><tspan font-style="italic">y</tspan></text><text x="190.0" y="23.5" class="cs-lab" text-anchor="middle"><tspan font-style="italic">z</tspan></text><line x1="242.6" y1="281.5" x2="242.6" y2="149.5" class="cs-dash"/><line x1="190.0" y1="93.0" x2="242.6" y2="149.5" class="cs-dash"/><line x1="190.0" y1="225.0" x2="242.6" y2="281.5" class="cs-main"/><text x="213.5" y="282.9" class="cs-lab-main" text-anchor="end"><tspan font-style="italic">r</tspan></text><text x="252.6" y="221.5" class="cs-lab" text-anchor="start"><tspan font-style="italic">z</tspan></text><polyline points="159.3,247.8 160.8,247.9 162.2,248.1 163.7,248.2 165.3,248.4 166.8,248.5 168.4,248.5 170.0,248.6 171.6,248.6 173.2,248.7 174.8,248.7 176.4,248.6 178.1,248.6 179.8,248.5 181.4,248.5 183.1,248.4 184.8,248.2 186.5,248.1 188.2,247.9 189.9,247.8 191.6,247.6 193.3,247.3 194.9,247.1 196.6,246.9 198.3,246.6 200.0,246.3 201.6,246.0 203.3,245.7 204.9,245.3 206.6,244.9" class="cs-angle"/><polygon points="208.2,244.6 201.2,249.9 199.6,242.8" class="cs-angle-head"/><text x="180.4" y="271.4" class="cs-lab-ang" text-anchor="middle">θ</text><circle cx="242.6" cy="281.5" r="3" class="cs-dot"/><circle cx="242.6" cy="149.5" r="4.5" class="cs-dot"/><text x="251.6" y="139.5" class="cs-lab" text-anchor="start">(<tspan font-style="italic">r</tspan>, θ, <tspan font-style="italic">z</tspan>)</text></svg></div>

**Conversions**

$$
x = r\cos\theta, \qquad y = r\sin\theta, \qquad z = z
$$

$$
r^2 = x^2 + y^2, \qquad \tan\theta = \frac{y}{x}
$$

**Domain**

$$
r \ge 0, \qquad 0 \le \theta < 2\pi, \qquad -\infty < z < \infty
$$

**Volume element**

$$
dV = r\, dz\, dr\, d\theta
$$

# Spherical Coordinates

<div class="cs-fig"><svg viewBox="0 0 400 355" class="cs-svg" role="img" xmlns="http://www.w3.org/2000/svg"><line x1="175.0" y1="235.0" x2="52.2" y2="326.1" class="cs-axis"/><polygon points="52.2,326.1 57.1,317.5 61.9,324.0" class="cs-axis-head"/><line x1="175.0" y1="235.0" x2="373.0" y2="260.7" class="cs-axis"/><polygon points="373.0,260.7 363.6,263.6 364.6,255.6" class="cs-axis-head"/><line x1="175.0" y1="235.0" x2="175.0" y2="31.5" class="cs-axis"/><polygon points="175.0,31.5 179.1,40.5 170.9,40.5" class="cs-axis-head"/><text x="46.2" y="346.1" class="cs-lab" text-anchor="middle"><tspan font-style="italic">x</tspan></text><text x="377.0" y="282.7" class="cs-lab" text-anchor="middle"><tspan font-style="italic">y</tspan></text><text x="175.0" y="22.5" class="cs-lab" text-anchor="middle"><tspan font-style="italic">z</tspan></text><line x1="175.0" y1="235.0" x2="230.9" y2="279.6" class="cs-dash"/><line x1="230.9" y1="279.6" x2="230.9" y2="159.1" class="cs-dash"/><line x1="230.9" y1="159.1" x2="175.0" y2="114.4" class="cs-dash"/><line x1="175.0" y1="235.0" x2="230.9" y2="159.1" class="cs-main"/><text x="215.7" y="205.2" class="cs-lab-main" text-anchor="start">ρ</text><text x="167.0" y="120.4" class="cs-lab-sm" text-anchor="end"><tspan font-style="italic">z</tspan> = ρ cos φ</text><text x="234.9" y="301.6" class="cs-lab-sm" text-anchor="start"><tspan font-style="italic">r</tspan> = ρ sin φ</text><polyline points="146.0,256.5 147.5,256.7 149.1,256.8 150.6,257.0 152.2,257.1 153.8,257.2 155.5,257.3 157.1,257.3 158.8,257.3 160.5,257.3 162.2,257.3 163.9,257.3 165.6,257.2 167.4,257.1 169.1,257.0 170.9,256.9 172.6,256.7 174.4,256.5 176.2,256.3 177.9,256.1 179.7,255.9 181.4,255.6 183.2,255.3 184.9,255.0 186.6,254.7 188.3,254.3 190.0,254.0 191.7,253.6 193.4,253.2 195.0,252.8" class="cs-angle"/><polygon points="196.7,252.3 189.9,257.8 188.0,250.9" class="cs-angle-head"/><text x="165.2" y="281.9" class="cs-lab-ang" text-anchor="middle">θ</text><polyline points="175.0,166.2 175.8,166.9 176.7,167.7 177.5,168.5 178.3,169.3 179.2,170.2 180.0,171.1 180.8,172.0 181.6,173.0 182.4,174.1 183.2,175.2 184.1,176.3 184.8,177.5 185.6,178.7 186.4,179.9 187.2,181.2 188.0,182.5 188.7,183.9 189.5,185.3 190.2,186.7 190.9,188.2 191.7,189.7 192.4,191.2 193.1,192.8 193.7,194.3 194.4,196.0 195.1,197.6 195.7,199.3 196.3,200.9 196.9,202.7" class="cs-angle"/><polygon points="197.5,204.4 191.5,198.0 198.3,195.6" class="cs-angle-head"/><text x="191.6" y="165.5" class="cs-lab-ang" text-anchor="middle">φ</text><circle cx="230.9" cy="279.6" r="3" class="cs-dot"/><circle cx="230.9" cy="159.1" r="4.5" class="cs-dot"/><text x="239.9" y="149.1" class="cs-lab" text-anchor="start">(ρ, φ, θ)</text></svg></div>

**Conversions**

$$
\begin{aligned}
x &= \rho\sin\phi\cos\theta \\
y &= \rho\sin\phi\sin\theta \\
z &= \rho\cos\phi
\end{aligned}
$$

$$
\rho^2 = x^2 + y^2 + z^2, \qquad \cos\phi = \frac{z}{\rho}, \qquad \tan\theta = \frac{y}{x}
$$

**Domain**

$$
\rho \ge 0, \qquad 0 \le \phi \le \pi, \qquad 0 \le \theta < 2\pi
$$

**Volume element**

$$
dV = \rho^2 \sin\phi\, d\rho\, d\phi\, d\theta
$$

<style>
	.cs-fig { margin: 0.25rem auto 1rem; max-width: 380px; }
	.cs-svg { width: 100%; height: auto; display: block; font-family: var(--bodyFont); }
	.cs-axis { stroke: var(--darkgray); stroke-width: 1.5; }
	.cs-axis-head { fill: var(--darkgray); }
	.cs-faint { fill: none; stroke: var(--gray); stroke-width: 1.2; stroke-dasharray: 2 4; }
	.cs-dash { stroke: var(--gray); stroke-width: 1.5; stroke-dasharray: 6 5; }
	.cs-main { stroke: var(--secondary); stroke-width: 3.5; stroke-linecap: round; }
	.cs-angle { fill: none; stroke: var(--tertiary); stroke-width: 2; }
	.cs-angle-head { fill: var(--tertiary); }
	.cs-dot { fill: var(--dark); }
	.cs-lab { fill: var(--dark); font-size: 17px; }
	.cs-lab-sm { fill: var(--darkgray); font-size: 15px; }
	.cs-lab-main { fill: var(--secondary); font-size: 20px; font-style: italic; }
	.cs-lab-ang { fill: var(--tertiary); font-size: 18px; font-style: italic; }
</style>
