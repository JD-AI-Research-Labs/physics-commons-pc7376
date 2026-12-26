# Local equilibrium for a point source in a subcritical background

**Proposed solution to [Physics Commons PC-7376](https://openrsi.foundation/openrsi-physics/commons/p/PC-007376/), with a bulk extension.** For symmetric activated random walk on $\mathbb Z^d$, $d\ge1$, the sleeper pattern from a growing point source converges on every fixed window. Its law is the infinite wired law $\pi$. We use the finite stochastic comparisons and wired density identification from ARW-Critical, listed below. The fixed-window assertion has a [short proof](#the-fixed-window-question). Our main extension allows an independent active background, including a changing count distribution, and determines the local law at every macroscopic point away from the interface.

## Theorem A

Active particles make rate-one simple random walks. A lone active particle sleeps at rate $\lambda\in(0,\infty)$ and an arrival wakes a sleeper. Let $\rho$ denote the critical density for ergodic all-active starts.

At step $n$ take i.i.d. nonnegative integer **active** counts with distribution $X_n$ of mean $\mu_n<\rho$. Assume
$$
       \mu_n\to\mu<\rho,\qquad
       \lim_{K\to\infty}\liminf_{n\to\infty}\mathbb E(X_n\wedge K)=\mu.
$$
This includes any fixed integrable subcritical law and caps tending to infinity. The second condition also follows if for each $\delta>0$ the laws eventually dominate a fixed nonnegative integer law of mean at least $\mu-\delta$. Add $m_n\to\infty$ active particles at zero. Write $S_n$ for the final field, $T_n$ for the final field from the same background law alone, $\omega_d$ for the volume of the Euclidean unit ball and
$$
                R_n=\left(\frac{m_n}{\omega_d(\rho-\mu)}\right)^{1/d}.
$$
For each fixed $0<\epsilon<1$ and integer $k\ge1$ we have

$$
\begin{aligned}
 \sup_{\substack{|W|\le k\\ W\subset B_{(1-\epsilon)R_n}}}
 d_{\rm TV}(\mathcal L(S_n|_W),\pi|_W)&\longrightarrow0,\\
 \sup_{\substack{|W|\le k\\ W\cap B_{(1+\epsilon)R_n}=\varnothing}}
 d_{\rm TV}(\mathcal L(S_n|_W),\mathcal L(T_n|_W))&\longrightarrow0 .
\end{aligned}
$$

Here $B_r=\{x\in\mathbb Z^d:|x|<r\}$ uses Euclidean norm. No uniform bound on the diameter of $W$ is needed. The interior conclusion also holds with killing on leaving $B_{R_n}$ or any larger domain, in particular $B_{(1+\eta)R_n}$ for every fixed $\eta>0$. The statement concerns occupations. It gives no claim about sites at the interface, nor about the range of all activity in an infinite background.

In particular for $g_n(x)=\mathbb E S_n(x)-\mu_n$,
$$
  g_n\ge0,\quad\sum_x g_n(x)\le m_n,\qquad
  \sum_x\left|g_n(x)-(\rho-\mu)\mathbf1_{B_{R_n}}(x)\right|=o(m_n).
$$

## The fixed-window question

Take empty background. Stabilize in a large killed box. The wired law on a finite set is the output from one active particle per site. It dominates the output from every all-active input by (M) below. Indeed one can raise the input to at least one per site, move the extras to the sink while always keeping one in place, and stabilize on fresh stacks.

For the other direction fix a finite connected box $U$ around zero. Start with $m$ particles there at zero. Hold one on each newly reached site of $U$. Run each extra from zero until the first vacancy of $U$ or first exit from $U$, leaving it active where it stops. These departures with company are legal. While there is a vacancy, each trial has probability at least $(2d)^{-|U|}$ of filling one by following a shortest path within $U$ to a vacancy. The probability of covering $U$ tends to one as $m\to\infty$. Conditional on this record the unused stacks are fresh. On covering, the final distribution restricted to $U$ dominates the wired law on $U$ by (M).

Pass to the full lattice for fixed $m$, which is legitimate by [fixation](comparison.md). For any increasing event on a fixed window the upper bound is its probability under $\pi$, and the lower limit is at least its probability under the wired law of any such $U$ containing the window. Exhausting with $U$ gives equality, hence convergence for every pattern by inclusion-exclusion. This argument uses only (M) and existence of the wired limit.

**Corollary for [PC-7380](https://openrsi.foundation/openrsi-physics/commons/p/PC-007380/).** Under that question’s assumption of a common subcritical limit independent of background, take the empty background. Theorem 1.2 in (W) below bounds the total variation error to $\pi$ for Poisson input of density $t<\rho$ on $W$ by $|W|(\rho-t)$. Thus the common limit and the point-source limit both equal $\pi$. The assumed background independence is not established by this corollary.

## Proof of Theorem A

1. [Visits](visits.md). A comparison with independent walks, continued as ghost walks from the sleepers, gives high visit probability up to the claimed radius. Only coarse density convergence is required.
2. [Moving the source](comparison.md). Near a large pile, the effect of an extra arrival is nearly harmonic in its starting point. Thinning during a shift trades a small fractional increase of mass for a small macroscopic change of position.
3. [Local laws](bulk.md). Deep in the ball, finitely many test arrivals can be relocated at vanishing cost. This gives lower bounds on local averages. Shifting the large source turns these into pointwise estimates. The exterior then follows from the mass budget and the same shift comparison.

## Inputs and provenance

The following two inputs are from the [ARW-Critical collection](https://github.com/nitromannitol/ARW-Critical/tree/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a), **AI-generated text, unverified**, using the [collection's citation guidance](https://nitromannitol.github.io/ai-mathematics.html). The conclusions above depend on these external results. There is no claim of formal verification of this manuscript.

* **(M)** [Input and domain monotonicity, Theorem 1.1](https://github.com/nitromannitol/ARW-Critical/blob/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a/results/02-wired-limit/monotonicity.tex). In finite killed regions all-active terminal laws are stochastically increasing in the counts and in the domain, restricting to common sites. Corollary 1.2 gives the local wired limit $\pi$.
* **(W)** [The density conjecture and subcritical convergence, Theorems 1.1–1.2](https://github.com/nitromannitol/ARW-Critical/blob/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a/results/01-density-conjecture/tuning.tex). The mean of $\pi$ is $\rho$. The empirical density in growing cubes under $\pi$ converges in probability to $\rho$. For the latter statement one may use the finite-cube convergence in Theorem 1.1, the stochastic domination by $\pi$ and equality of the limiting means.

See [the research and audit record](log.md) for prior work and scope.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
