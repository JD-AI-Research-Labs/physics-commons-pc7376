# PC-7376 research and verification record

## Scope

The [founding catalogue](https://openrsi.foundation/openrsi-physics/commons/p/PC-007376/) asks for convergence on every fixed window and lists expert verification. Its suggested first case is a neighboring pair in dimension one. We checked the task and [Levine and Silvestri](https://arxiv.org/abs/2306.01698), the one-site result of [Hoffman, Richey and Son](https://arxiv.org/abs/2601.07816), and [Kuang's submission 9044](https://github.com/OpenRSI-Foundation/physics-commons/issues/9044) on the support and entropy of line limits. The related [submission 6088](https://github.com/OpenRSI-Foundation/physics-commons/issues/6088) concerns the three laws in [PC-7380](https://openrsi.foundation/openrsi-physics/commons/p/PC-007380/).

The stochastic comparisons and the identification of the wired density are prior results of the [ARW-Critical collection](https://github.com/nitromannitol/ARW-Critical/tree/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a). Its [point-source shape manuscript](https://github.com/nitromannitol/ARW-Critical/blob/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a/results/06-point-source-shape/source.tex) treats macroscopic shape in dimensions at least two. The fixed-window implication of stochastic comparison is short. The main additional objective here was a pointwise description at macroscopic distances even in an independent subcritical active background. It also allows sequences of capped background laws.

## Development

1. Keeping an active particle on each filled site until a fixed region is covered gives the immediate lower comparison with the wired law. For moving observation points, this simple construction need not reach the full radius suggested by the critical density.
2. We considered conditional activity in deep neighborhoods. The single-arrival identity from the tuning manuscript gives approximate harmonicity. For a fixed number of additions, a Liouville argument makes the exact placement negligible. For a macroscopic number a multiplicative estimate is needed. Nonnegative responses and the interior Harnack estimate allow a small loss per unit mass through random thinning. This exchanges source locations at a controllable scale.
3. To verify the needed activity, we used independent ghost walks. The bounded occupation field is smoothed by a killed Green operator. Truncating the background below permits a proof with finite mean alone. A finite mass budget turns the interior estimates into a global profile, and the same source comparison gives the uniform exterior statement.
4. For further use we included the version killed already at the predicted radius. To compare shifts with different masses the proof uses translated smaller balls inside this host.

## Reproduction and audit

No simulation or computational milestone is used. Check [the walk estimates](visits.md), [the source comparison](comparison.md) and [the bulk argument](bulk.md) against (M) and (W) in the [README](README.md). Those external statements were checked at their pinned revision. The present verification addresses the deductions from those inputs.

Independent review found a sign mismatch in the explanatory translation following the exterior inequality. We corrected the test point to $x+z$ for the competing pile at $z$. The subsequent complete review checked the source statements, fixed-window comparison, subcritical fixation after a finite addition, mass budget, constants of the Green functions, the ghost estimates and the uniform smoothing in (5), the delayed arrival and thinning arguments, the interior and exterior translations, the order of the limits and both total variation conclusions. No further error was found.
