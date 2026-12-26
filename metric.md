# A maximal estimate in the metric parameters

Fix a compact translation surface $X$. Choose a Lipschitz function $f$ of area mean zero, a bounded measurable angular weight $w$ and a source $p$. Angles in this file are measured on $X$ in the translation coordinates, repeating the interval $[0,2\pi)$ on each sheet at a cone point. Omit any ray hitting a cone after launch, a countable set since each such direction is determined by the developed displacement in a relative homotopy class and a sheet.

Let $u_\theta=(\cos\theta,\sin\theta)$ and let $A$ have a bounded probability density relative to Haar measure supported on a compact subset of $SL_2(\mathbb R)$. Define
$$
 I(p,A,t)=\int w(\theta) f\big(F_\theta^{t/|Au_\theta|}p\big)\,d\theta.
$$
The integral ranges over the full angle at $p$. For every $\lambda>0$ and $\kappa>0$ we prove
$$
 \Pr_A\left\{\sup_{T\le t\le 2T}|I(p,A,t)|>\lambda\right\}
 \le C T^{-1+\kappa}
 \quad(T\ge1).
 \tag{2}
$$
The constant can be taken uniformly in $p$ and in $w$ with bounded supremum norm, for fixed $X,f$, parameter law, $\lambda,\kappa$.

## 1. Three linear parameters

Write $t=Tr$ with $1\le r\le2$. Put
$$
 \frac{A^\top A}{r^2}=
 \begin{pmatrix}a+b&c\\c&a-b\end{pmatrix},\qquad
 x=(b,c,a),\qquad v_\theta=(\cos 2\theta,\sin 2\theta,1).
$$
Then $|Au_\theta|^2/r^2=x\cdot v_\theta$. With $r$ independently uniform on $[1,2]$, the law of $x$ has bounded density supported on a compact $K$ in $a>\sqrt{b^2+c^2}$. Indeed polar decomposition leaves just a compact rotation factor and the positive definite determinant-one matrix $A^\top A$. Adjoining $r$ gives smooth coordinates on the positive definite cone since the determinant recovers $r^{-4}$.

Choose a smooth cutoff $\chi$ supported in $(0,\infty)$ and equal to one on a neighborhood of all $x\cdot v_\theta$ with $x\in K$. Define
$$
 g_{\theta,T,p}(u)=\chi(u) f(F_\theta^{T/\sqrt u} p),\qquad
 G_{T,p}(x)=\int w(\theta)g_{\theta,T,p}(x\cdot v_\theta)\,d\theta,
$$
setting the first function to zero for nonpositive $u$ or omitted rays. The functions $g$ are bounded uniformly and have Lipschitz constants at most $C T$ in $u$, since the trajectories move at unit speed. On $K$ the expression for $G$ gives exactly $I(p,A,Tr)$.

## 2. Low frequencies

