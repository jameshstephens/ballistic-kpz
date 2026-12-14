# KPZ universality for ballistic deposition on the line

## Model

At every $i\in\mathbb Z$ let $N_i$ be an independent Poisson process of rate one on $(0,\infty)$. Start from $h_i(0)=0$ for all $i$. At a ring of $N_i$ at time $t$, set

$$
h_i(t)=\max\{h_{i-1}(t-),\,h_i(t-)+1,\,h_{i+1}(t-)\}
$$

and leave all other heights unchanged. Use the right-continuous process on the infinite line. Only a vertical attachment adds one unit to the height it inherits. Write $H(t)=h_0(t)$. Translation invariance gives the same marginal law at every deterministic site.

## First target — the flat one-point law

Prove that there are deterministic constants $v,a\in(0,\infty)$ such that

$$
\boxed{\displaystyle \frac{h_0(t)-vt}{t^{1/3}}\ \xrightarrow[t\to\infty]{\mathrm{law}}\ a\,\xi_1 .}
$$

Theorem 1.1 in the [draft](kpz.pdf) includes convergence of all fixed moments. The distributional conclusion is equivalent to the following for every real $s$.

$$
\lim_{t\to\infty}
\mathbb P\!\left\{H(t)\le \left\lfloor vt+a t^{1/3}s\right\rfloor\right\}
=F_1(s).
$$

Here $F_1$ is the standard GOE Tracy–Widom distribution function. To fix the normalization, let $G_m$ be real symmetric with independent centered Gaussian entries on and above the diagonal, of variance $1$ off the diagonal and $2$ on the diagonal. Then $F_1$ is the limiting distribution function of
$m^{1/6}(\lambda_{\max}(G_m)-2\sqrt m)$. Any fixed positive factor from the flat KPZ convention is absorbed into $a$. The sign is that of a **maximum**. The speed $v$ must equal the deterministic law-of-large-numbers speed of the model.

### Intermediate target in standard deviation units

Let $\xi_1$ have distribution function $F_1$. Set $s(t)=\operatorname{sd}(H(t))/\operatorname{sd}(\xi_1)$. The first identification to aim for is

$$
\frac{H(t)-vt}{s(t)}\ \Longrightarrow\ \xi_1,
\qquad
\lim_{t\to\infty}\frac{s(ut)}{s(t)}=u^{1/3}
\quad\text{for every }u>0,
$$

with convergence of all fixed moments of the normalized heights. In particular this predicts $\mathbb E H(t)=vt+s(t)\mathbb E\xi_1+o(s(t))$. The scale ratios alone allow $s(t)=t^{1/3}L(t)$ for a slowly varying factor $L$. The fixed coefficient in the first target requires $L(t)\to a\in(0,\infty)$. The [draft](kpz.pdf) proposes a proof of the fixed coefficient using the response of the expected height to a change in the slope of a Brownian initial profile.

## Broader target — convergence to the directed landscape

Extend the same independent rate-one clocks to all real times. For $r<u$ and $i,j\in\mathbb Z$, let $K_{r,u}(i,j)$ be the height at $j$ obtained by starting at time $r$ with height zero at $i$ and $-\infty$ everywhere else. Use the rings in $(r,u]$ and the same clocks for **every** choice of sites and times. This is the forward deposition kernel. It is $-\infty$ for an unreachable pair. For an arbitrary initial profile $f$ for which the evolution is finite, the output is

$$
  h_j(u)=\sup_{i\in\mathbb Z}\{f_i+K_{r,u}(i,j)\}.
$$

Prove that there are deterministic constants $b,c>0$ such that, as $n\to\infty$,

$$
 \mathcal L_n(s,x;t,y)
 =\frac{K_{ns,nt}(b n^{2/3}x,b n^{2/3}y)-vn(t-s)}
             {c n^{1/3}}
 \ \Longrightarrow\ \mathcal D(s,x;t,y)
 \qquad (s<t).
$$

Here $\mathcal D$ is the [standard directed landscape](https://arxiv.org/abs/1812.00309) with time displayed first in each space-time pair. Its unit-time row $\mathcal D(0,0;1,y)$ has law $\mathcal A_2(y)-y^2$. Only linear growth is subtracted from the kernel. The parabolic cost remains part of the limit.

The requested convergence is joint in all four arguments, in distribution for the topology of uniform convergence on compact subsets of $\{(s,x,t,y)\in\mathbb R^4:s<t\}$. For a precise continuous version, sample at integer physical times and sites, set unreachable values to zero before centering and interpolate multilinearly on the rescaled grid. On each such compact set prove that all grid corners are reachable with probability tending to one. Values on cells touching $s=t$ are immaterial.

## Spatial process targets

Use the same $b,c$ as for the kernel and interpolate in space. Prove the following convergences in distribution, locally uniformly in $x$.

- **Flat surface.** For the original initial data,

$$
 \frac{h_{b n^{2/3}x}(n)-vn}{c n^{1/3}}
 \ \Longrightarrow\
 \sup_{z\in\mathbb R}\mathcal D(0,z;1,x)
 \ \stackrel{\mathrm{law}}{=}\ 2^{1/3}\mathcal A_1(2^{-2/3}x).
$$

- **Single point source.** Starting at the origin,

$$
 \frac{K_{0,n}(0,b n^{2/3}x)-vn}{c n^{1/3}}+x^2
 \ \Longrightarrow\ \mathcal A_2(x).
$$

The Airy conventions are those of [Matetski, Quastel and Remenik, equations (4.14)–(4.15)](https://arxiv.org/pdf/1701.00018). At a single location the flat limit has distribution function $F_1(4^{1/3}s)$, so $a=c/4^{1/3}$. Passing from the kernel to the flat process also requires localization of the maximizing starting sites uniformly on compact output windows.

## Scope and status

James Stephens directed this work and reports that 6.3 Astra produced the entire draft. Stephens checked only the statement of the flat one-point law. He did not check any proof or any other statement.

The draft contains a proposed proof of these targets. The planar comparison and the normalization arguments are under active review. The targets should be treated as unverified until that review is complete. The flat one-point law is the first milestone. A proof of the directed landscape limit would additionally identify the coupling across different point sources and times. Keep convergence in model-dependent, scale-varying units separate from convergence with fixed constants $b,c$. A result for one-sided sticking, a fixed strip or a near-axis regime alone leaves the two-sided problem open.

A variance estimate alone does not identify the limit. Centering by $\mathbb EH(t)$ also requires control of the shift relative to $vt$ on the $t^{1/3}$ scale. If second moments of the scaled heights are uniformly integrable, the target entails $\operatorname{Var}H(t)\sim a^2\operatorname{Var}(\mathrm{TW}_1)t^{2/3}$. Uniform integrability is an additional assertion.

See the [paper](kpz.pdf) and its [self-contained LaTeX source](kpz.tex).
