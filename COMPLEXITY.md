# Complexity-Theoretic Consequences

[日本語](COMPLEXITY.ja.md) · [Home](README.md) · [FPT](FPT.md) · [After ETH FPT](AFTER_ETH_FPT.md) · [Exact algorithms](EXACT.md) · [Assumptions and sources](ASSUMPTIONS.md)

Updated: 2026-12-10. **Overall status: draft.** Codex carried out most research, derivation, and writing. Section-specific reviews are recorded in Section 10; no human verification is recorded. Algorithmic upper bounds and conjectural lower bounds use separately stated premises. Unconditional class facts, conditional deductions, and existing conjectures are distinguished explicitly. Source attribution and mechanical checks do not certify the underlying theorem or these deductions. Inclusion is not a novelty claim.

## 1. Scope and main consequences

Either [sat26-general](ASSUMPTIONS.md#sat26-general) or [sat26-reported-formal](ASSUMPTIONS.md#sat26-reported-formal) supplies an explicit deterministic fixed-width SAT algorithm with time $2^{o_{\mathrm{eff}}(N)}L_{\mathrm{CNF}}^{O(1)}$. The effective little-oh means a computable rate of convergence. Positivity of the exact count decides satisfiability. These are alternative sufficient premises for the qualitative consequences, not assumptions that must be combined. The quantitative circuit statement in Section 6.2 specifically uses [sat26-sparse](ASSUMPTIONS.md#sat26-sparse).

Section 8 introduces SH and #SH as separate lower-bound hypotheses. They are not inferred from the SAT speedups and are not prerequisites for the upper bounds. The equivalences and transfer theorems cited there do not require the claimed ETH refutation to be correct.

| Topic | Statement recorded here | Scope |
| --- | --- | --- |
| Exponential-time hypotheses | ETH, SETH, Gap-ETH, and NSETH fail; exact counting also refutes #ETH | Source-stated consequences: [SAT26, Sections 1.1.1–1.1.2][sat26] |
| Parameterized classes | $\mathrm{FPT}=\mathrm{M}[1]$ | Apply the established M-hierarchy correspondence; Section 2 |
| Concrete complete problems | The miniaturized decision problems in Section 3 become FPT | The parameter and padding are part of each problem definition |
| W hierarchy | The current fixed-width SAT speedups do not establish W[1] = FPT; four natural subexponential parameterized algorithms are now exactly equivalent to W[1] = FPT | Section 4.1 records Koana–Kumabe Theorem 1.1 and the miniaturization consequence |
| Classical classes | Neither P versus NP nor NP versus EXP is settled by the displayed SAT upper bound | Section 5 explains the polynomial-size blowup |
| Circuit complexity | $\mathrm{E}^{\mathrm{NP}}\not\subseteq\mathrm{SIZE}(O(n))$ | Williams's existing theorem; Section 6 separates the manuscript's stronger claim |
| XP | $\mathrm{FPT}\subsetneq\mathrm{XP}$ is unconditional; some individual XP bounds can improve | Section 7 separates class-wide claims from small-encoding transfers |
| Logarithmic pathwidth | Clique becomes FPT for the normalized width of a supplied decomposition | A catalog deduction; Section 7 contrasts XNLP-complete Independent Set and Dominating Set |
| XNLP and space | No class-wide FPT simulation or SPSC refutation is established by the transfers checked here | Section 7 states the additional time–space bounds that would suffice |
| SH and #SH | Fixed power savings in the exponent are excluded under the separately stated hypotheses | Section 8 applies [MHG26][mhg26]; not every former ETH bound is recovered |
| Miniaturization parameter dependence | FPT under the SAT premises; no $2^{O(\kappa^c)}L^{O(1)}$ time for any fixed $c$ under SH | Catalog deduction in Section 8.4; the unary padding is included in the running time |
| Euclidean TSP | Existing geometric upper bounds, SH lower bounds, and the limits of a SAT transfer | Sections [8.6](#euclidean-tsp)–[8.8](#euclidean-tsp-approximation) distinguish computation models, fixed power savings, and precision dependence |

These class consequences are companion material, outside the catalog's 35 algorithm-entry and 11 candidate counts. Here logarithms are base two; small inputs are handled separately. A different fixed logarithm base changes parameters only by bounded factors.

## 2. The conditional equality FPT = M[1]

We use the M hierarchy of [Flum–Grohe, Definition 4.2][fg04]. Its first level is the union, over fixed clause widths $d$, of FPT many-one downward closures of **p-log-SAT on $d$-CNF**. For a formula with $N$ variables and combinatorial formula size $S$, this problem has parameter $\lceil N/\log S\rceil$. The formula representation permits repeated clauses and hence padding. $S$ is distinct from the bit length used to encode variable names.

Their correspondence and hierarchy inclusions give, under either qualitative SAT premise above,

$$
\boxed{\mathrm{FPT}=\mathrm{M}[1]}
\subseteq\mathrm{W}[1]\subseteq\mathrm{M}[2]\subseteq\mathrm{W}[2].
$$

See [FG04, Corollary 4.3, Theorem 4.4, and Section 7][fg04]. The argument below explains the needed algorithmic direction. The conclusion applies to problems **in M[1]**, including its complete problems; M[1]-hardness alone is not an algorithmic upper bound. These are decision classes, with no claim about a collapse of parameterized counting classes.

### Why the polynomial exponent becomes independent of the parameter

For a decision problem $Q$ with declared measure $\nu(x)$, use the miniaturization convention of [Chen–Grohe, Definition 13][cg06]:

$$
\text{input }(x,1^b),\qquad b\ge\max\{2,|x|_{\mathrm{bits}}\},\qquad
\kappa=\left\lceil\frac{\nu(x)}{\log b}\right\rceil.
$$

The question remains whether $x\in Q$. The integer $b$ is supplied **in unary**; the padded input length is $\Theta(|x|_{\mathrm{bits}}+b)$. The measure $\nu$ must be specified separately from bit length.

For variable-mini-$d$-SAT with fixed $d$, $\nu=N$ and $L=|x|_{\mathrm{bits}}$. Write the assumed SAT time as $2^{Na(N)}L^c$, with $a(N)\to0$ effectively. For each $\kappa\ge1$, choose a computable threshold $H(\kappa)$ such that $a(N)\le1/\kappa$ for $N\ge H(\kappa)$. Then

$$
N\ge H(\kappa)\quad\Longrightarrow\quad
2^{Na(N)}\le 2^{N/\kappa}\le b.
$$

For $N<H(\kappa)$, brute force costs at most $2^{H(\kappa)}L^{O(1)}$. Combining the cases yields $f(\kappa)(L+b)^{O(1)}$ with polynomial exponent independent of $\kappa$. The zero-variable case is trivial. Taking $b=S$ gives the same argument for p-log-SAT; there $S$ is at most a polynomial in the encoded input length, and no separate padding string is required. This is a direct explanation of the relevant direction of [CG06, Theorem 14][cg06], not a practical bound on $f$.

More generally, the same threshold argument works for an FPT reduction producing fixed-width SAT with at most $h(\kappa)\log L$ variables and encoded length $g(\kappa)L^c$, for computable $h,g$ and a constant $c$. The width must be a fixed constant independent of the input and parameter. Counting only witness bits while omitting auxiliary variables does not meet this premise.

## 3. Known complete problems and their exact parameters

Every row below includes the unary padding $1^b$ defined above. $N$ is the number of formula variables and $n$ the number of graph vertices. A requested solution size $r$ is ordinary input, **not the parameter**.

All completeness statements in this table are **under FPT Turing reductions**. This qualification does not replace the many-one closure in the class definition. The facts follow from [FG04, Theorem 5.3, Corollaries 5.6 and 5.8, Proposition 5.10 and the following discussion][fg04].

| Miniaturized decision problem | Parameter $\kappa$ |
| --- | --- |
| Variable-mini-3SAT: is the 3-CNF satisfiable? | $\lceil N/\log b\rceil$ |
| Vertex-mini-$q$-Colorability, fixed $q\ge3$: is the graph $q$-colorable? | $\lceil n/\log b\rceil$ |
| Vertex-mini-Independent Set: is there an independent set of size at least $r$? | $\lceil n/\log b\rceil$ |
| Vertex-mini-Clique: is there a clique of size at least $r$? | $\lceil n/\log b\rceil$ |
| Vertex-mini-Vertex Cover: is there a vertex cover of size at most $r$? | $\lceil n/\log b\rceil$ |

Vertex-mini-Clique and vertex-mini-Independent Set are related by graph complementation, preserving $n$; increase the unary padding to a polynomial in $b$ if necessary to cover the new explicit encoding length. The measure matters: **mini-Clique with total graph size $n+m$ in the numerator is already FPT**, as recorded in [FG04, Corollary 5.9][fg04]. The table therefore does not use an unqualified “Mini-Clique” label.

Unary padding is included in the running-time input length. These conclusions do not give an FPT algorithm for ordinary Clique parameterized by $r$.

For p-log-3SAT, one must likewise retain the paddable formula syntax. Restricting to duplicate-free canonical fixed-width formulas gives $S=N^{O(1)}$; then $\lceil N/\log S\rceil=\kappa$ implies $N=O(\kappa\log(\kappa+2))$, so brute force is already FPT. This is a catalog observation about a changed problem definition, not the cited completeness result.

### A normalized solution-size parameter for Vertex Cover

[Müller, Example 3.2.17, printed pp. 125–126][mueller08] records the following problem as M[1]-complete:

$$
\text{input }(G,r),\quad 0\le r\le n,\qquad
\kappa=\left\lceil\frac{r}{\log\max\{2,\|G\|\}}\right\rceil.
$$

The question is whether there is a vertex cover of cardinality $r$, equivalently at most $r$ on this input range. The source's structure size $\|G\|$ is $\Theta(n+m)$ for graphs (Appendix A.2, p. 195), not simply the vertex count or encoded bit length. There is no separate unary-padding input. We regularize the logarithm only for tiny graphs.

The cited example states completeness and the equivalence with ETH failing, but does not specify a completeness reduction type in that passage; we do not add one. Under the present SAT assumptions this reparameterization is FPT. Ordinary Vertex Cover was already FPT in $r$; the consequence concerns the smaller parameter $r/\log\|G\|$.

## 4. W-hardness and quantitative lower bounds

For the usual solution-size parameter, Clique is W[1]-complete and Dominating Set is W[2]-complete; see [Downey–Fellows, Introduction and Corollary 3.2][df95]. Their reduction statements do not depend on ETH and remain valid. A hardness statement alone establishes no class separation, however, and this note does not infer either $\mathrm{FPT}=\mathrm{W}[1]$ or $\mathrm{FPT}=\mathrm{W}[2]$.

A tempting direct route illustrates the obstacle. Selecting $r$ graph vertices uses $r\lceil\log n\rceil$ binary bits. But forbidding a nonedge between two selected positions produces a clause of width up to $2\lceil\log n\rceil$. The fixed-width SAT premise does not apply. A conversion to 3-CNF introduces auxiliary variables that must be counted. This diagnoses that encoding; it is not a lower bound on every possible encoding.

Separately, [Marx, Theorem 1.5][marx10] states that an $f(r)n^{o(r)}$ algorithm for Clique would refute ETH. If ETH is false, this implication remains a valid theorem but no longer excludes that algorithm on the basis of ETH. It does **not** supply the algorithm. Lower bounds proved from other hypotheses must be assessed under their actual premises.

Finally, a speedup from $2^{O(\kappa)}L^{O(1)}$ to $2^{o(\kappa)}L^{O(1)}$ improves an algorithm already in FPT. It is a different conclusion from making the M[1]-complete reparameterizations FPT.


<a id="w1-exact-subexp"></a>

### 4.1. Natural problems whose $2^{o(k)}$ algorithms are exactly equivalent to $\mathrm{FPT}=\mathrm{W[1]}$

Koana and Kumabe, [*On Problems Exactly as Hard as FPT = W[1]*][kk26], turn the preceding W[1] barrier from a one-way implication into an **exact equivalence with subexponential parameterized time**. Their Theorem 1.1 proves the equivalence of the following five statements, using an effective little-$o$:

- $\mathrm{FPT}=\mathrm{W[1]}$.
- Set Cover is solvable in $2^{o(n)}(n+m)^{O(1)}$ time parameterized by universe size $n$.
- Unweighted Steiner Tree is solvable in $2^{o(k)}(n+m)^{O(1)}$ time parameterized by the number of terminals $k$.
- Connected Vertex Cover is solvable in $2^{o(k)}(n+m)^{O(1)}$ time parameterized by solution size $k$.
- Directed $k$-Path is solvable in $2^{o(k)}(n+m)^{O(1)}$ time.

Thus the earlier one-way statement for Connected Vertex Cover can now be strengthened to

$$
\text{effective }2^{o(k)}\mathrm{poly}\text{ for Connected Vertex Cover}
\iff
\mathrm{FPT}=\mathrm{W[1]}
$$

and the same equivalence holds for the other three problems with their stated parameters. This gives a concrete algorithmic interpretation of the gap between the $\mathrm{FPT}=\mathrm{M[1]}$ consequence supplied by the present fixed-width SAT speedups and the stronger collapse $\mathrm{FPT}=\mathrm{W[1]}$.

#### Algorithmic direction: why $\mathrm{FPT}=\mathrm{W[1]}$ yields $2^{o(k)}$

Theorem 1.2 states that, assuming $\mathrm{FPT}=\mathrm{W[1]}$, one can decide whether a monotone arithmetic circuit $C$ contains a multilinear monomial of degree $k$ in time

$$
2^{o(k)}\lVert C\rVert^{O(1)}.
$$

The proof hashes variables to $2rk$ labels by color coding, splits a relevant parse tree into $O(r)$ connected pieces containing $O(k/r)$ variables each, and represents compatible choices of pieces by Multicolored Clique. The FPT algorithm supplied by $\mathrm{FPT}=\mathrm{W[1]}$ is then applied with $r=r(k)\to\infty$ sufficiently slowly, giving the subexponential dependence. Polynomial-size circuit constructions for the four problems yield the positive direction of Theorem 1.1.

There is a textual inconsistency in v1: the restatement of Theorem 1.2 in Section 2.1 displays $2^{O(k)}$, while the abstract, the theorem in the introduction, the subsequent explanation, and the main equivalence use $2^{o(k)}$. This catalog follows the main theorem and its intended use and records $2^{o(k)}$.

#### Converse direction: logarithmic parameter blowup

Section 3 uses exactly the kind of logarithmically normalized parameter that appears elsewhere in this catalog. From Clique with clique size $r$ on an $n$-vertex graph, the reductions produce parameter

$$
p\le h(r)\log n.
$$

An effective $2^{o(p)}N^{O(1)}$ algorithm for the target problem then becomes $f(r)n^{O(1)}$, making Clique fixed-parameter tractable and hence giving $\mathrm{FPT}=\mathrm{W[1]}$. Known reductions are used for Set Cover, Unweighted Steiner Tree, and Connected Vertex Cover; the paper gives a direct reduction for Directed $k$-Path. For the latter, the resulting path length satisfies

$$
K\le 20r^2\log n.
$$

#### The rank boundary visible in Set Cover

The Set Cover statement in Theorem 1.1 is for **unrestricted Set Cover**, with no bound on input-set size. Placing it next to two recent algorithmic papers exposes a concrete rank boundary.

- Kundu–Panolan–Saurabh–Zehavi [2612.10660](https://arxiv.org/abs/2612.10660): for fixed maximum set size $d$, the Quantitative $d$-SAT Assumption yields a deterministic universe-size bound
  $
  2^{O_d\!\left(n(\log\log n)^4/\sqrt{\log n}\right)}|I|^{O_d(1)}.
  $
- Koana–Kumabe–Nederlof [2612.05927](https://arxiv.org/abs/2612.05927): if the maximum set size is $s=o(\sqrt{\log n})$, minimum Set Cover is still solvable in $2^{o(n)}$ time.
- Koana–Kumabe [2612.10657](https://arxiv.org/abs/2612.10657): for unrestricted Set Cover, an effective $2^{o(n)}\mathrm{poly}$ algorithm parameterized by universe size is equivalent to $\mathrm{FPT}=\mathrm{W[1]}$.

Thus the range already affected by the current SAT speedups extends beyond fixed rank, but pushing all the way to unrestricted rank would itself cross the W[1] boundary. The 2612.10660 paper explicitly leaves growing rank—e.g. Set Packing with maximum set size about $\log k$—as an open direction.

#### Miniaturization

Section 4 applies the miniaturization theorem. For a problem with parameter $p$, unary padding $M$, and miniaturized parameter

$$
\kappa=\left\lceil\frac{p}{\log M}\right\rceil,
$$

one has

$$
\Pi\text{ in }2^{o(p)}\mathrm{poly}
\iff
\operatorname{mini}(\Pi)\in\mathrm{FPT}.
$$

Combining this with Theorem 1.1 shows that the miniaturization of each of the four problems satisfies

$$
\operatorname{mini}(\Pi)\in\mathrm{FPT}
\iff
\mathrm{FPT}=\mathrm{W[1]}.
$$

This is a natural W[1]-side counterpart to the M[1]/mini-SAT discussion in Sections 2–3.

The paper also lists two further examples of this phenomenon: Coloring parameterized by vertex-deletion distance to a disjoint union of at most two cliques, and Binary Matroid Girth parameterized by rank.

#### Meaning for this catalog

The fixed-width SAT algorithms assumed here imply

$$
\mathrm{FPT}=\mathrm{M[1]},
$$

but do not establish $\mathrm{FPT}=\mathrm{W[1]}$. Koana–Kumabe make the remaining gap concrete: crossing it is equivalent to obtaining an effective subexponential parameterized algorithm for any one of Set Cover, Unweighted Steiner Tree, Connected Vertex Cover, or Directed $k$-Path with the parameters above.

In contrast, the [Kundu et al. *After ETH* note](AFTER_ETH_FPT.md) records many problems that do become subexponential before reaching that wall, including Vertex Cover, fixed-rank Hitting Set, Cluster Editing, and Edge Dominating Set. Taken together, the two lines of work sharply separate the region already affected by faster fixed-width SAT from a region whose subexponential parameterized algorithms are exactly as strong as collapsing W[1] to FPT.

A classical one-way result still says that effective $2^{o(n)}(n+m)^{O(1)}$ time for unrestricted CNF-SAT would imply $\mathrm{FPT}=\mathrm{W[1]}$. Koana–Kumabe explicitly note that the converse remains open, so unrestricted CNF-SAT is not currently known to be "exactly as hard" in the same sense as the four problems above.


## 5. Why this does not establish NP versus EXP

**The catalog does not record $\mathrm{NP}\ne\mathrm{EXP}$ as a consequence established by these SAT upper bounds.** We use

$$
\mathrm{EXP}=\bigcup_{d\ge1}\mathrm{DTIME}(2^{n^d}),\qquad
\mathrm{SUBEXP}=\bigcap_{\varepsilon>0}\mathrm{DTIME}(2^{n^\varepsilon}).
$$

This definition of SUBEXP is stronger than merely admitting a $2^{o(n)}$ running time. [Vadhan, Lecture 5, Section 2][vadhan07] states these class definitions and the relevant time-hierarchy separation.

An NP language with input length $n$ may reduce to a 3-CNF with $N=\Theta(n^d)$ variables and polynomial encoded length. Substituting into the general manuscript profile gives

$$
2^{O\!\left(n^d\log\log n/\sqrt{\log n}\right)}n^{O(1)}.
$$

For $d>1$, this displayed guarantee is not $2^{o(n)}$. The degree depends on the language and reduction. Thus the argument gives no sufficiently small deterministic time class containing all of NP. The manuscript explicitly notes the reduction-size obstruction on p. 2, before Corollary 1.3; see also [IPZ01, Section 1.1.4][ipz01].

A much stronger hypothetical bound would suffice:

$$
\text{3SAT in }2^{N^{o(1)}}L_{\mathrm{CNF}}^{O(1)}
\quad\Longrightarrow\quad
\mathrm{NP}\subseteq\mathrm{SUBEXP}\subsetneq\mathrm{EXP}.
$$

Indeed, every fixed-degree polynomial reduction preserves this form because $(n^d)^{o(1)}=n^{o(1)}$. The final strict containment follows from the deterministic time hierarchy [Vadhan, Section 2][vadhan07]. The single-algorithm bound displayed here is a sufficient condition; the intersection definition of SUBEXP may use a different algorithm for each $\varepsilon$.

The current exponent $N\log\log N/\sqrt{\log N}=N^{1-o(1)}$ is much larger than $N^{o(1)}$. This compares stated upper-bound guarantees, not lower bounds on every possible SAT algorithm. We are identifying a failure of this inference, **not proving logical independence** between ETH and NP versus EXP.

Faster algorithms can in principle prove this kind of separation: if P = NP, then the known strict inclusion P $\subsetneq$ EXP immediately gives NP $\subsetneq$ EXP. The present bound does not provide such a sufficient class-wide improvement.

## 6. Circuit lower bounds

### 6.1. The qualitative consequence of Williams's theorem

**Provenance: existing theorem applied to the assumed SAT algorithm. Status: draft.**

[Williams, Theorem 6.1][williams10] proves

$$
\neg\mathrm{ETH}
\quad\Longrightarrow\quad
\mathrm{E}^{\mathrm{NP}}\not\subseteq\mathrm{SIZE}(O(n)).
$$

Here $\mathrm{E}^{\mathrm{NP}}$ is deterministic $2^{O(n)}$ time with an NP oracle, and $\mathrm{SIZE}(O(n))$ denotes nonuniform linear-size Boolean circuits over bounded-fan-in AND, OR, and NOT gates. The pinned manuscript records this application as Corollary C.1.

Only the decision guarantee is needed. A circuit with $n$ inputs and $s$ gates has a 3-CNF encoding with $O(n+s)$ variables and clauses. Thus linear-size circuits admit the subexponential SAT algorithm used in Williams's argument. Either general or reported-formal SAT assumption suffices for this qualitative consequence. It is not an NP-versus-EXP separation or a superpolynomial circuit lower bound for NP.

### 6.2. The manuscript's quantitative corollary

**Provenance: source-corollary. Status: draft. Dependency: sat26-sparse and the argument in Appendix C.1.**

[SAT26, Corollary 1.4, p. 3][sat26] states that some language $A\in\mathrm{E}^{\mathrm{NP}}$ and constant $c>0$ satisfy

$$
C_A(n)>c\,n\sqrt{\log n}\qquad\text{for infinitely many }n.
$$

$C_A(n)$ is the minimum number of **noninput gates**, allowing arbitrary Boolean gates of fan-in at most two and unrestricted fan-out. The proof is in Appendix C.1, pp. 51–52. This is an explicitly source-stated conditional corollary; the catalog has not independently verified that proof or its local-reduction ingredients. We do not attribute this sharper quantitative bound to the weaker reported-formalization profile.

<a id="xp-xnlp"></a>

## 7. XP, XNLP, and simultaneous time–space bounds

The SAT assumptions give substantial improvements for some problems, while leaving other algorithmic questions unresolved by the transfers checked here. This section separates unconditional class structure, conditional algorithms, and the additional progress that would suffice for broader consequences. Its scoped review record is in Section 10.

As in the algorithm catalog, write

$$
A(s)=2^{O(s\log\log s/\sqrt{\log s})},\qquad
B(s)=2^{O(s/\sqrt{\log s})},
$$

with bounded logarithms regularized. These are the manuscript's general-density and fixed-density profiles, respectively; $B$ requires the corresponding density or padding argument. The reported-formalization profile remains a separate assumption. Throughout, $L$ is the full original input bit length, including any supplied decomposition, and parameter-dependent functions are computable.

### 7.1. An unconditional boundary: FPT is strictly contained in XP

**Unconditional background, using strongly uniform classes.** Let $L$ denote the full encoded input length. FPT requires a single algorithm with running time $f(k)L^c$, where $f$ is computable and $c$ is a constant independent of $k$. XP permits a computable parameter-dependent exponent, for example $L^{g(k)}+g(k)$. Under these conventions,

$$
\mathrm{FPT}\subsetneq\mathrm{XP}
$$

holds unconditionally; see [Downey, Definition 1 and Section 2][downey12] and the uniform XP definition in [Chen–Grohe, Definition 11][cg06].

The time-hierarchy argument is useful here. A bounded-machine-acceptance problem can have slices simulating arbitrary deterministic polynomial-time machines, with the permitted polynomial degree increasing with $k$, while remaining in XP. If this problem had an FPT algorithm with a fixed polynomial exponent $c$, fixing a sufficiently large parameter would simulate all languages at a larger polynomial degree within degree $c$. The deterministic time hierarchy excludes this. The multiplicative factor $f(k)$ is only a constant on that fixed slice.

Thus the conditional equality $\mathrm{M}[1]=\mathrm{FPT}$ in Section 2 does not erase the outer boundary with XP. In particular, a problem complete for XP under FPT reductions is unconditionally outside FPT. This statement concerns XP-completeness, which must not be substituted for XNLP-completeness. The remaining questions concern particular problems and intermediate classes, not an ETH-based conjecture that FPT and XP differ.

### 7.2. A sufficient transfer condition, stronger than an $L^{o(k)}$ time bound

**Existing transfer principle, applied to the specified SAT assumptions.** [Chen–Flum, Proposition 43][cf08] proves that $2^{o_{\mathrm{eff}}(k\log L)}L^{O(1)}$ time implies FPT. Here the exponent is a single effectively sublinear function of the whole product $k\log L$; their Section 2 defines the required computable convergence rate. This is a sufficient condition, not a characterization asserted here for every FPT problem.

For applying the pinned SAT algorithms, the following concrete version allows a computable change of parameter. Suppose an input of length $L$ and parameter $k$ can be solved using fixed-width SAT queries such that:

- One constant clause width $w$ works for all inputs and parameter values.
- Each query has $N\le a h(k)\log_2(L+2)$ Boolean variables, for a constant $a$ and a computable function $h$. This counts **all** choice, verification, cardinality, and Tseitin variables.
- Query construction, one plus the length of every explicit CNF, the number of queries, and the other computation are bounded by $f(k)(L+2)^c$, after enlarging a computable $f$ and a fixed constant $c$ if needed. Queries may be adaptive.

Then either [sat26-general](ASSUMPTIONS.md#sat26-general) or [sat26-reported-formal](ASSUMPTIONS.md#sat26-reported-formal) yields an FPT algorithm. Only decision is needed: a positive exact SAT count decides a query.

To verify the uniform bound, write the SAT running time as $2^{g(N)}(L_{\mathrm{CNF}}+1)^d$, where $g(N)=o_{\mathrm{eff}}(N)$ and $d$ is constant for the fixed width. Set $H(k)=\max\{1,\lceil a h(k)\rceil\}$. Choose a computable threshold $T(k)\ge1$ for which

$$
N\ge T(k)\quad\Longrightarrow\quad g(N)\le N/H(k).
$$

For such queries, $2^{g(N)}\le 2^{N/H(k)}\le L+2$. For $N<T(k)$, the same factor is at most the computable parameter-only bound

$$
F_0(k)=\max_{0\le s<T(k)}2^{g(s)},
$$

with bounded cases regularized. Thus every query costs at most $(F_0(k)+L+2)f(k)^d(L+2)^{cd}$. Multiplying by the FPT number of calls and including construction gives $F(k)(L+2)^{c'}$ for computable $F$ and a constant $c'$ independent of $k$. Both explicit exponent profiles in the assumption register have the required effective convergence. A possibly enormous $F$ is permitted; this is a tractability statement, not a practical parameter dependence.

This condition must be distinguished from $L^{o(k)}=2^{o(k)\log L}$. For example, $L^{\sqrt{k}}$ has an exponent sublinear in $k$, but that displayed bound cannot be bounded by $F(k)L^c$ with a single constant $c$. More strongly, [Chen–Grohe, the first step of the proof of Lemma 18][cg06] constructs, for every XP problem, an FPT-equivalent reparameterization solvable in $L^{O(\sqrt{k})}$ time. Such a bound therefore does not imply FPT, even for XP-complete problems. We use $2^{o_{\mathrm{eff}}(k\log L)}$ only in the stronger whole-product sense above.

The conditions on the reduction are substantial. An $L^{h(k)}$ construction or query count is not FPT merely because the final SAT call is fast. Counting $h(k)\log L$ witness bits also does not bound the number of variables required to verify the witness in a fixed-width CNF. The polynomial-space SAT guarantee gives an $F_1(k)L^{O(1)}$ space bound for the stated construction; it does not give an $f(k)\log L$ space bound. These are limits of this transfer argument, not impossibility results for other reductions or algorithms.

### 7.3. XNLP: simultaneous nondeterministic time and space

The definitions and hardness facts in this subsection are unconditional. With original input bit length $L$ and parameter $k$, XNLP consists of decision problems solvable nondeterministically with the simultaneous bounds

$$
T\le f(k)L^c,\qquad S\le f(k)\log L,
$$

for a computable $f$ and a constant $c$. It satisfies $\mathrm{XNLP}\subseteq\mathrm{XP}$: there are at most $L^{g(k)}$ configurations, and deterministic reachability through them gives an XP algorithm. See [BGNS24, Sections 2.2–2.4 and Lemma 1][bgns24].

The completeness convention is **parameterized logspace (pl) reduction**: the output parameter is computably bounded by the input parameter, and the reduction uses deterministic space $g(k)+O(\log L)$. An XNLP-hard problem is W[$t$]-hard for every fixed positive $t$ [BGNS24, Lemma 2][bgns24]. This does not assert literal inclusions $\mathrm{W}[t]\subseteq\mathrm{XNLP}$ under ordinary FPT reductions.

The relevant possible collapse is $\mathrm{XNLP}\subseteq\mathrm{FPT}$. The reverse inclusion $\mathrm{FPT}\subseteq\mathrm{XNLP}$ would imply $\mathrm{P}=\mathrm{NL}$ by assigning a constant parameter to polynomial-time problems [BGNS24, Lemma 3][bgns24]. Thus we do not write $\mathrm{FPT}=\mathrm{XNLP}$. If XNLP were contained in FPT, its hardness consequence above would imply $\mathrm{W}[t]=\mathrm{FPT}$ for every fixed $t$.

A workspace bound controls what must be stored at one moment. It does not bound all nondeterministic guesses made during the computation, or all variables needed to describe the computation in a SAT tableau. Consequently, $f(k)\log L$ workspace alone does not supply a fixed-width SAT encoding with $f(k)\log L$ variables. A transfer would have to count all variables, including those recording successive stages and checking their consistency.

### 7.4. A positive example: Log-Pathwidth Clique

**Catalog deduction from the stated SAT assumptions (2026-10-29 JST).** This application concerns decision, the maximum clique size, and reconstruction of a maximum clique. It does not assert novelty or a new completeness classification.

The input is a simple undirected graph $G$ with $n$ explicitly represented vertices, an explicitly supplied valid path decomposition $B_1,\ldots,B_t$, and, for decision, an integer target $r$. For $n\ge1$, let

$$
p=\max_i|B_i|-1,\qquad s=p+1,\qquad
\kappa=\left\lceil\frac{p+1}{\log_2(n+2)}\right\rceil.
$$

Thus $p$ is the width of the **supplied decomposition**, and every bag has at most $p+1$ vertices. Let $L$ be the full encoded input length, including the decomposition; with explicit vertex and bag records, $n,t\le L$. The decomposition can be checked in polynomial time. We do not compute a minimum-width decomposition. The target $r$ is ordinary input, not the parameter.

[BGNS24, Section 4.2][bgns24] uses the parameter $\alpha=\lceil p/\log_2 n\rceil$ for $n\ge2$. Our regularization is an equivalent parameterization: $\alpha\le2\kappa$ and $\kappa\le2\alpha+1$. Inputs with $n=0$ or $n=1$ are answered directly, with maximum clique sizes zero and one respectively. If $p=0$ and $n\ge1$, validity of the decomposition implies that the graph is edgeless, so its maximum clique size is one. Decision targets outside $0\le r\le p+1$ are immediate; the empty clique is allowed.

**Why it suffices to inspect bags.** The indices of bags containing a fixed vertex form an interval. For a clique, any two such intervals intersect, because every edge is present together in a bag. A finite collection of pairwise intersecting intervals has a common index: its largest left endpoint is no larger than its smallest right endpoint. Hence every clique is contained in a single bag. The source makes this observation in the discussion immediately before [BGNS24, Proposition 19, printed p.20][bgns24]. Consequently,

$$
\omega(G)=\max_{1\le i\le t}\omega(G[B_i]).
$$

**The fixed-width encoding for one bag.** For a bag $B$ of size $b\le p+1$, introduce one selection variable $x_v$ per vertex. For every nonedge $uv$ in $G[B]$, add $\neg x_u\lor\neg x_v$. Add the condition $\sum_{v\in B}x_v\ge r$ using the balanced binary adder and comparator in [METHODS, Section 2](METHODS.md). This uses $O(b)$ gates in total; encoding all gate equivalences uses clauses of width at most three. Empty bags and impossible thresholds are handled directly. Including all auxiliary variables, every nontrivial query has

$$
N=O(p+1),\qquad M=O((p+1)^2),\qquad w\le3.
$$

Local variable names give encoded length $O((p+1)^2\log(p+2))$. Constructing all queries costs only a polynomial in $L$. The possibly quadratic clause count is allowed by the general-density assumption; a linear variable count does not assert linear density.

One threshold decision uses at most $t\le L$ SAT calls. The manuscript's general profile therefore gives

$$
A(p+1)L^{O(1)}
=2^{O\!\left((p+1)\log\log(p+1)/\sqrt{\log(p+1)}\right)}L^{O(1)},
$$

with logarithms regularized for bounded values. Independently, the reported-formalization profile gives

$$
2^{O\!\left((p+1)(\log\log(p+1))^2/\sqrt{\log(p+1)}\right)}L^{O(1)}.
$$

These are alternative conditional guarantees, with polynomial space under their respective assumptions. They are not interchangeable quantitative bounds.

**Optimization and a witness.** Binary search over $0,\ldots,p+1$ finds $\omega(G)$ using $O(\log(p+2))$ threshold tests. Locate and retain a bag that admits the optimum, and fix its original selection bits one at a time, retaining a value whenever a SAT query admits an extension with that optimum threshold. At most $p+1$ further calls reconstruct an actual maximum clique in that bag. Altogether there are $O(t\log(p+2)+p+1)$ calls; unit clauses for the fixed bits preserve the displayed encoding bounds. The calls are sequential, so the same time forms and polynomial-space guarantee apply.

**Why this is FPT in the normalized width.** Write either displayed exponential factor as $2^{g(s)}$, where $g(s)=o_{\mathrm{eff}}(s)$. Since $s\le\kappa\log_2(n+2)$, choose a computable threshold $T(\kappa)$ with $g(s)\le s/\kappa$ for all $s\ge T(\kappa)$. In that range,

$$
2^{g(s)}\le2^{s/\kappa}\le n+2\le L+2.
$$

For $s<T(\kappa)$, the exponential factor is bounded by a computable function of $\kappa$ alone. Multiplying by the polynomial construction and query costs gives $F(\kappa)L^{O(1)}$ for decision, optimization, and reconstruction. Thus ordinary single-exponential dependence on the supplied width is replaced here by effective subexponential dependence, which makes this smaller normalized parameter FPT.

This bag-local argument has a precise scope. A clique can occur in several bags, so adding their counts would overcount; no counting aggregation is claimed. [BGNS24, Theorems 17 and 18, printed pp.17–18][bgns24] instead proves Log-Pathwidth Dominating Set and Log-Pathwidth Independent Set XNLP-complete under parameterized logspace reductions. If either of those problems admitted a deterministic $2^{o_{\mathrm{eff}}(p)}L^{O(1)}$ algorithm with the supplied width $p$, the same threshold argument and their completeness would imply $\mathrm{XNLP}\subseteq\mathrm{FPT}$. The catalog's current $A(n)L^{O(1)}$ algorithms for those problems concern the total number of vertices and do not establish an $A(p)L^{O(1)}$ bound. A supplied decomposition may have small width and many bags, so replacing $n$ by $p$ requires a new argument. No separation or logical independence follows from the absence of that argument here.

### 7.5. XP time and small space must hold simultaneously

The **Slice-wise Polynomial Space Conjecture (SPSC)** asserts that an XNLP-complete problem has no deterministic algorithm simultaneously using

$$
T\le L^{f(k)},\qquad S\le g(k)L^c,
$$

where $f,g$ are computable and the constant $c$ is independent of $k$ and $L$. This is the XP-time/FPT-space formulation in [PW16, Conjecture 2 and Corollary 13][pw16]; see also [BGNS24, Conjectures 30–31][bgns24]. The exponent in the space bound must be fixed. A separate XP-time algorithm and a separate FPT-space algorithm do not establish this simultaneous guarantee.

The current SAT assumptions do not establish such a simulation by the following two generic substitutions:

1. **Construct an XP-size formula.** If an explicit reduction produces a formula of length $L'=L^{h(k)}$, a polynomial-space guarantee in that length supplies only $(L')^{O(1)}=L^{O(h(k))}$ space. This displayed bound is XP space; it does not establish $g(k)L^c$ with a fixed $c$. The construction time and SAT running time must also be included.
2. **Construct an FPT-size computation tableau.** Unfolding an XNLP computation of FPT running time can give a fixed-width formula with $N+M\le F(k)L^d$ for a fixed $d$. Polynomial space then becomes FPT space. However, direct substitution gives a running-time guarantee of the form $A(F(k)L^d)F(k)L^{O(1)}$, which does not establish a polynomial dependence on $L$ for each fixed $k$. Thus this route supplies no XP-time guarantee. Even the sparse profile $B(F(k)L^d)$ does not fix this issue.

These are limitations of the displayed guarantees, not lower bounds on every possible encoding or algorithm.

For a concrete comparison, take either Independent Set or Dominating Set on an explicitly represented $n$-vertex graph with a supplied path decomposition of width $p$. Include that decomposition in $L$ and use the regularized parameter from Section 7.4,

$$
\kappa=\left\lceil\frac{p+1}{\log_2(n+2)}\right\rceil.
$$

Both decision problems are XNLP-complete for this parameter, equivalently up to bounded factors and tiny cases to the source's logarithmic pathwidth parameter [BGNS24, Section 4.2, Theorems 17–18][bgns24]; [Linear-XNLP25, Theorem 6][linear-xnlp25]. For **either** problem, the following statements have different strengths:

| Bound for the problem with a supplied decomposition | Space bound | Consequence under parameter $\kappa$ |
| --- | --- | --- |
| Current general-input transfer: $A(n)L^{O(1)}$ | $L^{O(1)}$ | This substitution does not establish XP time or FPT time in $\kappa$; the graph may be large even when $\kappa$ is constant. |
| Hypothetical $2^{O(p)}L^{O(1)}$ time | $p^{O(1)}L^{O(1)}$ | XP time and FPT space in $\kappa$; this would refute SPSC. |
| Hypothetical $2^{o_{\mathrm{eff}}(p)}L^{O(1)}$ time | No additional space premise needed for this implication | FPT in $\kappa$; by completeness, $\mathrm{XNLP}\subseteq\mathrm{FPT}$. |

For the second row, $p\le\kappa\log_2(n+2)$ turns the time bound into $(n+2)^{O(\kappa)}L^{O(1)}$, while the displayed space bound has a polynomial exponent independent of $\kappa$. For the third row, apply the effective-threshold argument of Section 7.2 with $p\le\kappa\log_2(n+2)$; bounded $p$ is absorbed into a computable function of $\kappa$. Completeness transfers the resulting algorithm through pl-reductions. The relationship between normalized pathwidth and simultaneous time–space bounds also appears in [PW16, Theorems 14–15][pw16].

The second and third rows are **sufficient hypothetical breakthroughs**, not algorithms obtained from the present SAT assumptions. In contrast, Section 7.4 actually obtains the effective subexponential dependence on $p+1$ for Clique by restricting the problem to individual bags.

### 7.6. Interpreting the remaining obstacles

There are three distinct kinds of statements here:

- **An unconditional class separation.** Section 7.1's $\mathrm{FPT}\subsetneq\mathrm{XP}$ concerns the full classes. It does not identify a particular W-hard or XNLP-complete problem as being outside FPT.
- **Hardness theorems and conditional barriers.** The cited reduction-based hardness theorems remain valid. Deducing the absence of an algorithm requires the corresponding noncollapse assumption or a time–space conjecture such as SPSC. These assumptions must be stated separately.
- **Limits of the present transfer.** Counting all auxiliary variables, controlling clause width, and obtaining simultaneous time and space bounds remain necessary. Failure to meet those conditions establishes that the proposed route is insufficient; it is not an impossibility theorem for the problem.

Under the pinned SAT assumptions, ETH-dependent lower bounds lose their hypothesis. Their implications remain mathematical theorems, but no longer exclude algorithms on that basis; an algorithm must still be constructed. This distinction applies equally to finer exponents within XP.

Polynomial space for an explicit SAT formula also does not give a logarithmic-space simulation in the original input length. XL and XNL use deterministic and nondeterministic space $f(k)\log L$, respectively, without the additional FPT-time requirement of XNLP [BGNS24, Section 2.2][bgns24]; [PW16, Section 3][pw16]. We establish neither $\mathrm{XNLP}\subseteq\mathrm{XL}$ nor $\mathrm{XL}=\mathrm{XNL}$.

The remaining obstacles are therefore substantial: some concern finding algorithms, and others concern preserving a specified resource bound through a reduction. This discussion does not prove logical independence between the SAT assumptions and any of the unresolved class or space questions.

<a id="sh-lower-bounds"></a>

## 8. Lower bounds under SH and #SH

This section compares lower bounds under explicitly stated hypotheses with the catalog's conditional upper bounds. The source results are from [MHG26][mhg26]; Section 8.4 gives a separately identified catalog deduction about parameter dependence.

### 8.1. SH and #SH are separate lower-bound hypotheses

**Source results, pinned to arXiv:2611.02650v1, November 2, 2026.** The MIT Hardness Group paper [MHG26, Section 2, pp.5–7][mhg26] relates the Satisfiability Hypothesis (SH) to a variable-based hypothesis called Weak ETH in that paper. Algorithms are deterministic unless explicitly stated otherwise. These are additional lower-bound hypotheses, not consequences of the SAT upper-bound assumptions in this catalog. We neither assume SH for the algorithm entries nor treat the paper as verification of the assumed SAT algorithms.

For a CNF with $n$ declared variables, $m$ clauses, and $\operatorname{occ}$ literal occurrences, the paper uses the combinatorial length $\ell=n+m+\operatorname{occ}$. This includes unused declared variables. Our $L$ denotes encoded bit length. In a standard explicit representation, relabeling variables by integers in $\{1,\ldots,n\}$ bounds the naming overhead by $O(\ell\log(\ell+2))$ bits. We keep the two measures distinct; standard logarithmic encoding overhead can be absorbed by decreasing a fixed power saving. A succinctly specified variable universe is not the representation used for this comparison.

SH says that, for every fixed $\varepsilon>0$, arbitrary-width CNF-SAT has no $O(2^{\ell^{1-\varepsilon}})$ algorithm. Weak ETH says that, for every fixed $\varepsilon>0$, 3SAT has no $O(2^{n^{1-\varepsilon}})(n+m)^{O(1)}$ algorithm. The counting hypotheses #SH and Weak #ETH replace decision by exact satisfying-assignment counting. Quantification over all positive constants $\varepsilon$ makes the corresponding formulations with $2^{O(\ell^{1-\varepsilon})}$ or $2^{O(n^{1-\varepsilon})}$ equivalent: constants and polynomial factors are absorbed by reducing $\varepsilon$. It suffices to consider $0<\varepsilon<1$.

[MHG26, Theorem 2.4][mhg26] proves

$$
\mathrm{SH}\iff\text{Weak ETH},\qquad
\#\mathrm{SH}\iff\text{Weak \#ETH}.
$$

SH implies #SH because a positive exact count decides satisfiability; we do not assert the converse. Lemma 2.1 gives the size formulation: for every fixed clause width $d\ge3$, SH is equivalent to excluding $2^{O((n+m)^{1-\varepsilon})}$ time for $d$-SAT for every fixed $\varepsilon>0$, with the analogous statement for #SH and #$d$-SAT. Corollary 2.5 also equates SH with the variable-based Weak $d$-ETH for each fixed $d\ge3$. These statements do not allow $d$ to grow with the input.

The sparsification step needs its quantitative form. For fixed $d\ge3$ and fixed $0<\delta<1$, Lemma 2.2 chooses $\eta=n^{-\delta}$ and produces

$$
t=2^{O(n^{1-\delta})},\qquad
m_i=O(n^{1+C_d\delta})
$$

for a constant $C_d\ge1$. Each output has the same original variables; their satisfying-assignment sets are disjoint, and their union is the original set. Generation takes $2^{O(n^{1-\delta})}(n+m)^{O(1)}$ time, so the counts may be added. Choosing $\delta$ sufficiently small makes both $1-\delta<1$ and $(1+C_d\delta)(1-\varepsilon)<1$, yielding the equivalence. Keeping $\eta$ fixed would supply only a $2^{O(n)}$ branching guarantee, insufficient for this fixed power saving. Here $\eta$ decreases with $n$, while $C_d$ depends only on the fixed width. **This does not guarantee constant clause density.** It therefore does not justify applying the catalog's fixed-density $B(n)$ profile to these outputs.

### 8.2. Transferring a power lower bound: the reduction and the measure

**Source theorem and source-listed examples.** [MHG26, Theorem 3.1, p.7][mhg26] allows a many-one reduction from 3SAT of source size $s=n+m$ to a problem $\Pi$ with target parameter $K$. Suppose that, for fixed constants $0<\alpha<1$ and $b>0$,

$$
T_{\rm red}(s)=2^{O(s^\alpha)},\qquad K\le s^{b+o(1)}.
$$

Then SH rules out a $2^{O(K^{1/b-\varepsilon})}L^{O(1)}$ algorithm for $\Pi$, for every fixed $\varepsilon>0$. Here $L$ is the full target bit length, not $K$. Polynomial-time reductions satisfy the time requirement for any fixed positive $\alpha<1$; the theorem also permits the stated slower reductions. Polylogarithmic factors in the parameter blowup fit the $o(1)$ term.

The proof accounts for the polynomial factor in $L$. The reduction can output only $L\le2^{O(s^\alpha)}$ bits. After restricting to $0<\varepsilon<1/b$, substituting the parameter bound into a hypothetical algorithm and adding construction time gives

$$
\begin{aligned}
T(s)&\le 2^{O(s^\alpha)}+
2^{O(s^{1-b\varepsilon+o(1)})}\,2^{O(s^\alpha)}\\
&=2^{O(s^{\max\{\alpha,1-b\varepsilon\}+o(1)})}.
\end{aligned}
$$

The maximum is strictly below one. The result contradicts the size formulation of SH in Lemma 2.1, after decreasing the fixed power saving if needed. Ignoring the output length would miss a required part of this argument.

The following are selected **decision-problem** rows of [MHG26, Table 1, p.4][mhg26]. Every prohibited time has a factor $L^{O(1)}$, and each exclusion holds for every fixed $\varepsilon>0$ under SH. These are source-reported applications; this update has not independently re-audited every cited original reduction.

| Problem | Target measure | Blowup exponent $b$ used | Time excluded under SH |
| --- | --- | --- | --- |
| Vertex Cover | Solution budget $k$ | $1$ | $2^{O(k^{1-\varepsilon})}L^{O(1)}$ |
| Planar Vertex Cover | Solution budget $k$ | $2$ | $2^{O(k^{1/2-\varepsilon})}L^{O(1)}$ |
| Vertex Cover; Independent Set; 3-Coloring | Number of vertices $n$ | $1$ | $2^{O(n^{1-\varepsilon})}L^{O(1)}$ |
| Independent Set | Rank-width $k$ | $1/2$ | $2^{O(k^{2-\varepsilon})}L^{O(1)}$ |
| $k\times k$ Clique | Number of rows $k$ in a graph on $k^2$ vertices | $1$ | $2^{O(k^{1-\varepsilon})}L^{O(1)}$ |

The rank-width row uses a reduction with $\alpha=b=1/2$, including the removal of weights discussed in Table 1's footnote; the subexponential reduction-time allowance matters. The $k\times k$ Clique row has the stronger relation $k\log k=O(s)$, which still fits $b=1$ here. These measures cannot be interchanged: the rank-width statement is not a vertex-count statement, and the solution budget for Vertex Cover is not its logarithmically normalized parameter. The table is not a counting lower-bound table.

The reduction direction also matters. These lower bounds use $\text{3SAT}\to\Pi$. The catalog's upper bounds use $\Pi\to\text{fixed-width SAT}$. A size bound for one direction does not supply a size bound for the other.

### 8.3. Comparison with the catalog: sublinear exponents and class questions

The SH bounds above do not exclude the catalog's displayed profiles

$$
A(k)=2^{O(k\log\log k/\sqrt{\log k})},\qquad
B(k)=2^{O(k/\sqrt{\log k})}.
$$

Both displayed exponent functions are $o(k)$ but $k^{1-o(1)}$. For every fixed $\varepsilon>0$,

$$
\frac{k/\sqrt{\log k}}{k^{1-\varepsilon}}
=\frac{k^\varepsilon}{\sqrt{\log k}}\longrightarrow\infty.
$$

Thus neither guarantee establishes the fixed power saving prohibited by a $2^{O(k^{1-\varepsilon})}$ lower bound. The reported-formal profile, with another $\log\log k$ factor, has the same property. This compares upper-bound guarantees; it does not infer an actual running-time lower bound from a displayed upper bound.

For ordinary Vertex Cover with solution budget $k$, the catalog's conditional $A(k)L^{O(1)}$ algorithm remains an upper-bound consequence of its named SAT premise. Separately, SH excludes $2^{O(k^{1-\varepsilon})}L^{O(1)}$ for every fixed $\varepsilon>0$. These bounds do not conflict. The current Vertex Cover encoding has $O(k)$ variables but $O(k^2)$ clauses, so this comparison does not upgrade it to the sparse $B(k)$ profile. The planar lower bound has a different exponent and must retain the planar restriction.

Some historical precision is lost. [MHG26, Section 3, pp.7–8][mhg26] contrasts the old ETH exclusion of $2^{o(k\log k)}L^{O(1)}$ for $k\times k$ Clique with the SH exclusion of $2^{O(k^{1-\varepsilon})}L^{O(1)}$. A hypothetical $2^{O(k)}L^{O(1)}$ algorithm, through the cited $k\log k=O(s)$ reduction, would give only $2^{O(s/\log s)}$ time for SAT, which is not a fixed power saving. The stated SH transfer does not recover the former exclusion; the paper discusses a separate $k\times k$ Clique Hypothesis. The row parameter here already permits enumeration of $k^k$ choices, hence an unconditional FPT algorithm. It is not ordinary Clique parameterized by its requested size on unrestricted-size graphs.

A power lower bound also does not exclude every FPT dependence. FPT permits $f(k)L^c$ for any computable $f$ and fixed $c$; for example, $f(k)=2^{2^k}$ is allowed. Excluding the particular functions in Table 1 therefore does not establish $\mathrm{FPT}\ne\mathrm{W}[1]$, $\mathrm{FPT}\ne\mathrm{W}[2]$, or $\mathrm{XNLP}\not\subseteq\mathrm{FPT}$. The catalog's conditional $\mathrm{FPT}=\mathrm{M}[1]$ in Section 2 and the unconditional $\mathrm{FPT}\subsetneq\mathrm{XP}$ in Section 7.1 retain their stated premises. W-hardness and XNLP-hardness reductions likewise remain valid. This describes what the cited bounds establish; it is not a proof of logical independence between SH and any class equality.

### 8.4. A catalog deduction: mini-3SAT is FPT, but SH excludes a bounded-power exponential dependence

**Catalog deduction, not a theorem stated in MHG26.** Consider exactly the variable-mini-3SAT problem from Section 2 and [CG06, Definition 13 and Theorem 14][cg06]. Its input, parameter, and full bit length are

$$
(F,1^B),\qquad B\ge\max\{2,|F|_{\rm bits}\},\qquad
\kappa=\left\lceil\frac{n}{\log_2 B}\right\rceil,\qquad
L'=\Theta(|F|_{\rm bits}+B),
$$

where $F$ is a 3-CNF on $n$ variables. The question is whether $F$ is satisfiable. The padding is **unary**, and generating or reading it costs time. Either of the catalog's general or reported-formal SAT assumptions makes this decision problem FPT, by Section 2's effective-threshold argument. For clarity, write the assumed exponential factor as $2^{n\rho(n)}$, where $\rho(n)\to0$ effectively; the other costs are polynomial in the padded input. For $\kappa\ge1$, choose a computable $T(\kappa)$ such that $\rho(n)\le1/\kappa$ for $n\ge T(\kappa)$. In that range $2^{n\rho(n)}\le2^{n/\kappa}\le B$. Below the threshold, the exponential factor is bounded by a computable function of $\kappa$ alone. The zero-variable case is direct. Including the padding read cost gives a single FPT algorithm with a polynomial exponent independent of $\kappa$; this argument supplies no small bound on that parameter-only function.

Under the separate hypothesis SH, however, for **every fixed constant $c>0$** this problem has no algorithm with time

$$
2^{O(\kappa^c)}(L')^{O(1)}.
$$

This specifically excludes a bounded polynomial power of the parameter in the exponential, while allowing the possibility of other computable FPT dependences under the SAT assumptions. The proof below uses the size formulation of SH in [MHG26, Lemma 2.1][mhg26]. It does not use a counting-class collapse or assert novelty.

Suppose such an algorithm exists for some fixed $c>0$. Its hidden constants and the polynomial degree in $L'$ are fixed independently of $\kappa$ and the input length; they may depend on the chosen algorithm and $c$. Take an arbitrary 3SAT instance $F$ and put $s=n+m$. Normalize variable names to $1,\ldots,n$ in a standard explicit encoding, so $|F|_{\rm bits}=O(s\log(s+2))$. This renaming preserves satisfiability, the declared variable count, and the clause count. Zero-variable formulas and bounded values of $s$ can be decided directly. Choose a fixed integer $d\ge\max\{1,c\}$ and set

$$
a=\frac{d}{d+1},\qquad
q=\left\lceil s^{d/(d+1)}\right\rceil,\qquad
B=2^q.
$$

The use of an integer $d$ avoids any need to compute an arbitrary real exponent $c$: $q$ is the least integer with $q^{d+1}\ge s^d$ and is computable by integer arithmetic. For all sufficiently large $s$, $B\ge\max\{2,|F|_{\rm bits}\}$, so $(F,1^B)$ is a valid instance of the same padded problem. The exceptional range is bounded by a constant depending only on $d$ and the encoding and is handled directly, rather than changing the parameter definition.

Actually writing the unary padding takes

$$
2^{O(s^a)}\text{ time},\qquad L'=\Theta(B)=2^{O(s^a)}.
$$

The output parameter obeys

$$
\kappa=\left\lceil\frac{n}{q}\right\rceil
\le 1+s^{1/(d+1)},\qquad
\kappa^c=O(s^{c/(d+1)})=O(s^a).
$$

The assumed mini-3SAT algorithm, including its fixed polynomial factor in $L'$, and the padding construction therefore give a 3SAT algorithm with total time

$$
2^{O(s^a)}+
2^{O(s^{c/(d+1)})}(L')^{O(1)}
=2^{O(s^{d/(d+1)})}.
$$

Since $d/(d+1)<1$, this contradicts SH's size formulation. The reasoning applies to each fixed $c$, proving the claim. The padding construction is itself subexponential, not polynomial in the source length; Theorem 3.1 explicitly permits such reductions, and the displayed calculation accounts for their cost.

Thus “some computable $f(\kappa)$ yields FPT” and “$2^{O(\kappa^c)}$ suffices for a fixed $c$” are different claims. This deduction does **not** establish a double-exponential lower bound or a pointwise lower bound on every possible parameter function. It concerns the specified variable measure and unary-padded problem; dropping padding changes the problem, and transferring the quantitative claim to other complete problems requires control of their parameter blowup, not merely an arbitrary FPT reduction.

### 8.5. Counting, approximation, and randomized variants

**Counting requires its own hypothesis and reduction.** SH implies #SH: an exact count decides satisfiability by testing whether it is positive. No converse is asserted. Under #SH, [MHG26, Corollary 5.1, p.9][mhg26] excludes, for every fixed $\varepsilon>0$, an $O(2^{(n+m)^{1-\varepsilon}})$ algorithm for #2SAT with $n$ variables and $m$ clauses, even on constant-degree formulas. The proof uses a linear-size reduction from #3SAT to two #2SAT instances whose **exact counts are subtracted**. The counts have polynomially many bits. Testing either auxiliary formula for satisfiability does not replace this subtraction.

This also clarifies attribution in the catalog. Optional markers for falsified clauses and the even-minus-odd identity already appear in [BDGH26, Proposition 2.1 and Equation (3.1), PDF p.4][bdgh26]. Its Theorem 3.8 (PDF p.7) further reaches width two using additional cancellation. [METHODS, Section 9](METHODS.md) retains the explicit width-three gate construction and its problem-specific variable accounting. The added citation records prior art; it changes neither those encodings nor their conditional upper bounds.

**Approximation needs a gap reduction.** Under SH, [MHG26, Corollary 4.1, p.8][mhg26] gives a fixed $0<\rho<1$ such that, for every fixed $\varepsilon>0$, no $O(2^{m^{1-\varepsilon}})$ algorithm distinguishes a satisfiable 3CNF from one in which at most $(1-\rho)m$ clauses can be satisfied. Here $m$ is the **number of clauses**. Consequently, the same time bound is excluded for every fixed approximation ratio $1\le r<1/(1-\rho)$ for Max-3SAT. This uses an existing nearly linear PCP gap reduction; the paper credits the earlier Weak-ETH formulation to Manurangsi. It does not exclude every $2^{o(m)}$ algorithm.

**Randomized bounds use randomized hypotheses.** [MHG26, Section 6, Theorem 6.1(b)–(c), pp.9–10][mhg26] gives the corresponding bounded-error results under **rSH** for the decision/gap statements and **r#SH** for the counting statement. Success means probability at least $2/3$ on each input. In r#SH, success is outputting the **exact integer count**, not an approximation to it. For the two-query reduction, constant amplification and a union bound make both counts, hence their difference, correct with probability at least $2/3$. The deterministic SH/#SH statements alone are not asserted to exclude these randomized algorithms.

<a id="euclidean-tsp"></a>

### 8.6. Exact Euclidean TSP: the computation model and a squared-distance example

Fix an integer $d\ge2$ and put $\alpha=1-1/d$. Let $n$ be the number of distinct points; $L$ denotes the full bit length when coordinates and a decision threshold are encoded. Small instances are handled directly. The existing exact Euclidean TSP algorithm takes $2^{O(n^\alpha)}$ time in a **real-RAM with square roots and unit-cost exact distance addition and comparison**; see [DBBKK23, the model discussion on p.742 and Lemma 3.3, pp.755–757][dbbkk23]. This is a source upper bound, independent of this catalog's SAT assumptions.

**SH lower bound.** [MHG26 v1, Table 1, p.4, and Theorem 3.1, p.7][mhg26] excludes deterministic $2^{O(n^{\alpha-\varepsilon})}L^{O(1)}$ time for every fixed $0<\varepsilon<\alpha$ under SH. The reduction explains both the measure and the finite encoding. Start from 3SAT of size $s=n_0+m_0$. Splitting occurrences and imposing binary implication clauses in a directed cycle gives a bounded-occurrence formula of size $O(s)$. This uses the linear construction in [DBBKMZ20, Proposition 3.1, p.1310][dbbkmz20], without importing its ETH sparsification step. Clauses of size two are allowed.

The induced-grid construction and its TSP conversion [DBBKMZ20, Theorem 4.7 and Corollary 4.8, pp.1326–1328][dbbkmz20] produce

$$
n=O(s^b),\qquad b=\frac{d}{d-1},\qquad b\alpha=1.
$$

The integer coordinates have polynomial magnitude in $s$, hence $O(\log(s+2))$ bits each, and $L=O(n\log(s+2))$. For $d=2$ the construction fits an $O(s)\times O(s)$ grid; higher dimensions use cube wiring with side $O(s^{1/(d-1)})$. Every distance between distinct points is at least one, with equality precisely on grid edges. Therefore the grid graph is Hamiltonian exactly when the points admit a tour of length at most the integer threshold $n$. An optimal-tour algorithm also decides this by checking whether all returned edges have squared length one; comparing general sums of square roots is unnecessary for this reduction.

A hypothetical algorithm in the prohibited time would solve 3SAT in

$$
2^{O(s^{b(\alpha-\varepsilon)})}s^{O(1)}
=2^{O(s^{1-b\varepsilon})}s^{O(1)},
$$

contradicting SH's size formulation. These are deterministic reductions. Excluding bounded-error randomized algorithms instead requires rSH [MHG26 v1, Theorem 6.1(b)][mhg26].

The ordinary bit-model lower bound and the real-RAM upper bound must retain their model labels. Short integer hard instances do not supply a general efficient bit simulation of exact real arithmetic. Accordingly, we do not combine them into an unqualified bit-model power-index equality for true Euclidean lengths.

**A separate finite-bit example.** Consider instead minimizing the sum of **squared** distances on integer points with coordinates bounded by $n^C$, for a fixed sufficiently large constant $C$. Compute $D_{ij}=\|p_i-p_j\|_2^2$ internally in polynomial time. [DBBKK23, Section 4 and Theorem 4.1, p.757; Corollary 4.2, p.759][dbbkk23] supplies the $2^{O(n^\alpha)}$ Word-RAM algorithm for this case. Costs and tour sums have $O(\log n)$ bits, giving only polynomial bit overhead. The same grid reduction and threshold $n$ work for squared costs. Its coordinates fit this restricted input class: each active variable of the split formula has its own gadget, so the polynomial coordinate bound also holds in $n$. Thus SH gives the same exclusion for this different optimization problem. Squaring distances need not preserve the optimum Euclidean tour.

For this coordinate-input squared-distance problem, define the point-count power index as the infimum of $\beta>0$ admitting deterministic $2^{O(n^\beta)}L^{O(1)}$ time. The upper bound and SH lower bound give this infimum **exactly $\alpha$**. The usual bit-length infimum agrees because the explicit coordinate encoding satisfies $L=n^{1+o(1)}$; the dense matrix $D$ is computed, not part of that input. This identifies an infimum of powers, not a tight constant in the exponent: a hypothetical $2^{O(n^\alpha/\log n)}$ algorithm would still have the same power index.

<a id="euclidean-tsp-sat-transfer"></a>

### 8.7. What a SAT transfer would have to improve

**An unresolved route, with a sufficient encoding target.** Let $\alpha=1-1/d$ for a fixed $d\ge2$, and keep the point count $n$ separate from the input bit length $L$. The conditional SAT profiles are algorithms on finite Boolean encodings. Before comparing their bit complexity with the geometric upper bound, an application must specify its exact cost representation and computational model. In particular, rounding Euclidean edge lengths does not automatically preserve the order of tour-length sums, and optimizing squared distances is a different objective.

The requirement for a logarithmic improvement is less restrictive than $N=o(n^\alpha)$. Suppose a chosen finite-input problem has an exact reduction to fixed-width CNF, with all auxiliary variables included, such that

$$
N=O(n^\alpha),\qquad M\le L^{O(1)},
$$

and constructing the queries and reconstructing the requested output take $L^{O(1)}$ time, with at most $L^{O(1)}$ calls and $L^{O(1)}$ bits in each encoded query. Then the general-density SAT profile gives

$$
A(N)L^{O(1)}
=2^{O(n^\alpha\log\log n/\sqrt{\log n})}L^{O(1)}
=2^{o(n^\alpha)}L^{O(1)}.
$$

The reported-formal profile also gives a sub-$n^\alpha$ exponent, with $(\log\log n)^2$ in the numerator. The sparse profile would give $2^{O(n^\alpha/\sqrt{\log n})}L^{O(1)}$ if the additional condition $N+M=O(n^\alpha)$ were established. These are sufficient substitutions, not completed Euclidean-TSP algorithms. If $L$ is polynomial in $n$, its polynomial factor can also be absorbed into $2^{o(n^\alpha)}$; with unrestricted coordinate bit lengths it must remain explicit. For optimization, numerical thresholds and the number and bit cost of search/reconstruction calls must satisfy the same budget.

A direct representation with one Boolean choice per edge of the complete graph already has $\binom{n}{2}$ such variables before connectivity and arithmetic are encoded. Local degree-two conditions alone specify a 2-factor, which can have several cycles. Those observations identify why this direct approach has not produced the desired transfer; they are not lower bounds on all possible encodings. A small geometric separator or a compact dynamic-programming boundary state also does not by itself give a small CNF for the whole optimization problem. The next target is to control connectivity, boundary completion costs, and every arithmetic variable together. The [candidate record](CANDIDATES.md#euclidean-tsp-improving-the-exact-exponent-via-sat) keeps this route separate from the established geometric upper bound.

The SH exclusion in Section 8.6 leaves these logarithmic savings open. It excludes every fixed power $n^{\alpha-\eta}$ in the exponent, whereas $n^\alpha/\sqrt{\log n}$ and $n^\alpha\log\log n/\sqrt{\log n}$ are $n^{\alpha-o(1)}$. This is precisely the distinction between determining a power index and determining the exponent up to constant factors.

<a id="euclidean-tsp-approximation"></a>

### 8.8. Euclidean TSP approximation: a power lower bound under SH

**Published bounds and a separate catalog deduction.** For each fixed integer $d\ge2$, [KNW25, Theorem 1.1, pp.42:2–3][knw25] gives a randomized $(1+\varepsilon)$-approximation scheme for Euclidean TSP on $N$ points in $\mathbb R^d$ with time

$$
2^{O_d((1/\varepsilon)^{d-1})}N+
\operatorname{poly}_d(1/\varepsilon)N\log N.
$$

[MZ25, Theorem 1, arXiv v2][mz25] improves this to $2^{O_d((1/\varepsilon)^{d-1})}N$ in a **real-RAM model with atomic floor or mod operations**. Both statements fix $d$; their constants need not remain bounded when $d$ grows. These geometric operation bounds must retain their computational models when compared with bit complexity.

KNW25 also excludes $2^{o((1/\varepsilon)^{d-1})}N^{O(1)}$ time under Gap-ETH. Its Section 6 states Gap-ETH using constants $\rho,\gamma>0$ and exclusion of $2^{\gamma q}$ time for distinguishing satisfiable 3CNFs with $q$ clauses from those with at least $\rho q$ unsatisfied clauses under every assignment. Under the catalog's subexponential fixed-width SAT premise, removing unused variables and normalizing their names gives at most $3q$ variables and polynomial encoding length, so exact SAT distinguishes these cases in $2^{o(q)}$ time; the former Gap-ETH premise is then unavailable, while SH remains a separate hypothesis. The following weaker exclusion follows from **SH** by combining existing reductions; it is a catalog deduction, not a theorem attributed to KNW25 or MHG26.

**Claim.** For every fixed $d\ge2$ and $0<\eta<d-1$, SH rules out a deterministic, uniformly applicable, **tour-returning** $(1+\varepsilon)$-approximation algorithm with bit-operation time

$$
2^{O((1/\varepsilon)^{d-1-\eta})}L^{O(1)},
$$

where $0<\varepsilon<1$ is supplied as a rational number and $L$ is the full encoded input length. The exclusion already holds on the integer-coordinate instances below. The same bounded-error exclusion uses **rSH**. A geometric-model algorithm inherits this conclusion when its computation on this family admits a fixed polynomial overhead in bit operations.

**Preserving the gap before the geometric reduction.** By [MHG26, Corollary 4.1, p.8][mhg26], SH excludes every fixed power saving $2^{O(q^{1-\zeta})}$, $0<\zeta<1$, for a suitable constant-gap 3SAT problem. Use the occurrence-copy and implication-amplifier construction in [Pap94, pp.315–318][pap94], also cited by KNW25's Corollary 6.1. It deterministically produces a formula $F$ with $u$ variables and $m=O(q)$ clauses, each variable occurring at most three times and each clause containing at most three literals. Remove unused variables; then $m=\Theta(u)$.

The specific construction preserves perfect completeness: a satisfying source assignment extends by assigning every copy and amplifier variable its source value. Conversely, majority rounding of each variable's copies gains at least as many satisfied implication clauses as it loses original clauses. Thus the number of violated source clauses after rounding is at most the number violated in the output. Linear size therefore preserves a constant unsatisfied fraction, say a fixed rational $\delta>0$. These properties concern the actual construction; an arbitrary L-reduction need not preserve perfect completeness. Ordinary SAT sparsification is not used here.

**The point set and its decoding.** [KNW25, Section 6.1, Theorem 6.2, pp.42:29–31][knw25] constructs, in polynomial time, an integer point set $P$ such that

$$
N=|P|=O(u^{d/(d-1)}),\qquad
F\text{ satisfiable}\Longrightarrow\operatorname{OPT}(P)=N.
$$

A tour of length at most $(1+\varepsilon)N$ yields an assignment violating at most $90\varepsilon N$ clauses of $F$. Set

$$
\varepsilon=\min\left\{\frac12,\frac{\delta m}{180N}\right\}.
$$

In the satisfiable case a successful approximation therefore decodes to at most $\delta m/2$ violated clauses; in the gap case every assignment violates at least $\delta m$. The decoder and this integer clause-count comparison decide the promise problem.

This procedure does not need an exact comparison of sums of square roots. Shortcut a returned walk to the visit order of the input points, then test whether each edge has squared Euclidean length one using integer arithmetic. For a short tour, at most $\varepsilon N/(\sqrt2-1)$ edges are nonunit. Mark structures incident to those edges as damaged and use KNW25's unit-edge gadget decoding on the remaining structures. An edge affects at most four structures, a structure at most three variables, and a variable at most three clauses; hence the loss is below $90\varepsilon N$. The decoder extends the remaining partial assignment arbitrarily. No short-tour guarantee is needed in the gap case, because every resulting assignment violates the promised number of clauses.

**Substituting the sizes.** The construction has polynomial encoded length in $q$, and

$$
\frac1\varepsilon=O(u^{1/(d-1)})=O(q^{1/(d-1)}).
$$

The hypothetical approximation algorithm, construction, and decoding would consequently solve the gap problem in

$$
2^{O(q^{1-\eta/(d-1)})}q^{O(1)},
$$

contradicting Corollary 4.1. The randomized version follows from [MHG26, Theorem 6.1, pp.9–10][mhg26]: deterministic construction and decoding preserve the approximation algorithm's success probability.

This excludes a **fixed power improvement** in the precision exponent. It does not recover the full Gap-ETH exclusion of every little-$o$ improvement; division of $(1/\varepsilon)^{d-1}$ by a logarithmic factor is not excluded by this deduction. For any fixed $\varepsilon>0$, the cited approximation schemes remain polynomial in $N$. The lower bound concerns their uniform dependence as the requested error decreases. It neither supplies a faster approximation scheme from the catalog's SAT assumptions nor claims that SH follows from those assumptions.

## 9. Primary sources and locations

Full bibliographic metadata also appears in the [shared source register](ASSUMPTIONS.md#source-register). The locators below identify the statements used in this note.

| Reference | Version and locator |
| --- | --- |
| [SAT26: OpenAI, The Exponential Time Hypothesis is False][sat26] | October 25, 2026 revision, Git commit 42907c9e999cc00d6abe7a50bfc1023250edd1b9; Theorem 1.1 and reduction warning (p. 2); Corollary 1.4 (p. 3); Sections 1.1.1–1.1.2; Appendix C.1 (pp. 51–52). |
| [FG04: Flum–Grohe, Parameterized Complexity and Subexponential Time][fg04] | Bulletin of the EATCS 84 (2004), 71–100; Definition 4.2, Corollary 4.3, Theorem 4.4; Theorem 5.3, Corollaries 5.6, 5.8, 5.9; Proposition 5.10 and following discussion; Section 7. |
| [CG06: Chen–Grohe, An Isomorphism between Subexponential and Parameterized Complexity Theory][cg06] | ECCC TR06-011 (2006); Section 2.1; Definitions 11 and 13 (printed p.7), Theorem 14 (p.8), first step of the proof of Lemma 18 (p.9). Numbering follows this report. |
| [M08: Müller, Parameterized Randomization][mueller08] | November 2008 dissertation; Example 3.2.17 (printed pp. 125–126); Appendix A.2 (p. 195). |
| [DF95: Downey–Fellows, Fixed-Parameter Tractability and Completeness II][df95] | Author-hosted article; Introduction (Dominating Set), Corollary 3.2 (Clique). |
| [Marx10: Can You Beat Treewidth?][marx10] | Theory of Computing 6 (2010), 85–112; Theorem 1.5, p. 89. |
| [IPZ01: Which Problems Have Strongly Exponential Complexity?][ipz01] | JCSS 63(4) (2001), 512–530; Sections 1.1.1–1.1.4. |
| [Vadhan07: Basic Derandomization Techniques][vadhan07] | CS225 Lecture 5, February 15, 2007; Section 2, p. 2, Definition 1 and the following hierarchy statement. |
| [Williams10: Improving Exhaustive Search Implies Superpolynomial Lower Bounds][williams10] | Author full version dated May 4, 2010; Theorem 6.1, printed pp. 20–21 (PDF pp. 21–22); journal version SICOMP 42(3) (2013), 1218–1244. |
| [Downey12: A Basic Parameterized Complexity Primer][downey12] | Author-hosted 38-page version of the 2012 chapter; Definition 1 (PDF p.5) and Section 2 (PDF p.8). Strongly uniform FPT and the unconditional strict inclusion FPT ⊊ XP. |
| [CF08: Chen–Flum, Subexponential Time and Fixed-Parameter Tractability: Exploiting the Miniaturization Mapping][cf08] | Author preprint dated August 20, 2008; Section 2 (printed p.4), Proposition 43 (pp.26–27). Effective little-o and the FPT consequence of effective subexponential time in k log L. |
| [BGNS24: Bodlaender–Groenland–Nederlof–Swennenhuis, Parameterized problems complete for nondeterministic FPT time and logarithmic space][bgns24] | Information and Computation 300 (2024), 105195; Sections 2.2–2.3 (printed p.4), Section 2.4, Lemmas 1–3 (p.5); Section 4.2, Theorems 17–18 (pp.17–18), Clique discussion before Proposition 19 (p.20). Section 5.1, Conjectures 30–31 (p.31). Journal numbering; the repository PDF adds one cover page. |
| [Linear-XNLP25: Bodlaender–Groenland–Jacob–Jaffke–Lima, XNLP-Completeness for Parameterized Problems on Graphs with a Linear Structure][linear-xnlp25] | Algorithmica 87 (2025), 465–506; first online November 4, 2024. Introduction, Conjecture 1 and Footnote 2; Theorem 6; Sections 3.1–3.2. |
| [PW16: Pilipczuk–Wrochna, On Space Efficiency of Algorithms Working on Structural Decompositions of Graphs][pw16] | STACS 2016, LIPIcs 47, Article 57. Conjecture 2 (printed p.57:3); Section 3, Theorem 12, Corollary 13, Theorems 14–15 (pp.57:8–57:9). Numbering follows the STACS version. |
| [MHG26: MIT Hardness Group et al., ETH is Dead, Long Live SH][mhg26] | arXiv:2611.02650v1, November 2, 2026, 13 pages. Size conventions, footnotes 1–2 on pp.1–2 and Section 2 on p.5; Table 1, p.4; Lemmas 2.1–2.2, pp.5–6; Theorem 2.4, Corollary 2.5, Theorem 3.1, p.7; logarithmic-factor limitation, pp.7–8; Corollary 4.1, p.8; Corollary 5.1, p.9; Theorem 6.1, pp.9–10. Section 8.4's padding argument is a catalog deduction, not a theorem attributed to this source. |
| [BDGH26: Bannach–Demaine–Gomez–Hecher, A Novel Reduction from #SAT to #2SAT Based on Symmetry: Simply Drop the Large Clauses][bdgh26] | SOSA 2026, pp.254–265; DOI 10.1137/1.9781611978964.19. Author-hosted 12-page proceedings PDF: Section 2.1, Proposition 2.1 and Section 3, Equation (3.1), p.4; Sections 3.1–3.3 and Theorem 3.8, pp.5–7. Prior marker/parity mechanism; its width-two strengthening is distinguished from the catalog's retained width-three implementation. |

| [DBBKMZ20: de Berg–Bodlaender–Kisfaludi-Bak–Marx–van der Zanden, A Framework for Exponential-Time-Hypothesis–Tight Algorithms and Lower Bounds in Geometric Intersection Graphs][dbbkmz20] | SICOMP 49(6) (2020), 1291–1331; DOI 10.1137/20M1320870. Proposition 3.1, p.1310 (linear occurrence splitting); Theorem 3.3, p.1313 (cube wiring); Theorem 4.7 and Corollary 4.8, pp.1326–1328 (induced integer grids and exact TSP). The hosted PDF adds one cover page. This source states the historical ETH lower bound; the SH transfer is separately attributed to MHG26. |
| [DBBKK23: de Berg–Bodlaender–Kisfaludi-Bak–Kolay, An ETH-Tight Exact Algorithm for Euclidean TSP][dbbkk23] | SICOMP 52(3) (2023), 740–760; DOI 10.1137/22M1469122. Model discussion, p.742; Lemma 3.3, pp.755–757; Section 4 and Theorem 4.1, p.757; Corollary 4.2, p.759. The hosted PDF adds one cover page. Separate real-RAM exact lengths from Word-RAM monotone distance costs. Section 8.6's squared-distance power-index equality is a catalog deduction. |
| [KNW25: Kisfaludi-Bak–Nederlof–Węgrzycki, A Gap-ETH-Tight Approximation Scheme for Euclidean TSP][knw25] | JACM 72(6), Article 42 (November 2025), 42:1–42:48; DOI 10.1145/3766548. Theorem 1.1, pp.42:2–3; Section 6 and Corollary 6.1, p.42:29; Theorem 6.2, Observation 6.3, and the tour-to-assignment decoding, pp.42:29–31. [Published PDF][knw25-pdf]. Section 8.8's SH/rSH precision lower bound is a separate catalog deduction. |
| [MZ25: Mömke–Zhou, A Linear Time Gap-ETH-Tight Approximation Scheme for Euclidean TSP][mz25] | arXiv:2411.02585v2, April 3, 2025; Theorem 1 and model remark, printed p.1 (PDF p.2); Section 1.2.1. This version covers every fixed dimension, and uses a real-RAM with atomic floor or mod. |
| [Pap94: Papadimitriou, Computational Complexity][pap94] | Addison-Wesley, 1994, ISBN 978-0-201-53082-7; inspected reprint with corrections, August 1995. Section 13.2, pp.315–318: Definition 13.6, occurrence-copy/implication construction and majority rounding, Lemma 13.2′, Theorem 13.10. The construction is linear, deterministic, and preserves perfect completeness and a constant gap. The link is a bibliographic record. |

## 10. Scoped review records

### 10.1. October 29 review of Section 7

This historical record identifies the version in commit [e67c6c0](https://github.com/ono-work/sat-algorithm-consequences/commit/e67c6c041749c12c60777cb7bd9d821b2e651aa3). In that version, the bibliography was Section 8 and reviews were Section 9. The November 7 edition changes Section 7's review-section reference from 9 to 10; its mathematical text is unchanged.

- **Date:** 2026-10-29 (JST).
- **Status and reviewer:** `ai-audited` for Section 7 only; reviewer type AI, independent Codex agent `transfer_audit`.
- **Scope:** the English and Japanese Section 7, including class definitions and reduction conventions, the effective-threshold transfer, all-variable encoding counts and the supplied-width Clique algorithm, optimization and witness calls, normalized-parameter equivalence, the simultaneous time–space implications, and their primary-source locators in Section 8 and the shared source register. No substantive mathematical or translation errors were identified in this review.
- **Limits:** this does not record human verification, verification of the assumed SAT theorem, or a renewed audit of Sections 2–6. The note's overall status remains `draft`. Mechanical generation and preservation checks are separate from this mathematical review.

The exact reviewed Section 7 in each file **at that commit** is the UTF-8 substring beginning with `<a id="xp-xnlp"></a>` and ending immediately before the following `## 8` heading, including the intervening final blank lines. Its fingerprints are:

| File and scope | Bytes | SHA-256 |
| --- | ---: | --- |
| `COMPLEXITY.md`, Section 7 | 19,225 | `4cd67cb0739e917ecd7468590813ca7a6090a69383d5cda2dc068041c5697551` |
| `COMPLEXITY.ja.md`, Section 7 | 23,308 | `9b99786939cb217b50c3c5fb700f19ccc6cfa3fa80fa52c07dd004da8003ce63` |

### 10.2. November 7 review of Section 8 and counting attribution

This historical record identifies commit [52ad4cf](https://github.com/ono-work/sat-algorithm-consequences/commit/52ad4cf7938b01a5cb13c1281d33135fe6075964), before Sections 8.6–8.8 were added. The hashes below describe that version; the mathematical text of its Sections 8.1–8.5 is retained.

- **Date:** 2026-11-07 (JST).
- **Status and reviewer:** `ai-audited` for the scope below; reviewer type AI, independent Codex agent `transfer_audit`.
- **Scope:** both language versions of Section 8, the SH/#SH quantifiers and size conventions, quantitative sparsification, reduction time and output length in the lower-bound transfer, comparison with the Vertex Cover upper bound, the logarithmic-factor limitation, the mini-3SAT padding proof for every fixed $c>0$, and the counting, gap, and randomized qualifications. The reviewer checked the corresponding primary-source locators, the two new source records, and the README/protocol/assumption-register navigation. No substantive mathematical or translation errors were identified. A clarification of the location of MHG26 footnotes 1–2 was applied in the bibliography and source register.
- **Counting attribution:** the four added English/Japanese paragraphs in METHODS Section 9 and the BDGH26 references appended to five entries were checked against Proposition 2.1 and Equation (3.1), PDF p.4, and the distinct width-two strengthening in Theorem 3.8, PDF p.7. Comparison with commit [e67c6c0](https://github.com/ono-work/sat-algorithm-consequences/commit/e67c6c041749c12c60777cb7bd9d821b2e651aa3) confirmed that the existing entry mathematics, variants, assumptions, encodings, and bounds are unchanged. The existing METHODS construction is unchanged apart from these attribution paragraphs. The five entry review histories record their exact updated payload fingerprints.
- **Limits:** this is not human verification, verification of the assumed SAT theorem, a renewed audit of Sections 2–6 or the existing algorithm derivations, or independent verification of every original reduction cited in MHG26 Table 1. The note's overall status remains `draft`. Mechanical checks are recorded separately from this mathematical/source-scope review.

The exact reviewed Section 8 **at that commit** is the UTF-8 substring beginning with `<a id="sh-lower-bounds"></a>` and ending immediately before the following `## 9` heading, including the final blank lines. The METHODS fingerprint identifies the full reference version, while this review covers only its attribution additions and preservation of its existing mathematical text.

| File and scope | Bytes | SHA-256 |
| --- | ---: | --- |
| `COMPLEXITY.md`, Section 8 | 16,142 | `a15a24e8270f69125097452d1cb1e9144517096a8ca4ff8a37e58383b6f1b3a6` |
| `COMPLEXITY.ja.md`, Section 8 | 19,038 | `604d8c231efa673e42fd896611df99ee0a36647f885b9283b2cb9105294dc348` |
| `METHODS.md`, full reference version | 43,150 | `9545317379469119c22dada170445fc34f13633efa7f3573392045d54a2eda6a` |

### 10.3. November 27 review of the Euclidean-TSP additions

- **Date:** 2026-11-27 (JST). **Status:** `ai-audited` only for the scopes below; reviewers are AI. The companion's overall status remains `draft`.
- **Sections 8.6–8.7 and the new candidate:** independent Codex agent `transfer_audit` reviewed both languages against the drafts and primary sources. The scope covers the distinct 2020 lower-bound and 2023 upper-bound papers; occurrence splitting without ETH sparsification; grid size and coordinate lengths; the exact threshold and tour output; deterministic SH versus rSH; the real-RAM/bit-model distinction; the separate squared-distance objective and power-index infimum; and the sufficient fixed-width SAT target, all auxiliary variables, polynomial query/encoding/reconstruction budgets, and failure of this particular direct route. The candidate's review history records the payload below. No substantive mathematical or translation error was identified. The README summary was clarified to retain the polynomial budgets.
- **Section 8.8:** independent Codex agent `linear_kernel_fpt`, separate from this subsection's author, reviewed both languages and the KNW25, MZ25, Pap94, and MHG26 locators. The scope includes the old Gap-ETH premise under the SAT assumptions; the concrete amplifier's deterministic construction, linear size, perfect completeness and gap preservation; all size/accuracy substitutions; integer-arithmetic tour decoding and the 90εN bound; fixed dimension, uniform precision input and tour output; SH/rSH and bit-model restrictions; and the distinction between a fixed power saving and an arbitrary little-o saving. No substantive mathematical or translation error was identified.
- **Sources and version check:** the five added source records, both bibliographies, and navigation were checked. Codex agent `fpt_other_routes` also compared only the Euclidean Table 1 row, the transfer theorem, constant-gap consequence, and randomized extension of MHG26 v2 (November 16, 2026) with the pinned v1. No relevant change was found. In v2 the corresponding locations are Table 1 p.4, Theorem 3.1 p.8, Corollary 5.1 p.9, and Theorem 7.1 pp.10–11. The inspected v2 PDF has SHA-256 `279f40ba4af59dce4098afe1003bf7a180e97da0cd87ab9c08c5bfc6d5fbd561`. This is a limited comparison, not a full v2 audit or migration; existing v1 references and assumptions are retained.
- **Limits:** these reviews check the local derivations, models, cited ingredients, and bilingual consistency. They are not human review, validation of the SAT/SH premises, a full reproof of every source theorem or gadget, a renewed audit of earlier algorithm entries, or a novelty assessment. Generation and preservation checks are recorded separately in the changelog.

For Sections 8.6–8.7, the reviewed UTF-8 substring begins at `<a id="euclidean-tsp"></a>` and ends immediately before `<a id="euclidean-tsp-approximation"></a>`. For Section 8.8 it begins at the latter anchor and ends immediately before `## 9`. Final blank lines are included. The candidate fingerprint uses UTF-8 JSON with `ensure_ascii=False`, sorted keys, separators `(',', ':')`, no final newline, and the `review_status`/`review_history` fields omitted.

| File or payload and scope | Bytes | SHA-256 |
| --- | ---: | --- |
| `COMPLEXITY.md`, Sections 8.6–8.7 | 7,133 | `a6a20fad9521624efe21133e48d29b35efab41e0f4b49499345dc74f09e22d49` |
| `COMPLEXITY.ja.md`, Sections 8.6–8.7 | 8,158 | `daac03db2799ed5784c6a31c31aa72a7a4d45cf9efa31d827ddf243fe811092f` |
| `COMPLEXITY.md`, Section 8.8 | 5,933 | `6a7a53bf8220f00066d761ff194514e65d9cc961369dffe1c48e5f281262d3de` |
| `COMPLEXITY.ja.md`, Section 8.8 | 7,251 | `f318b19670b680282a9d3dda25bce215795abee30113c73911e385d08bb97588` |
| `exact-euclidean-tsp-sat-transfer`, candidate payload | 3,227 | `0bf6f15b17a7169b6727df99a5c781230c7d93e5f35f133b1dc8bfdcec598528` |

[sat26]: https://github.com/openai/math/blob/42907c9e999cc00d6abe7a50bfc1023250edd1b9/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf
[fg04]: https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.190/Mitarbeiter/toran/beatcs/column84.pdf
[cg06]: https://eccc.weizmann.ac.il/report/2006/011/download
[mueller08]: https://d-nb.info/993356915/34
[df95]: https://homepages.ecs.vuw.ac.nz/~downey/publications/2.pdf
[marx10]: https://toc.cs.uchicago.edu/articles/v006a005/v006a005.pdf
[ipz01]: https://cseweb.ucsd.edu/~russell/ipz.pdf
[vadhan07]: https://people.seas.harvard.edu/~salil/cs225/spring07/lecnotes/lec5.pdf
[williams10]: https://people.csail.mit.edu/rrw/improved-algs-lbs2.pdf
[downey12]: https://homepages.ecs.vuw.ac.nz/~downey/publications/basic.pdf
[cf08]: https://basics.sjtu.edu.cn/~chen/papers/subeptjlc.pdf
[bgns24]: https://research-portal.uu.nl/ws/portalfiles/portal/236951425/1-s2.0-S0890540124000609-main.pdf
[linear-xnlp25]: https://link.springer.com/article/10.1007/s00453-024-01274-9
[pw16]: https://drops.dagstuhl.de/storage/00lipics/lipics-vol047-stacs2016/LIPIcs.STACS.2016.57/LIPIcs.STACS.2016.57.pdf
[mhg26]: https://arxiv.org/pdf/2611.02650v1
[bdgh26]: https://dbai.tuwien.ac.at/staff/hecher/easy_sharp2sat.pdf
[dbbkk23]: https://pure.tue.nl/ws/portalfiles/portal/313460337/22m1469122.pdf
[dbbkmz20]: https://pure.tue.nl/ws/portalfiles/portal/197811844/20m1320870.pdf
[knw25]: https://doi.org/10.1145/3766548
[mz25]: https://arxiv.org/abs/2411.02585v2
[pap94]: https://books.google.com/books/about/Computational_Complexity.html?id=JogZAQAAIAAJ
[knw25-pdf]: https://pure.mpg.de/rest/items/item_3681543_2/component/file_3681544/content

[kk26]: https://arxiv.org/abs/2612.10657
