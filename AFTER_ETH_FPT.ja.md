# After ETH：パラメータ化アルゴリズム側の体系的研究

[English](AFTER_ETH_FPT.md) · [トップ](README.ja.md) · [FPT](FPT.ja.md) · [計算量理論](COMPLEXITY.ja.md)

更新日：2026-12-10。**状態：draft。** このページは主として Kundu–Panolan–Saurabh–Xue–Zehavi のプレプリント
[*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668)
（arXiv:2612.03668v1，2026年12月2日投稿）の主張を整理する。以下はプレプリントに記載された条件付き結果の要約であり、本リポジトリが証明を独立に検証したことを意味しない。

## 1．この論文の位置づけ

本カタログは、固定幅SATの高速化を仮定したときに、既知のカーネル化・符号化・計数などからどのようなFPTおよびexact exponential-time algorithmが導けるかを整理してきた。このプレプリントは、そのうち**パラメータ化アルゴリズム側を体系的に研究した基準文献**である。

論文は、単純な「問題をSATへ戻す」だけでなく、次の技法を組み合わせる。

- 解を保存する sparsification；
- 選択した要素を少数のBoolean変数で記述する bucket/address 型のコンパクト符号化；
- modulator 境界上だけに変数を置く coloring の符号化；
- Small-Weight Cut&Count による連結性の処理；
- 有向連結性を扱うための sparse subgraph family。

したがって、本カタログで独立に得ていた直接的な系のいくつかは、この論文によって一次資料を持つ結果になった。一方、Cluster Editing や一般の (d)-Hitting Set のように、素直な線形カーネル／1要素1変数の経路では足りず、追加技術が本質的な例も明確になった。

## 2．SAT側の主な前提

論文は複数のSAT仮定を分けて使う。以下では (N) を変数数、(M) を相異なる節の数、(d) を固定節幅とする。多項式の入力長因子は省略する。

| 名称 | 論文で使う指数因子 |
| --- | --- |
| Subexponential 3-SAT | (2^{o(N)}) |
| Quantitative (d)-SAT | (2^{O_d(Nloglog N/sqrt{log N})}) |
| Clause-Based (d)-SAT | (2^{O_d(M/sqrt{log M})}) |
| Counting (d)-SAT | (2^{O_d(N(loglog N)^2/sqrt{log N})}) |

最初の定性的仮定は、固定幅3SATに対する実効的な劣指数時間アルゴリズムを要求する。Quantitative (d)-SAT は、本カタログの sat26-general と同型の変数数依存を用いる。Counting (d)-SAT は、正確な計数を必要とする連結性問題で用いられる。

## 3．代表的なFPT帰結

下表は、プレプリントの代表的な結果を抜粋したもの。いずれも固定問題定数を隠した多項式入力因子を伴う。

| 問題・パラメータ | 前提 | 主張された時間 | 乱択性 |
| --- | --- | --- | --- |
| Vertex Cover；解サイズ (k) | Quantitative (d)-SAT | (2^{O(kloglog k/sqrt{log k})}) | 決定的 |
| 固定 (d) の (d)-Hitting Set；解サイズ (k) | Quantitative (d)-SAT | (2^{O_d(k(loglog k)^2/sqrt{log k})}) | 決定的；より簡単な乱択版もあり |
| Cluster Editing；編集予算 (k) | Quantitative (d)-SAT | (2^{O(k(loglog k)^{1/9}/(log k)^{1/18})}) | 決定的 |
| 固定 (q) の (q)-Coloring / List (q)-Coloring；vertex cover number (k) | Quantitative (d)-SAT | (2^{O_q(kloglog k/sqrt{log k})}) | 決定的 |
| 固定 (q,h) の同問題；treedepth (le h) への削除距離 (k) | Quantitative (d)-SAT | (2^{O_{q,h}(kloglog k/sqrt{log k})}) | 決定的 |
| Max Leaf Spanning Tree；葉の目標数 (k) | Counting (d)-SAT | (2^{O(k(loglog k)^3/sqrt{log k})}) | 片側誤り乱択 |
| Feedback Vertex Set；削除予算 (k) | Counting (d)-SAT | (2^{O(k(loglog k)^{3/19}/(log k)^{1/38})}) | 片側誤り乱択；完全な証明は companion paper に委ねる部分あり |

さらに、Split Vertex Deletion、(mathcal H)-Vertex Deletion、MaxSAT Above Half、Directed Steiner Tree、Strongly Connected Steiner Subgraph、Maximum Leaf Out-Branching なども扱われている。完全な一覧は論文の Table 1 と Appendix D を参照する。

### Vertex Cover

