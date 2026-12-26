# Moving the source and controlling the exceptional set

We deduce the [theorem](README.md) from [the metric estimate (2)](metric.md). Throughout, $T$ runs through positive dyadic integers. For a test $f$, subtract its normalized area mean unless already centered.

## 1. Fixed sources and angular changes

Fix $X$ and a probability density as in (2). For any prescribed point, the right side of (2) is summable in $T$ for $0<\kappa<1$. Apply Borel–Cantelli for positive rational thresholds, a countable dense set of Lipschitz tests in $C(X)$, and a countable dense set of bounded weights in $L^1$ on the angular interval. This works simultaneously for the countable list and all the cone points.

The radial supremum over $[T,2T]$ gives the full time limit. Uniform approximation of the spatial tests and $L^1$ approximation of the weights extend it to all continuous tests and integrable weights on the resulting single set of full parameter measure. This extension is important because tests on $Y=AX$ can depend on $A$ after pullback. The natural map $X\to Y$ preserves normalized area. The new launch angle is
$$
 \vartheta=\arg(Au_\theta),\qquad \frac{d\vartheta}{d\theta}=|Au_\theta|^{-2}
$$
by the determinant-one condition, with the lift to the full angle at each cone. A time $t$ in $Y$ means a time $t/|Au_\theta|$ in $X$. Pulling an angular weight back with this Jacobian again gives an $L^1$ weight. Thus the convergence just proved gives (1).

## 2. A modulus in the source point

On any fixed compact translation surface $Y$, let $p$ be regular and $N_p(d)$ the number of rays from $p$ whose first positive cone hit is at distance at most $d$. We have
$$
 N_p(d)\le C_p (1+d)^2. \tag{4}
