# SAT高速化から導かれるパラメータ化・厳密アルゴリズム

[English](README.md) · [FPT](FPT.ja.md) · [After ETH・FPT](AFTER_ETH_FPT.ja.md) · [厳密アルゴリズム](EXACT.ja.md) · [計算量理論](COMPLEXITY.ja.md) · [全体一覧](CATALOG.ja.md) · [候補・障害](CANDIDATES.ja.md) · [仮定と出典](ASSUMPTIONS.ja.md)

## このカタログを作るに至った経緯

2026年10月26日、OpenAIは、指数時間仮説（Exponential Time Hypothesis; ETH）の反証を主張する研究結果を[発表](https://openai.com/index/building-scientific-understanding-with-academic-communities/)し、原稿 [*The Exponential Time Hypothesis is False*](https://github.com/openai/math/blob/42907c9e999cc00d6abe7a50bfc1023250edd1b9/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf)と関連するLean形式化を公開しました。これは、固定幅CNFの充足割当てを決定的な劣指数時間・多項式領域で厳密に数えられるという主張です。OpenAIは、Russell Impagliazzo、Ramamohan Paturi、Ryan Williamsの3氏が率いる独立した研究者グループが、その検証と理解を進めると説明しています。すでにShiva Kintaliによる簡易版 [*A simplified proof of ETH is false*](https://shivakintali.github.io/papers/ETH.pdf)や、[John D. Cookによる紹介記事](https://www.johndcook.com/blog/2026/10/27/eth-false/)も公開されており、2026年11月27日には，Mazor–PassによるGIRを用いた[初等的な別証明](https://eccc.weizmann.ac.il/report/2026/347/)も公開されました．その主張の範囲は[後述](#mazor-pass-gir)します．こうした動きからも、この結果の正しさや意味への関心の広がりがうかがえます。

結果の正しさを確かめることはもちろん重要ですが、**正しいと仮定した場合に、どのような影響があるのかを見極めることも重要**だと考えます。この主張の核心には、固定幅のSATに対して、従来想定されていたより高速なアルゴリズムが存在するかもしれない、という可能性があります。NP完全性の理論から、多くの問題はSATへ帰着できるため、その高速化が他の問題にも及ぶことが期待されます。ただし、NP完全性は多項式時間帰着に基づく概念であり、帰着先の変数数などが、元の問題で測りたいサイズに対して大きく増えることがあります。そのため、SATの劣指数時間アルゴリズムから、すべてのNP完全問題に対する劣指数時間アルゴリズムや既知上界の改善が直ちに導かれるわけではありません。現時点で直接に導ける高速化の範囲には、帰着のサイズや前処理のコストによる制約があります。だからこそ、まず既存の結果や標準的な帰着から素直に導ける帰結を整理し、どの問題に、どの程度の波及効果があるのかを具体的に確かめることが重要です。

私自身もこの波及効果に興味を持ち、具体的に何が導けるのかを調べたいと考えました。同じ疑問を持つ方も多いのではないかと思い、調べた内容を日本語と英語のカタログとしてここに整理し、共有することにしました。最も直接的な対象は **exact exponential-time algorithmsの高速化**ですが、符号化や部分問題への縮約など、技術的に似た構造を持つ **FPTアルゴリズムの設計**にも同じ視点を適用できます。本カタログではこの両方を対象に、判定・計数・厳密最適化を含むアルゴリズム上の帰結を集め、どの入力サイズやパラメータについて、どのような条件のもとで高速化が得られるのかを記録していきます。

## 作成・確認・更新方針

**本カタログの文献調査、帰結の列挙、導出の作成、文章化の大部分はCodexによるものです。私自身が各項目を一つずつ精査し、正しさを確認した資料ではありません。** 多くの項目は、既知の結果と比較的直接的な帰着や線形サイズの符号化を組み合わせたものですが、前提条件の見落とし、符号化や計算量評価の誤り、文献の読み違いなどが残っている可能性があります。議論が単純に見えることや、AIによる点検を経ていることを、人間による独立した正しさの確認と同一視しないようご注意ください。

元のSATアルゴリズムの主張を仮定した場合でも、そこから導く個々の帰結の正しさまで保証するものではありません。各項目には出典、使用する仮定、符号化のサイズ、導出、確認状況を記録していますが、**研究で利用・引用する際には、対応する原典と導出をご確認ください。** 確認が行われた場合は、その対象と範囲を記録します。

個別アルゴリズム項目の上界は、その項目で指定するSATアルゴリズムの主張を仮定したものです。解説には、無条件の事実と、SH・#SHなど別途明記した仮説の下での下界も記録します。出典に明記された系、既知の結果を組み合わせた導出、追加調査が必要な候補を区別し、掲載自体によって新規性や網羅性を主張するものではありません。各項目は確認状況を明記した草稿として公開し、GitHub上で文献の追加や原稿の改訂、誤りの指摘に応じて継続的に更新する方針です。誤りや抜けの指摘、関連文献の補足、項目の追加を歓迎します。

## 対象とする版

初版では *The Exponential Time Hypothesis is False* の**2026年10月25日改訂版**を対象にします。これは10月26日という発表日とは別の日付です。原稿と形式化の範囲説明は、GitのコミットとSHA-256で版を固定しています。両者で異なる計算時間は、別の仮定として管理します。具体的な主張と出典は[仮定一覧](ASSUMPTIONS.ja.md)を参照してください。

<a id="mazor-pass-gir"></a>

### 関連する初等的な別証明：Mazor–Pass

[Mazor–Pass，*Counting from Geographic Information Retrieval: An Elementary Refutation of ETH*](https://eccc.weizmann.ac.il/report/2026/347/)（ECCC TR26-347，原稿日付2026年11月25日，公開11月27日）は，別の自己完結した証明を提示しています．GIRは人工的なアドレスと短い線形hintを使って復号を局所化します．第4節の計数ではhintを列挙し，その整合性も課しています．SATの結果自体の証明を簡略化する文献として位置づけます．

出典の主張は，**固定した各** $\varepsilon>0$ に対する以下の形です．定数や多項式の次数は $\varepsilon$ に依存し得ます．$n,m$ は元の変数数・節数，$N$ は出現分割後の変数数です．

| 対象 | 記載された計算時間 | 参照箇所 |
| --- | --- | --- |
| 各変数の出現回数が高々3の3CNFの計数 | $2^{\varepsilon N}\operatorname{poly}(N)$ | Theorem 1，p.1 |
| 出現回数を制限しない3CNFの計数 | $2^{\varepsilon m}\operatorname{poly}(n+m)$ | Corollary 11，p.15 |
| 出現回数を制限しない3SATの判定 | $2^{\varepsilon n}\operatorname{poly}(n+m)$ | Corollary 12，p.15，付録A |

さらにRemark 9（p.15）は，出現回数を制限した後のインスタンスについて

$$
2^{O(N(\log\log N)^2/\sqrt{\log N})}
$$

という明示的な時間を記載しています．Lemma 10により $N\le3m$ なので，代入すれば**節数に関する**同じ形の上界も得られます．計数では，宣言されている未使用変数が $u$ 個あれば，先に取り除き，最後に $2^u$ 倍を戻します．付録のOR分解には互いに素という条件がなく，その計数値を単純に足しても，元の変数数に関する計数上界にはなりません．

この文献は出典として追加し，カタログの定量的な依存先は移しません．Remark 9の明示的な時間は，元の変数数で測ったカタログの一般密度版の定量的上界ではなく，原稿には既存のプロファイルで使う多項式領域の保証も明記されていません．この出典注記で確認したのは主張の範囲と参照箇所であり，新旧の証明全体の検証や証明支援系による形式化ではありません．著者らはAI Statement（p.15）でChatGPT（Astra）の広範な支援も開示しています．

## 現在の内容

12月13日の更新では，Hamiltonicity と fixed-rank packing / covering の新しい *After ETH* 結果を本表へ反映しました．Koana–Kumabe–Nederlof [2612.05927](https://arxiv.org/abs/2612.05927) の directed Hamiltonian Cycle に対する決定的 $2^{O(n(\log\log n)^2/\sqrt{\log n})}$ 時間・多項式領域上界を [exact本表](EXACT.ja.md)へ追加し，標準帰着により無向cycleとdirected/undirected Hamiltonian Pathも同じ項目で扱います．Ajaykrishnan–Lokshtanov–Saurabh–Xue [2612.06420](https://arxiv.org/abs/2612.06420) の片側誤り乱択 $2^{O_\delta(n/\log^{1/2-\delta}n)}$ 経路も，minimum-cost Hamiltonian cycleを保存する疎化とmodular-counting符号化を含む独立経路として記録しました．旧Hamiltonian Cycle候補は削除しました．

同時に Kundu–Panolan–Saurabh–Zehavi [2612.10660](https://arxiv.org/abs/2612.10660) の $d$-Set Packing，$d$-Set Cover，Max $k$-Coverage を [FPT本表](FPT.ja.md)へ追加しました．固定 $d$ の下で決定的 $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ で，同じ形はuniverse sizeを尺度にしても成り立ちます．[計算量理論第4.1節](COMPLEXITY.ja.md#w1-exact-subexp)には，fixed $d$ → 最大集合サイズ $o(\sqrt{\log n})$ → unrestricted Set Cover という三段階を追記し，最後の $2^{o(n)}$ が $\mathrm{FPT}=\mathrm{W[1]}$ と同値になる境界を明確にしました．現在の本表は **FPT 29項目・exact 20項目の計49項目**，候補・障害は **10項目**です．

12月12日の更新では、[FPT本表](FPT.ja.md)で固定幅 A/B のどちらを使うかと、合成後の上界を明記しました。Cluster Editing、固定ランク Hitting Set、二つの葉・閉路の問題、一般 EDS と二部 Vertex Cover 後悔などを追加しました。一般 EDS と後悔は、幅3の符号化から従う上界を掲載しています。

さらに12月10日の更新で，Koana–Kumabe の [*On Problems Exactly as Hard as FPT = W[1]*](https://arxiv.org/abs/2612.10657) を追加しました．[計算量理論の第4.1節](COMPLEXITY.ja.md)を，「Connected Vertex Cover に劣指数時間があれば FPT = W[1]」という片方向の障壁から，**Set Cover（universe size），Unweighted Steiner Tree（terminal数），Connected Vertex Cover（解サイズ），Directed $k$-Path（$k$）の各 $2^{o(p)}\mathrm{poly}$ と $\mathrm{FPT}=\mathrm{W[1]}$ がすべて同値**というTheorem 1.1を中心に書き換えました．Theorem 1.2のmultilinear monomial detection，Section 3の $O(h(k)\log n)$ 型の逆向き帰着，Section 4のminiaturizationとの同値も記録しています．これにより，現在の固定幅SAT高速化から得られる $\mathrm{FPT}=\mathrm{M[1]}$ と，さらに強い $\mathrm{FPT}=\mathrm{W[1]}$ の間の壁を，自然なアルゴリズム問題として具体的に表せるようになりました．

同じ12月10日の追記で，Cluster Editing の Theorem 1.2 の指数の転記を修正しました。正しくは分子が $k(\log\log(k+4))^{1/9}$ で，$k$ は $1/9$ 乗の外です。また，Kundu–Panolan–Saurabh–Zehavi の第2の *After ETH* 論文 [*Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660) の Theorem 5.4 を追加しました。Quantitative $d$-SAT Assumption の下で，一般グラフの Edge Dominating Set / Minimum Maximal Matching を決定的 $2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}$ 時間で解きます。これにより一般 EDS の候補記録は「直接カーネル＋SAT経路の障害」として残しつつ，問題自体には別技法による劣指数アルゴリズムがあることを明記しました。さらに，二部グラフで全頂点の費用区間が $[0,1]$ の Vertex Cover min-max regret について，最適後悔値が Minimum Maximal Matching / Edge Dominating Set の最適値と一致することから，**regret $\le k$ 判定にも同じ $k$ と同じ時間上界がそのまま移る**ことを専用ページにカタログ側の系として記録しました。

12月10日の更新では，Kundu–Panolan–Saurabh–Xue–Zehavi の [*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668) を，パラメータ化アルゴリズム側の体系的な基準文献として追加しました．[専用の英日解説](AFTER_ETH_FPT.ja.md)では，Vertex Cover，固定ランク Hitting Set，Cluster Editing，coloring，連結性問題などの肯定的結果と，Connected Vertex Cover・Min-Weight 3-SAT に対する W[1] の壁を整理しています．Vertex Cover にはこの論文を一次資料として追加し，一般 d-Hitting Set・Cluster Editing・Tournament Feedback Vertex Set の候補記録は，「問題が未解決」という意味ではなく，「単純な直接符号化／カーネル代入の経路だけでは得られない」という記録に修正しました．本表の A/B 二種類の生成スキーマでは論文固有の対数指数をそのまま表せないため，それらの結果は専用ページに記録しています．個別アルゴリズム35項目・候補11項目という件数は変えていません．

11月28日の更新では，[Mazor–Passによる初等的な別証明](#mazor-pass-gir)を経緯と出典一覧に加え，節数に関する正確な計数と，変数数に関するSAT判定を区別しました．既存のアルゴリズム35項目，候補11項目，それらが依存する固定版の仮定は維持しています．

11月27日の更新では，解説に **Euclidean TSP** を追加しました．[厳密アルゴリズムの上界とSH下界](COMPLEXITY.ja.md#euclidean-tsp)，[SATによる改善のための目標](COMPLEXITY.ja.md#euclidean-tsp-sat-transfer)，[SH・rSHの下での近似精度の下界](COMPLEXITY.ja.md#euclidean-tsp-approximation)を扱います．厳密上界の計算モデルは平方根を扱うreal-RAMであり，モデルをそろえたpower indexの例として平方距離版を別に示します．全Boolean変数数$O(n^{1-1/d})$の正確な固定幅符号化だけでも，第8.7節の構成・問い合わせのビット長と回数・復元に関する多項式のコスト条件も満たせば，一般密度版SATから対数因子分の改善に十分です．そのようなTSP符号化は未導出です．近似については，既存のギャップ保存帰着を組み合わせ，SHの下で$(1/ε)^{d-1}$の固定べきの改善を排除するカタログ側の帰結を示します．有界誤り乱択にはrSHを用い，従来のGap-ETHによる全てのlittle-o改善の排除までは回復しません．候補一覧にSATへの未完成の経路を加え，一次資料5件と範囲限定の確認を記録しました．個別アルゴリズム35項目と固定されたSAT仮定は維持しています．

11月7日の更新では、MIT Hardness Groupの[*ETH is Dead, Long Live SH*](https://arxiv.org/abs/2611.02650v1)を受け、[**SH・#SHの下で残る下界**](COMPLEXITY.ja.md#sh-lower-bounds)を追加しました。Vertex Coverに対するカタログの劣指数時間上界と、SHが排除する指数の固定べきの改善を比較し、以前のETH下界から対数因子の区別が失われることを説明します。また、variable-mini-3SATは指定したSATアルゴリズムの仮定からFPTになる一方、SHの下では固定した$c$による$2^{O(\kappa^c)}L^{O(1)}$時間では解けない、というカタログ側の帰結を別に示しました。これらの下界の仮説は、上界の前提とは区別します。[METHODS第9節](METHODS.md)の印・偶奇による計数の技法には、Bannach–Demaine–Gomez–HecherのSOSA 2026論文への帰属を明記し、既存5項目にも出典を補いました。個別アルゴリズムの項目数は維持しています。

10月29日の更新では、解説に[**XP・XNLPと時間・領域の同時上界**](COMPLEXITY.ja.md#xp-xnlp)を追加しました。無条件の真包含 FPT ⊊ XP、小さい固定幅SAT符号化から得られる条件付きFPT、XNLPやSlice-wise Polynomial Space Conjectureに波及するために必要な追加の進展を分けて説明します。分解が与えられたCliqueでは、その幅を頂点数の対数で割ったパラメータについて肯定的な帰結を得ます。同じ正規化をしたIndependent Set・Dominating Setとの違いも示し、なお大きな課題が残ることを説明します。SATの仮定との論理的独立性を証明したという主張はしていません。解説内の議論として収録し、下記の個別アルゴリズムの項目数は維持しています。

10月28日の更新では、[偶奇による包含排除](METHODS.md)を共通手法に追加しました。目的の個数を固定幅#SATの二つの計数値の差として表し、[Dominating Setの計数](docs/ja/exact-count-dominating-sets.md)と[最小Dominating Set・最適解の復元](docs/ja/exact-minimum-dominating-set.md)を、密なグラフでも元の頂点数nに関する一般密度版のA(n)で扱います。従来のB(n+m)の導出と、密度を固定した場合のB(n)も残しています。この手法は正確な計数を使い、補助的な二つの式のどちらかの充足可能性だけでは目的の条件を判定できません。

新規項目として、[極大独立集合・極小Vertex Coverの計数](docs/ja/exact-count-maximal-independent-sets.md)、[最小独立支配集合・Upper Vertex Cover](docs/ja/exact-minimum-independent-dominating-set.md)、[変数数と節数の和を尺度にする任意幅CNFの計数](docs/ja/exact-count-unrestricted-cnf.md)、元の頂点数を尺度にする[固定有限禁止族への頂点削除](docs/ja/exact-count-finite-obstruction-vertex-deletions.md)と[Tournament Feedback Vertex Set](docs/ja/exact-count-tournament-feedback-vertex-sets.md)の計数・最適化を追加しました。FPT側には、vertex cover numberをパラメータにした[最大Clique](docs/ja/clique-vertex-cover.md)と[指定サイズのクリークの計数](docs/ja/count-cliques-vertex-cover.md)、[rankと最大・最小の正の出現回数の比を固定したHitting Set](docs/ja/bounded-ratio-occurrence-hitting-set.md)を加えました。

2026年10月28日の更新で、[**計算量理論への影響**](COMPLEXITY.ja.md)を追加しました。条件付きの FPT = M[1]、ミニ化された具体的な問題とパラメータ、W階層やETHに基づく下界への影響の範囲、NPとEXPの関係で重要となる二つの劣指数時間の違い、回路下界を扱います。この解説もCodexが作成した草稿で、人間による正しさの確認は記録されていません。個別アルゴリズムの項目数には含めません。

同日の先の更新では、[Vertex Coverの導出](docs/ja/vertex-cover-solution-size.md)と[個数制約の符号化の解説](METHODS.md)に、具体的なゲートの節、計算例、変数O(k)・節O(k²)の区別を追記しました。また、[最大次数を固定したEdge Dominating Set](docs/ja/bounded-degree-edge-dominating-set.md)と、[辺数を尺度とする厳密最適化](docs/ja/exact-edge-dominating-set.md)を追加しました。一般グラフで解サイズだけをパラメータにした場合は、[候補・障害](CANDIDATES.ja.md)に未導出の項目として別に記録しています。

**FPT 29項目、厳密アルゴリズム20項目の計49項目**と、**10項目の候補・障害の記録**を英日で収録しています。10月28日の包含排除の更新で追加・更新した12項目と、先に確認したVC・EDSの3項目を合わせた **15項目** に、対象範囲を限定した **AI監査** の記録があります。一般EDSとEuclidean TSPの候補にも範囲限定のAI監査を記録し、残る34項目と候補9項目は **draft** です。11月7日の更新では、このうち5項目に出典の帰属に限定した確認を追加し、確認済み項目の件数は変えていません。解説の各節に対する確認は、その解説内で別に記録します。人間による確認の記録はありません。調査・導出・記述の大部分はCodexによるもので、AI監査は元のSAT定理の認定や人間による正しさの検証に代わるものではありません。計数と非重み付き最適化は別の版として記録し、明記した項目では最適解の復元も扱います。現在の最良アルゴリズムとの系統的比較は今後の調査項目です。Perfect Matchingの項目では、permanentの古典的な比較用上界だけを、その範囲を明記して収録しています。

| 区分 | 代表的な対象 | 主な尺度 |
| --- | --- | --- |
| [FPT](FPT.ja.md) | 線形カーネル、小さいmodulator、目標値による縮小を使う判定・計数・最適化、vertex cover numberをパラメータにしたClique | 意味を各項目で指定するパラメータ $k$ |
| [厳密アルゴリズム](EXACT.ja.md) | 頂点・辺の選択、支配、固定禁止パターンへの削除、固定領域CSPなどの計数・最適化、任意幅CNFの計数 | 各項目で指定する $n$、$m$、$n+m$ |
| [計算量理論](COMPLEXITY.ja.md) | クラスの一致、M[1]完全問題、XP・XNLPと時間・領域の同時上界、SH・#SH下界とパラメータ依存性、古典的クラスへの帰結の限界、回路下界 | クラス・パラメータ・帰着の種類・計算モデルを明記 |
| [候補・障害](CANDIDATES.ja.md) | 解サイズをパラメータにした直接経路の一般Edge Dominating Set、行列の次元に関する密なpermanent、Chromatic Number、二進重み問題，Euclidean TSPなどの未完成の導出 | 問題名だけで一括せず、目標とする尺度を明記 |

FPT・厳密アルゴリズムの両方で、定性的な帰結が出典に明記されている項目には `source-corollary` を付けます。その場合も、定量的な上界は本カタログで導出することがあります。帰結自体を本カタログで導出した項目には `catalog-deduction` を付けます。いずれも新規性の主張を意味しません。

## 1項目に記録するもの

**問題 × パラメータまたはサイズ尺度 × 入力クラス × 問題の版**を1項目にします。固定定数、前処理、補助変数を含むBoolean変数数 $N$、節数 $M$、節幅 $w$、使用する仮定、短い導出、適用範囲、定理番号付きの出典、確認状況を記録します。判定・計数・最適化・探索を区別し、判定カーネルが自動的に解の個数も保存するとは扱いません。

3種類の仮定から、次の上界を区別して表示します。

| 仮定 | 指定する尺度 $s$ に関して得られる上界 |
| --- | --- |
| 原稿・$N=O(s)$、節数は多項式 | $A(s)L^{O(1)}=2^{O(s\log\log s/\sqrt{\log s})}L^{O(1)}$ |
| 原稿・$N+M=O(s)$ | $B(s)L^{O(1)}=2^{O(s/\sqrt{\log s})}L^{O(1)}$ |
| 公開された形式化の範囲説明・$N=O(s)$ | $2^{O(s(\log\log s)^2/\sqrt{\log s})}L^{O(1)}$ |

$L$ は元の入力の符号長、$s$ は明記したパラメータまたはサイズ尺度です。いずれも節幅が固定で、符号化の長さが元の入力長の多項式以下であることを要求します。$N+M=O(s)$ の場合は、計数を保存するpaddingで密度を定数にできます。[METHODS.md](METHODS.md)に導出があります。小さい尺度では対数を適宜正則化します。固定した問題定数により、Oの定数や多項式次数は変わります。使っている前提は具体的なアルゴリズムの上界であり、単に「ETHが偽」という命題だけから導くものではありません。

辺数やincidenceの総数を尺度にする上界は、そのまま表示します。例えばPerfect Matchingの計数に対する $B(m)$ は、$m=O(n)$ なら $n$ に関しても劣指数ですが、任意の密なグラフについて同じことは言えません。一般の重み付き版や、より広い代数的表現は、別途サイズと演算コストを調べる必要があります。

## 状態の意味

導出の状態と、誰が確認したかを別々の欄にします。

| 表示 | 意味 |
| --- | --- |
| `derivation-available` | 条件付きの具体的な導出を掲載している。 |
| `candidate` | 導出を引き続き調べる必要がある。 |
| `not-obtained-by-this-route` | 記載した方法では目標の上界を示せていない。高速化の不可能性を意味しない。 |
| `draft` | 確認の記録がまだ付いていない。 |
| `ai-audited` | 記載した範囲をAIが点検した記録がある。 |
| `human-reviewed` | 名前を記録した人が、対象の版と範囲を確認した。 |

草稿も、状態を表示して公開できます。確認状況は個々の項目についてのもので、元のSAT定理の正しさの認定ではありません。機械的チェックはデータと生成物の整合性を調べ、証明や確認者の本人性を検証するものではありません。

## ファイル構成

| ファイル・ディレクトリ | 用途 |
| --- | --- |
| `data/catalog.json` | 個別アルゴリズム・SATの仮定・出典・状態の共通データと、各項目の英日の説明文。 |
| `CATALOG.md`, `CATALOG.ja.md` | 自動生成する全体一覧。 |
| `FPT.md`, `FPT.ja.md` | FPTアルゴリズムの一覧。 |
| `EXACT.md`, `EXACT.ja.md` | 問題の版とサイズ尺度を明記した厳密アルゴリズムの一覧。 |
| `COMPLEXITY.md`, `COMPLEXITY.ja.md` | 計算量理論への影響を扱う手書きの解説。英日の主張と出典の参照箇所をそろえて更新。 |
| `AFTER_ETH_FPT.md`, `AFTER_ETH_FPT.ja.md` | Kunduらの *After ETH* を基準に，SAT高速化後の体系的なFPT結果・技法・転送限界を整理する英日解説． |
| `docs/en/`, `docs/ja/` | 自動生成する各項目のページ。 |
| `ASSUMPTIONS.md`, `ASSUMPTIONS.ja.md` | 仮定の定義と出典の版。 |
| `CANDIDATES.md`, `CANDIDATES.ja.md` | 未完成の導出と具体的な障害。 |
| [METHODS.md](METHODS.md) | 共通の初等的導出とサイズ評価。英日併記。 |
| [RESEARCH_PROTOCOL.md](RESEARCH_PROTOCOL.md) | 発見・導出・点検・更新の手順。 |
| [prompts/](prompts/) | Codexに渡す調査・監査・出典更新の指示。 |
| [AGENTS.md](AGENTS.md) | このリポジトリで作業するAIへの指示。 |

## 更新方法

Python 3.10以降を使います。外部パッケージは不要です。

```bash
python3 tools/render_catalog.py
python3 tools/render_catalog.py --check
```

共通JSONと手書きの手順書を編集し、各項目と一覧を再生成します。計算量クラスへの帰結、パラメータ、帰着の種類、出典を変更する場合は、英日の `COMPLEXITY` を一緒に更新します。元データと生成物を一緒にコミットしてください。個別アルゴリズムの数式・出典ID・確認状況は同じデータから両言語へ出力します。説明文の翻訳が数学的に一致しているかは、別途読み合わせます。

追加調査には[調査用タスク](prompts/investigate.md)、導出の点検には[監査用タスク](prompts/audit.md)、元論文の改訂には[出典更新用タスク](prompts/update-sources.md)を使います。候補追加と誤り指摘のIssueテンプレートも含めています。

## 公開先

本カタログは2026年10月28日に [ono-work/sat-algorithm-consequences](https://github.com/ono-work/sat-algorithm-consequences) で公開しました。公開に使ったGitHubアカウントは `agent-maria`、ブランチは `main` です。ライセンスは未選定です。公開記録と認証・更新の手順は [PUBLISH.md](PUBLISH.md) を参照してください。
