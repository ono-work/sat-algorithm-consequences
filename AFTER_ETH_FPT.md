# After ETH: systematic parameterized-algorithm consequences

[日本語](AFTER_ETH_FPT.ja.md) · [Home](README.md) · [FPT](FPT.md) · [Complexity theory](COMPLEXITY.md)

Updated 2026-12-12. **Status: draft.** This page primarily records the claims of Kundu–Panolan–Saurabh–Xue–Zehavi,
[*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668)
(arXiv:2612.03668v1, submitted 2 December 2026). It is a source-oriented summary of conditional preprint results, not an independent verification of the proofs.

## 1. Role of this paper

This catalog has been collecting FPT and exact-exponential consequences that follow when faster fixed-width SAT algorithms are assumed. This preprint is now a **systematic reference for the parameterized-algorithm side** of that program.

Beyond direct reverse reductions to SAT, the paper develops and combines:

- solution-preserving sparsification;
- bucket/address encodings that describe selected elements with few Boolean variables;
- boundary-only encodings for coloring over a structural modulator;
- Small-Weight Cut&Count for connectivity;
- sparse subgraph families for directed connectivity.

Several direct consequences independently assembled in this catalog therefore now have a primary preprint source. Conversely, problems such as Cluster Editing and general \(d\)-Hitting Set show why a linear kernel or one-variable-per-element encoding is not the whole story.

## 2. SAT premises used in the paper

Let \(N\) be the number of variables, \(M\) the number of distinct clauses, and \(d\) a fixed clause width. Polynomial input-length factors are suppressed.

| Premise | Exponential factor used in the paper |
| --- | --- |
| Subexponential 3-SAT | \(2^{o(N)}\) |
| Quantitative \(d\)-SAT | \(2^{O_d(N\log\log N/\sqrt{\log N})}\) |
| Clause-Based \(d\)-SAT | \(2^{O_d(M/\sqrt{\log M})}\) |
| Counting \(d\)-SAT | \(2^{O_d(N(\log\log N)^2/\sqrt{\log N})}\) |

