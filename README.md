# Recurrence and occupation times on growing graphs

**Zhouding Liu** · Research preprint · 5 pages

[Read the paper](Growing_Graphs.pdf) · [LaTeX source](Growing_Graphs.tex) · [Dembo, Huang and Sidoravicius, Conjecture 1.2](https://arxiv.org/pdf/1312.4610#page=2)

## A shape-independent criterion

Let $d\ge3$. A simple random walk moves on deterministic increasing connected lattice domains containing the ball of radius $f(t)$ and contained in the ball of radius $Af(t)$, where $f$ is positive, nondecreasing and unbounded. Theorem 1.2 proves the conjectured criterion

$$
\text{almost sure recurrence}\quad\Longleftrightarrow\quad\int_0^\infty f(t)^{-d}\,dt=\infty.
$$

[Dembo, Huang and Sidoravicius](https://arxiv.org/abs/1312.4610) proved transience in the convergent case and proved recurrence under additional restrictions on the shape and the scales of growth. The new argument gives the recurrent direction under their original Assumption 1.1 and matching finite-horizon bounds on the expected number of visits.

## Other results

- Theorem 1.1 proves a zero-one law on every deterministic increasing graph with locally finite connected union. Infinite expected occupation at one point implies almost sure recurrence. In the transient alternative the visit count at each vertex has an exponential tail uniformly in the start. This resolves the distinction in [Huang, Definition 1.4 and Remark 1.5](https://arxiv.org/pdf/1607.00552#page=4).
- Divergence of the reciprocal-volume sum suffices for recurrence without geometric or mixing hypotheses.
- Theorem 5.1 proves convergence of the normalized Green kernel as the starting time goes to infinity. The limit is symmetric and can differ from the static Green kernel by an arbitrarily large factor on the diagonal.
- Theorem 6.1 compares two growth schedules when each graph is included in the other after at most a fixed multiplicative change of clock. Corollary 6.2 treats the discrete and two continuous-time walks.

The proof develops a bilinear form of the current identity of [Li and Park](https://arxiv.org/abs/2609.28848v2). Their Conjectures 7.1 and 7.3 become equivalent. **The unrestricted comparison in Dembo, Huang and Sidoravicius, Conjecture 1.8, remains open in this paper.**

This is an AI-assisted, unrefereed proof. Independent checks of the stopped current identity, the Green kernel limit and the clock comparison are welcome.

Build with `latexmk -pdf Growing_Graphs.tex` using TeX Live.

**Keywords** — growing domains, random walk in changing environments, recurrence, transience, zero-one law, occupation time, Green function, volume growth, conductance, time-inhomogeneous Markov chains.
