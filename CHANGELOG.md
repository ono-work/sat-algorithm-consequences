# Changelog / 更新履歴

## 2026-12-13 — Hamiltonicity and fixed-rank packing/covering / Hamiltonicityとfixed-rank packing・covering

- Added Koana–Kumabe–Nederlof, *Subexponential-Time Algorithms for k-Set Cover and Hamiltonicity via Containers* (arXiv:2612.05927), and a separate linear-incidence Boolean-CSP profile corresponding to their Theorem 2.2 / Appendix A.
- Promoted Hamiltonian Cycle / Hamiltonian Path from the candidate list to the exact main table. The displayed deterministic bound is $2^{O(n(\log\log n)^2/\sqrt{\log n})}$ with polynomial space; standard reductions extend directed Hamiltonian Cycle to the undirected and path variants.
- Added Ajaykrishnan–Lokshtanov–Saurabh–Xue, *After ETH: Directed Hamiltonicity in Subexponential Time* (arXiv:2612.06420v1), as an independent one-sided-randomized route. Recorded its $2^{O_\delta(n/\log^{1/2-\delta}n)}$ bound, minimum-cost-preserving sparsification, and modular-counting CNF encoding. This does not by itself establish exact binary-weight TSP optimization.
- Expanded the use of Kundu–Panolan–Saurabh–Zehavi, *After ETH: Canonical Sparsification for Set Packing and Covering* (arXiv:2612.10660v1), beyond Edge Dominating Set. Added source-reported main-table entries for fixed-$d$ Set Packing, fixed-$d$ Set Cover, and Max $k$-Coverage with deterministic $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ time, plus the source's universe-size variants.
- Extended Complexity Section 4.1 with a rank boundary for Set Cover: fixed rank is subexponential under the quantitative SAT premise; arXiv:2612.05927 reaches maximum set size $o(\sqrt{\log n})$; unrestricted universe-size subexponential Set Cover is equivalent to FPT = W[1] by arXiv:2612.10657.
- Generalized the renderer so source-reported custom quantitative profiles can appear in the exact track and can depend on a named profile other than the direct A/B fixed-width SAT assumptions.
- Generated counts are now 49 main entries (29 FPT, 20 exact) and 10 candidate/obstacle notes. The newly added source entries are draft and are not recorded as human-reviewed.

- Koana–Kumabe–Nederlof の *Subexponential-Time Algorithms for k-Set Cover and Hamiltonicity via Containers*（arXiv:2612.05927）と，Theorem 2.2 / Appendix A に対応するlinear-incidence Boolean CSPプロファイルを追加しました．
- Hamiltonian Cycle / Hamiltonian Path を候補からexact本表へ移しました．表示する決定的上界は $2^{O(n(\log\log n)^2/\sqrt{\log n})}$・多項式領域で，標準帰着によりdirected Hamiltonian Cycleから無向版とpath版へ広げます．
- Ajaykrishnan–Lokshtanov–Saurabh–Xue の *After ETH: Directed Hamiltonicity in Subexponential Time*（arXiv:2612.06420v1）を独立経路として追加し，片側誤り乱択 $2^{O_\delta(n/\log^{1/2-\delta}n)}$，minimum-cost保存疎化，modular-counting CNFを記録しました．これは一般binary-weight TSPの厳密最適化を直ちに与えるものではありません．
- Kundu–Panolan–Saurabh–Zehavi の arXiv:2612.10660v1 をEDSだけでなく fixed-$d$ Set Packing / Set Cover / Max $k$-Coverageへ拡張し，決定的 $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ とuniverse-size版を本表へ追加しました．
- 計算量解説第4.1節にSet Coverのrank境界を追加しました．fixed rankは現在のSAT高速化で劣指数化でき，2612.05927は最大集合サイズ $o(\sqrt{\log n})$ まで進みますが，制限なしのSet Coverをuniverse sizeで劣指数化することは2612.10657により FPT = W[1] と同値です．
- source-reportedな独自の定量プロファイルをexact本表にも載せ，A/B以外の名前付き依存プロファイルを扱えるようrendererを一般化しました．
- 現在は本表49項目（FPT 29，exact 20），候補・障害10項目です．今回追加した出典項目はdraftで，人間による確認済みとはしていません．

## 2026-12-12 — Fixed-width A/B FPT bounds / 固定幅A/BのFPT上界

- The FPT table now displays the fixed-width A/B premise, the resulting factor and the algorithm mode. Composed entries specify their actual dependencies.
- Added ten bilingual entries. General Edge Dominating Set and bipartite all-[0,1] Vertex Cover regret use a width-three re-encoding and the sparse B premise. Max Leaf Spanning Tree uses exact counting under A for the improved exponent. The FVS entry records the published statement with the weaker counting rate implied by A.
- FPT本表に固定幅の A/B 仮定・合成後の時間因子・決定性／乱択の別を示し、日英10項目を追加しました。一般 EDS と全区間 [0,1] の二部 Vertex Cover 後悔は幅3の再符号化で B を適用します。Max Leaf Spanning Tree は A の正確な計数により指数を改善し、FVS は A が含意する計数仮定の下で原典の定理を記録します。

## 2026-12-10 — After ETH parameterized algorithms / After ETH後のパラメータ化アルゴリズム

- Added Koana–Kumabe, *On Problems Exactly as Hard as FPT = W[1]* (arXiv:2612.10657v1), to the shared source register and the complexity/FPT companion notes.
- Rewrote Complexity Section 4.1 around Theorem 1.1: FPT = W[1] is equivalent to effective subexponential algorithms for Set Cover by universe size, Unweighted Steiner Tree by terminal count, Connected Vertex Cover by solution size, and Directed k-Path by k.
- Added the algorithmic direction via Theorem 1.2 (multilinear monomial detection under FPT = W[1]), the logarithmic-parameter converse reductions from Section 3, and the Section 4 miniaturization consequence. This upgrades the earlier Connected Vertex Cover one-way barrier to an exact equivalence and gives a concrete boundary beyond the current FPT = M[1] consequence.
- Recorded the v1 textual inconsistency: the Section 2.1 restatement writes $2^{O(k)}$, while the abstract, introduction theorem, proof discussion, and main equivalence use $2^{o(k)}$; the catalog follows the latter.