$$
If the cone set is empty this is immediate. Otherwise take a double cover branched at $p$ and a fixed cone point by cutting two copies along a simple arc between them and gluing crosswise. The pullback translation structure has $p$ lifted to a genuine cone. A ray counted here cannot revisit $p$ before hitting a cone, since that would make it periodic. Thus it lifts to a saddle connection. Apply the quadratic upper bound on this fixed cover, for example [Dozier, Theorem 1.4](https://arxiv.org/pdf/1705.10847#page=5) with the full circle and after area normalization. The constant may depend on $p$.

Take any $p'$ within distance $h$ of $p$, with $h$ small enough that the closed disc of radius $4h$ at $p$ is Euclidean and embedded. For $T\ge1$ the angular measure of directions in which **any** ray launched from the closed radius-$h$ disc reaches a cone by time $2T$ is bounded by
$$
 C'_p h T . \tag{5}
$$
The constant here can depend on a fixed embedded disc at $p$. We give the geometric justification.

For such a direction $\theta$ let $\tau$ be the earliest cone hit from the closed disc. This time is attained. Indeed take converging initial points along a minimizing sequence. If the limiting ray were regular up to and including the infimum time it would remain regular a little longer, as would nearby rays, by compactness of the regular flight. The infimum is bounded away from zero by the distance from the disc to the cone set. Write the attaining launch point as $p+v$ in the flat chart, $|v|\le h$. For $0\le s<\tau$ the path
$$
 s\longmapsto F_\theta^s(p+(s/\tau)v)
$$
is regular and has constant velocity $u_\theta+v/\tau$ in translation charts. Indeed for each earlier time all starts in the disc have regular trajectories up to that time and the fixed-time map is locally a translation. The path tends to the same cone as the attaining ray, since at time $s$ their distance is at most $(1-s/\tau)|v|$ by translating the connecting segment.

Hence there is a ray from $p$ of length $d=|\tau u_\theta+v|\le2T+h$ to its first cone with angular deviation from $\theta$ at most $C h/d$. Here we may take $h$ smaller than a quarter of a fixed embedded radius at $p$. Summing these interval lengths over (4) proves (5). Indeed lengths below one are bounded away from zero for fixed $p$, and the contribution of the shell $2^j\le d<2^{j+1}$ is at most $C_p h\,2^j$ for $j\ge0$.

For all remaining directions, the endpoints from $p$ and $p'$ are within $h$ for every $t\le2T$ by the same translation argument. Consequently for
$$
 J_Y(p,t)=\int_0^{2\pi} w(\theta) f(F_\theta^t p)\,d\theta
$$
at regular sources, any fixed Lipschitz $f$ and bounded $w$ satisfy
$$
 \sup_{T\le t\le2T}|J_Y(p,t)-J_Y(p',t)|
 \le C_{p,f,w} h T . \tag{6}
$$
We compare the same global translation angles at the two points. No uniformity of (4) or (6) over $Y$ is required.

## 3. Nets and dimension

Use an auxiliary array of independent normalized area samples on $X$. At each $T$ take
$$
 M_T=\lceil T^2(1+\log T)^2\rceil
$$
such points $p_{T,i}$. With probability one these form eventually a $c/T$-net for **every** $c>0$. Indeed a compact flat cone surface has area of small balls bounded below by a positive constant times radius squared, from its finitely many local models. A maximal $c/(2T)$-separated set has $O_{X,c}(T^2)$ points by packing. The probability of missing any one of the corresponding balls of radius $c/(2T)$ is at most $\exp(-c_{X,c} M_T/T^2)$ with $c_{X,c}>0$. Sum the union bound and take countably many $c\downarrow0$. This net property passes to the transported samples on $Y$ by the bi-Lipschitz metric change.

Independently choose $A$ as above. For each $s>1$, $\lambda>0$, Lipschitz centered test and bounded weight on $X$, estimate (2) gives
$$
 \mathbb E\sum_T T^{-s}\#
 \left\{i\le M_T:\sup_{T\le t\le2T}|I(p_{T,i},A,t)|>\lambda\right\}
 \le C\sum_T T^{-s} M_T T^{-1+\kappa}<\infty
$$
by choosing $0<\kappa<s-1$. Again use countable dense families and rational $s,\lambda$. The same approximation as in §1 gives, almost surely, for the transported array $y_{T,i}$ on $Y$,
$$
 \sum_T T^{-s}\#
 \left\{i\le M_T:\sup_{T\le t\le2T}|J_Y(y_{T,i},t)|>\lambda\right\}
 <\infty . \tag{7}
$$
This holds simultaneously for all $s>1,\lambda>0$ and all continuous centered tests and integrable weights on $Y$. In fact the pulled-back integral is uniformly approximated within $\lambda/2$ at **all** the sample points and times by a single test and weight from the dense families, using the supremum and $L^1$ norms. Sample points are almost surely regular.

Fix a Lipschitz centered test, a bounded weight and a positive threshold $\lambda$ on $Y$. Consider a regular $p$ where the dyadic time supremum is greater than $\lambda$ infinitely often. By (6), some integer $k\ge1$ depending on $p$ is large enough that for all large such $T$, every source within $1/(kT)$ has supremum greater than $\lambda/2$. The net property supplies such a sample point. For each fixed $k$, the limsup of the balls of radius $1/(kT)$ around these bad samples has zero $s$-dimensional Hausdorff measure by (7), since the tails of the sum of the $s$-powers of their diameters tend to zero. Take the union over $k$.

Taking countable unions over dense tests and weights as before and positive rational thresholds, and then taking $s\downarrow1$, gives the dimension bound. Outside this set (1) follows by approximation. The conclusion depends only on the surface, and the argument works for each fixed $X$ for almost every $A$ by Fubini with the auxiliary array. A countable exhaustion by compact parameter sets gives the Haar statement.

**Prescribed thin sets.** For the fixed $X$ statement, suppose also that a prescribed subset $E$ has upper box dimension $d<2$. Separately handling its possible cone points, choose nets of its regular part in $X$ of radius $1/(kT)$ with regular centers in $E$, for each fixed integer $k\ge1$. Their size is $O_{k,\eta}(T^{d+\eta})$ for each $\eta>0$, by the definition of upper box dimension and a harmless factor two in radii. Apply (2) to these centers. The argument for (7) now works for $s\ge0$ whenever $s>d-1$, by taking $\eta+\kappa<s+1-d$. Their transported radii are at most $\|A\|/(kT)$, so (6) applies with $k$ arbitrarily large. For $d\ge1$ this gives exceptional dimension at most $d-1$ on the image of $E$. In particular a finite-length rectifiable arc admits $O_k(T)$ such centers by arclength subdivision. For $d<1$ take $s=0$. Each fixed net sequence then has only finitely many bad occurrences per test and threshold, ruling out *every* exceptional point in the transported set.

## 4. Invariant probabilities and the flow

For an invariant probability law, first sample $X$ from it, then draw the array and $A$ as above. Conditional on $X,A$, the transported array has product normalized area law on $Y$. By invariance $Y$ has the original surface law, including any transported marks. Thus the net property, (7), and convergence at the cone points and prescribed marks hold almost surely under the original surface law with an auxiliary area array. The deterministic argument of §3 proves the theorem.

For clarity, this procedure can use only countably many measurable events. Local polygon charts give Borel distances and area sampling. Finite regular flights are measurable there by following chart transitions, or by continuity near a regular flight. Rays from a cone are treated by an initial short radial segment in a sector. Choices of angular cuts and sheets can be made in these charts, since only finitely many sectors are needed at each cone. The ignored directions have angular measure zero. Angular integration therefore gives measurable tests. Use rational times for suprema by continuity in time under the integral. The array is almost surely dense. Its covering radii can be checked against the entire countable array by density. A countable dense test algebra on the sampled surface is given by rational polynomials in distances to the sample points, by separation of points and Stone–Weierstrass. Center these Lipschitz tests by normalized area and use rational step weights. This verifies measurability on the sampled spaces without needing a measurability assertion about the dimension of a varying exceptional set.

Finally almost every regular point satisfies (1) since the dimension bound is below two. For products of continuous functions on $Y$ and on its global direction circle, apply (1) with the product of the angular factors (conjugating the test factor as appropriate), then integrate over the starting position by dominated convergence. This gives
$$
 \lim_{t\to\infty}\langle h\circ g_t,k\rangle
 =\langle \mathbb E_\mu[h\mid\text{direction}],k\rangle .
$$
Finite sums of such products are dense in $L^2(\mu)$, and the flow is unitary there. This yields the limit for arbitrary $L^2$ tests. The invariant sigma-algebra is precisely the angular one modulo null sets by directional ergodicity for almost every direction. Equivalently, applying the weak limit to an invariant vector shows directly that it equals its angular conditional expectation.
