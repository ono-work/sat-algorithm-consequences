# After ETH：パラメータ化アルゴリズム側の体系的研究

[English](AFTER_ETH_FPT.md) · [トップ](README.ja.md) · [FPT](FPT.ja.md) · [計算量理論](COMPLEXITY.ja.md)

更新日：2026-12-10。**状態：draft。** このページは主として Kundu–Panolan–Saurabh–Xue–Zehavi のプレプリント
[*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668)
（arXiv:2612.03668v1，2026年12月2日投稿）の主張を整理する。以下はプレプリントに記載された条件付き結果の要約であり，本リポジトリが証明を独立に検証したことを意味しない。

## 1．この論文の位置づけ

本カタログは，固定幅SATの高速化を仮定したときに，既知のカーネル化・符号化・計数などからどのようなFPTおよびexact exponential-time algorithmが導けるかを整理してきた。このプレプリントは，そのうち**パラメータ化アルゴリズム側を体系的に研究した基準文献**である。

論文は，単純な「問題をSATへ戻す」だけでなく，次の技法を組み合わせる。

- 解を保存する sparsification；
- 選択した要素を少数のBoolean変数で記述する bucket/address 型のコンパクト符号化；
- modulator 境界上だけに変数を置く coloring の符号化；
- Small-Weight Cut&Count による連結性の処理；
- 有向連結性を扱うための sparse subgraph family。

したがって，本カタログで独立に得ていた直接的な系のいくつかは，この論文によって一次資料を持つ結果になった。一方，Cluster Editing や一般の \(d\)-Hitting Set のように，素直な線形カーネル／1要素1変数の経路では足りず，追加技術が本質的な例も明確になった。

## 2．SAT側の主な前提

論文は複数のSAT仮定を分けて使う。以下では \(N\) を変数数，\(M\) を相異なる節の数，\(d\) を固定節幅とする。多項式の入力長因子は省略する。

| 名称 | 論文で使う指数因子 |
| --- | --- |
| Subexponential 3-SAT | \(2^{o(N)}\) |
| Quantitative \(d\)-SAT | \(2^{O_d(N\log\log N/\sqrt{\log N})}\) |
| Clause-Based \(d\)-SAT | \(2^{O_d(M/\sqrt{\log M})}\) |
| Counting \(d\)-SAT | \(2^{O_d(N(\log\log N)^2/\sqrt{\log N})}\) |