- Koana–Kumabe の *On Problems Exactly as Hard as FPT = W[1]*（arXiv:2612.10657v1）を共通の出典一覧と計算量／FPT解説に追加しました．
- 計算量解説第4.1節をTheorem 1.1を中心に書き換え，FPT = W[1] が Set Cover（universe size），Unweighted Steiner Tree（terminal数），Connected Vertex Cover（解サイズ），Directed k-Path（k）の effective 劣指数時間とそれぞれ同値であることを記録しました．
- Theorem 1.2 のmultilinear monomial detection，Section 3 の対数パラメータ帰着，Section 4 のminiaturizationによる同値も追加しました．これにより，以前のConnected Vertex Coverの片方向の障壁を完全同値へ強化し，現在のFPT = M[1]帰結のさらに先に残る境界を自然問題で表しました．
- v1の本文上の不一致も記録しました．Section 2.1の再掲では $2^{O(k)}$ とありますが，Abstract，Introductionの定理，証明の説明，主定理の用途は $2^{o(k)}$ であり，カタログでは後者を採用します．

- Corrected the Cluster Editing transcription from Theorem 1.2: the exponent is $O(k(\log\log(k+4))^{1/9}/(\log(k+2))^{1/18})$; the factor $k$ is outside the $1/9$ power.
- Added Kundu–Panolan–Saurabh–Zehavi, *After ETH: Canonical Sparsification for Set Packing and Covering* (arXiv:2612.10660v1). Theorem 5.4 gives a deterministic $2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}$ algorithm for general Edge Dominating Set / Minimum Maximal Matching under the Quantitative $d$-SAT Assumption.
- Updated the general-graph EDS candidate note to a route-specific obstacle: the previously checked quadratic-kernel/direct-SAT route remains insufficient, but the problem itself now has the above conditional subexponential parameterized algorithm by a different method.
- Added the catalog-side corollary for bipartite Vertex Cover with all cost intervals $[0,1]$: $\min_C R(C)$ equals the minimum maximal matching size, hence the minimum edge dominating set size. Therefore regret $\le k$ has the same parameter $k$ and inherits the same deterministic conditional running time.

- Cluster Editing の Theorem 1.2 の転記を修正しました。指数は $O(k(\log\log(k+4))^{1/9}/(\log(k+2))^{1/18})$ で，$k$ は $1/9$ 乗の外です。
- Kundu–Panolan–Saurabh–Zehavi の *After ETH: Canonical Sparsification for Set Packing and Covering*（arXiv:2612.10660v1）を追加しました。Theorem 5.4 は Quantitative $d$-SAT Assumption の下で，一般グラフの Edge Dominating Set / Minimum Maximal Matching を決定的 $2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}$ 時間で解きます。
- 一般グラフ EDS の候補記録は，以前確認した二乗カーネル＋直接SAT経路の障害として残しつつ，問題自体には上記の別技法による条件付き劣指数アルゴリズムがあることを明記しました。
- 全区間 $[0,1]$ の二部グラフ Vertex Cover 後悔について，最適後悔値が Minimum Maximal Matching，したがって Minimum Edge Dominating Set と一致するカタログ側の系を追加しました。このため regret $\le k$ 判定はパラメータ $k$ を変えず，同じ決定的条件付き時間上界を継承します。

