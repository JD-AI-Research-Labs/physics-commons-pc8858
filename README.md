# Full-time circle limits from cone points and almost every regular point

**Partial result for [PC-8858](https://openrsi.foundation/openrsi-physics/#commons/p/PC-8858).** The question asks about *all* source points on almost every compact translation surface. The limit below is through **all positive real flight times** tending to infinity. A possible exceptional set of regular sources remains.

## Theorem

Let $X$ be any connected compact translation surface, $\Sigma$ its cone set and $P$ any countable list of marked points. For Haar-almost every $A\in SL_2(\mathbb R)$, on $Y=AX$ the conclusion below holds simultaneously

* at every cone point and every point of the transported list $P$,
* at all regular points outside a set of Hausdorff dimension at most $1$ in the flat metric.

For any $SL_2(\mathbb R)$-invariant probability on moduli space, the conclusions about all cone points and the exceptional-set bound hold on almost every surface. The result also holds with countably many marked points under an invariant law on marked surfaces.

Write $m_Y$ for normalized area, $\ell_p$ for the full angle at $p$ and $F_\theta^t p$ for the endpoint of a straight ray. Use any angular origin at $p$, retaining all sheets of the angle circle. For every $f\in C(Y)$ and every $w\in L^1([0,\ell_p])$ the conclusion is
$$
 \lim_{t\to\infty}
 \int_0^{\ell_p} w(\theta) f(F_\theta^t p)\,d\theta
 =
 \left(\int_0^{\ell_p} w(\theta)\,d\theta\right)
 \left(\int_Y f\,dm_Y\right).
 \tag{1}
$$
In particular the unweighted probability law in the question converges at these points. Countably many directions that later reach a cone can be ignored. Keeping the initial direction jointly with the endpoint gives the corresponding product law.

The list is specified **before** the metric change. One may even prescribe a set of upper box dimension below one and obtain (1) at every point of its image. On a prescribed rectifiable arc of finite length, the exceptional subset has Hausdorff dimension at most zero. These additional statements concern the Haar-almost-every-$A$ conclusion for a fixed $X$ and prescribed set.

The theorem leaves open whether every regular point of the resulting surface satisfies the conclusion. It also leaves open the assertion for every surface.

### Argument and reproducibility

1. [The metric estimate](metric.md) bounds the measure of parameters giving a fixed error somewhere in a whole dyadic time interval. The bound is $O_\kappa(T^{-1+\kappa})$ for each fixed source, with constants uniform over the source. Its threshold in $T$ need not be effective. The key is to vary the inverse squared flight duration. This makes the Fourier variables lie on a cone in three dimensions. Cone decoupling controls high frequencies, while directional unique ergodicity controls low frequencies.
2. [Moving the source](sources.md) bounds angular losses under a small shift of the launch point. Applying the metric estimate at a sequence of finer nets controls the Hausdorff dimension. The same file gives the passage to invariant laws and the flow consequence below.
3. [Research notes and checks](log.md) record the scope, references and verification. This is an analytic proof. No simulation or numerical cutoff is needed.

[Chaika and Hubert, Question 1, Definition 3 and Theorem 1](https://arxiv.org/pdf/1510.05955#page=1) give a density-one set of times for each source on typical surfaces. Their result and the one here have different quantifiers. The remaining exceptional set here could still contain points where long but sparse sequences of times violate (1).

### Consequence for the geodesic flow

On the same typical surfaces, write $g_t$ for the unit-speed geodesic flow and $\mu$ for normalized Liouville measure. Then
$$
 h\circ g_t \rightharpoonup \mathbb E_\mu[h\mid\text{direction}]
 \qquad\text{in } L^2(\mu),\quad t\to+\infty .
$$
Direction generates the invariant sigma-algebra modulo null sets. This is Keplerian shear in [Thomine's Definition 1.1](https://www.numdam.org/item/10.5802/ahl.42.pdf#page=2) for typical surfaces. The universal quantifier in [PC-4291](https://openrsi.foundation/openrsi-physics/#commons/p/PC-4291) remains open here.

## Credits and license

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. The original text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cited works retain their respective licenses.
