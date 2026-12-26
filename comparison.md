# Moving a source

## 1. Fixation and budget

Fix a subcritical i.i.d. all-active count law $X$ of mean $\mu_X<\rho$. Under stabilization it fixates, and its terminal one-site mean is $\mu_X$. We use [Rolla, Theorems 2.7, 2.13 and 10.1](https://arxiv.org/abs/1906.05037), with the standard abelian stack construction of §2. Adding any fixed finite pile preserves almost sure fixation. Indeed add an independent i.i.d. field taking either zero or the size of that pile, with positive probability of the latter small enough to stay subcritical. Condition on this extra field supplying the pile at the designated site. Monotonicity of activity proves the assertion. This argument also handles finitely many designated piles.

In increasing killed domains, jump counts converge locally to the finite counts of the infinite stabilization. Thus the final occupation fields converge on every fixed window. Write $s(h)$ for the terminal field from all-active counts $h$, specifying the domain when needed. For a finite pile of size $m$ at $i$, we have
$$
     \mathcal L(s(h))\preceq_{\rm st}\mathcal L(s(h+m\delta_i))
                      \preceq_{\rm st}\pi
$$
when $h$ has the background law. This follows from (M) in the [README](README.md) by exhaustion. The expected occupation gains at individual sites are nonnegative and sum to at most $m$. In finite domains the latter bound follows by particle balance since the number of exits cannot decrease under extra active input on the same stacks. For the infinite bound first sum on any finite subset and then exhaust. The same finite-domain budget works for arbitrary random all-active counts independent of the stacks and arbitrary deterministic additions.

## 2. One arrival

In a finite host and for an observable $0\le f\le1$ of the terminal field, put
$$
 D_y=\mathbb E[f(s(h+\delta_y))-f(s(h))].
$$
Set $D=0$ outside and let $P$ denote simple random walk. Write $e_y$ for the probability of no active visit at $y$ with input $h$. Then
$$
                       |D_y-(PD)_y|\le e_y.                       \tag{7}
$$
This is the harmonic comparison in [ARW-Critical, tuning](https://github.com/nitromannitol/ARW-Critical/blob/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a/results/01-density-conjecture/tuning.tex). Hold the extra particle back until the first active visit in the original stabilization. On that visit deliver it immediately and let it jump with company, which has exactly the law of delivering it at a random neighbor instead, with a possible exit. Unused directions and instructions are fresh after the compulsory jump. An extra particle initially assigned to the random neighbor can likewise be held back until this time. If the original process does not visit $y$, bound the discrepancy by one. This argument uses delayed active inputs, allowed by the abelian property.

Here are two consequences.

* **Bounded shifts.** Suppose along some sequence all fixed lattice offsets from $x$ are eventually in the host, with $e_{x+v}\to0$ for every fixed $v$. Then for fixed $v,w$, terminal laws after an extra arrival at $x+v$ or at $x+w$ differ in total variation by $o(1)$, even on the whole finite host. Otherwise choose witnessing events and pass to a pointwise subsequential limit of $D_{x+\cdot}$ by boundedness. Equation (7) gives a bounded nonconstant harmonic function on $\mathbb Z^d$, impossible by Liouville's theorem. For instance one can couple continuous-time simple walks coordinatewise until they meet. The same statement holds on moving any fixed number of additions among a bounded set of offsets. Compare one at a time with the others already included in $h$, since additions can only decrease $e$.
* **Macroscopic shifts.** If $f$ is increasing, $D_y\ge0$ by (M). Suppose $e_y\le C e^{-cL}$ throughout a ball of radius $L$ about $i$ inside the host. For $|i-j|\le L/4$,
$$
             D_j\le (1+C_d |j-i|/L)D_i+C'e^{-c'L}.              \tag{8}
$$
Indeed replace $D$ by the harmonic extension of its exit values into the ball. The error by (7) is at most $C e^{-cL}$ times the expected exit time, uniformly $O(L^2 e^{-cL})$. The nonnegative harmonic extension has adjacent differences in the half ball bounded by $C_d/L$ times its central value, by the interior difference estimate and Harnack inequality of [Lawler and Limic, §6.3](https://www.math.uchicago.edu/~lawler/srwbook.pdf). In dimension one this is the elementary bound for a nonnegative affine function. A coordinate path gives (8).

## 3. Trading a little mass for location

Let $F_i(m)$ be the expectation of any increasing $[0,1]$-valued terminal test after adding $m$ active particles at $i$ to a common all-active background. For each fixed $\eta>0$ there is $\delta>0$ such that
$$
  F_i(M)\ge F_j(m)-C_\eta e^{-c_\eta m^{1/d}},\qquad
  M=\lceil(1+\eta)m\rceil,\quad |i-j|\le\delta m^{1/d}.          \tag{9}
$$
The finite host must contain $B_{2M^{1/d}\omega_d^{-1/d}}$ about both $i$ and $j$. This radius requirement may be reduced as follows. In (2) of [the visit estimates](visits.md) any smaller fixed host radius proportional to $m^{1/d}$ works by using a smaller fixed fraction of the pile and shrinking $b$. Thus (9) holds with any fixed positive multiple of $m^{1/d}$ as the required radius, adjusting $\delta,c_\eta,C_\eta$ accordingly. For the infinite i.i.d. subcritical setting apply the finite result and exhaust.

Choose $p<1$ with $p(1+\eta)>1$. Replace each of the $M$ particles at $i$, one by one, by a particle at $j$ with probability $p$ and by nothing otherwise, independently. Immediately before a replacement, remove the particle being tested from the comparison input. The others consist of the remaining initial particles at $i$ and a binomial number at $j$. Except on an event of probability $Ce^{-cm}$ one site has at least $c_p m$ particles from these sources alone. Indeed either at least a third are still there deterministically or a positive fraction have already had independent trials. Condition on these counts. Estimate (2) applies by monotonicity on a ball of radius $L=c' m^{1/d}$ about $i$, also when the large count is at $j$, by taking $\delta$ small. The comparison input includes the background.

Choose $\delta$ still smaller so that $p(1+C_d|i-j|/L)\le1$. Then (8) gives $pD_j\le D_i+C'e^{-c'L}$. The expected increase of the test during this replacement is at most the last error plus the exceptional probability. Sum over the $M$ steps. The final binomial count is below $m$ with probability exponentially small in $m$, so (M) proves (9), absorbing polynomial factors by decreasing $c_\eta$. All these estimates are uniform in the independent background law and the increasing test.
