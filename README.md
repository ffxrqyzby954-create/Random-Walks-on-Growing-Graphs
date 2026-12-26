# Recurrence and occupation times on growing graphs

**Zhouding Liu** · Research preprint · 8 pages · Version 2

[Read the revised paper](Growing_Graphs_v2.pdf) · [LaTeX source](Growing_Graphs_v2.tex) · [Dembo, Huang and Sidoravicius, Conjectures 1.2 and 1.8](https://arxiv.org/pdf/1312.4610#page=2)

## A shape-independent criterion

Let $d\ge3$. A simple random walk moves on increasing connected lattice domains containing the ball of radius $f(t)$ and contained in the ball of radius $Af(t)$, where $f$ is positive, nondecreasing and unbounded. Theorem 1.2 proves the criterion in Conjecture 1.2

$$
\text{almost sure recurrence}\quad\Longleftrightarrow\quad\int_0^\infty f(t)^{-d}\,dt=\infty .
$$

[Dembo, Huang and Sidoravicius](https://arxiv.org/abs/1312.4610) proved transience in the convergent case and recurrence under additional restrictions on the shape and the scales of growth. The new argument gives the recurrent direction under their original Assumption 1.1 and matching finite-horizon bounds on the expected number of visits.

## New in version 2

In a bounded-degree growing graph, let $v_t$ be the number of vertices within distance $\sqrt t$ from the starting point **in the graph at time $t$**.

- Theorem 1.3 gives a lower bound of order $1+\sum_{1\le t<T}1/v_t$ on expected visits through time $T-1$, with no geometric assumption.
- If nested sets of comparable size inside these balls have edge expansion at least $c/\sqrt t$, the matching upper bound holds for **every bounded-degree growing supergraph**. This proves the implication in Conjecture 1.8 under a condition on the smaller graph alone.
- Corollary 1.4 treats growing boxes with arbitrary side lengths. Section 7 uses a truncated entropy and a flow construction by linear programming duality. See also [the continuous result for growing convex domains](https://github.com/ffxrqyzby954-create/Brownian-Motion-in-Growing-Domains).

**The unrestricted comparison in Conjecture 1.8 remains open here.**

## Other results

- Theorem 1.1 proves a zero-one law on every deterministic increasing graph with locally finite connected union. Infinite expected occupation at one point implies almost sure recurrence. In the transient alternative the number of visits to each vertex has an exponential tail uniformly in the start. This resolves the distinction in [Huang, Definition 1.4 and Remark 1.5](https://arxiv.org/pdf/1607.00552#page=4).
- Theorem 5.1 proves convergence of the normalized Green kernel as the starting time goes to infinity. The limit is symmetric and can differ from the static Green kernel by an arbitrarily large factor on the diagonal.
- Theorem 6.1 compares two growth schedules when each graph is included in the other after a bounded multiplicative change of clock. Corollary 6.2 treats the discrete and two continuous-time walks.

The proof develops a bilinear form of the current identity of [Li and Park](https://arxiv.org/abs/2609.28848v2). Their Conjectures 7.1 and 7.3 become equivalent.

[First version, 5 pages](Growing_Graphs.pdf) · [First version source](Growing_Graphs.tex)

This is an AI-assisted, unrefereed proof. Independent checks of the stopped current identity, the Green kernel limit and the entropy and flow bounds are welcome.

Build with `latexmk -pdf Growing_Graphs_v2.tex` using TeX Live.

**Keywords** — growing domains, random walk in changing environments, recurrence, transience, zero-one law, occupation time, Green function, Cheeger inequality, entropy, volume growth, conductance, time-inhomogeneous Markov chains.
