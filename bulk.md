# From visits to local laws

We prove [Theorem A](README.md) using [the visit estimates](visits.md) and [the comparison lemmas](comparison.md). Write $m=m_n$ and $R=R_n$. In addition to the stated interior conclusion we prove that the same interior estimate holds after **killing on leaving $B_R$**, or any larger finite domain. In particular it holds for killing on leaving $B_{(1+\eta)R}$ for every fixed $\eta>0$.

## 1. Interior averages

Take any $x=x_n$ with $|x|\le(1-\epsilon)R$. First use the finite host $B_R$. Write $s$ for its output and $C_r=[-r,r]^d\cap\mathbb Z^d$. For fixed positive integers $r,T$ let $k=|C_r|$. Then
$$
 \frac1{|C_T|}\sum_{z\in C_T}\mathbb E s(x+z)
       \ \ge\ \pi_{C_r}(\eta_0=1)-\frac{k}{|C_T|}-o(1).          \tag{10}
$$
In this formula $\pi_{C_r}$ denotes the wired law and $\eta_0$ its central occupation.

Indeed add $k$ test particles at $x$. For each $z\in C_T$ their locations can be changed to one at each point of $x+z+C_r$ with error $o(1)$ in total variation, by (1) and the bounded-shift lemma following (7). With these locations the terminal law restricted to the small cube dominates its wired law by (M). Consequently the single experiment with all $k$ extra particles at $x$ has expected occupation at least $\pi_{C_r}(\eta_0=1)-o(1)$ at **every** $x+z$ in the sum. The total occupation gain over the original experiment is at most $k$ by §1 of the comparison proof, proving (10).

## 2. Interior points

Choose $\eta>0$ small and $m'=\lfloor m/(1+\eta)\rfloor$ with corresponding radius $R'=(m'/[\omega_d(\rho-\mu)])^{1/d}$. Choose $\eta$ so that eventually $(1-\epsilon)R\le(1-\epsilon/2)R'$. Use the background distribution $X_n$ unchanged. For each fixed $z\in C_T$, in the common host $B_R$ compare the source of size $m$ at zero with a source of size $m'$ at $-z$. By (9), monotonicity and $\lceil(1+\eta)m'\rceil\le m$, the expected occupation at $x$ in the first experiment is at least that in the second up to $o(1)$. For the second experiment restrict the host further to $-z+B_{R'}$, lowering occupancy in stochastic order by (M). The smaller ball is contained in the larger one since $R-R'\to\infty$ and $T$ is fixed. Translating, its expected occupation at $x$ is exactly that at $x+z$ for source $m'$ at zero in $B_{R'}$, since the background is i.i.d.

Average over $z$ and apply (10) at the smaller mass. For fixed $r$, let first $n$ and then $T$ tend to infinity. Finally let $r$ tend to infinity and use (W). This gives
$$
              \liminf_n\mathbb E s(x)\ge\rho .
$$
Every finite-domain output is dominated by the restriction of $\pi$, so this proves convergence to $\rho$. The argument holds for every sequence of interior sites. It is therefore uniform, also in larger domains and on the full lattice by (M).

Couple the restriction to any window in this order below $\pi$. The probability of any disagreement is bounded by the sum of the one-site mean deficits there. This gives the interior total variation estimate, including the killed variant.

## 3. Exterior points

For the infinite system put $g_n(x)=\mathbb E S_n(x)-\mu_n$. By the budget and (M),
$$
                 0\le g_n(x)\le\rho-\mu_n,\qquad
                 \sum_x g_n(x)\le m .
$$
On $B_{(1-\epsilon)R}$ the gain is uniformly $\rho-\mu+o(1)$. This uses up $(1-\epsilon)^d m+o(m)$ of the budget. Letting $\epsilon\downarrow0$ yields the $\ell^1$ conclusion of Theorem A.

Now take $|x|\ge(1+\epsilon)R$ and $M=\lceil(1+\eta)m\rceil$ with $\eta>0$ small enough that the corresponding radius $R''$ is below $(1+\epsilon/3)R$ for large $n$. Denote the gain field with this larger mass and the same background by $g'_n$. By (9) in the infinite system and translation invariance,
$$
        g_n(x)\le g'_n(x+z)+o(1)
                  \qquad(|z|\le\delta m^{1/d}) .
$$
Indeed compare the source of size $m$ at $z$ with the larger source at zero, testing at $x+z$. Shrink $\delta>0$ so these $x+z$ all lie outside $B_{R''}$. The error is uniform and there are at least $c m$ translates. The just proved $\ell^1$ estimate for the larger mass gives total gain $o(m)$ on this exterior. Averaging proves $g_n(x)=o(1)$ uniformly there. In the stochastic coupling above the background alone, the probability of any disagreement on a window of bounded cardinality is again bounded by the sum of these gains. This proves the second claim.