- Added Kundu–Panolan–Saurabh–Xue–Zehavi, *After ETH: Foundations of Subexponential Parameterized Algorithms* (arXiv:2612.03668v1), as a systematic baseline source for parameterized consequences of faster fixed-width SAT.
- Added matched bilingual companion notes, [AFTER_ETH_FPT.md](AFTER_ETH_FPT.md) and [AFTER_ETH_FPT.ja.md](AFTER_ETH_FPT.ja.md). They summarize the paper's SAT premises, representative results for Vertex Cover, fixed-rank Hitting Set, Cluster Editing, coloring, Max Leaf Spanning Tree, Feedback Vertex Set, and the Connected Vertex Cover / Min-Weight 3-SAT barriers.
- Added the preprint to the shared source register and to the Vertex Cover source list. The generated catalog was regenerated with data date 2026-12-10.
- Reclassified the Cluster Editing, general d-Hitting Set, and Tournament Feedback Vertex Set candidate notes as **route-specific obstacles**: the naive direct encoding / checked kernel-substitution route remains insufficient, while the new preprint obtains subexponential parameterized algorithms by different techniques.
- Added a complexity-note subsection explaining the concrete W[1] barriers: an effective deterministic \(2^{o(k)}|I|^{O(1)}\) algorithm for Connected Vertex Cover or Min-Weight 3-SAT with their stated solution-size parameters would imply FPT = W[1]. Also recorded the unrestricted-CNF-SAT barrier from Proposition A.1. These are conditional implications, not a proof that FPT differs from W[1].
- Added a lightweight GitHub Actions renderer for changes to \`data/catalog.json\`, so generated bilingual indexes, assumptions, candidates, and per-entry pages stay synchronized with the shared data.
- The generated schema still directly supports only the A/B quantitative profiles. Distinct logarithmic exponents from the new preprint are therefore recorded in the companion note rather than forced into inaccurate generated entries. The counts remain 35 algorithm entries (16 FPT, 19 exact) and 11 candidate/obstacle notes.
- The new source-oriented material remains draft. It records source claims and scoped cross-checking, not a human review or independent verification of the complete preprint or the underlying SAT theorem.

- Kundu–Panolan–Saurabh–Xue–Zehavi の *After ETH: Foundations of Subexponential Parameterized Algorithms*（arXiv:2612.03668v1）を，固定幅SAT高速化から得られるパラメータ化アルゴリズムの体系的な基準文献として追加しました．
- 英日の専用解説 [AFTER_ETH_FPT.md](AFTER_ETH_FPT.md) / [AFTER_ETH_FPT.ja.md](AFTER_ETH_FPT.ja.md) を追加し，論文のSAT仮定，Vertex Cover，固定ランク Hitting Set，Cluster Editing，coloring，Max Leaf Spanning Tree，Feedback Vertex Setの代表的結果と，Connected Vertex Cover / Min-Weight 3-SAT の障壁を整理しました．
- 共通の出典一覧とVertex Coverの出典にこのプレプリントを追加し，データ日付2026-12-10で生成カタログを再生成しました．
- Cluster Editing，一般 d-Hitting Set，Tournament Feedback Vertex Set の候補記録を，問題自体の未解決性ではなく，**確認した単純な直接符号化／カーネル代入経路の障害**として修正しました．新プレプリントは別の技法によって劣指数パラメータ化アルゴリズムを与えています．
- 計算量解説にW[1]の具体的な壁を追記しました．Connected Vertex Cover または Min-Weight 3-SAT に対し，論文で指定された解サイズパラメータについて決定的な effective \(2^{o(k)}|I|^{O(1)}\) アルゴリズムがあれば FPT = W[1] が従います．unrestricted CNF-SATについての Proposition A.1 も記録しました．これは FPT ≠ W[1] の証明ではなく，指定した改善が大きなクラス崩壊を含意するという条件付きの障壁です．
- \`data/catalog.json\` の更新時に英日索引・仮定・候補・個別項目を同期する軽量なGitHub Actionsレンダラーを追加しました．
- 現在の生成スキーマはA/B二種類の定量的プロファイルだけを直接扱うため，新論文固有の対数指数は無理に本表へ入れず，専用解説に記録しています．項目数はFPT 16・厳密19の計35項目，候補・障害11項目のままです．
- 今回の出典中心の追記もdraftであり，プレプリント全体や元のSAT定理の人間による検証・独立監査を意味しません．

## 2026-11-28 — Mazor–Pass elementary proof / Mazor–Passによる初等的な別証明

- Added Mazor–Pass, *Counting from Geographic Information Retrieval: An Elementary Refutation of ETH*, ECCC TR26-347, to both README introductions and the shared source register. Distinguished the November 25 manuscript date from the November 27 publication date.
- Added matched source notes and a theorem-scope table: bounded-occurrence counting (Theorem 1), clause-based counting (Corollary 11), and variable-based SAT decision (Corollary 12). Identified Remark 9's explicit rate as a bound in the variable count after occurrence splitting, rather than the catalog's general-density quantitative bound in the original variable count. Recorded the unused-variable count factor, the limitation of the Appendix's OR decomposition for counting, and the absence of a stated polynomial-space guarantee matching the existing profiles.
- Explained GIR's artificial addresses, linear hints, and hint consistency during counting. Recorded the authors' AI Statement without treating an alternative proof or AI-assisted writing as verification of the earlier proof or machine-checked formalization.
- Preserved all 35 algorithm entries, 11 candidates, three SAT assumptions, 32 previous source records, METHODS, the complexity companion, protocol, and renderer. There are now 33 sources. Regenerated 80 pages; all 70 individual entry pages and eight candidate/index pages differ only in their banner dates. Generation, whitespace, preservation, and new-anchor checks passed.

- Mazor–Passの *Counting from Geographic Information Retrieval: An Elementary Refutation of ETH*（ECCC TR26-347）を，英日READMEの経緯と共通の出典一覧に加えました．原稿日付の11月25日と公開日の11月27日を区別しています．
- 出現回数を制限した計数（Theorem 1），節数による計数（Corollary 11），変数数によるSAT判定（Corollary 12）を，英日対応表に整理しました．Remark 9の明示的な時間は，出現分割後の変数数に対するものであり，元の変数数で測ったカタログの一般密度版の定量的上界とは区別しています．未使用変数の計数因子，付録のOR分解を計数に使う際の制限，既存のプロファイルと対応する多項式領域保証が明記されていない点も記録しました．
- GIRの人工アドレス，線形hint，計数時のhintの整合性を説明しました．著者らのAI Statementも記録し，別証明の提示やAI支援の記述を，原証明の検証完了や機械的な形式検証とはしていません．
- 既存のアルゴリズム35項目，候補11項目，SAT仮定3件，出典32件，METHODS，計算量解説，手順，生成器を維持しました．出典は33件になりました．80ページを再生成し，個別項目70ページと候補・索引8ページは冒頭の更新日だけが変更されています．生成物，空白，既存部分の維持，新しいanchorを確認しました．

### Scoped AI review / 範囲を限定したAI確認

On 2026-11-28 (JST), independent Codex agent `transfer_audit` checked the new bilingual source notes, introduction/snapshot additions, and source record against the primary statements and locators. The recommended clarification that the general-density comparison concerns Remark 9's explicit rate was applied and rechecked. Codex agent `linear_kernel_fpt` separately checked the conceptual GIR explanation, AI Statement, bilingual equivalence, and navigation. These are reviews of the stated scopes and attribution, not full audits of the new or earlier SAT proofs, and not human verification.

2026年11月28日（JST），独立したCodexエージェント `transfer_audit` が，英日の出典注記，経緯・snapshotへの追記，出典レコードを一次資料の主張・参照箇所と照合しました．一般密度版との比較対象をRemark 9の明示的な時間に限定する提案を反映し，再確認しました．`linear_kernel_fpt` は別に，GIRの概念説明，AI Statement，英日等価性，導線を確認しました．主張の範囲と帰属の確認であり，新旧のSAT証明全体の監査や人間による確認ではありません．

The README fingerprints cover the UTF-8 substring from `<a id="mazor-pass-gir"></a>` to immediately before the following `## Current snapshot` / `## 現在の内容`, including final blank lines. The source-record fingerprint uses UTF-8 JSON with `ensure_ascii=False`, sorted keys, separators `(',', ':')`, and no final newline. / READMEの指紋は指定anchorから次の現在の内容の見出し直前まで，末尾空行を含むUTF-8です．出典の指紋は上記の正規化JSONを用います．

