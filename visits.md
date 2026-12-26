# Visits in a loaded ball

Use Theorem A's notation, suppressing the subscript $n$. Work in $V=B_R$ with killing. A visit includes an active particle present initially. We will prove for fixed $\epsilon>0$
$$
   \sup_{x\in B_{(1-\epsilon)R}}\mathbb P(x\text{ is unvisited})=o(1).
                                                                    \tag{1}
$$
In addition, with no background and $m$ particles at the center, there is a constant $b>0$ depending only on dimension such that on killing anywhere outside a host ball of radius $2b m^{1/d}$,
$$
  \sup_{|x|\le b m^{1/d}}\mathbb P(x\text{ is unvisited})
                       \le C\exp(-c m^{1/d}).                      \tag{2}
$$
In (2) one may take any finite killed domain containing that host ball. By the monotone activity comparison both bounds also hold with added active inputs or in larger domains.

## 1. Walk estimates

Let $G(x,y)$ be the expected visits to $y$ before exit from $V$ of simple walk started at $x$, counting time zero. By symmetry and the stopped squared-norm martingale
$$
     \sum_y G(y,x)=\mathbb E_x\tau=R^2-|x|^2+O(R+1).
$$
For $0<s=|x|/R\le1$ bounded away from zero,
$$
 \omega_d R^{d-2} G(0,x)=F_d(s)+o(1),\qquad
 F_d(s)=
 \begin{cases}
  2(s^{2-d}-1)/(d-2),&d\ne2,\\
  2\log(1/s),&d=2 .
 \end{cases}                                                       \tag{3}
$$
In dimension one the killed Green function here is $\lceil R\rceil-|x|$. In higher dimensions use the full-space Green asymptotic or planar potential kernel, [Lawler and Limic, Theorems 4.3.1 and 4.4.4](https://www.math.uchicago.edu/~lawler/srwbook.pdf). For $d\ge3$ subtract the expected full-space Green function to zero from the exit location from its value at $x$, with leading coefficient $2/((d-2)\omega_d)$. For $d=2$ take the expected potential kernel at exit minus that at $x$, with log coefficient $2/\pi$. Exit distances are between $R$ and $R+1$. The same bounds give $\max_x G(x,x)\le CR$ in all dimensions.

Now $F_d(s)>1-s^2$ for $0<s<1$, by differentiation and equality at one. Thus uniformly in $B_{(1-\epsilon)R}$
$$
      \omega_d R^d G(0,x)-\mathbb E_x\tau\ge c_\epsilon R^2.         \tag{4}
$$
At very small radii use the minimum principle for the superharmonic function $G(\cdot,0)$ on a small concentric ball. Take its relative radius $s_0$ with $F_d(s_0)>1$ and bound $\mathbb E_x\tau$ by $R^2+O(R)$ there.

## 2. Bounded fields smoothed by the Green function

Suppose a uniformly bounded field $f$ on the lattice has averages tending to zero in probability on cubes of any fixed positive side length in units of $R$, with fixed rescaled location. The field may depend on $n$. Then
$$
             \sup_{x\in V}|(Gf)(x)|=o_{\mathbb P}(R^2).            \tag{5}
$$
To see this, write $P$ for the unrestricted walk operator and $L=(I+P)/2$ for the lazy one. For fixed $\delta>0$ take $l=\lfloor\delta R^2\rfloor$. The local central limit theorem for the lazy walk gives $\sup_{x\in V}|L^l f(x)|=o_{\mathbb P}(1)$. Indeed truncate displacements at a large multiple of $R$ by the second moment bound. Inside that cutoff approximate the translated scaled Gaussian kernels by constants on a fixed fine grid of cubes, uniformly for the centers in $V$. One can truncate using a fixed large cube around zero for all the centers. The resulting finite sum tends to zero by the assumed averages.

Finally $f-L^l f=(I-P)u$ on the entire lattice for $u=\tfrac12\sum_{j<l}L^j f$. Its killed Green potential is $u(x)-\mathbb E_x u(S_\tau)$, where $S$ denotes simple walk here. Its absolute value is at most $l\|f\|_\infty$. Letting $\delta$ decrease proves (5).

## 3. Continuing the walks

First cap each background count at a fixed large $K$, writing $h$ for these capped counts and $\mu'_n=\mathbb E(X_n\wedge K)$. It suffices to prove (1) with these counts. From each initial particle, including the $m$ at zero, sample a simple walk up to exit. Use its successive steps whenever that particle jumps during stabilization. Complete the unused part of each surviving walk after stabilization. The full walks are independent. Conditional on the stabilization record, the continuations from the final sleepers are independent walks from their terminal positions. Call these the ghost walks. These statements follow by revealing directions only as used, choosing the departing particle without looking at the next direction. For the history of this method in internal aggregation and activated random walk see [Rolla, §12.1](https://arxiv.org/pdf/1906.05037#page=62).

For a site $x$, write $U_x$ for the sum of visits by the full walks and $V_x$ for the sum by the ghosts, counting the ghosts' starting positions. Conditional respectively on the inputs and on the stabilization record, the corresponding means are
$$
       A_x=mG(0,x)+(Gh)(x),\qquad B_x=(Gs)(x)
$$
where $s$ is the terminal occupation field. If $U_x>V_x$, there was a departure at $x$ and so a visit.

For either conditional sum $Y$ with mean $a$, each walk contributes zero if it misses $x$, and otherwise a geometric number on $\{1,2,\ldots\}$ of mean $g=G(x,x)$. For $|z|\le c/g$ the centered exponential moment of the sum is bounded by $\exp(C z^2 g a)$. Indeed the geometric variable $J$ has $\mathbb E[J^2 e^{cJ/g}]\le Cg^2$ for small $c$, by summing its series. For each walk multiply this bound by its hitting probability and use the Taylor remainder and $1+u\le e^u$. Consequently
$$
   \mathbb P(|Y-a|\ge l)\le 2\exp[-c l^2/(g(a+l))].              \tag{6}
$$
For any fixed small $\eta>0$, with error at most $C_\eta\exp(-c_\eta R)$ we therefore have simultaneously for all $x$
$$
 U_x\ge A_x-\eta(A_x+R^2),\qquad V_x\le B_x+\eta R^2 .
$$
Here $g\le CR$, $B_x\le\mathbb E_x\tau\le CR^2$. The full-walk and ghost estimates are applied separately and combined by a union bound.

By (5) for $h-\mu'_n$, the background term differs from $\mu'_n\mathbb E_x\tau$ by $o_{\mathbb P}(R^2)$ uniformly, since the capped counts are bounded and independent. By (M), $s$ is stochastically dominated by $\pi|_V$. Applying (5) under $\pi$ to the occupation field minus $\rho$, using (W) and translation invariance, gives
$$
                     B_x\le\rho\mathbb E_x\tau+o_{\mathbb P}(R^2)
$$
simultaneously. This uses increasing events of the terminal field only.

Since $m=(\rho-\mu)\omega_d R^d$, (4) shows $A_x-B_x\ge c R^2$ throughout the smaller ball with probability tending to one, choosing $K$ so that $\mu'_n\ge\mu-c_\epsilon(\rho-\mu)/4$ eventually. Taking $\eta$ small in the walk estimates now gives $U_x>V_x$ there, since $B_x=O(R^2)$. This proves (1).

For (2) take $R=(m/\omega_d)^{1/d}$ in this argument, use no background, and bound $B_x$ deterministically by $\mathbb E_x\tau$. On $|x|\le R/2$ equation (4) gives the margin with no exceptional event. Thus (6) alone suffices. Take $b=\omega_d^{-1/d}/2$.