The qualitative premise asks for an effective subexponential algorithm for fixed-width 3-SAT. For any fixed width, the variable part of the Quantitative \(d\)-SAT profile has the same rate as \`sat26-general\`. The full source assumption additionally bounds its dependence on growing width, which is used by the general EDS theorem. Counting \(d\)-SAT is used for connectivity applications that require exact counting.

## 3. Representative parameterized consequences

The table below records representative parameterized consequences from the recent *After ETH* line of work; each running time also has a polynomial factor in the original input length.

| Problem and parameter | Premise | Stated running time | Randomization |
| --- | --- | --- | --- |
| Vertex Cover; solution budget \(k\) | Quantitative \(d\)-SAT | \(2^{O(k\log\log k/\sqrt{\log k})}|I|^{O(1)}\) | deterministic |
| fixed-\(d\) \(d\)-Hitting Set; solution budget \(k\) | Quantitative \(d\)-SAT | \(2^{O_d(k(\log\log k)^2/\sqrt{\log k})}|I|^{O(1)}\) | deterministic; a simpler randomized version also exists |
| Cluster Editing; edit budget \(k\) | Quantitative \(d\)-SAT | \(\displaystyle 2^{O(k(\log\log(k+4))^{1/9}/(\log(k+2))^{1/18})}|I|^{O(1)}\) | deterministic |
| fixed-\(q\) \(q\)-Coloring / List \(q\)-Coloring; vertex-cover number \(k\) | Quantitative \(d\)-SAT | \(2^{O_q(k\log\log k/\sqrt{\log k})}n^{O_q(1)}\) | deterministic |
| same problems; distance \(k\) to treedepth \(\le h\), fixed \(q,h\) | Quantitative \(d\)-SAT | \(2^{O_{q,h}(k\log\log k/\sqrt{\log k})}n^{O_{q,h}(1)}\) | deterministic |
| Max Leaf Spanning Tree; target \(k\) leaves | Counting \(d\)-SAT | \(2^{O(k(\log\log k)^3/\sqrt{\log k})}|I|^{O(1)}\) | one-sided randomized |
| Feedback Vertex Set; deletion budget \(k\) | Counting \(d\)-SAT | \(2^{O(k(\log\log k)^{3/19}/(\log k)^{1/38})}|I|^{O(1)}\) | one-sided randomized; the full treatment is partly deferred to a companion paper |
| Edge Dominating Set / Minimum Maximal Matching; edge budget \(k\) | Quantitative \(d\)-SAT | \(2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}\) | deterministic |
| $d$-Set Packing; target $k$ | Quantitative $d$-SAT | $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ | deterministic |
| $d$-Set Cover; budget $k$ | Quantitative $d$-SAT | $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ | deterministic |
| Max $k$-Coverage; budget $k$ | Quantitative $d$-SAT | $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ | deterministic |

The paper also treats Split Vertex Deletion, \(\mathcal H\)-Vertex Deletion, MaxSAT Above Half, Directed Steiner Tree, Strongly Connected Steiner Subgraph, Maximum Leaf Out-Branching, and further applications. See Table 1 and Appendix D of the preprint.

### Vertex Cover

Theorem 1.1 and Section 5 apply Nemhauser–Trotter to obtain at most \(2k\) vertices, then use one selection variable per remaining vertex plus a cardinality constraint. The kernel may have \(O(k^2)\) edges, but an edge contributes only the existing-variable clause \(x_u\lor x_v\); the Boolean-variable count remains \(O(k)\). This is the same basic route as the catalog's [Vertex Cover entry](docs/en/vertex-cover-solution-size.md).

### \(d\)-Hitting Set

For general fixed \(d\ge2\), known element kernels do not simply give the \(O(k)\)-element universe needed for the direct argument. The paper goes beyond one variable per element by combining solution-preserving sparsification with compact bucket/address encodings. Thus the catalog should no longer treat general \(d\)-Hitting Set as lacking a subexponential parameterized algorithm; the remaining candidate note records only the failure of the direct route.

### $d$-Set Packing / $d$-Set Cover / Max $k$-Coverage

Kundu–Panolan–Saurabh–Zehavi, [*After ETH: Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660), systematically handle fixed-rank packing and covering. For fixed $d$ and fixed $\rho>0$, canonical sparsification enumerates, in $2^{\rho k}|I|^{O_d(1)}$ time, subfamilies of size $O_{d,\rho}(k)$ so that whenever a $k$-packing exists, one output contains the canonical packing in full.

Combined with the short-address SAT encoding, the Quantitative $d$-SAT Assumption gives deterministic

$
2^{O_d\!\left(k(\log\log k)^4/\sqrt{\log k}\right)}|I|^{O_d(1)}
$

algorithms for $d$-Set Packing, $d$-Set Cover, and Max $k$-Coverage. The same form of bound also holds with the **universe size $n$** in place of $k$. Minimum $d$-Set Cover can be optimized in the same form with the optimum cover size $k^*$. For weighted packing and coverage, fixed-range integer weights are exact, while nonnegative binary-rational weights admit a fixed-$\varepsilon$ $(1-\varepsilon)$ approximation.

The fixed-rank condition is crucial. This is consistent with the [Koana–Kumabe W[1] boundary](COMPLEXITY.md#w1-exact-subexp): fixed $d$ admits subexponential universe-size algorithms from the current SAT speedups, while effective $2^{o(n)}\mathrm{poly}$ for unrestricted Set Cover by universe size is equivalent to $\mathrm{FPT}=\mathrm{W[1]}$. The paper itself leaves growing rank, e.g. maximum set size about $\log k$, as an open direction for Set Packing.

### Cluster Editing

A linear-vertex kernel can still leave quadratically many candidate pairs to edit. Theorem 1.2 / Section 7 instead uses the fact that every edit in a minimum solution is the unique edited pair in some induced \(P_3\) of the original graph, making the edit set amenable to the solution-preserving sparsification developed for 3-Hitting Set. This is a representative result that is not obtained by the naive "linear kernel + SAT" template.

### Edge Dominating Set and bipartite all-\([0,1]\) Vertex Cover regret

The second *After ETH* paper by Kundu–Panolan–Saurabh–Zehavi, [*After ETH: Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660), gives in Theorem 5.4 a deterministic algorithm for Edge Dominating Set (equivalently Minimum Maximal Matching) on general graphs under the Quantitative \(d\)-SAT Assumption. With edge budget \(k\), its running time is

\[
2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}.
\]

The method combines packing sparsification with a replacement argument that preserves prescribed matching endpoints. Accordingly, the [general-graph EDS candidate note](CANDIDATES.md#edge-dominating-set-on-general-graphs--direct-kernelencoding-route) now records only the failure of the previously checked quadratic-kernel/direct-SAT route, not the absence of a subexponential parameterized algorithm.

This also transfers directly to the previously established min-max regret formulation of **Vertex Cover on bipartite graphs when every vertex-cost interval is \([0,1]\)**. For a vertex cover \(C\) of a bipartite graph \(G\), the worst-case regret is

\[
R(C)=\alpha(G[C])=|C|-\nu(G[C]),
\]

where \(\nu\) denotes maximum matching size; the last equality uses bipartiteness and Kőnig's theorem.

If \(M\) is a maximal matching, its endpoint set \(C=V(M)\) is a vertex cover, and \(M\) is a perfect matching of \(G[C]\), so \(R(C)=|M|\). Conversely, for any vertex cover \(C\), take a maximum matching \(M\) of \(G[C]\) and extend it to a maximal matching of \(G\). Since \(V\setminus C\) is independent, each added edge consumes an unmatched vertex of \(C\), so at most \(|C|-2\nu(G[C])\) edges are added. The final maximal matching therefore has size at most

\[
\nu(G[C])+\bigl(|C|-2\nu(G[C])\bigr)
=|C|-\nu(G[C])
=R(C).
\]

Hence

\[
\boxed{\min_C R(C)
=\text{minimum maximal matching size}
=\text{minimum edge dominating set size}.}
\]

Thus the decision problems **regret \(\le k\)** and **Edge Dominating Set \(\le k\)** have exactly the same parameter \(k\), and Theorem 5.4 yields a deterministic

\[
2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}
\]

algorithm for bipartite all-\([0,1]\) interval-regret Vertex Cover. This regret consequence is a **catalog deduction**, not a statement of Theorem 5.4 itself.

### Hamiltonicity: subexponential time by number of vertices

Hamiltonian Cycle is no longer merely an unresolved connectivity-encoding candidate. Koana–Kumabe–Nederlof, [*Subexponential-Time Algorithms for k-Set Cover and Hamiltonicity via Containers*](https://arxiv.org/abs/2612.05927), prove in Theorem 1.2 that directed Hamiltonian Cycle on $n$ vertices can be decided **deterministically** in

$
2^{O\!\left(n(\log\log n)^2/\sqrt{\log n}\right)}
$

time and polynomial space. Their container-based sparsification enumerates subexponentially many sparse spanning subgraphs, and each is reduced to a Boolean CSP with total incidence $O(N)$ and solved by their Theorem 2.2. Standard reductions extend the same asymptotic bound to undirected cycles and to Hamiltonian paths. The result is now a positive entry in the exact track of this catalog.

Ajaykrishnan–Lokshtanov–Saurabh–Xue, [*After ETH: Directed Hamiltonicity in Subexponential Time*](https://arxiv.org/abs/2612.06420), give an independent route. For every fixed $\delta\in(0,1/2)$ they obtain a one-sided randomized

$
2^{O_\delta(n/\log^{1/2-\delta}n)}
$

algorithm for directed and undirected Hamiltonian Cycle and Path. This route uses the fixed-width **exact-counting** algorithms directly. Theorem 1.2 deterministically enumerates $2^{O(n/\log n)}$ low-outdegree spanning subgraphs and guarantees that one preserves a **minimum-cost Hamiltonian cycle** when one exists. Theorems 1.3–1.4 then build bounded-width CNFs with $O(n\log^\varepsilon n)$ variables and detect Hamiltonicity by whether $\#\mathrm{SAT}(\varphi)$ is nonzero modulo a small prime.

The minimum-cost preservation is structurally interesting for weighted problems, but the subsequent step is an existence test; this does not by itself establish an exact algorithm for general binary-weight TSP.

### Connectivity

Theorem 1.3 / Section 9 uses Small-Weight Cut&Count so that disconnected selections or selections leaving undominated vertices cancel modulo parity. It gives a vertex-count subexponential algorithm for Connected Dominating Set and, together with an existing \(O(k)\)-vertex kernel, a subexponential dependence on the leaf target \(k\) for Max Leaf Spanning Tree.

Theorem 1.6 states a one-sided randomized \(2^{o(k)}|I|^{O(1)}\) algorithm for Feedback Vertex Set, while part of the full treatment is deferred to a companion paper.

## 4. Transfer limits and the exact \(\mathrm{FPT}=\mathrm{W[1]}\) boundary

The first Kundu et al. *After ETH* paper shows that faster fixed-width SAT makes many natural FPT problems subexponential in their parameters, while for Connected Vertex Cover and Min-Weight 3-SAT an effective \(2^{o(k)}\) dependence would imply \(\mathrm{FPT}=\mathrm{W[1]}\).

Koana and Kumabe, [*On Problems Exactly as Hard as FPT = W[1]*](https://arxiv.org/abs/2612.10657), subsequently prove the converse for Connected Vertex Cover and add three more problems. Their Theorem 1.1 states that the following are equivalent:

- \(\mathrm{FPT}=\mathrm{W[1]}\);
- Set Cover is solvable in \(2^{o(n)}(n+m)^{O(1)}\) time parameterized by universe size \(n\);
- Unweighted Steiner Tree is solvable in \(2^{o(k)}(n+m)^{O(1)}\) time parameterized by the number of terminals \(k\);
- Connected Vertex Cover is solvable in \(2^{o(k)}(n+m)^{O(1)}\) time parameterized by solution size \(k\);
- Directed \(k\)-Path is solvable in \(2^{o(k)}(n+m)^{O(1)}\) time.

Thus an effective subexponential parameterized algorithm for any one of these four natural problems would yield such algorithms for all four and collapse W[1] to FPT; conversely, \(\mathrm{FPT}=\mathrm{W[1]}\) supplies all four algorithms.

The algorithmic core is Theorem 1.2: under \(\mathrm{FPT}=\mathrm{W[1]}\), degree-\(k\) multilinear-monomial detection in a monotone arithmetic circuit \(C\) runs in

\[
2^{o(k)}\|C\|^{O(1)}.
\]

The proof combines color coding, parse-tree splitting, and a compressed Multicolored Clique instance. Section 3 proves the converse direction by reductions from Clique whose target parameter satisfies \(p\le h(r)\log n\).

Section 4 also applies miniaturization. For each of the four problems,

\[
\operatorname{mini}(\Pi)\in\mathrm{FPT}
\iff
\mathrm{FPT}=\mathrm{W[1]}.
\]

This makes the gap between the \(\mathrm{FPT}=\mathrm{M[1]}\) consequence of the current fixed-width SAT speedups and the stronger \(\mathrm{FPT}=\mathrm{W[1]}\) collapse concrete in terms of natural subexponential parameterized algorithms. See [Complexity, Section 4.1](COMPLEXITY.md) for the detailed connection.

For Min-Weight 3-SAT we retain the one-way Kundu et al. barrier: an effective \(2^{o(k)}\) algorithm would imply \(\mathrm{FPT}=\mathrm{W[1]}\). It is not one of the four equivalences in Koana–Kumabe Theorem 1.1.

Unrestricted CNF-SAT remains different as well. Effective \(2^{o(n)}(n+m)^{O(1)}\) time is known to imply \(\mathrm{FPT}=\mathrm{W[1]}\), but Koana–Kumabe explicitly state that the converse is open.

**Textual note.** In arXiv:2612.10657v1, the restatement of Theorem 1.2 in Section 2.1 displays \(2^{O(k)}\), while the abstract, the theorem in the introduction, the immediately following explanation, and the role of the theorem in Theorem 1.1 use \(2^{o(k)}\). This catalog follows the main theorem and intended use and records \(2^{o(k)}\).


## 5. Effect on this catalog

This source changes the catalog as follows.

1. The [Vertex Cover entry](docs/en/vertex-cover-solution-size.md) now cites this preprint as a direct systematic source for the same transfer.
2. The general \(d\)-Hitting Set, Cluster Editing, and Tournament Feedback Vertex Set candidate notes are retained only as records of why the **naive direct encoding / kernel-substitution route** fails. The preprint provides different successful subexponential parameterized algorithms.
3. This page serves as the baseline reference for systematic "after ETH" parameterized-algorithm work.
4. The [main FPT table](FPT.md) gives the bounds supported by fixed-width A/B and identifies the premise in each row. For general EDS, Theorem 5.4 uses growing clause width and a width-uniform SAT premise. The A/B version re-encodes the candidate edge families of §5.1 at width three and obtains exponent $O(k(\log\log k)^{2/3}/(\log k)^{1/6})$ under B. The bound also transfers to bipartite all-$[0,1]$ Vertex Cover regret. For Max Leaf Spanning Tree, A supplies exact counting and reduces the source's $(\log\log k)^3$ factor to $(\log\log k)^2$.

## 6. Source

- Madhumita Kundu, Fahad Panolan, Saket Saurabh, Jie Xue, and Meirav Zehavi, [*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668), arXiv:2612.03668v1 [cs.DS], submitted 2 December 2026.
  - Theorem 1.1 / Sections 5–6: Vertex Cover and \(d\)-Hitting Set.
  - Theorem 1.2 / Section 7: Cluster Editing.
  - Theorem 1.3 / Section 9: Connected Dominating Set and Max Leaf Spanning Tree.
  - Theorem 1.6: Feedback Vertex Set.
  - Theorem 1.7 / Section 8: \(q\)-Coloring and List \(q\)-Coloring.
  - Table 1 and Appendix D: further applications.
  - Theorems 12.1 and 12.4: Connected Vertex Cover and Min-Weight 3-SAT barriers.

- Madhumita Kundu, Fahad Panolan, Saket Saurabh, and Meirav Zehavi, [*After ETH: Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660), arXiv:2612.10660v1 [cs.DS], submitted 7 December 2026.
  - Theorem 5.4 / Section 5.2: Edge Dominating Set / Minimum Maximal Matching under the Quantitative \(d\)-SAT Assumption.

- Tomohiro Koana and Soh Kumabe, [*On Problems Exactly as Hard as FPT = W[1]*](https://arxiv.org/abs/2612.10657), arXiv:2612.10657v1 [cs.CC], submitted 7 December 2026.
  - Theorem 1.1: exact equivalence with subexponential Set Cover, Unweighted Steiner Tree, Connected Vertex Cover, and Directed \(k\)-Path.
  - Theorem 1.2: multilinear-monomial detection under \(\mathrm{FPT}=\mathrm{W[1]}\).
  - Section 3: logarithmic-parameter converse reductions.
  - Section 4: miniaturization consequence and further examples.

- Tomohiro Koana, Soh Kumabe, and Jesper Nederlof, [*Subexponential-Time Algorithms for $k$-Set Cover and Hamiltonicity via Containers*](https://arxiv.org/abs/2612.05927), arXiv:2612.05927.
  - Theorem 1.1: bounded-set-size Set Cover by universe size.
  - Theorem 1.2 / Section 5.3: deterministic directed Hamiltonian Cycle.
  - Theorem 2.2 / Appendix A: linear-incidence Boolean CSP profile.

- Ajaykrishnan E S, Daniel Lokshtanov, Saket Saurabh, and Jie Xue, [*After ETH: Directed Hamiltonicity in Subexponential Time*](https://arxiv.org/abs/2612.06420), arXiv:2612.06420v1.
  - Theorems 1.1–1.4: Hamiltonicity sparsification, modular-counting encoding, and one-sided randomized algorithm.

This page records the sources' claims and has not independently verified the complete proofs.