| Reviewed scope / 確認対象 | Bytes | SHA-256 |
| --- | ---: | --- |
| `README.md`, Mazor–Pass note | 2,157 | `5297b33eb47fcc42dc71013928ec2c433e8f864e7ee634008811f431cd341cbc` |
| `README.ja.md`, Mazor–Pass注記 | 2,504 | `93c3c7f20d5cc0c7e21f5688b7bc972cc46a9725cae82f4902c9a801a02e1366` |
| `mazor-pass2026-gir`, source record | 1,033 | `2d7e0c3f0d70590167cbb586f13a955239d058fb1f3916a272e4eb11a8a2b055` |

## 2026-11-27 — Euclidean TSP, computation models, and approximation / Euclidean TSP・計算モデル・近似

- Added matched companion Sections 8.6–8.8. Recorded the existing exact Euclidean-TSP real-RAM upper bound and the SH finite-bit lower bound with their respective models, fixed dimension, point count, coordinate length, and reduction blowup. Distinguished the 2023 exact-algorithm paper from the 2020 geometric lower-bound paper.
- Added a separate coordinate-input squared-distance example with a model-matched power-index infimum of 1−1/d under SH. This changes the objective; neither arbitrary rounding nor squaring is asserted to preserve the optimum Euclidean tour.
- Corrected the proposed SAT encoding target: O(n^{1−1/d}) total fixed-width Boolean variables already suffice for a logarithmic improvement under the stated SAT profiles, provided every encoding, numerical, query, and reconstruction cost fits the budget. No such TSP encoding is supplied. Added one not-obtained-by-this-route candidate next to the binary-weight TSP obstacle.
- Derived a precision lower bound from SH by combining the MHG26 constant-gap consequence, Papadimitriou's deterministic linear amplifier construction, and the KNW25 Euclidean-TSP gap reduction. Included perfect completeness, bounded occurrences, an explicit accuracy choice, polynomial input length, and integer-arithmetic tour decoding. The claim excludes fixed power savings in (1/epsilon)^{d−1}; bounded-error algorithms require rSH, and the former Gap-ETH little-o exclusion is not recovered. Included KNW25 and MZ25 upper-bound context with model labels.
- Added five primary-source records and precise publication/version locators. Kept MHG26 v1 pinned; a limited comparison with v2 (November 16) found no change to the Euclidean transfer or the gap/randomized ingredients used here. No general migration to v2 is claimed.
- Recorded separate AI reviews of the new exact/SAT-route material and the new approximation deduction, with final section and candidate payload fingerprints. Preserved the November 7 review and hashes as history at commit 52ad4cf. The overall companion remains draft; no human review or verification of the underlying SAT theorem is recorded.
- Updated both READMEs, the companion navigation, research protocol, and generated pages. There are still 35 algorithm entries (16 FPT, 19 exact), now with 11 candidates. The 35 entry objects, 10 prior candidate objects, 27 prior source records, SAT assumptions, METHODS, and previous companion mathematical sections are preserved. Mechanical generation and preservation checks are separate from the scoped mathematical reviews.

- 英日解説に第8.6–8.8節を追加しました．既存の厳密Euclidean TSPのreal-RAM上界とSHによる有限ビット下界について，計算モデル，固定次元，点数，座標の長さ，帰着のサイズ増大を明記しました．2023年の上界論文と2020年の幾何的下界論文を区別しています．
- 座標入力の平方距離版を別の例として追加し，モデルをそろえたpower indexの下限値がSHの下で1−1/dになることを記録しました．目的関数は異なり，距離の丸めや平方がEuclidean TSPの最適巡回路を保存するとはしていません．
- 提案されたSAT符号化の目標を修正し，全ての補助変数を含む固定幅CNFの変数数がO(n^{1−1/d})であれば，構成・数値処理・呼出し・復元の予算が収まる限り，指定したSATプロファイルによる対数因子の改善に十分としました．TSPについてその符号化は未導出であり，二進重みTSPの隣にnot-obtained-by-this-routeの候補を1件追加しました．
- MHG26の定数ギャップの帰結，Papadimitriouの決定的・線形な増幅器の構成，KNW25のEuclidean TSPへのギャップ帰着を組み合わせ，SHから近似精度の下界を導きました．完全性，出現回数制限，明示的な精度の選択，多項式の符号長，整数演算による巡回路の復号を含めています．排除するのは(1/epsilon)^{d−1}の固定べきの改善であり，有界誤り乱択にはrSHを用います．従来のGap-ETHによる全てのlittle-o改善の排除は回復していません．KNW25・MZ25の既存上界にも計算モデルを明記しました．
- 一次資料5件と，雑誌版・原稿版の正確な参照箇所を追加しました．MHG26はv1を固定したままです．v2（11月16日）との限定比較では，今回使うEuclideanの移送，ギャップ・乱択の部分に変更は見つかりませんでした．v2全般への移行や再監査はしていません．
- 新しい厳密・SAT経路の部分と近似の導出を，それぞれ別担当のAIが確認し，最終節と候補データの指紋を記録しました．11月7日の確認とhashはコミット52ad4cfの履歴として保持しています．解説全体はdraftで，人間の確認や元のSAT定理の検証を記録したものではありません．
- 英日README，解説の導線，調査手順，生成ページを更新しました．個別アルゴリズムは35項目（FPT 16・厳密19）のまま，候補は11項目です．既存の35項目，候補10件，出典27件，SAT仮定，METHODS，解説の既存の数学的な節は維持しています．生成・維持の機械的チェックと，範囲を限定した数学的確認は区別します．