Theorem 2.1 は、Nemhauser–Trotter により高々 (2k) 頂点へ縮約し、各頂点の選択変数と個数制約を用いる。辺が (O(k^2)) 本あり得ても、各辺は既存変数の二項節 (x_ulor x_v) を一つ追加するだけなので、Boolean変数数は (O(k)) のままである。これは本カタログの [Vertex Cover項目](docs/ja/vertex-cover-solution-size.md) と同じ基本経路である。

### (d)-Hitting Set

固定 (dge2) の一般 (d)-Hitting Set では、既知のelement kernelだけでは単純に (O(k)) 要素へ落とせない。この論文は、solution-preserving sparsification と bucket/address 型のコンパクト符号化を用い、単純な1要素1変数の経路を越えて (2^{o(k)}) を得る。したがって、本カタログの候補欄に残すべきなのは「一般 (d)-Hitting Set が未解決」という意味ではなく、**直接の1要素1変数経路が失敗する**という事実である。

### Cluster Editing

線形頂点カーネルがあっても編集候補の頂点対は二乗個あるため、素直な符号化では変数数を (O(k)) にできない。論文は、最小編集集合が元グラフの誘導 (P_3) に対応する3-Hitting Setの包含極小解として捉えられることを利用し、solution-preserving sparsificationを適用して候補編集を絞る。これは、本カタログで「単純な線形カーネル＋SAT」では出なかった結果の代表例である。

### 連結性

Connected Dominating Set や Max Leaf Spanning Tree では、支配・連結性を少数Boolean変数で直接書くことが難しい。論文は Small-Weight Cut&Count により、非連結解や未支配頂点を持つ解の寄与を偶奇で相殺する。Max Leaf Spanning Tree では既知の (O(k))-vertex kernel と組み合わせて解サイズ (k) に関する劣指数時間へ移す。

## 4．転送の限界

このプレプリントは、固定幅SATの高速化がすべてのFPT問題へ一様に (2^{o(k)}) を与えるわけではないことも具体的に示す。

- **Connected Vertex Cover**：解サイズ (k) に関する決定的な effective (2^{o(k)}|I|^{O(1)}) アルゴリズムがあれば (mathrm{FPT}=mathrm{W[1]})。
- **Min-Weight 3-SAT**：真にする変数数の上限 (k) をパラメータとした決定的な effective (2^{o(k)}|I|^{O(1)}) アルゴリズムがあれば (mathrm{FPT}=mathrm{W[1]})。

一方、これらも頂点数・変数数を尺度にすれば、固定幅SATの仮定から劣指数時間アルゴリズムが得られる。したがって、**入力サイズに関する劣指数化と、解サイズパラメータに関する劣指数化の間には依然として大きな壁がある**。

また、固定幅SATと節幅が入力とともに増える unrestricted CNF-SAT は区別される。論文は、unrestricted CNF-SAT に effective subexponential algorithm があれば (mathrm{FPT}=mathrm{W[1]}) となることも指摘する。

## 5．本カタログへの反映

この論文を受け、次の扱いに変更する。

1. [Vertex Cover](docs/ja/vertex-cover-solution-size.md) には、この論文を直接の比較・一次資料として追加する。
2. 「一般 (d)-Hitting Set」と「Cluster Editing」の候補記録は、問題自体の未解決性ではなく、**単純な直接符号化経路の障害**として残す。このプレプリントが別の技法で劣指数パラメータ化アルゴリズムを与えていることを明記する。
3. 本ページを、SAT高速化後のパラメータ化アルゴリズム研究を追うための基準文献ページとして使う。
4. 本カタログのA/B二種類の生成スキーマでは、この論文の (d)-Hitting Set、Cluster Editing、Max Leaf Spanning Tree などの独自の対数指数を直接表せない。スキーマを拡張するまでは、これらを本ページで記録する。

## 6．出典

- Madhumita Kundu, Fahad Panolan, Saket Saurabh, Jie Xue, and Meirav Zehavi, [*After ETH: Foundations of Subexponential Parameterized Algorithms*](https://arxiv.org/abs/2612.03668), arXiv:2612.03668v1 [cs.DS], submitted 2 December 2026.
  - Theorem 1.1 / Theorem 2.1 / Sections 5–6: Vertex Cover and (d)-Hitting Set.
  - Theorem 1.2 / Section 7: Cluster Editing.
  - Theorems 1.3–1.7 / Sections 8–10: coloring and connectivity applications.
  - Table 1 and Appendix D: further applications.
  - Theorems 12.1 and 12.4: Connected Vertex Cover and Min-Weight 3-SAT barriers.

このページは論文の主張の整理であり、証明全体の独立検証ではない。