We use [Kerckhoff, Masur and Smillie](https://annals.math.princeton.edu/1986/124-2/p04). For almost every $\theta$ the directional flow on this fixed surface is uniquely ergodic. Remove also the countable set of directions parallel to saddle connections.

In any remaining direction the averages of $f$ over regular straight segments of length tending to infinity tend to zero uniformly over the segments. We include the details since the starting points will move. Take a weak limit $\nu$ of empirical time probabilities on such segments. In each regular flow box this measure is locally invariant along the flow. Indeed integrating the flow derivative of a smooth compactly supported test function gives an endpoint difference divided by the segment length. Hence in the box $\nu$ is the product of Lebesgue length along the flow and a transverse measure.

There is no mass at a cone point. In a fixed small cone disc of radius $\rho$, the projection of each visit to a Euclidean disc follows a straight line. The time in the inner disc of radius $\epsilon<\rho/2$ per visit is at most $2\epsilon$ and distinct visits reaching the inner disc require a trip back to radius $\rho$. The fraction of time in the open inner disc is thus $O(\epsilon/\rho)+O(\epsilon/\text{length})$, which bounds the limiting mass there as well.

Every separatrix meeting a cone in this direction continues infinitely on its other side, since there is no saddle connection. Its regular part has no self-intersection, since a return to the same point in the same direction would make the regular trajectory periodic. A transverse atom on it would carry the same positive density along arbitrarily long embedded regular subarcs by the local product rule. This contradicts finiteness. The finitely many incoming and outgoing separatrices therefore have measure zero. On their complement the local invariances give global invariance, by covering a regular finite flight by successive flow boxes and using a countable cover of its possible starting points. Unique ergodicity now gives $\nu=m_X$. This proves the claimed uniformity by subsequences.

Choose $0<\delta<1/2$, set $N=T^{1-\delta}$, and let $\psi$ be a smooth even Fourier cutoff equal to one on $[-1,1]$ and zero outside $[-6/5,6/5]$. Apply the multiplier $\psi(\xi/N)$ in the one-dimensional variable of $g$. If $\varphi$ is the inverse Fourier transform of $\psi$, the resulting value at $u$ is
$$
 \int \varphi(y)\, g_{\theta,T,p}(u-y/N)\,dy .
$$
For $u=x\cdot v_\theta$ with $x\in K$, this tends to zero uniformly in $p,x$ for each of the good directions above. Indeed truncate $|y|\le C_0$ with arbitrarily small uniform tail error. The cutoff is then one for large $T$, and
$$
 \frac{T}{\sqrt{u-y/N}}=
 \frac{T}{\sqrt u}+\frac{T y}{2Nu^{3/2}}+O_{C_0}(T/N^2).
$$
The time error is $o(1)$. Approximate $\varphi$ on this interval in $L^1$ by step functions. On each fixed nondegenerate step the affine time ranges over a regular segment of length tending uniformly to infinity since $T/N\to\infty$. This also works for a launch at a cone since these time intervals are strictly positive. Omitted rays contribute zero by convention.

The angular integral of the low frequencies is therefore $o(1)$ uniformly in $x,p,w$ as in (2). For example, take any sequence of these parameters, bound by the integrals of the absolute values times $\|w\|_\infty$ and use dominated convergence separately on the finitely many possible sheets.

## 3. High frequencies by cone decoupling

Take $n=N(5/4)^j$, $j\ge0$. Use the telescoping multipliers
$$
 \psi\big(\xi/((5/4)n)\big)-\psi(\xi/n)
$$
and separate positive and negative frequencies. For either sign the multiplier has a Schwartz kernel with bounded $L^1$ norm uniformly in $n$. Thus the resulting function $g_n$ of one variable is uniformly bounded. Its frequencies satisfy $n\le|\xi|\le 3n/2$. For
$$
 G_n(x)=\int w(\theta)g_n(x\cdot v_\theta)\,d\theta
$$
we claim, for any $\varepsilon>0$,
$$
 \|G_n\|_{L^6(K)}\le C_\varepsilon n^{-1/3+\varepsilon}.
 \tag{3}
$$

We apply [Bourgain and Demeter, Theorem 1.2](https://arxiv.org/pdf/1403.5335#page=3) in dimension three at $p=6$. In the form used here, on the $d$-neighborhood of the truncated forward cone $(\zeta,|\zeta|)$, $1\le|\zeta|\le2$, the $L^6$ norm is bounded by $C_\varepsilon d^{-\varepsilon}$ times the square root of the sum of the squared $L^6$ norms of the Fourier restrictions to angular sectors of aperture comparable to $\sqrt d$. The backward cone follows by reflection. Scaling all frequencies by a common factor leaves this inequality unchanged.

Multiply by a fixed Schwartz function $\eta(x)$ with Fourier support in the unit ball and $|\eta|\ge1$ on $K$, obtained by dilating a function nonzero at zero and multiplying by a constant. For each $\theta$ the Fourier support after multiplication lies within distance one of the vectors
$$
 \xi(\cos 2\theta,\sin 2\theta,1),\qquad n\le|\xi|\le 3n/2
$$
of the chosen sign. This follows by one-dimensional Fourier inversion followed by convolution with $\widehat\eta$. The same support inclusion with the union of the corresponding segments holds for integration over any set of angles, since the one-dimensional transforms are integrable with a uniform bound at fixed $n,T$. After rescaling frequencies by $6/(5n)$ this is within $d=2/n$ of the truncated cone. We may assume $n$ sufficiently large.

To implement the sector restrictions exactly, discard those $\theta$ for which the horizontal frequency angle ($2\theta$ or $2\theta+\pi$ modulo $2\pi$) is within $10/n$ of a sector boundary. There are $O(\sqrt n)$ boundary angles and bounded multiplicity of the angular map, so the discarded contribution to $G_n$ is $O(n^{-1/2})$ in supremum norm. The remaining part of each sector stays wholly inside that sector after convolution, since the angular change due to the unit ball is at most $2/n$. The pieces of $\eta G_n$ with the discarded angles removed are therefore exactly the corresponding Fourier restrictions. They are Schwartz functions by the smooth band multipliers and the factor $\eta$.

For a sector piece $H$ after multiplication by $\eta$, its angular length $O(n^{-1/2})$ and the uniform bound on $g_n$ give $\|H\|_\infty\le C n^{-1/2}$. To improve the finite-exponent norm, divide that sector into $O(\sqrt n)$ subintervals of horizontal frequency angle of width $1/n$ (the last may be shorter). Integrate separately over the corresponding original angles. Each subpiece $H_j$ has $L^2(\mathbb R^3)$ norm at most $C n^{-1}\|\eta\|_2$ by its angular length. Its Fourier support stays in the corresponding interval enlarged by $2/n$ on each side, so these supports have bounded overlap. Plancherel gives
$$
 \|H\|_2^2\le C\sum_j \|H_j\|_2^2\le C n^{-3/2}.
$$
Hence $\|H\|_6^6\le \|H\|_\infty^4\|H\|_2^2\le C n^{-7/2}$. With $O(\sqrt n)$ sectors the decoupling inequality gives
$$
 C_\varepsilon n^\varepsilon (\sqrt n\cdot n^{-7/6})^{1/2}
 = C_\varepsilon n^{-1/3+\varepsilon}.
$$
Restoring the discarded angles proves (3). All constants allow the bounded multiplicity at the cone points of $X$.

## 4. Taking a supremum in time

For fixed $T$, the telescoping sum reconstructs the original function, since smooth low-pass approximation converges uniformly on functions with the common Lipschitz and supremum bounds here. By (3) and geometric summation the high part has $L^6(K)$ norm at most $C_\varepsilon N^{-1/3+\varepsilon}$ for $0<\varepsilon<1/3$. For sufficiently large $T$ the entire low part is at most $\lambda/4$ by §2. Using the joint density of §1 gives
$$
 \Pr_{A,r}\{|I(p,A,Tr)|>\lambda/2\}
 \le C_{\lambda,\varepsilon} N^{-2+6\varepsilon}.
$$
The original function of $r$ has Lipschitz constant at most $C T$ uniformly on the compact parameter set. If its absolute value exceeds $\lambda$ anywhere in $[1,2]$, it exceeds $\lambda/2$ on a subinterval of length at least $c_\lambda/T$, also at the ends. Thus the probability in (2) is at most
$$
 C T^{1-(1-\delta)(2-6\varepsilon)} .
$$
First choosing $\delta,\varepsilon$ sufficiently small in terms of $\kappa$ and then adjusting the constant for bounded $T$ proves (2).