## 2026-11-07 — SH lower bounds and counting attribution / SHによる下界と計数手法の出典

- Added matched English and Japanese Section 8 of the complexity companion, based on MIT Hardness Group's *ETH is Dead, Long Live SH*, arXiv:2611.02650v1. Defined SH/#SH separately from the pinned SAT-algorithm premises and distinguished the paper's combinatorial size from encoded bit length.
- Recorded the SH/Weak-ETH and counting equivalences, quantitative sparsification, and the exponent-transfer theorem with reduction time and output bit length included. Compared the existing Vertex Cover upper bound with fixed power savings excluded under SH; documented the loss of logarithmic-factor distinctions and the limits of class-separation conclusions.
- Added a catalog deduction for variable-mini-3SAT: the specified SAT algorithms make it FPT, whereas SH excludes every 2^{O(κ^c)}L^{O(1)} bound for fixed c. The proof includes unary-padding construction and its cost; it is not attributed as a theorem of the new paper and does not assert a double-exponential lower bound.
- Included the #2SAT lower bound, Max-3SAT gap example, and the separate randomized hypotheses. Attributed the marker/parity inclusion-exclusion ingredient in METHODS Section 9 to Bannach–Demaine–Gomez–Hecher's SOSA 2026 paper; retained the catalog's explicit width-three implementation and all quantitative upper bounds. Added the source to five existing parity-based entries.
- Added two primary-source records. Updated both READMEs, the assumption-register navigation, and maintenance guidance. Renumbered the companion bibliography/reviews to Sections 9/10 and preserved the October 29 Section 7 review and hashes against its exact historical Git commit.
- Recorded an independent, scoped AI review of the new bilingual Section 8, its sources and navigation, the METHODS attribution additions, and the five entry references, with exact section and payload hashes. Applied a minor source-locator clarification. The overall note remains draft; this is not human review or verification of the SAT theorem.
- The catalog still contains 35 algorithm entries (16 FPT, 19 exact) and 10 candidates. SAT assumptions, source pins, existing mathematical entry content, and candidates are unchanged; this update adds companion consequences and source attribution.

- MIT Hardness Groupの *ETH is Dead, Long Live SH*（arXiv:2611.02650v1）に基づく第8節を英日の計算量解説に追加。SH・#SHを固定されたSATアルゴリズムの前提とは別に定義し、論文の組合せ的なサイズと符号化のビット長を区別しました。
- SHとWeak ETH、対応する計数仮説の同値、定量的な疎化、帰着時間と出力符号長を含む指数の移送定理を記録。既存のVertex Coverの上界とSHが排除する固定べきの改善を比較し、対数因子の区別が失われる点と、クラス分離の結論としては扱えない範囲を明記しました。
- variable-mini-3SATについて、指定したSATアルゴリズムからFPTになる一方、SHの下では固定cによる2^{O(κ^c)}L^{O(1)}時間が得られないというカタログ側の帰結を追加。単項パディングの構成とその時間を含む証明を示し、新論文の定理として帰属させず、二重指数の下界も主張しません。
- #2SATの下界、Max-3SATのギャップの例、別途必要な乱択仮説を記載。METHODS第9節の印・偶奇による包含排除の技法に、Bannach–Demaine–Gomez–HecherのSOSA 2026論文への帰属を明記しました。幅3の明示的実装と定量的上界は維持し、既存の偶奇に基づく5項目に出典を補いました。
- 一次資料2件、英日README、仮定一覧への導線、更新手順を追加・更新。解説の出典一覧と確認記録を第9・10節へ移し、10月29日の第7節の確認とhashは、対象のGitコミットを明記した履歴として残しました。
- 新しい英日第8節・出典・導線、METHODSの帰属の追記、5項目の参照について、独立したAIによる範囲限定の確認と正確な対象のhashを記録。参照箇所の小さな明確化も反映しました。解説全体はdraftのままで、人間の確認やSAT定理の検証ではありません。
- 個別アルゴリズム35項目（FPT 16・厳密19）、候補10項目のままです。SAT仮定と固定版、既存項目の数学的な本文、候補は維持し、解説の帰結と出典の補強を行っています。

## 2026-10-29 — XP, XNLP, and time–space obstacles / XP・XNLPと時間・領域に関する障害

- Expanded the bilingual complexity companion with Section 7. Distinguished the unconditional strongly uniform separation FPT ⊊ XP, conditional algorithms from fixed-width SAT encodings with O(h(k) log L) total variables, and existing conjectures. Explained why L^{o(k)} alone does not imply FPT.
- Added a conditional Log-Pathwidth Clique derivation for a supplied path decomposition: O(p+1) variables, O((p+1)²) clauses, fixed width, and FPT time in ceil((p+1)/log₂(n+2)). Included decision, the optimum, a maximum-clique witness, tiny cases, and the separate reported-formalization profile.
- Contrasted XNLP-complete normalized-pathwidth Independent Set and Dominating Set with Clique. Distinguished small workspace from a short complete SAT encoding, and vertex-count bounds from width bounds. Recorded XNLP⊆FPT as the relevant possible inclusion, without assuming its reverse.
- Explained the Slice-wise Polynomial Space Conjecture and why XP time and FPT space must be achieved simultaneously. The comparison table separates current A(n) transfers from hypothetical width-dependent algorithms that would refute SPSC or imply XNLP⊆FPT. No logical-independence or algorithm-impossibility claim is made.
- Added five primary sources and appended Chen–Grohe locators. Recorded an independent, scoped AI audit of both language versions of Section 7 and their source locators, with exact section hashes. The overall note remains draft; no human review or validation of the SAT theorem is asserted.
- Updated navigation, the protocol, and generated snapshot dates. The 35 algorithm entries (16 FPT, 19 exact), 10 candidate records, existing entry reviews, pinned SAT assumptions, and METHODS.md are unchanged.

