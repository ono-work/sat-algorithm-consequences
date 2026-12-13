# Parameterized and Exact Algorithms from Faster SAT

[日本語](README.ja.md) · [FPT](FPT.md) · [After ETH FPT](AFTER_ETH_FPT.md) · [Exact algorithms](EXACT.md) · [Complexity theory](COMPLEXITY.md) · [All entries](CATALOG.md) · [Candidates](CANDIDATES.md) · [Assumptions and sources](ASSUMPTIONS.md)

## How this catalog began

On October 26, 2026, OpenAI [announced](https://openai.com/index/building-scientific-understanding-with-academic-communities/) a claimed refutation of the Exponential Time Hypothesis (ETH), releasing the manuscript [*The Exponential Time Hypothesis is False*](https://github.com/openai/math/blob/42907c9e999cc00d6abe7a50bfc1023250edd1b9/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf) and an associated Lean formalization. The claim is a deterministic algorithm for exactly counting the satisfying assignments of fixed-width CNF formulas in subexponential time and polynomial space. OpenAI states that an independent group led by Russell Impagliazzo, Ramamohan Paturi, and Ryan Williams will examine and explain the result. Shiva Kintali's simplified exposition, [*A simplified proof of ETH is false*](https://shivakintali.github.io/papers/ETH.pdf), and [an introductory article by John D. Cook](https://www.johndcook.com/blog/2026/10/27/eth-false/) have also appeared. On November 27, 2026, Mazor and Pass also published [an elementary alternative proof](https://eccc.weizmann.ac.il/report/2026/347/), based on geographic information retrieval; its scope is recorded [below](#mazor-pass-gir). These developments suggest growing interest in the correctness and implications of the claimed result.

Checking correctness is, of course, essential, but **understanding the impact if the claim is correct is also important**. At its core, the claim raises the possibility that fixed-width SAT admits faster algorithms than previously expected. The theory of NP-completeness provides reductions from many problems to SAT, suggesting that such a speedup may extend to other problems. However, NP-completeness is based on polynomial-time reductions, which may substantially increase the number of variables or another quantity relative to the size measure of the original problem. A subexponential-time SAT algorithm therefore does not automatically yield subexponential algorithms, or improvements over known bounds, for every NP-complete problem. The speedups that can be derived directly are constrained by the size increase and preprocessing costs of the reductions. This makes it important to first identify the consequences that follow straightforwardly from existing results and standard reductions, and determine which problems benefit and by how much.

I became interested in these consequences myself and wanted to investigate what can actually be derived. Expecting that many others may share this question, I decided to organize and share the findings here as a catalog in Japanese and English. The most direct application is to **faster exact exponential-time algorithms**, but related structures in encodings and reductions to smaller subproblems also make this perspective relevant to **FPT algorithm design**. The catalog covers both directions, including consequences for decision, counting, and exact optimization. For each entry, it records the input-size measure or parameter governing the speedup and the conditions under which it follows.

## Preparation, verification, and updates

**Most of the literature research, identification of consequences, derivations, and writing in this catalog were carried out by Codex. I have not carefully examined and verified the correctness of every entry myself.** Many entries combine known results with relatively direct reductions or linear-size encodings, but they may still contain overlooked assumptions, encoding or running-time errors, or misreadings of the literature. An apparently simple argument, or one checked by AI, should not be treated as independently verified by a human.

Even assuming the underlying SAT-algorithm claims are correct, the correctness of each consequence derived from them is not guaranteed. Each entry records its sources, assumptions, encoding sizes, derivation, and review status, but **please check the original sources and the derivation before relying on or citing an entry in research.** When a review takes place, its subject and scope will be recorded.

Algorithm-entry upper bounds are conditional on the SAT-algorithm assumptions named in each entry. The companion note also records unconditional facts and lower bounds under separately stated hypotheses, including SH and #SH. We distinguish corollaries explicitly stated in a source, deductions combining known results, and candidates requiring further investigation. Inclusion is not a claim of novelty or completeness. Entries are intended to be shared as drafts with their review status visible and updated on GitHub as references are added, manuscripts are revised, and errors are reported. Reports of errors or omissions, additional references, and new entries are welcome.

## Source version

The initial focus is the **October 25, 2026 revision** of *The Exponential Time Hypothesis is False*. This manuscript revision date is distinct from the October 26 announcement date. The manuscript and the accompanying formalization-scope description are pinned by Git commit and SHA-256. Their different running-time bounds are recorded as separate assumptions. See [the assumption register](ASSUMPTIONS.md) for the precise statements and sources.

<a id="mazor-pass-gir"></a>

### Related elementary proof: Mazor–Pass

[Mazor–Pass, *Counting from Geographic Information Retrieval: An Elementary Refutation of ETH*](https://eccc.weizmann.ac.il/report/2026/347/) (ECCC TR26-347; manuscript November 25, published November 27, 2026) presents an alternative, self-contained proof. GIR uses artificial addresses and short linear hints to localize decoding; Section 4 enumerates the hints and enforces consistency while counting. This is a simplification of the proof of the SAT result itself.

The following are the source's statements for **each fixed** $\varepsilon>0$; constants and polynomial degrees may depend on it. Here $n,m$ are the original variable and clause counts, and $N$ is the variable count after occurrence splitting.

| Task and input | Stated time | Locator |
| --- | --- | --- |
| Count 3CNF assignments, each variable occurring at most three times | $2^{\varepsilon N}\operatorname{poly}(N)$ | Theorem 1, p.1 |
| Count assignments of an unrestricted 3CNF | $2^{\varepsilon m}\operatorname{poly}(n+m)$ | Corollary 11, p.15 |
| Decide unrestricted 3SAT | $2^{\varepsilon n}\operatorname{poly}(n+m)$ | Corollary 12, p.15; Appendix A |

Remark 9 (p.15) additionally reports

$$
2^{O(N(\log\log N)^2/\sqrt{\log N})}
$$

for the bounded-occurrence instance. Lemma 10 gives $N\le3m$, so this also yields a **clause-based** rate after substitution. For counting, first remove $u$ unused declared variables and restore their $2^u$ multiplicity. The Appendix's OR decomposition is not stated to be disjoint; summing its counts does not establish a variable-based counting bound.

We register this source without migrating the catalog's quantitative dependencies. Remark 9's explicit rate is not the catalog's general-density quantitative bound in the original variable count, and the manuscript does not state the polynomial-space guarantee used by the existing profiles. This source note checks statement scopes and locations, not the complete new proof, the earlier proof, or a machine-checked formalization. The authors' AI Statement (p.15) discloses extensive ChatGPT (Astra) assistance.

## Current snapshot

The December 13 update promotes Hamiltonicity and fixed-rank packing/covering results into the generated main tables. Koana–Kumabe–Nederlof [2612.05927](https://arxiv.org/abs/2612.05927) give a deterministic, polynomial-space $2^{O(n(\log\log n)^2/\sqrt{\log n})}$ algorithm for directed Hamiltonian Cycle; standard reductions extend the same asymptotic bound to undirected cycles and directed/undirected Hamiltonian Path, and the old Hamiltonian candidate note has been removed. Ajaykrishnan–Lokshtanov–Saurabh–Xue [2612.06420](https://arxiv.org/abs/2612.06420) are recorded as an independent one-sided-randomized $2^{O_\delta(n/\log^{1/2-\delta}n)}$ route, including minimum-cost-preserving sparsification and modular counting.

The same update adds $d$-Set Packing, $d$-Set Cover, and Max $k$-Coverage from Kundu–Panolan–Saurabh–Zehavi [2612.10660](https://arxiv.org/abs/2612.10660) to the [FPT table](FPT.md), with deterministic $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ bounds for fixed $d$ and the corresponding universe-size variants. [Complexity Section 4.1](COMPLEXITY.md#w1-exact-subexp) now contrasts fixed rank, maximum set size $o(\sqrt{\log n})$, and unrestricted Set Cover, for which effective universe-size $2^{o(n)}$ is equivalent to $\mathrm{FPT}=\mathrm{W[1]}$. The catalog now contains **49 main entries: 29 FPT and 20 exact**, plus **10 candidate/obstacle notes**.

The December 12 update adds composed bounds to the [main FPT table](FPT.md), with their fixed-width A/B premises shown in each row. This includes Cluster Editing, fixed-rank Hitting Set, Max Leaf Spanning Tree, Feedback Vertex Set, general EDS, and bipartite Vertex Cover regret. The EDS and regret entries use a width-three transfer.

The December 10 update also adds Koana and Kumabe, [*On Problems Exactly as Hard as FPT = W[1]*](https://arxiv.org/abs/2612.10657). [Complexity, Section 4.1](COMPLEXITY.md) has been rewritten from a one-way Connected Vertex Cover barrier into the paper's full Theorem 1.1: effective subexponential algorithms for Set Cover (universe size), Unweighted Steiner Tree (number of terminals), Connected Vertex Cover (solution size), and Directed $k$-Path ($k$) are each equivalent to $\mathrm{FPT}=\mathrm{W[1]}$. The note also records the multilinear-monomial algorithm of Theorem 1.2, the $O(h(k)\log n)$ converse reductions from Section 3, and the miniaturization equivalence from Section 4. This makes the gap between the current fixed-width-SAT consequence $\mathrm{FPT}=\mathrm{M[1]}$ and the stronger collapse $\mathrm{FPT}=\mathrm{W[1]}$ concrete in terms of natural algorithmic problems.

The same December 10 update corrects the Cluster Editing transcription from Theorem 1.2: the numerator is $k(\log\log(k+4))^{1/9}$, with $k$ **outside** the $1/9$ power. It also adds the second Kundu–Panolan–Saurabh–Zehavi *After ETH* preprint, [*Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660). Its Theorem 5.4 gives a deterministic $2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}$ algorithm for general-graph Edge Dominating Set / Minimum Maximal Matching under the Quantitative $d$-SAT Assumption. The general EDS candidate note is therefore retained only as a direct-kernel/direct-SAT route obstacle. The dedicated note also records a catalog deduction for bipartite Vertex Cover with every cost interval equal to $[0,1]$: the optimum min-max regret equals the minimum maximal matching / edge dominating set size, so the **regret $\le k$** decision problem inherits exactly the same parameter $k$ and running time.

The December 10 update adds Kundu–Panolan–Saurabh–Xue–Zehavi, [*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668), as a systematic baseline reference for the parameterized-algorithm side. A [dedicated bilingual note](AFTER_ETH_FPT.md) records positive results for Vertex Cover, fixed-rank Hitting Set, Cluster Editing, coloring, and connectivity problems, together with the W[1] barriers for Connected Vertex Cover and Min-Weight 3-SAT. The Vertex Cover entry now cites this preprint directly. The general d-Hitting Set, Cluster Editing, and Tournament Feedback Vertex Set candidate notes now mean only that the naive direct encoding / kernel-substitution route fails; the preprint obtains subexponential parameterized algorithms by different techniques. Because the generated A/B schema cannot yet express the paper's distinct logarithmic exponents, those source results are recorded in the dedicated note. The counts remain 35 algorithm entries and 11 candidate/obstacle notes.

The November 28 update adds the [Mazor–Pass elementary proof](#mazor-pass-gir) to the source history and register, distinguishing clause-based exact counting from variable-based SAT decision. The existing 35 algorithm entries, 11 candidates, and their pinned assumptions are unchanged.

The November 27 update adds **Euclidean TSP** to the companion note: [exact upper and SH lower bounds](COMPLEXITY.md#euclidean-tsp), [the target for a SAT-based improvement](COMPLEXITY.md#euclidean-tsp-sat-transfer), and [approximation precision under SH/rSH](COMPLEXITY.md#euclidean-tsp-approximation). The exact upper bound uses a square-root real-RAM; a separate squared-distance problem supplies a model-matched power-index example. An exact fixed-width encoding with $O(n^{1-1/d})$ total Boolean variables would already suffice for a logarithmic improvement under the general SAT profile, provided construction, query bit lengths and counts, and reconstruction satisfy the polynomial budgets in Section 8.7. No such TSP encoding is established here. Combining existing gap-preserving reductions gives a catalog deduction excluding a fixed power improvement in $(1/ε)^{d-1}$ under SH (rSH for bounded-error algorithms), without recovering the stronger little-o exclusion formerly based on Gap-ETH. The candidate list gains the unresolved SAT route. Five primary sources and scoped review records document this update; the 35 algorithm entries and pinned SAT premises are unchanged.

The November 7 update adds [**lower bounds under SH and #SH**](COMPLEXITY.md#sh-lower-bounds), following MIT Hardness Group's [*ETH is Dead, Long Live SH*](https://arxiv.org/abs/2611.02650v1). It compares the catalog's subexponential Vertex Cover upper bound with the fixed power savings excluded under SH, explains the loss of logarithmic factors in former ETH bounds, and gives a separate catalog deduction for variable-mini-3SAT: the stated SAT algorithms make it FPT, while SH excludes every $2^{O(\kappa^c)}L^{O(1)}$ bound with fixed $c$. These lower-bound hypotheses are distinct from the premises used for the upper bounds. The update also attributes the marker/parity counting ingredient in [METHODS, Section 9](METHODS.md) to Bannach–Demaine–Gomez–Hecher's SOSA 2026 paper and adds its reference to five existing entries. The algorithm-entry counts are unchanged.

The October 29 update expands the companion note with [**XP, XNLP, and simultaneous time–space bounds**](COMPLEXITY.md#xp-xnlp). It separates the unconditional strict inclusion FPT ⊊ XP, conditional FPT algorithms from small fixed-width SAT encodings, and the additional progress needed for XNLP or the Slice-wise Polynomial Space Conjecture. A positive example is Clique with a supplied path decomposition, parameterized by its width divided by the logarithm of the vertex count; the corresponding Independent Set and Dominating Set parameterizations expose a different obstacle. The discussion explains why substantial questions remain, without claiming logical independence from the SAT assumptions. These are companion statements; the algorithm-entry counts below are unchanged.

The October 28 update adds [parity inclusion-exclusion](METHODS.md), which expresses a target count as the difference of two fixed-width #SAT counts. This strengthens [Dominating Set counting](docs/en/exact-count-dominating-sets.md) and [minimum Dominating Set with a witness](docs/en/exact-minimum-dominating-set.md) to the general-density bound A(n), measured by the original number of vertices even on dense graphs. The previous B(n+m) route and B(n) bound at fixed density remain available. This transfer uses exact counting; satisfiability of either auxiliary formula alone does not test the target condition.

New entries cover [maximal independent sets / minimal vertex covers](docs/en/exact-count-maximal-independent-sets.md), [minimum independent domination / Upper Vertex Cover](docs/en/exact-minimum-independent-dominating-set.md), [arbitrary-width CNF counting measured by variables plus clauses](docs/en/exact-count-unrestricted-cnf.md), and counting or optimizing [fixed finite-obstruction vertex deletion](docs/en/exact-count-finite-obstruction-vertex-deletions.md) and [Tournament Feedback Vertex Set](docs/en/exact-count-tournament-feedback-vertex-sets.md), measured by the original vertex count. The FPT additions are [maximum Clique](docs/en/clique-vertex-cover.md) and [specified-size clique counting](docs/en/count-cliques-vertex-cover.md), parameterized by vertex cover number, and [fixed-rank Hitting Set with a fixed ratio of maximum to minimum positive occurrence](docs/en/bounded-ratio-occurrence-hitting-set.md).

An earlier October 28 update expands the [Vertex Cover derivation](docs/en/vertex-cover-solution-size.md) and [cardinality-encoding explanation](METHODS.md), with exact gate clauses, a worked example, and the distinction between O(k) variables and O(k²) clauses. It also adds [Edge Dominating Set with fixed maximum degree](docs/en/bounded-degree-edge-dominating-set.md) and [exact optimization measured by the number of edges](docs/en/exact-edge-dominating-set.md). The solution-size parameter on unrestricted graphs is recorded separately as an unresolved transfer in [Candidates](CANDIDATES.md).

The October 28, 2026 update adds [**Complexity-Theoretic Consequences**](COMPLEXITY.md): the conditional equality FPT = M[1], concrete miniaturized problems and their parameters, the scope of W-hierarchy and ETH-based lower-bound consequences, the distinction between two subexponential time scales in the NP-versus-EXP question, and circuit lower bounds. This companion note is a Codex-prepared draft with no human verification recorded; its statements are not counted as additional algorithm entries.

The catalog contains **49 entries: 29 FPT and 20 exact-algorithm entries**, plus **10 candidate/obstacle notes**, in English and Japanese. Scoped **AI audit** records cover **15 entries**: the twelve added or revised in the October 28 parity-counting update and the three previously reviewed VC/EDS entries. The general-EDS and Euclidean-TSP candidates also have scoped AI audits; the remaining 34 entries and nine candidates are **draft**. The November 7 update adds a separate source-attribution review to five of these entries without changing this count. Reviews of companion-note sections are recorded separately in those notes. No human review is recorded. Most of the research, derivation, and writing were carried out by Codex; an AI audit does not certify the underlying SAT theorem or replace human verification. Counting and unweighted optimization are recorded as separate variants, including optimum witnesses where stated. A systematic comparison against the latest best algorithms remains open; the perfect-matching entry records one classical permanent benchmark explicitly as such.

| Track | Representative scope | Main scale |
| --- | --- | --- |
| [FPT](FPT.md) | Decision, counting, and optimization using linear kernels, small modulators, or target-based size reductions; Clique parameterized by vertex cover number | Parameter $k$, with its meaning stated per entry |
| [Exact algorithms](EXACT.md) | Counting and optimizing vertex/edge selections, domination, fixed-pattern deletion, fixed-domain CSPs, and other stated families; arbitrary-width CNF counting | $n$, $m$, or $n+m$, as stated per entry |
| [Complexity theory](COMPLEXITY.md) | Class equalities, M[1]-complete examples, XP/XNLP and simultaneous time–space bounds, SH/#SH lower bounds and parameter dependence, limits of classical-class conclusions, and circuit lower bounds | Declared class, parameter, reduction type, and model |
| [Candidates and obstacles](CANDIDATES.md) | Incomplete routes including unrestricted Edge Dominating Set by solution size, dense permanent by matrix dimension, Hamiltonian Cycle, Chromatic Number, binary-weight problems, and Euclidean TSP | The specific target scale, not a generic problem-name claim |

For both FPT and exact algorithms, `source-corollary` means that a cited source explicitly states the qualitative consequence. The quantitative bound may still be derived in this catalog. We use `catalog-deduction` when the catalog derives the consequence itself. These provenance labels do not assert novelty.

## What an entry records

An entry is one **problem × parameter or size measure × input class × variant**. It records fixed constants, preprocessing, the Boolean variable count $N$ including auxiliary variables, the clause count $M$ and width $w$, the chosen assumptions, a short derivation, limitations, references with theorem locations, and review status. Decision, counting, optimization and search must be distinguished; a decision kernel is not automatically counting-preserving.

The three initial assumption profiles yield distinct bounds:

| Profile | Consequence at the declared scale $s$ |
| --- | --- |
| Manuscript, $N=O(s)$ and polynomially many clauses | $A(s)L^{O(1)}=2^{O(s\log\log s/\sqrt{\log s})}L^{O(1)}$ |
| Manuscript, $N+M=O(s)$ | $B(s)L^{O(1)}=2^{O(s/\sqrt{\log s})}L^{O(1)}$ |
| Published formalization scope, $N=O(s)$ | $2^{O(s(\log\log s)^2/\sqrt{\log s})}L^{O(1)}$ |

Here $L$ is the original encoded input length, and $s$ is the declared parameter or size measure. Fixed clause width and polynomial encoding length are required throughout. For $N+M=O(s)$, count-preserving padding makes the density bounded; see [METHODS.md](METHODS.md). Logarithms are regularized for small measures. Fixed problem constants may affect the O constants and polynomial degree. These are assumptions about explicit algorithms, not deductions from the bare statement that ETH is false.

An edge-size or incidence-size bound must retain that measure. For example, $B(m)$ for perfect-matching counting gives subexponential dependence on $n$ when $m=O(n)$; it does not give the same statement on arbitrary dense graphs. General weighted variants and broader algebraic representations need separate accounting.

## Review labels

Mathematical completion and review are separate fields.

| Field | Meaning |
| --- | --- |
| `derivation-available` | A concrete conditional derivation is written down. |
| `candidate` | The derivation still needs investigation. |
| `not-obtained-by-this-route` | A specified approach does not establish the desired bound; this is not an impossibility result. |
| `draft` | The entry has no recorded review. |
| `ai-audited` | A recorded AI audit checked the stated scope. |
| `human-reviewed` | A named human reviewed the stated scope and version. |

Drafts can be published with their labels. A review label concerns this entry, not validation of the underlying SAT theorem. Mechanical checks validate data and generated files, not proofs or reviewer identities.

## Repository map

| File or directory | Purpose |
| --- | --- |
| `data/catalog.json` | Shared algorithm-entry fields, SAT assumptions, sources, statuses, and bilingual entry text. |
| `CATALOG.md`, `CATALOG.ja.md` | Generated overall indexes. |
| `FPT.md`, `FPT.ja.md` | Generated parameterized-algorithm indexes. |
| `EXACT.md`, `EXACT.ja.md` | Generated exact-algorithm indexes, with variants and size measures. |
| `COMPLEXITY.md`, `COMPLEXITY.ja.md` | Hand-maintained companion notes on complexity-theoretic consequences, with matched statements and source locators. |
| `AFTER_ETH_FPT.md`, `AFTER_ETH_FPT.ja.md` | Bilingual companion note on systematic post-ETH FPT results, techniques, and transfer barriers following Kundu et al. |
| `docs/en/`, `docs/ja/` | Generated entry pages. |
| `ASSUMPTIONS.md`, `ASSUMPTIONS.ja.md` | Generated assumption definitions and source versions. |
| `CANDIDATES.md`, `CANDIDATES.ja.md` | Unfinished routes and concrete obstacles. |
| [METHODS.md](METHODS.md) | Shared elementary derivations and parameter accounting, in both languages. |
| [RESEARCH_PROTOCOL.md](RESEARCH_PROTOCOL.md) | Discovery, derivation, audit, and update procedure. |
| [prompts/](prompts/) | Reusable investigation, audit, and source-update tasks for Codex. |
| [AGENTS.md](AGENTS.md) | Instructions for assistants working in this repository. |

## Updating the catalog

Use Python 3.10 or newer; no third-party packages are needed.

```bash
python3 tools/render_catalog.py
python3 tools/render_catalog.py --check
```

Edit the shared JSON and hand-written methods/protocol, then regenerate the entry pages and indexes. Maintain both `COMPLEXITY` notes together when changing a class consequence, parameter, reduction convention, or source attribution. Commit the source data and regenerated files together. Shared algorithm-entry formulas, source IDs, and status fields are rendered into both languages from the same record. Translation equivalence still requires reading both explanations.

To add a result, use [the investigation task](prompts/investigate.md). To challenge a derivation, use [the audit task](prompts/audit.md). To handle an upstream revision, use [the source-update task](prompts/update-sources.md). Candidate and correction issue templates are included.

## Public repository

This catalog was published on October 28, 2026 at [ono-work/sat-algorithm-consequences](https://github.com/ono-work/sat-algorithm-consequences), using the GitHub account `agent-maria` and branch `main`. No license has been selected. See [PUBLISH.md](PUBLISH.md) for the publication record and authentication and update guidance.
