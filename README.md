# KPZ scaling for ballistic deposition

[Read the paper](kpz.pdf) · [Problem statement](problem.md) · [LaTeX source](kpz.tex) · [Lean formalization](lean/)

This research draft proposes a proof of KPZ universality for two-sided ballistic deposition on the infinite line. The initial surface is flat. Each column has an independent rate-one Poisson clock. A ring at site $i$ changes only its height, to $\max\lbrace h_{i-1},h_i+1,h_{i+1}\rbrace$.

The proposed one-point law is

```math
\frac{h_0(t)-vt}{t^{1/3}} \Longrightarrow a\,\xi_1,
```

where $v$ is the growth speed, $a>0$ is a fixed constant, and $\xi_1$ has the GOE Tracy–Widom distribution. The final section treats joint convergence of the passage kernel to the directed landscape and the resulting Airy process limits.

The [`lean/`](lean/) folder contains a Lean 4.36 formalization of Theorem 1.1 and of the joint limit in §40. Its [README](lean/README.md) describes the verification and the status of each result.

## Authorship and review

James Stephens directed this work. He reports that 6.3 Astra produced the entire draft. Stephens checked only the statement of the flat one-point law. He did not check any proof or any other statement.

The proof is under review. The results should be treated as provisional.

## Building the paper

The source includes all sections and references. With a standard TeX Live installation and `latexmk`, run

```sh
latexmk -pdf -halt-on-error -outdir=build kpz.tex
```

The resulting file is `build/kpz.pdf`.