- 英日の計算量解説に第7節を追加。強一様なFPT ⊊ XPの無条件の分離、全変数数O(h(k) log L)の固定幅SAT符号化から得る条件付きアルゴリズム、既存の予想を区別し、L^{o(k)}だけではFPTにならないことを説明しました。
- 与えられたパス分解を使うLog-Pathwidth Cliqueの条件付き導出を追加。変数O(p+1)・節O((p+1)²)・固定幅を数え、ceil((p+1)/log₂(n+2))についてFPTを得ます。判定・最適値・最大クリークの復元、小さい入力、報告された形式化による別のプロファイルも記載しました。
- 同じ正規化幅でXNLP完全なIndependent Set・Dominating Setと比較。作業領域の小ささと完全なSAT符号化の小ささ、頂点数に関する上界と幅に関する上界を区別し、逆包含を仮定せずXNLP⊆FPTを論点として記録しました。
- Slice-wise Polynomial Space Conjectureと、XP時間・FPT領域を同じアルゴリズムで同時に満たす必要性を説明。現在のA(n)の移送と、SPSCの反証やXNLP⊆FPTに十分な仮想的な幅依存アルゴリズムを表で分けました。論理的独立性やアルゴリズムの不可能性は主張しません。
- 一次資料5件とChen–Groheの参照箇所を追加。英日第7節と対応する出典箇所について、独立したAIによる範囲限定の確認と、対象節のhashを記録しました。解説全体はdraftのままで、人間の確認やSAT定理の検証は意味しません。
- 導線・更新手順・生成物の日付を更新。個別アルゴリズム35項目（FPT 16・厳密19）、候補10項目、既存項目の確認記録、固定されたSAT仮定、METHODS.mdは維持しています。

## 2026-10-28 — Parity counting and additional consequences / 包含排除による計数と追加の帰結

- Added METHODS.md Section 9 in both languages: fixed-width bad events, optional markers, full-equivalence XOR gates, the difference of two exact #SAT counts, the cancellation identity, integer bit lengths, and positive-difference tests for optimization and witness recovery. The scope requires exact counting, not just SAT decision.
- Strengthened the two Dominating Set entries to A(n) on general graphs, measured by the original number of vertices. Preserved the direct B(n+m) construction and the B(n) bound for fixed-density graphs.
- Added seven exact-algorithm entries: maximal independent set/minimal vertex cover counting; minimum independent domination/Upper Vertex Cover; arbitrary-width CNF counting at scale n+m; and separate counting/optimization entries for fixed finite-obstruction vertex deletion and Tournament Feedback Vertex Set at scale n. The latter two families do not establish a solution-size-k bound.
- Added three FPT entries: maximum Clique and specified-size clique counting parameterized by vertex cover number, and fixed-rank Hitting Set with a fixed maximum/minimum positive occurrence ratio. The ratio condition allows unbounded absolute occurrence; incidence counting gives the required O(k) universe. Added a variant column to the FPT indexes.
- Added the 2008 van Rooij–Nederlof–van Dijk report as historical context for inclusion-exclusion in dominating-set counting, without attributing the two-query SAT transformation to it. No novelty or systematic latest-best claim is made.
- The snapshot now has 35 entries (16 FPT and 19 exact) and 10 candidates. Separate AI reviewers audited the twelve added/revised entry records, including their English/Japanese text, encoding sizes, boundary cases, arithmetic, and variant/parameter scope; their reviewed payload hashes and scopes are recorded. There are 15 AI-audited entries and one AI-audited candidate in total; the remaining records are draft. This is not human review or verification of the underlying SAT theorem. The pinned SAT assumptions, other existing entries, and candidate records are unchanged.

- METHODS.md第9節を英日で追加。固定幅の禁止事象、任意に選べる印、完全同値のXORゲート、正確な#SATの2回の計数値の差、相殺の恒等式、整数のビット長、差の正値性による最適化・復元を説明。SATの判定だけでなく、正確な計数を使う範囲を明示しました。
- Dominating Setの2項目を、一般グラフでも元の頂点数nに関するA(n)へ強化。直接構成によるB(n+m)と、密度を固定したグラフのB(n)を維持しました。
- 厳密アルゴリズム7項目を追加。極大独立集合・極小vertex coverの計数、最小独立支配集合・Upper Vertex Cover、n+mを尺度とする任意幅CNFの計数、元のnを尺度とする固定有限禁止族への頂点削除とTournament Feedback Vertex Setの計数・最適化を収録。後二者から解サイズkに関する上界は主張しません。
- FPT 3項目を追加。vertex cover numberに関する最大Cliqueと指定サイズのクリークの計数、rankと最大・最小の正の出現回数の比を固定したHitting Setです。出現回数の絶対値は非有界でもよく、所属関係の数え上げで台集合をO(k)に抑えます。FPT索引にも問題の版の列を追加しました。
- 支配集合の計数における包含排除の背景としてvan Rooij・Nederlof・van Dijkの2008年報告を追加。SATを2回数える変換の出典とは扱わず、新規性や最新最良の系統的比較は主張しません。
- 計35項目（FPT 16・厳密19）と候補10項目になりました。追加・更新した12項目は別担当のAIが英日、符号化サイズ、境界例、数値演算、版・パラメータの範囲を監査し、対象データのhashと確認範囲を記録。全体で15項目と候補1項目がAI監査済み、残りはdraftです。人間の確認や元のSAT定理の証明検証を意味しません。固定されたSATの仮定、他の既存項目、候補のデータは維持しています。

## 2026-10-28 — Vertex Cover encoding and Edge Dominating Set / VCの符号化とEdge Dominating Set