最初の定性的仮定は，固定幅3SATに対する実効的な劣指数時間アルゴリズムを要求する。Quantitative \(d\)-SAT は，本カタログの \`sat26-general\` と固定幅で同じ変数数依存を持つ。原典の仮定はさらに、節幅が増える場合にも計算量の幅依存を明示し、一般 EDS の定理5.4はその一様性を使う。Counting \(d\)-SAT は，正確な計数を必要とする連結性問題で用いられる。

## 3．代表的なFPT帰結

下表は，最近の *After ETH* 系プレプリントから代表的なパラメータ化結果を抜粋したもの。いずれも元入力長に関する多項式因子を伴う。

| 問題・パラメータ | 前提 | 主張された時間 | 乱択性 |
| --- | --- | --- | --- |
| Vertex Cover；解サイズ \(k\) | Quantitative \(d\)-SAT | \(2^{O(k\log\log k/\sqrt{\log k})}|I|^{O(1)}\) | 決定的 |
| 固定 \(d\) の \(d\)-Hitting Set；解サイズ \(k\) | Quantitative \(d\)-SAT | \(2^{O_d(k(\log\log k)^2/\sqrt{\log k})}|I|^{O(1)}\) | 決定的；より簡単な乱択版もあり |
| Cluster Editing；編集予算 \(k\) | Quantitative \(d\)-SAT | \(\displaystyle 2^{O(k(\log\log(k+4))^{1/9}/(\log(k+2))^{1/18})}|I|^{O(1)}\) | 決定的 |
| 固定 \(q\) の \(q\)-Coloring / List \(q\)-Coloring；vertex cover number \(k\) | Quantitative \(d\)-SAT | \(2^{O_q(k\log\log k/\sqrt{\log k})}n^{O_q(1)}\) | 決定的 |
| 固定 \(q,h\) の同問題；treedepth \(\le h\) への削除距離 \(k\) | Quantitative \(d\)-SAT | \(2^{O_{q,h}(k\log\log k/\sqrt{\log k})}n^{O_{q,h}(1)}\) | 決定的 |
| Max Leaf Spanning Tree；葉の目標数 \(k\) | Counting \(d\)-SAT | \(2^{O(k(\log\log k)^3/\sqrt{\log k})}|I|^{O(1)}\) | 片側誤り乱択 |
| Feedback Vertex Set；削除予算 \(k\) | Counting \(d\)-SAT | \(2^{O(k(\log\log k)^{3/19}/(\log k)^{1/38})}|I|^{O(1)}\) | 片側誤り乱択；完全な証明は companion paper に委ねる部分あり |
| Edge Dominating Set / Minimum Maximal Matching；選択辺数の上限 $k$ | Quantitative $d$-SAT | $2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}$ | 決定的 |
| $d$-Set Packing；target $k$ | Quantitative $d$-SAT | $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ | 決定的 |
| $d$-Set Cover；budget $k$ | Quantitative $d$-SAT | $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ | 決定的 |
| Max $k$-Coverage；budget $k$ | Quantitative $d$-SAT | $2^{O_d(k(\log\log k)^4/\sqrt{\log k})}|I|^{O_d(1)}$ | 決定的 |


さらに，Split Vertex Deletion，\(\mathcal H\)-Vertex Deletion，MaxSAT Above Half，Directed Steiner Tree，Strongly Connected Steiner Subgraph，Maximum Leaf Out-Branching なども扱われている。完全な一覧は論文の Table 1 と Appendix D を参照する。

### Vertex Cover

Theorem 1.1 と Section 5 は，Nemhauser–Trotter により高々 \(2k\) 頂点へ縮約し，各頂点の選択変数と個数制約を用いる。辺が \(O(k^2)\) 本あり得ても，各辺は既存変数の二項節 \(x_u\lor x_v\) を一つ追加するだけなので，Boolean変数数は \(O(k)\) のままである。これは本カタログの [Vertex Cover項目](docs/ja/vertex-cover-solution-size.md) と同じ基本経路である。

### \(d\)-Hitting Set

固定 \(d\ge2\) の一般 \(d\)-Hitting Set では，既知のelement kernelだけでは単純に \(O(k)\) 要素へ落とせない。論文は，solution-preserving sparsification と bucket/address 型のコンパクト符号化を用い，単純な1要素1変数の経路を越えて \(2^{o(k)}|I|^{O(1)}\) を得る。したがって，本カタログの候補欄に残すべきなのは「一般 \(d\)-Hitting Set が未解決」という意味ではなく，**直接の1要素1変数経路が失敗する**という事実である。

### $d$-Set Packing / $d$-Set Cover / Max $k$-Coverage

Kundu–Panolan–Saurabh–Zehavi の [*After ETH: Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660) は，fixed rank の packing / covering を体系的に扱います。固定 $d$ と任意の固定 $\rho>0$ に対し，canonical sparsification は $2^{\rho k}|I|^{O_d(1)}$ 時間で，各々 $O_{d,\rho}(k)$ 個の候補集合しか含まないsubfamilyを列挙し，$k$-packingが存在すればそのうち一つがcanonical packingを丸ごと含むようにします。

short-address SAT encodingと組み合わせると，Quantitative $d$-SAT Assumption の下で，$d$-Set Packing，$d$-Set Cover，Max $k$-Coverageはいずれも

$
2^{O_d\!\left(k(\log\log k)^4/\sqrt{\log k}\right)}|I|^{O_d(1)}
$

時間で決定的に解けます。同じ形の上界は **universe size $n$ を尺度にしても**成り立ちます。Set Cover ではminimum coverも最適サイズ $k^*$ に依存する同じ形の時間で求められます。weighted packing / coverageについては，固定範囲の整数重みならexact，一般の非負binary rational weightには固定 $\varepsilon$ の $(1-\varepsilon)$-近似です。

ここで最大集合サイズ $d$ は固定です。これは [Koana–Kumabe の一般 Set Cover のW[1]境界](COMPLEXITY.ja.md#w1-exact-subexp) と矛盾しません。むしろ，

- fixed $d$：現在のSAT高速化から universe sizeについても劣指数化できる；
- unrestricted Set Cover：universe sizeについて effective $2^{o(n)}\mathrm{poly}$ にすること自体が $\mathrm{FPT}=\mathrm{W[1]}$ と同値，

という具体的な境界になります。10660自身も，最大集合サイズが $\lfloor\log_2(k+1)\rfloor$ 程度まで増える場合のSet Packingをopen problemとして残しています。

### Cluster Editing

線形頂点カーネルがあっても編集候補の頂点対は二乗個あるため，素直な符号化では変数数を \(O(k)\) にできない。Theorem 1.2 / Section 7 は，最小編集集合の各編集が元グラフのある誘導 \(P_3\) で唯一の編集対になることを利用し，編集対を3-Hitting Set型の対象として solution-preserving sparsification にかける。これは，本カタログで「単純な線形カーネル＋SAT」では出なかった結果の代表例である。

### Edge Dominating Set と二部 \([0,1]\)-Vertex Cover 後悔

Kundu–Panolan–Saurabh–Zehavi の第2の *After ETH* 論文 [*After ETH: Canonical Sparsification for Set Packing and Covering*](https://arxiv.org/abs/2612.10660) の Theorem 5.4 は，Quantitative \(d\)-SAT Assumption の下で，一般グラフの Edge Dominating Set（同値に Minimum Maximal Matching）を，辺予算 \(k\) に関して

\[
2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}
\]

時間で決定的に解く。論文の方法は packing sparsification と，指定した matching endpoint を保存する replacement argument を組み合わせる。したがって，[候補欄の一般グラフ EDS](CANDIDATES.ja.md#一般グラフのedge-dominating-set--直接カーネル符号化経路) は「問題自体が未解決」という記録ではなく，以前調べた二乗カーネル＋直接SAT符号化の経路が不十分だった、という記録に読み替える。

さらに，これは本カタログ外で以前得ていた **全頂点の不確実費用区間が \([0,1]\) の二部グラフ Vertex Cover** の min-max regret にそのまま移る。二部グラフ \(G\) の vertex cover \(C\) に対し，このモデルでの worst-case regret は

\[
R(C)=\alpha(G[C])=|C|-\nu(G[C]),
\]

である。ここで \(\nu\) は最大マッチングサイズであり，最後の等号に二部性とKőnigの定理を使う。

極大マッチング \(M\) の端点集合 \(C=V(M)\) は vertex cover で，\(M\) は \(G[C]\) の完全マッチングだから \(R(C)=|M|\)。逆に任意の vertex cover \(C\) について \(G[C]\) の最大マッチング \(M\) を取り，これを \(G\) の極大マッチングへ延長する。\(V\setminus C\) は独立なので，新しく加える各辺は \(C\) 内の未マッチ頂点を一つ消費し，高々 \(|C|-2\nu(G[C])\) 本しか追加されない。したがって得られる極大マッチングの大きさは

\[
\nu(G[C])+\bigl(|C|-2\nu(G[C])\bigr)
=|C|-\nu(G[C])
=R(C)
\]

以下である。よって最適値について

\[
\boxed{\min_C R(C)
=\text{minimum maximal matching size}
=\text{minimum edge dominating set size}.}
\]

したがって **regret \(\le k\)** 判定と **Edge Dominating Set \(\le k\)** 判定はパラメータを変えずに同値であり，Theorem 5.4 から，全区間 \([0,1]\) の二部グラフ Vertex Cover の regret \(\le k\) 判定も

\[
2^{O(k(\log\log k)^4/\sqrt{\log k})}|G|^{O(1)}
\]

時間で決定的に解ける。これは Theorem 5.4 自体の主張ではなく，既存の regret–Minimum Maximal Matching 同値性と組み合わせた**カタログ側の系**である。

### Hamiltonicity：頂点数に関する劣指数時間

Hamiltonian Cycleについては，もはや「連結性を小さいSAT符号化でどう扱うか」という候補だけを残す状況ではありません。Koana–Kumabe–Nederlof の [*Subexponential-Time Algorithms for k-Set Cover and Hamiltonicity via Containers*](https://arxiv.org/abs/2612.05927) の Theorem 1.2 は，$n$ 頂点の directed Hamiltonian Cycle を

$
2^{O\!\left(n(\log\log n)^2/\sqrt{\log n}\right)}
$

時間・多項式領域で**決定的**に判定します。container methodでsubexponential個の疎なspanning subgraphを列挙し，各々をtotal incidence $O(N)$ のBoolean CSPへ帰着して，論文のTheorem 2.2を適用します。無向cycleは各辺を両向きarcに置換し，pathは新頂点を1個加える標準帰着で同じ漸近上界になります。この結果は本カタログのexact本表へ移しました。

Ajaykrishnan–Lokshtanov–Saurabh–Xue の [*After ETH: Directed Hamiltonicity in Subexponential Time*](https://arxiv.org/abs/2612.06420) は独立の経路を与えます。任意の固定 $\delta\in(0,1/2)$ に対し，directed / undirected Hamiltonian Cycle / Path を

$
2^{O_\delta(n/\log^{1/2-\delta}n)}
$

時間で解く片側誤り乱択アルゴリズムです。こちらは固定幅の**正確な計数**を直接使います。まずTheorem 1.2で $2^{O(n/\log n)}$ 個の低出次数spanning subgraphを決定的に列挙し，Hamiltonianならそのうち一つが **minimum-cost Hamiltonian cycle** を保持します。その後Theorems 1.3–1.4で，$O(n\log^\varepsilon n)$ 変数のbounded-width CNFとsmall prime $p$ を作り，$\#\mathrm{SAT}(\varphi)\bmod p$ の非零性でHamiltonicityを検出します。

後者のminimum-cost保存は重み付き問題に興味深い構造を与えますが，後段は存在検出なので，これだけで一般binary-weight TSPの厳密最適化上界が得られたとは記録しません。

### 連結性

Theorem 1.3 / Section 9 は Small-Weight Cut&Count を用い，非連結な選択や未支配頂点を持つ選択の寄与を偶奇で相殺する。Connected Dominating Set を頂点数 \(n\) に関して劣指数時間で扱い，既知の \(O(k)\)-vertex kernel と結合して Max Leaf Spanning Tree を葉の目標数 \(k\) に関して劣指数時間にする。

Theorem 1.6 は Feedback Vertex Set に対する片側誤り乱択の \(2^{o(k)}|I|^{O(1)}\) アルゴリズムを述べるが，完全な扱いの一部は companion paper に委ねられている。

## 4．転送の限界と \(\mathrm{FPT}=\mathrm{W[1]}\) の正確な境界

Kunduらの最初の *After ETH* 論文は，固定幅SATの高速化から多数の自然なFPT問題を \(2^{o(k)}\) に改善する一方，Connected Vertex Cover や Min-Weight 3-SAT では，そのような改善が \(\mathrm{FPT}=\mathrm{W[1]}\) を含意することを示しました。

その後，Koana–Kumabe の [*On Problems Exactly as Hard as FPT = W[1]*](https://arxiv.org/abs/2612.10657) は，Connected Vertex Cover について逆向きも示し，さらに3問題を加えて完全な同値にしました。Theorem 1.1 により，次は同値です。

- \(\mathrm{FPT}=\mathrm{W[1]}\)；
- Set Cover が universe size \(n\) について \(2^{o(n)}(n+m)^{O(1)}\) 時間；
- Unweighted Steiner Tree が terminal 数 \(k\) について \(2^{o(k)}(n+m)^{O(1)}\) 時間；
- Connected Vertex Cover が解サイズ \(k\) について \(2^{o(k)}(n+m)^{O(1)}\) 時間；
- Directed \(k\)-Path が \(k\) について \(2^{o(k)}(n+m)^{O(1)}\) 時間。

したがって，これら4問題のうち一つでも自然なパラメータについて effective \(2^{o(p)}\mathrm{poly}\) にできれば，残りも同様に高速化でき，しかも \(\mathrm{FPT}=\mathrm{W[1]}\) が従います。逆に \(\mathrm{FPT}=\mathrm{W[1]}\) なら全てにそのようなアルゴリズムが存在します。

このアルゴリズム方向の核は Theorem 1.2 です。単調算術回路が次数 \(k\) のmultilinear monomialを含むかを，\(\mathrm{FPT}=\mathrm{W[1]}\) の下で

\[
2^{o(k)}\|C\|^{O(1)}
\]

時間で判定します。color coding，parse tree の分割，Multicolored Cliqueへの圧縮を組み合わせます。逆方向はSection 3で，Cliqueから各問題へ \(p\le h(r)\log n\) のパラメータを持つ帰着を作ることで得ます。

Section 4ではminiaturizationも整理され，4問題それぞれについて

\[
\operatorname{mini}(\Pi)\in\mathrm{FPT}
\iff
\mathrm{FPT}=\mathrm{W[1]}
\]

が従います。この意味で，現在の固定幅SAT高速化から得られる \(\mathrm{FPT}=\mathrm{M[1]}\) と，さらに強い \(\mathrm{FPT}=\mathrm{W[1]}\) の間の差は，具体的な自然問題のsubexponential parameterized algorithmとして特徴づけられます。詳細は [計算量理論の第4.1節](COMPLEXITY.ja.md) にまとめています。

一方，Min-Weight 3-SATについては，Kunduらの「effective \(2^{o(k)}\) なら \(\mathrm{FPT}=\mathrm{W[1]}\)」という片方向の障壁をここでは維持します。Koana–Kumabe のTheorem 1.1の4問題には含まれていません。

また，固定幅SATと節幅が入力とともに増える unrestricted CNF-SAT は区別されます。effective \(2^{o(n)}(n+m)^{O(1)}\) なら \(\mathrm{FPT}=\mathrm{W[1]}\) という片方向は既知ですが，Koana–Kumabe は逆向きが未解決であると明記しています。

**原稿上の注意。** arXiv:2612.10657v1 のSection 2.1でTheorem 1.2を再掲する箇所には \(2^{O(k)}\) とありますが，Abstract，IntroductionのTheorem 1.2，その直後の説明，およびTheorem 1.1の用途は \(2^{o(k)}\) です。本カタログでは主定理と証明の用途に合わせて \(2^{o(k)}\) と記録します。


## 5．本カタログへの反映

この論文を受け，次の扱いに変更する。

1. [Vertex Cover](docs/ja/vertex-cover-solution-size.md) に，この論文を直接の体系的な一次資料として追加した。
2. 「一般 \(d\)-Hitting Set」「Cluster Editing」「Tournament Feedback Vertex Set」の候補記録は，問題自体の未解決性ではなく，**単純な直接符号化／カーネル代入経路の障害**として残す。このプレプリントが別技法で劣指数パラメータ化アルゴリズムを与えていることを明記した。
3. 本ページを，SAT高速化後のパラメータ化アルゴリズム研究を追うための基準文献ページとして使う。
4. [FPT本表](FPT.ja.md)では、固定幅の A/B から確認できる上界を元の仮定と共に掲載する。一般 EDS の定理5.4は節幅が $k$ とともに増える一様な SAT 仮定を使う。A/B 版では §5.1 の候補辺集合を幅3で再符号化し、B の下で指数 $O(k(\log\log k)^{2/3}/(\log k)^{1/6})$ を得る。全区間 $[0,1]$ の二部 Vertex Cover 後悔にも同じ上界が移る。Max Leaf Spanning Tree では正確な計数の A を用いると、原典の $(\log\log k)^3$ が $(\log\log k)^2$ になる。

## 6．出典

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

このページは論文の主張の整理であり，証明全体の独立検証ではない。