- Expanded the bilingual Vertex Cover derivation: edge clauses use existing vertex variables, the cardinality circuit adds only O(k) variables, and the final O(k)-variable/O(k²)-clause formula uses the general-density SAT assumption. The bound itself is unchanged.
- Expanded METHODS.md Section 2 with exact AND/OR/XOR clauses, the balanced-adder size proof, a comparator for an arbitrary budget, and the four-input/at-most-two example. Added Sinz's parallel-counter reference and distinguished its optimized encoding from the explicit width-three, unique-extension implementation used here.
- Added Edge Dominating Set on fixed-maximum-degree graphs as a B(k) FPT decision consequence, and general-graph exact optimization with an optimum witness as a B(m) consequence measured by the original edge count.
- Added a separate general-k EDS obstacle note. The checked quadratic-vertex/cubic-edge kernel does not yield O(k) Boolean variables; the vertex-cover necessary condition and a P4 example do not justify reusing VC kernel guarantees. This is not an impossibility or latest-best claim.
- The snapshot now has 13 FPT entries, 12 exact entries, and 10 candidate/obstacle notes. Scoped AI audits are recorded for the three updated/new entries and the general-EDS note; no human review or verification of the assumed SAT theorem is asserted. Existing SAT assumptions remain pinned and unchanged.

- VCの英日導出を拡充。辺の節は既存の頂点変数だけで書け、個数制約の追加変数はO(k)、全体は変数O(k)・節O(k²)となるため、SATの一般密度版を使うことを明示。上界自体は変更していません。
- METHODS.md第2節にAND・OR・XORの具体的な節、平衡加算木のサイズ評価、任意の予算との比較器、4入力の和を2以下にする例を追加。Sinzの文献を加え、その最適化された符号化と、ここで用いる幅3・一意拡張の明示的実装を区別しました。
- 最大次数を固定したEDSのB(k)のFPT判定と、元の辺数mを尺度にする一般グラフのB(m)の厳密最適化・最適解復元を追加。
- 一般kのEDSは別の候補・障害として記録。確認した二乗頂点・三乗辺カーネルではO(k)変数が得られず、頂点被覆という必要条件やP4の例からもVCの保証をそのまま使えないことを説明。不可能性や最新最良の主張ではありません。
- 現在はFPT 13項目、厳密12項目、候補10項目。更新・追加した3項目と一般EDSの記録には範囲限定のAI監査を記録し、人間の確認や元のSAT定理の検証とは扱いません。SATの仮定と固定版は維持しています。

## 2026-10-28 — Complexity-theoretic consequences / 計算量理論への影響

- Added matched English and Japanese companion notes, [COMPLEXITY.md](COMPLEXITY.md) and [COMPLEXITY.ja.md](COMPLEXITY.ja.md), with conditional scope, draft status, and exact primary-source locations.
- Explained FPT = M[1] under the assumed effective subexponential SAT algorithms; included the threshold argument and known complete miniaturizations with explicit measures, unary padding, parameters, and FPT Turing completeness. Recorded logarithmically normalized Vertex Cover separately, preserving the source's reduction-type qualification.
- Distinguished the continued validity of W-hardness reductions from the loss of ETH as a quantitative lower-bound premise. Added the fixed-width obstacle in the direct binary Clique encoding.
- Explained why the current SAT upper bounds do not establish NP versus EXP, and why the stronger hypothetical 2^{N^{o(1)}} bound would suffice. No logical-independence claim is made.
- Recorded Williams's qualitative E^NP circuit lower bound and the manuscript's stronger, infinitely-often quantitative corollary with distinct provenance and assumption scope.
- Linked the notes from both READMEs and generated indexes; added eight primary references to the shared source register and updated maintenance guidance. The algorithm-entry schema, 23 entries, 9 candidates, pinned SAT assumptions, and their review labels are unchanged.

- 英日の解説を追加し、条件付きの範囲、draft表示、一次資料の参照箇所を明記。
- 実効的な劣指数時間SATの仮定から FPT = M[1] を得る閾値の議論を説明。完全なミニ化問題の尺度・単項padding・パラメータ・FPT Turing完全性を明示し、対数で正規化したVertex Coverは、出典の帰着種別の留保を保って別に記載。
- W困難性の帰着が有効であることと、ETHを定量的な下界の前提として使えなくなることを区別。Cliqueの直接的な二進符号化で節幅が増える問題を説明。
- 今回の上界からNP対EXPを決着できない理由と、より強い仮定なら時間階層定理で分離を導けることを記載。論理的独立性は主張しない。
- Williamsの定性的な回路下界と、元原稿の「無限に多くの入力長」に対する定量的な系を、由来・仮定を分けて記録。
- READMEと生成索引からのリンク、8件の一次資料、更新手順を追加。個別アルゴリズムのスキーマ、23項目・候補9項目、固定されたSATの仮定、既存の確認状況は維持。

## 2026-10-28 — Initial public publication / 初回公開

- Published the bilingual catalog at [ono-work/sat-algorithm-consequences](https://github.com/ono-work/sat-algorithm-consequences) using `agent-maria`, with 12 FPT entries, 11 exact-algorithm entries, and 9 candidate/obstacle notes.
- Confirmed public visibility, branch `main`, and the GitHub author/committer association with `agent-maria` for initial commit [ca01598](https://github.com/ono-work/sat-algorithm-consequences/commit/ca0159823fdef57bf970de2dae9cb3bccb2702d8).
- Retained the Codex provenance and verification notice, all draft labels, and the unselected license. Publication does not change the mathematical review status.

- `agent-maria` から上記の公開リポジトリへ英日カタログを公開。FPT 12項目、厳密アルゴリズム11項目、候補・障害の記録9項目を収録。
- 公開範囲がpublic、ブランチが `main`、初回コミットの作成者・コミッターがGitHub上で `agent-maria` に対応することを確認。
- Codexによる調査と未確認であることの注意書き、すべてのdraft表示、ライセンス未選定の状態を維持。公開によって数学的な確認状況が変わるものではない。

## 2026-10-28 — Publication target prepared / 公開先の準備

- Recorded the selected public destination `ono-work/sat-algorithm-consequences`, publishing account `agent-maria`, and branch `main` in the maintenance documents.
- Added GitHub CLI web authentication and account verification before repository creation/upload; distinguished authentication from Git commit identity and preserved the workflow for existing repositories.
- Left the license unselected and all mathematical data and review labels unchanged. This records preparation, not successful publication.

- 公開先 `ono-work/sat-algorithm-consequences`、公開に使うアカウント `agent-maria`、ブランチ `main` を手順書に反映。
- リポジトリ作成・アップロード前のGitHub CLIによるWeb認証とアカウント確認を記載。認証とコミットの作成者情報を区別し、既存リポジトリを保つ手順を明示。
- ライセンスは未選定のまま、数学的データと確認状況は変更しない。公開完了ではなく準備の記録。

## 2026-10-28 — Codex provenance and verification notice / Codexによる調査と未確認であることの明示

- Made explicit in both READMEs that Codex carried out most research, derivation, and writing, and that the maintainer has not carefully verified every entry.
- Distinguished relatively direct reductions and linear-size encodings from verified correctness; asked readers to check sources and derivations before research use or citation.
- Kept the three-paragraph motivation and all mathematical entries and review statuses unchanged.

- 調査・導出・記述の大部分をCodexが行い、管理者が各項目の正しさを詳細に確認した資料ではないことを英日で明示。
- 比較的直接的な帰着・線形サイズの符号化に基づくことと正しさの確認を区別し、研究での利用・引用時に原典と導出の確認を依頼。
- 冒頭の経緯三段落、数学的な各項目、確認状況は変更しない。

## 2026-10-28 — Three-paragraph motivation / 三段落による動機の整理

- Reorganized the opening around the announcement and independent review group, quantitative limits of transferring SAT speedups, and the maintainer's motivation to share exact/FPT consequences.
- Linked Kintali's simplified exposition and Cook's introductory article as background reading; retained the existing pinned mathematical assumptions.
- Moved AI-assisted preparation and continuing correction policies to their own section after the three-paragraph introduction.

- 発表と独立検証グループ、SATの高速化を帰着で移す際の定量的な制約、exact/FPTの波及効果を共有する動機の三段落に再構成。
- Kintaliの簡易版とCookの紹介記事へのリンクを追加。計算量の根拠とする既存の仮定は変更しない。
- AIによる作成と継続的な訂正の方針を、三段落の後の独立した節へ移動。

## 2026-10-28 — Historical introduction / 冒頭の経緯説明

- Added a bilingual account of the October 26 OpenAI announcement, the motivation to investigate consequences beyond SAT, and the expansion from FPT to exact algorithms.
- Distinguished the public announcement date from the pinned October 25 manuscript revision. Linked the primary announcement and manuscript.
- Brought AI-assisted investigation, conditional scope, and the intended continuing correction process into the opening; moved version-management details into a separate section.

- 10月26日のOpenAIの発表から、SAT以外への帰結に関心を持ち、FPTから厳密アルゴリズムへ対象を広げた経緯を英日で追加。
- 発表日と対象原稿の10月25日改訂日を区別し、一次資料へのリンクを追加。
- AIによる調査、条件付きの対象範囲、継続的に訂正する方針を冒頭に移し、版管理の説明を独立した節に整理。

## 2026-10-28 — FPT and exact-algorithm scope extension / FPT・厳密アルゴリズムへの対象拡張

- Expanded the living bilingual reference to **12 FPT entries and 11 exact-algorithm entries**, with **9 candidate/obstacle notes**. All entries and candidates remain draft.
- Adopted the proposed title **Parameterized and Exact Algorithms from Faster SAT** and proposed repository/archive slug `sat-algorithm-consequences`.
- Added schema version 2: FPT/exact tracks; explicit k, n, m, or n+m measures; decision, counting, optimization, and search variants; and separate catalog-deduction/source-corollary provenance.
- Added generated FPT and EXACT indexes in both languages and retained the overall catalog. Bounds now substitute each entry's declared measure.
- Extended maintenance guidance to count preservation and unique extension, objective preservation and reconstruction, encoded input lengths, sparse/dense distinctions, and binary weights.
- Kept classical-benchmark comparisons separate from latest-best surveys; preserved the original pinned assumptions and review/source rules.

- 英日の継続参照資料を **FPT 12項目・厳密アルゴリズム11項目・候補9項目** に拡張。項目と候補はすべてdraft。
- 題名とリポジトリ・アーカイブ名の候補を上記のとおり拡張。
- schema version 2で区分、k/n/m/n+mの尺度、判定・計数・最適化・探索の版、原稿の系とカタログ側の導出の由来を明示。
- 英日それぞれのFPT・EXACT索引を追加し、全体一覧も維持。各項目の尺度に対応した上界を生成。
- 計数保存・一意拡張、目的関数の保存・解の復元、入力符号長、疎密、二進重みを扱う更新手順を補完。
- 古典的基準との比較と最新最良上界の調査を区別し、既存の固定された仮定・確認状態・出典の規則を維持。

## 2026-10-28 — Initial draft / 初版草稿

- Added 12 bilingual derivation drafts and 4 candidate/obstacle notes.
- Pinned the October 25 SAT manuscript and formalization-scope description to Git commit `42907c9e999cc00d6abe7a50bfc1023250edd1b9` and their SHA-256 hashes.
- Separated general-density, sparse, and reported-formalization assumptions.
- Added a shared-data renderer, investigation/audit/update prompts, and issue templates.
- All entries remain draft; no human-review claims or systematic latest-best comparisons were added.

- 英日12項目の導出草稿と、4項目の候補・障害を追加。
- SAT原稿と形式化の範囲説明の版を、上記コミットとSHA-256で固定。
- 一般密度・疎な場合・形式化の説明にある上界を別々の仮定として記録。
- 共通データからの生成、調査・監査・更新タスク、Issueテンプレートを追加。
- 全項目はdraft。人間の確認済みという表示や、最新の最良上界を調べ尽くしたという主張は付けていない。
