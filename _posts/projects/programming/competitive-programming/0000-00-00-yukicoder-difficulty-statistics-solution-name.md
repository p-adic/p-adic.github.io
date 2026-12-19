---
url: https://p-adic.github.io/yukicoder-difficulty-statistics-solution-name/
layout: project
title: yukicoder過去問解法別難易度統計の解法名ラベル解説
date: 2026-12-19
excerpt: "yukicoderの過去問の解法別難易度統計ページに記載した解法名ラベルの解説です。"
project: true
parent: competitive-programming-project
prev-child: yukicoder-difficulty-statistics
next-child: 
image-directory: 
tags: [競技プログラミング,数学]
---


[yukicoderの過去問の解法別難易度統計のページ]({{ site.url }}/yukicoder-difficulty-statistics)で用いた、特殊な解法名ラベルの解説ページです。


## 目次

- <a href="#解法場合分け" class="tag">解法場合分け</a>
- <a href="#良いケースに帰着" class="tag">良いケースに帰着</a>
- <a href="#総和計算の期待値への帰着" class="tag">総和計算の期待値への帰着</a>
- <a href="#損をしない変形" class="tag">損をしない変形</a>
- <a href="#操作・選択を数値に翻訳" class="tag">操作・選択を数値に翻訳</a>
- <a href="#自明な全探索" class="tag">自明な全探索</a>
- <a href="#非自明な全探索" class="tag">非自明な全探索</a>
- <a href="#操作回数上限以内の達成可能性判定を操作回数最小値計算に帰着" class="tag">操作回数上限以内の達成可能性判定を操作回数最小値計算に帰着</a>
- <a href="#breakに関する考察" class="tag">breakに関する考察</a>
- <a href="#距離空間の重み付きグラフ化" class="tag">距離空間の重み付きグラフ化</a>
- <a href="#連結成分の値の更新" class="tag">連結成分の値の更新</a>
- <a href="#自明なトポロジカルソート" class="tag">自明なトポロジカルソート</a>
- <a href="#非自明なトポロジカルソート" class="tag">非自明なトポロジカルソート</a>
- <a href="#集合管理" class="tag">集合管理</a>
- <a href="#重複選択個数の線形関係式" class="tag">重複選択個数の線形関係式</a>
- <a href="#自明な行列累乗" class="tag">自明な行列累乗</a>
- <a href="#非自明な行列累乗" class="tag">非自明な行列累乗</a>
- <a href="#合成による次元削減" class="tag">合成による次元削減</a>
- <a href="#緩和" class="tag">緩和</a>
- <a href="#単調関数の緩和計算" class="tag">単調関数の緩和計算</a>
- <a href="#場合分けによるmax・min・絶対値計算" class="tag">場合分けによるmax・min・絶対値計算</a>
- <a href="#指定序数の値の計算を始切片の数え上げに帰着" class="tag">指定序数の値の計算を始切片の数え上げに帰着</a>
- <a href="#指定序数の値の計算を被覆の先頭項管理で処理" class="tag">指定序数の値の計算を被覆の先頭項管理で処理</a>
- <a href="#01列に翻訳" class="tag">01列に翻訳</a>
- <a href="#括弧列DP" class="tag">括弧列DP</a>
- <a href="#表示可能性DP" class="tag">表示可能性DP</a>
- <a href="#不変量を保つ戦略" class="tag">不変量を保つ戦略</a>
- <a href="#高さ奇数ニム和" class="tag">高さ奇数ニム和</a>
- <a href="#最終手番の任意性" class="tag">最終手番の任意性</a>
- <a href="#解説なし問題" class="tag">解説なし問題</a>
- <a href="#作問用チェックリスト非準拠問題" class="tag">作問用チェックリスト非準拠問題</a>
- <a href="#ヘルプ非準拠問題" class="tag">ヘルプ非準拠問題</a>
- <a href="#難易度インフレ問題" class="tag">難易度インフレ問題</a>

　
{% assign solution = "解法場合分け" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

入力が大きい場合と小さい場合で別の解法を取る手法。

- $O(B)$解と$O(N/B)$解がある時に$B \leq \sqrt{N}$か否かで解法を切り替える$O(\sqrt{N})$解
- $O(N)$解と$N > M$の時のみ有効な$O(1)$解がある時に$N \leq M$か否かで解法を切り替える$O(M)$解

などが典型。

　
{% assign solution = "良いケースに帰着" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

操作を伴う問題で、初期状態に依存した値を計算する問題を考える。

- 初期状態から１・２回の操作を行うと必ず良い初期状態に遷移する場合
- 最終状態を全探索し、最終状態を変更した上で操作を逆順に実行した時に良い初期状態に戻れる場合

などで一般の１ケースを良い初期状態を持つ有限個のケースに帰着させる手法。

再帰の特別な例だが、再帰深度がせいぜい２程度であり一般の再帰と区別するため、良いケースに帰着させる問題は他に非自明な再帰を行わない限り再帰の問題として集計しない。

　
{% assign solution = "総和計算の期待値への帰着" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

何らかの集合$S$とその部分集合$U$と$S$上の関数$f$が与えられた時に、$U$上での$f$の値の総和$\sum_{u \in U} f(u)$を求める問題を考える。

- もちろん$U = S$としても良く、$S$と$U$を分けているのはその方が計算しやすい（$U$より$S$の方が全探索しやすい）状況があるため。
- $f$が$U$の特性関数$\chi_U$である時、$U$の要素数の数え上げ問題である。

$f$の値の総和を直接求める代わりに、$S$の要素$s$の一様ランダムなサンプリングをした時の$f(s) \chi_U(s)$の期待値を求めてそれに$S$の要素数を掛ける手法。

- $U = S$である時は、$f(s)$の期待値を求めてそれに$S$の要素数を掛けることになる。
- $f = \chi_U$である時は、$s \in U$となる確率$p$を求めてそれに$S$の要素数を掛けることになる。例えば以下の状況で有効になる。
    - $P$が独立事象の積事象で表せ、確率を積で計算しやすい場合。
    - $p$が自然に和に分解され、期待値の線形性が適用しやすい場合。

　
{% assign solution = "損をしない変形" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

何らかの価値を最大化する（またはコストを最小化する）組み合わせ最適化を考える。

可能な操作全体のうち、適当な条件$P$を満たす操作のみに絞って考えれば良いことを示すために「任意の操作$X$に対し、条件$P$を満たすある操作$X'$が存在して、$X'$の価値は$X$の価値以上である」ということを示す手法。

- 非自明な貪欲法の正当性を証明する。
- 可能な操作全体の集合が大きすぎるために、考える操作の個数に計算量が依存する既存のアルゴリズム（全探索、グラフアルゴリズム、動的計画法、etc.）が使えない状況で、最適な操作を少なくとも１つ含む部分集合を構成し、それに対してアルゴリズムを適用する。

などといった目的で使われる。枝刈りの特別な例だが、他に非自明な枝刈りを行わない限り枝刈りの問題として集計しない。

　
{% assign solution = "操作・選択を数値に翻訳" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

いくつかの操作や選択が与えられ、

- 操作・選択を継続できる回数の最大化
- 操作・選択を繰り返すことによって条件が達成できるか否かの判定と、達成できる時の操作・選択回数の最小化
- $1$回のまたは複数回の操作・選択によって得られる項の
    - 数え上げ
    - 最大・最小化

などを行う問題を考える。

操作・選択を数値や数値の固定長有限列に翻訳することで、forループなどによる操作の全探索を可能にする手法。

選択方法を全探索する際の<a href="{{ site.url }}/yukicoder-difficulty-statistics#bit全探索">bit全探索</a>や<a href="{{ site.url }}/yukicoder-difficulty-statistics#next_permutation">next_permutation</a>が典型例。

　
{% assign solution = "自明な全探索" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

問題文または入力で与えられた有限集合$S$であってその列挙方法が自明なものと計算方法の明確な$S$上の関数$f$に対し、問題文で$S$の各要素$s$をわたる$f(s)$の総和・総乗・最大値・最小値計算などが直接問われていたり$f$に関する方程式の解の存在や個数や構成が直接問われている場合に、愚直に行う$S$の要素の全探索のこと。

　
{% assign solution = "非自明な全探索" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

<a href="{{ site.url }}/yukicoder-difficulty-statistics#自明な全探索">自明な全探索</a>以外の全探索のこと。

- 配列の長さ不定の連続部分列の全探索
- next_permutation
- bit全探索
- 部分集合の要素全探索を全体集合の要素全探索に帰着させたもの
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#損をしない変形">損をしない変形</a>で有界な探索範囲を絞った上での全探索（単に合同式の法を上限とするだけのものは除く）
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#操作・選択を数値に翻訳">操作・選択を数値に翻訳</a>した上での全探索
- ★2以上の考察を伴う全探索

など全探索が有効であることに気付くこと自体に非自明なアルゴリズム知識や考察が要求されるもの。

　
{% assign solution = "操作回数上限以内の達成可能性判定を操作回数最小値計算に帰着" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

複数種類の操作と正整数$K$が与えられ、操作を高々$K$回繰り返すことによって項$x$が得られるか否かを判定する問題を考える。

項$x$を得るために必要な操作回数の最小値$f(x)$を決定し、$f(x) \leq K$か否かを判定する手法。

一見当たり前だが、操作が複数種類であれば$K$回以下適用する方法は一意でなく指数関数的に増えるため$K$回以内に得られる項全体の集合は計算が困難である一方で、$x$に注目して$x$のみから一意に定まる数値である$f(x)$の計算に帰着させる考察は見落としやすいかもしれない。

　
{% assign solution = "breakに関する考察" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

全探索や明示式の計算などでループを行う際、最後までループを続けると実行時間制限を超えてしまったりオーバーフローを起こしてしまったりする状況で、

- ループを途中で打ち切れること。
- 打ち切った場合に実行時間制限に間に合うことや、オーバーフローを回避できること

を考察すること。

- $10^9$個の要素から解を探す際、鳩の巣原理で少なくとも$10^6$要素集めれば解があることが分かっている場合は最初の$10^6$個の探索でループを打ち切れば良い。
    - $\oplus$を有限可換群演算として、$\bigoplus_{i=\ell}^{r} A_i = 0$かつ$0 \leq \ell < r < N$を満たす組$(\ell,r)$の構築時にこのような考察が要求される。
    - $x \neq y$かつ$f(x) = f(y)$を満たす解$(x,y)$の構築時にこのような考察が要求される。
- $f(x) < K$を満たす$x \in S$の個数や最大の$x \in S$を求める際、$f(x)$が非負値関数の和で表される時は和を計算していく過程で値が$K$を超えた時点で即座に計算を打ち切れば良い。
    - $f(x) \geq K$を満たす場合の$f(x)$の計算量が大きい場合は高速化になる。
    - $f(x)$の値がオーバーフローしうる場合はオーバーフロー回避になる。

　
{% assign solution = "距離空間の重み付きグラフ化" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

ユークリッド空間を始めとする距離空間において、距離に関する何らかの値を最小化する組み合わせ最適化を考える。

問題設定に応じて距離空間から重み付きグラフ（[単位円盤グラフ](https://en.wikipedia.org/wiki/Unit_disk_graph)や[Vietoris--Rips複体](https://en.wikipedia.org/wiki/Vietoris%E2%80%93Rips_complex)の$1$次元骨格など）を構成し、それに対してグラフアルゴリズムを適用する手法。

- 例えば$(X,d)$を距離空間とする。$X$を頂点集合とし$x_0 \neq x_1$を満たす各$(x_0,x_1) \in X^2$に重み$d(x_0,x_1)$の無向辺を貼った重み付きグラフを考える。構築は$(x_0,x_1)$の全探索により$O(\\# X^2)$となる。
- 例えば$n$を正整数とし、$d$を$n$次元格子$\mathbb{Z}^n$の$\ell^1$距離や$\ell^{\infty}$距離とし、$X$を$\mathbb{Z}^n$の部分集合とし、$L$を正整数とする。$X$を頂点集合として$x_0 \neq x_1$かつ$d(x_0,x_1) \leq L$を満たす各$(x_0,x_1) \in X^2$に重み$1$の無向辺を貼ったグラフを考える。構築は$(x_0,x_1)$の全探索または$x_0$の$L$近傍探索により$O(\\# X \min \\{\\# X,L^n\\})$となる。

　
{% assign solution = "連結成分の値の更新" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

辺が動的に追加されていくグラフ$G$が与えられており、その連結成分$C$ごとに値$f(C)$が定まるとする。

$G$に辺を追加することで連結成分$C_1$と$C_2$が結合され連結成分$C_{1,2}$が得られる時、$f(C_3) = f(C_1) \otimes f(C_2)$を満たすとする。ただし$\otimes$は単位的とも結合的とも限らない（$1$価である場合は可換だが値の選択肢が複数あっても良い場合は可換とも限らない）$2$項演算である。

更新中または最終的な$G$の各連結成分$C$に対する$f(C)$を以下の手順で求める手法。

1. $G$を[素集合データ構造]({{ site.url }}/yukicoder-difficulty-statistics#素集合)で管理する。特に$G$の頂点数を$V(G)$と置くと、$G$の各頂点は$V(G)$未満の非負整数と同一視され、$G$の各連結成分$C$には基点$r(C)$が定義され、$C$の各頂点$v$の情報から$r(C)$が高速に取得可能である。
1. $G$の初期状態が離散グラフでないならば、擬似的に初期状態を離散グラフに変更し、元の初期状態を次の状態とすることで離散グラフを初期状態として辺を追加していく問題に帰着させる。
1. 長さ$V(G)$の配列$F$を、$V(G)$未満の各非負整数$v$に対し$F[v] = f(\\{v\\})$と定めることで初期化する。
1. $G$を更新する処理をシミュレーションする。
    1. その際に辺が追加されるたび、連結成分が新たに結合されるか否かを判定する。
    1. 連結成分$C_1$と$C_2$が結合されて連結成分$C_{1,2}$となる場合、$F[r(C_{1,2})]$を$F[r(C_1)] \otimes F[r(C_2)]$に置き換えることで$F$を更新する。

また$G$の連結成分$C$をわたる$f(C)$全体を用いて定義される値$g(G)$を求める必要がある場合、$g(G)$の値を格納する変数$x$を追加で用意し、$F$に並行して更新していく。

もし$F$に並行して$x$の更新が高速に行えない場合は、$F$のデータに[低次項などを追加して高速化]({{ site.url }}/yukicoder-difficulty-statistics#低次項の追加による線形化)を行う。

1. 例えば$G$の各頂点$v$に整数$A[v]$が定義されており$f(C)$が$C$の各頂点$v$をわたる$A[v]$の総和である場合は、$\otimes$は整数の加法である。
    1. [動的なグラフの連結成分の頂点数取得]({{ site.url }}/yukicoder-difficulty-statistics#動的なグラフの連結成分の頂点数取得)を要求する問題、すなわち$f(C)$を$C$の頂点数$V(C)$とする問題は、$A[v] = 1$の場合に相当する。
    1. $A$の一点加算クエリは$F$の一点加算クエリに翻訳可能である。実際、頂点$v$と整数$c$がクエリで与えられ$A[v]$に$c$を加算する際は、$v$の連結成分を$C$として$F[r(C)]$に$c$を加算すればよい。
1. 例えば$G$の各頂点$v$に整数$A[v]$が定義されており$f(C)$が$C$の各頂点$v$をわたる$A[v]$の総乗である場合は、$\otimes$は整数の乗法である。
    1. $A$の一点乗算クエリは$F$の一点乗算クエリに翻訳可能である。実際、頂点$v$と整数$c$がクエリで与えられ$A[v]$に$c$を乗算する際は、$v$の連結成分を$C$として$F[r(C)]$に$c$を乗算すればよい。
1. 例えば$f(C)$を$C$の頂点数の$2$乗$V(C)^2$とする問題は、$\otimes$を形式的には「平方根を取ってから足して$2$乗する」という演算にすればよいが、実装上は$f(C)$を低次項$V(C)$と定義し直し1-1に帰着させれば良いので平方根が不要である。
    1. $V(C)^2$が必要な時は$f(C)^2$を参照すれば良い。
    1. $g(G)$が$G$の連結成分$C$をわたる$V(C)^2$の総和として定義され$g(G)$を求める必要がある設定であれば、連結成分$C_1$と$C_2$が結合されて連結成分$C_{1,2}$となる場合、$x$に$2V(C_1)V(C_2) = 2f(C_1)f(C_2)$を加算すれば良い。
1. 例えば$f(C)$が$C$の頂点全体の集合の場合は、$\otimes$は集合の排他的和集合である。帰属判定は基点の比較に帰着できるので、実装上はsetを使わずともvectorを使えば良い。
1. 例えば$f(C)$が$C$の頂点の$1$つならば何でも良い場合は、$f(C) = r(C)$として$\otimes$は結合後の連結成分の基点を返す必ずしも可換でない$2$項演算とすれば良い。
    1. $g(G)$が$G$の連結成分$C$をわたる$f(C)$全体の集合と定義され$g(G)$を求める必要がある設定であれば、連結成分$C_1$と$C_2$が結合されて連結成分$C_{1,2}$となる場合、$x$から$r(C_1) = f(C_1)$と$r(C_2) = f(C_2)$を削除して$r(C_{1,2}) = f(C_{1,2})$を追加すれば良い。

4のように$\otimes$が集合や可変長配列や連想配列の何かしらのマージ処理を伴う場合など、$\otimes$の計算量が引数に依存する設定では[データ構造をマージする一般的なテク]({{ site.url }}/yukicoder-difficulty-statistics#データ構造をマージする一般的なテク)もしばしば併用される。

　
{% assign solution = "自明なトポロジカルソート" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

グラフの頂点に重みが与えられており、その重みに関してソートするだけで自動的にそのグラフまたは欲しい誘導部分グラフのトポロジカルソートが与えられる場合のソート。

重みが単調に変化するようにしか頂点を移動できない場合の経路を処理する際などに用いられる。

　
{% assign solution = "非自明なトポロジカルソート" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

<a href="{{ site.url }}/yukicoder-difficulty-statistics#自明なトポロジカルソート">自明なトポロジカルソート</a>以外のトポロジカルソート。

　
{% assign solution = "集合管理" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

集合をデータ構造で管理する手法。

<ul>
<li> 配列の<a href="{{ site.url }}/yukicoder-difficulty-statistics#ソート">ソート</a> </li>
<li> <a href="{{ site.url }}/yukicoder-difficulty-statistics#キュー">キュー</a> </li>
<li> <a href="{{ site.url }}/yukicoder-difficulty-statistics#優先度付き">キュー</a> </li>
<li> <a href="{{ site.url }}/yukicoder-difficulty-statistics#set">set</a>（c++のunordered set、pythonのset）</li>
<li> <a href="{{ site.url }}/yukicoder-difficulty-statistics#multiset">multiset</a>（c++のunordered multiset）</li>
<li> <a href="{{ site.url }}/yukicoder-difficulty-statistics#sorted set">sorted set</a>（c++のset）</li>
<li> <a href="{{ site.url }}/yukicoder-difficulty-statistics#フェニック木">フェニック木</a>を用いた<a href="{{ site.url }}/yukicoder-difficulty-statistics#配列を像・頻度表で管理">像・頻度表の管理</a> </li>
</ul>

などがこれに該当する。整数の二進法表記やbool値配列で集合を管理するものは含まない。

　
{% assign solution = "重複選択個数の線形関係式" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

１つの項目が無制限に複数回選択可能なナップサック問題であって、各項目のコストや価値が選択回数に依存しないものを考える。

項目の個数を$N$とし、$N$以下の各正整数$i$に対し項目$i$のコストを$W_i$と置く。もし等式$\sum_{i=1}^{N} a_i W_i = \sum_{i=1}^{N} b_i W_i$を満たす相異なる非負整数係数ベクトル$(a_i)\_{i=1}^{N}$と$(b_i)\_{i=1}^{N}$が存在するならば、最適な選択個数を表す非負整数係数ベクトル$(c_i)\_{i=1}^{N}$を考える際は辞書式順序に関して$(a_i)\_{i=1}^{N} \leq (c_i)\_{i=1}^{N}$か$(b_i)\_{i=1}^{N} \leq (c_i)\_{i=1}^{N}$のいずれか少なくとも一方が成り立たないとして良いので、特に$N$以下のある正整数$i$が存在して$c_i < \max \{a_i,b_i\}$が成り立つとして良い。これによりいくつかの変数を決め打った全探索を行い価値の最大化を行う手法。

$(a_i)\_{i=1}^{N}$と$(b_i)\_{i=1}^{N}$を見つけるには、縦ベクトル$(W_i)\_{i=1}^{N}$に右から掛けて零ベクトルとなる$N$次整数係数縦ベクトルを探してその正成分と負成分に分けて差で表せば良い。

なおコストが$1$次元であるならば、コスト上限を$C$と置くと通常の動的計画法で$O(NC)$で解くことができるので、コストが多次元である場合（例えば個数に制限のある複数個の項目を抱き合わせで選択する必要があるナップサック問題）に特に有効である。次元を$D$と置くと$(W_i)\_{i=1}^{N}$は$D \times N$行列とみなせるため、$(a_i)\_{i=1}^{N}$と$(b_i)\_{i=1}^{N}$の組を$\max \\{0,N-D\\}$次元分探すことが可能である。

　
{% assign solution = "自明な行列累乗" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

問題文または入力で与えられた行列を累乗すること。

　
{% assign solution = "非自明な行列累乗" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

<a href="{{ site.url }}/yukicoder-difficulty-statistics#自明な行列累乗">自明な行列累乗</a>以外の行列累乗。非自明な考察によって動的計画法や確率漸化式などを行列累乗に帰着させた場合など。

　
{% assign solution = "合成による次元削減" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

非空有限集合$S$と関数$f \colon S \to \mathbb{R}$が与えられ、$f$の総和、総乗、最大値、最小値などを求める問題を考える。

集合$X,Y$と全単射$i \colon S \to X \times Y$と写像$g_1 \colon X \to \mathbb{R}$と$g_2 \colon Y \to \mathbb{R}$と写像$h \colon \mathbb{R}^2 \to \mathbb{R}$を用いて$f = h \circ (g_1 \times g_2) \circ i$と表すことで、$f$の計算を$g_1$と$g_2$の計算に帰着させる手法。

例えば$f$の総和$\sum_{s \in S} f(s)$を求める場合、$g_1$の像$g_1(X)$と$g_2$の像$g_2(Y)$と、各$z \in g_1(X)$ごとのファイバー$g_1^{-1}(\{z\}) = \{x \in X \mid g_1(x) = z\}$の要素数$c_1(z)$と各$w \in g_2(Y)$ごとのファイバー$g_2^{-1}(\{w\}) = \{y \in Y \mid g_2(y) = w\}$の要素数$c_2(w)$を求め、$\sum_{z \in g_1(X)} c_1(z) \sum_{w \in g_2(Y)} c_2(w) h(z,w)$を求めれば良い。

こちらは平たく言えば、総和を求めたい関数の引数を、合成によって関数値が同じになることが分かっているグループごとに纏め上げることで全探索などの計算量を下げるテクニックである。

例えば$f$の最大値$\max f(S)$を求める場合、$h$が辞書式順序に関する順序保存性を満たすならば、$g_1$の最大値$\max g_1(X)$と$g_2$の最大値$\max g_2(Y)$を求め、$h(\max g_1(X),\max g_2(Y))$を求めれば良い。

こちらは平たく言えば、最大化したい関数の値を独立な項に分解してそれぞれを最大化することで全探索などの計算量を下げるテクニックである。

　
{% assign solution = "緩和" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

束縛条件を緩めることで解を求めやすくし、その結果を用いて元の束縛条件における厳密解を求める手法。

- $x^2 \leq N$を満たす整数$x$の最大値を求める際に、代わりに実数の範囲で解いて（つまり$x = \sqrt{N}$として）その近傍にある整数値を探索する。
- 下に凸な可微分関数$f$に整数$x$を代入した時の最小値を求める際に、代わりに実数の範囲で最小値を与える実数$x$を求めてその近傍にある整数値を探索する。
- 単調増加・減少関数$f$を用いた等式条件$f(x) = K$を満たす整数$x$を求める問題において、代わりに$=$を$\leq$／$\geq$に変更した条件を満たす$x$の最小・最大値を求める方法を考え、以下の考察に繋げる：
    - 求解問題を二分探索で解く。
    - 求めたい値の上界である必要十分条件を決定して上界の最小値を計算する。
    - 全順序集合の$K$番目の要素を<a href="#指定序数の値の計算を各値未満の数え上げに帰着" class="tag">各値未満の要素数に関する二分探索</a>で決定する。
- 関数$f(x)$の最大・最小値を求める問題において、$f(x) = g(x) + h(x)$を満たす関数$g(x), h(x)$であって最大・最小値の計算がしやすいものを探し、$f(x)$の$2$変数化$g(x_0) + h(x_1)$の最大・最小値（つまり$g(x), h(x)$の最大・最小値の和）により$f(x)$の最大・最小値の上・下界を得て、以下の考察に繋げる：
    - 得られた上・下界を用いて全探索の枝刈りを行う。
    - 得られた上・下界を実際に達成する（$g(x), h(x)$の最大・最小化を同時に達成する）$x$を構築する。
- 条件$P(i)$を満たす$0 \leq i < N$全体をわたる$f(i)$の総和$a_N$を求める際に、$P(i)$を外すか緩めるか置き換えて$0 \leq i \leq n$全体をわたる$f(i)$の総和を求めた値を$b_n$と置いて、$b_0, b_1, \ldots, b_N$などの値から$a_N$を求める。
    - $P(i)$が$i \in \bigcup_{j in [0,M)} S_j$ならば、$P(i)$を外して包除原理に帰着。
    - $P(i)$が$\textrm{gcd}(i,M) = 1$ならば、$P(i)$を外して約数包除原理に帰着。
    - 特に$P(i)$が$i \equiv 1 \pmod{2}$ならば、$P(i)$を外して$i$に$2$冪を掛ける（もしくは$i \equiv 0 \pmod{2^d}$という条件に置き換える）ことで$b_{\lfloor N \rfloor},b_{\lfloor N/2 \rfloor},b_{\lfloor N/2^2 \rfloor}, \ldots$に関する包除原理に帰着。
    - $P(i)$が「$i$が$D$桁の$B$進法表記を持ち各桁が非零」ならば、$P(i)$を外し$i$に$B$冪を掛ける（もしくは$i \equiv 0 \pmod{B^d}$という条件に置き換える）ことで$b_{\lfloor N \rfloor},b_{\lfloor N/B \rfloor},b_{\lfloor N/B^2 \rfloor}, \ldots$に関する包除原理に帰着。

といった用途がある。

　
{% assign solution = "単調関数の緩和計算" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

<a href="#緩和">緩和</a>の具体例。全順序集合$I$と単調関数$f \colon I \to \mathbb{R}$が与えられているとする。

- 与えられた$Y \in \mathbb{R}$に対し$f(i) = Y$を満たす$i \in I$の存在判定や存在する時の最大・最小値を求める問題
- $I$を有限として各$i \in I$に対する$f(i)$を計算する問題

などを考える。

前者の問題を$f(i) \leq Y$や$f(i) \geq Y$に緩和し、その条件を満たす$i \in I$の最大・最小値を二分探索や式変形で求める。その$i$に対し$f(i) = Y$が成り立つか否かを判定することで、$f(i) = Y$を満たす$i \in I$の存在判定と存在する時の最大・最小値計算をする手法。

その応用として後者の問題も、$I$の部分集合$J$であって$I \setminus J$と$f_J$の像$f(J)$がともに小さいものが取れれば各$i \in I \setminus J$に対しては$f(i)$を愚直に求め、各$y \in f(J)$に対して$f(i) \leq y$を満たす最大の$i \in J$を求め$g(y)$と置くことで、$g$に対する二分探索に帰着できる。

ただし追加で

- 任意の$i \in I$に対し、$f(i)$を含む区間$J$が与えられた時$f(i)$の計算量が$\# J$の線形オーダーで抑えられる
- $I = [1,N] \cap \mathbb{Z}$かつ任意の$i \in I$に対し$f(i) \in [0,N/i] \cap \mathbb{Z}$が成り立つ（cf. https://codeforces.com/blog/entry/134445）

のいずれかが成り立てば、monotone minimaのような$I$を再帰的に二等分する手法の方が高速になりうることに注意。

　
{% assign solution = "場合分けによるmax・min・絶対値計算" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

$\max \\{f(x),g(x)\\}$や$\min \\{f(x),g(x)\\}$と$\lvert f(x) \rvert$の最大・最小化や像・逆像計算やこれらの値を用いた更新クエリ処理を考える。

$\max$や$\min$は$f(x) \leq g(x)$の場合と$f(x) > g(x)$の場合で分けて問題を解き、絶対値は$f(x) \leq 0$の場合と$f(x) > 0$の場合で分けて問題を解く手法。

一般に場合分けを定義に含む関数は直接処理することが難しいが、定義に従って場合分けをして簡単な関数に帰着させることで明示的公式やデータ構造により簡単に処理できることがある。

　
{% assign solution = "指定序数の値の計算を始切片の数え上げに帰着" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

有限全順序集合$S$とその要素数以下の正整数$K$が与えられた時、$S$の$K$番目の要素を求める問題を考える。

「$s$未満の$S$の要素の個数が$K$より大きい最小の$s \in S$」を二分探索などで求める手法。

通常の二分探索より非自明な<a href="#緩和" class="tag">緩和</a>の特別な例。

　
{% assign solution = "指定序数の値の計算を被覆の先頭項管理で処理" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

全順序集合$S$とその要素数$N$以下の正整数$K$が与えられ、$S$の$K$番目の要素を求める問題を考える。

$M$を$N$より十分小さい正整数とし、$S$が$M$個の非空部分集合の族$(S_j)_{j=1}^{M}$で被覆され、$M$以下の各正整数$j$に対し後続関数$S_j \setminus \\{\max S_j\\} \to S_j \setminus \\{\min S_j\\}$が高速に計算できるとする。

この時、$S$を管理して$S$から先頭要素を$K$回取り出す代わりに、$M$以下の各正整数$j$に対する$S_j$から先頭要素を取り出した$M$元集合$T$に先頭要素のpopと要素追加を繰り返す手法。

例えば$S$が全順序集合$X,Y,Z$と辞書式順序について順序保存な写像$f \colon X \times Y \to Z$を用いて$S = f(X \times Y)$と表せる時、$S$の分割として$(f(\\{x\\} \times Y))_{x \in X}$を考えれば良い。

　
{% assign solution = "01列に翻訳" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

これは解法別難易度統計のための便宜的な解法名である。まず競技プログラミングでしばしば以下の対象間での相互変換が要求される。

- 01列
- 非負整数
- 非負整数の広義単調増大列
- グリッド上で原点から$x$軸正方向か$y$軸にのみ進む経路
- 括弧列
- 二分木
- ヤング図形

解法別難易度統計において、これらから２つを選ぶ組み合わせそれぞれに解法名を付してしまうと解法名の集計が困難になるため、代わりに01列とそれ以外の翻訳の組み合わせとして解法名を管理している。それらをまとめて参照するために付す統一的な解法名がこの「01列に翻訳」である。

　
{% assign solution = "括弧列DP" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

括弧列に関する動的計画法のうち、「前から何文字目までを見るか」と「$($と$)$の個数の差はいくつか」を添え字に持つもののこと。

$2$乗オーダーで処理できることが多く、括弧列を構文木に分割する動的計画法が$3$乗オーダーで間に合わない時などに活躍する。

　
{% assign solution = "表示可能性DP" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

演算の集合$S$と配列$A$と項$t$が与えられた時、$A$の成分に（問題設定次第では順番の入れ替えを許して）$S$に属すいずれかの演算を施した時に$t$が構成可能か否かを判定する問題を考える。構文木まで指定されている場合は葉から根に向かう向きに$A$をトポロジカルソートしておく。

「$A$の第$i$成分までで打ち切った配列に$S$に属す演算を施した時に構成可能な項全体の集合$\textrm{dp}[i]$」や「$A$の（連続とは限らない部分列$B$に$S$に属す演算を施した時に構成可能な項全体の集合$\textrm{dp}[B]$」などを管理する動的計画法。

例えば$S$に属す演算が１つのモノイド演算$\oplus$（の定義域を制限したもの）と$\oplus$の単位元を返す$2$変数定数関数と$2$変数第$1$射影である場合は「第$i$成分までで打ち切った配列の連続とは限らない部分列に$\oplus$を施した時に構成可能な項全体の集合$\textrm{dp}[i]$」を管理することに他ならない。
- $\oplus$が順序モノイド演算で、順番の入れ替えを許さない設定での場合は（価値上限付き）コストなし[ナップサックDP]({{ site.url }}/yukicoder-difficulty-statistics#ナップサックDP)となる。
- $(<,\oplus)$が可換順序モノイド構造で、順番の入れ替えを許す設定で上限・下限が部分式にも適用される場合は[ヘルド・カープ法]({{ site.url }}/yukicoder-difficulty-statistics#ヘルド・カープ法)の[bitDP]({{ site.url }}/yukicoder-difficulty-statistics#bitDP)となる。

　
{% assign solution = "不変量を保つ戦略" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

合法手を失ったプレイヤーの負けとなる二人ゲームにおいて、ゲームの状態から定まる不変量が常に敗北局面の不変量と同じ値になるように相手に手番を返す必勝戦略のこと。

例えば最初に$20$個の石があり交互に$1$個以上$4$個以下の石を取っていき取れなくなったら負けのゲームにおいて、石の残数を$5$で割った余りが$0$となるように後手が石を取って先手に手番を渡すことで後手必勝となる。

例えばターンを経るごとに合法種が減っていくゲームでプレイヤー$A$がある着手$m$を行った場合に$A$の必敗となる（$B$が$m$を行っても$B$の必敗とならなくても良い）ことが分かっている状況で、$B$が$m$を避け続けることが可能ならば$A$に$m$を強制する（着手$m$が合法手でるという不変量を保つ）ことでプレイヤー$B$の必勝となる。

　
{% assign solution = "高さ奇数ニム和" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

有限非輪状有向グラフの頂点上に石の山があり、石を山から取り除く代わりに有向辺に沿って石を山から山に移動させるニムの亜種であって、任意の頂点$s$から出次数$0$の任意の頂点$t$への経路$p$の経路長の偶奇が$s$のみに依存し$t,p$に依存しない二人ゲームの勝敗を判定する問題を考える。

このゲームの勝敗を、奇数になる$s$のみのニムに帰着させてニム和で決定する手法。

　
{% assign solution = "最終手番の任意性" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

規定の手数後の何らかの不変量の値に従って勝敗が決まる二人ゲームにおいて、最終手番で不変量を自由に変更できれば最終手番のプレイヤーが勝つことを用いた考察。

初期状態次第で、

- 最終手番のプレイヤーは最終手番の自由度をなるべく残すことで必勝となる。
- 最終手番のプレイヤーでないプレイヤーは最終手番の自由度をなるべく減らすように操作することが強いられる（自由度を残さざるを得ない場合は必敗となる）。
- いずれかのプレイヤーが最終手番の自由度をなるべく減らすことで途中までで最終手番を確定させて必勝となる。

などといった状況が起こる。

　
{% assign solution = "解説なし問題" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

解説が存在しない問題を表すためのタグ。少なくとも実装だけはwriter提出を見れば分かるが、どのような考察（特に正当性の証明）がなされたかが非公開となる。

　
{% assign solution = "作問用チェックリスト非準拠問題" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

作問用チェックリストに即していない問題を表すタグ。部分タグに

- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1の実行時間100ms超の想定解">★1の実行時間100ms超の想定解</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#実行時間制限6[s]以下でテストケース20個未満の問題">実行時間制限6[s]以下でテストケース20個未満の問題</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#最大ケースが登録されていない問題">最大ケースが登録されていない問題</a>

がある。作問者が作問用チェックリストとは別の思惑を持つ場合や、作問用チェックリストを見ずに作問した時などに起こる。

　
{% assign solution = "ヘルプ非準拠問題" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

ヘルプに記載されている難易度基準と異なる問題を表すタグ。例えばヘルプで★2の要素に挙げられている解法を★1.5で要求する問題など。部分タグに

- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1の64bit整数要求">★1の64bit整数要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1の高校以上の数学知識要求">★1の高校以上の数学知識要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下の高校２年生以上の数学知識要求">★1.5以下の高校２年生以上の数学知識要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下の素数を法とする逆元計算要求">★1.5以下の素数を法とする逆元計算要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下のユークリッドの互除法要求">★1.5以下のユークリッドの互除法要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下の幅優先探索要求">★1.5以下の幅優先探索要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下のエラトステネスの篩要求">★1.5以下のエラトステネスの篩要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下の動的計画法要求">★1.5以下の動的計画法要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2以下のnext_permutation要求">★2以下のnext_permutation要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2以下の素数を法とする二項係数計算要求">★2以下の素数を法とする二項係数計算要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2.5以下のワーシャル・フロイド法要求">★2.5以下のワーシャル・フロイド法要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2.5以下のトポロジカルソート要求">★2.5以下のトポロジカルソート要求</a>
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2.5以下の優先度付きキュー要求">★2.5以下の優先度付きキュー要求</a>（運営さん自身も出題しているので考慮しなくても良いかも？　ダイクストラ法の実装に含まれる優先度付きキューは含まず）
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2.5以下のsorted set要求">★2.5以下のsorted set要求</a>（優先度付きキューより高度なデータ構造であるため）
- <a href="{{ site.url }}/yukicoder-difficulty-statistics#★2.5以下のニム必勝戦略要求">★2.5以下のニム必勝戦略要求</a>

がある。公開後に難易度投票結果に合わせて★の数が減った場合（2026/10/31以前に気付いた難易度修正のみ対応）や、作問者が意図的に上の難易度帯の典型を下の難易度でも出題しようとした時などに起こる。

ただしヘルプで★3.5に挙げられている桁DPと★4に挙げられている行列冪乗と★4.5に挙げられている高速フーリエ変換はそれら想定の問題の多くがヘルプ非準拠であるためそれらは考慮しない。

またヘルプで★2に挙げられている全探索は恐らく<a href="#非自明な全探索" class="tag">非自明なもの</a>を指していると思うが、どこまでを非自明な全探索とみなすかは人によるので考慮しない。同様に★3に挙げられている応用的な動的計画法と★2に挙げられている基本的な動的計画法の区別は主観的であるため、ここではそれらを区別しない。

基本的なアルゴリズムはヘルプで★2相当として記載されているが、何をもって基本的とするかは主観的であるためヘルプで例示されていない基本的なアルゴリズムを★1.5で要求しているものはヘルプ非準拠問題とせず参考までに<a href="{{ site.url }}/yukicoder-difficulty-statistics#★1.5以下のアルゴリズム要求">★1.5以下のアルゴリズム要求</a>のタグを付した。

　
{% assign solution = "難易度インフレ問題" %}
<h2 id="{{ solution }}"><a href="{{ site.url }}/yukicoder-difficulty-statistics#{{ solution }}">{{ solution }}</a></h2>

★3以下でいわゆる難易度インフレの兆候が見られる問題を表すタグ。例えば

- その問題以下の難易度で1年以上要求されなかった手法を要求する問題
- ほぼ同じまたはほぼ下位互換である問題が過去に出題されており、かつその過去問より★の数が少ない問題

が該当する。公開後に難易度投票結果に合わせて★の数が減った場合（2026/10/31以前に気付いた難易度修正のみ対応）や、同様の解法が頻繁に出題されて作問陣の難易度評価に混乱が生じた時や、作問陣が意図的に過去問の難易度基準と別の基準で難易度を設定している時などに起こる。

あくまで上記2条件に機械的に従って難易度インフレの傾向を記録するためのものであり、実際に難易度インフレが起きた証拠として問題を紐づけるタグではなく、また何かしらの良し悪しを含意するタグでもない。

内容の内訳は以下の通り：

##### ★☆

- [No.2565 はじめてのおつかい](https://yukicoder.me/problems/no/2565)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#幅優先探索">幅優先探索</a>が想定解
- [No.2679 MODice](https://yukicoder.me/problems/no/2679)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#素数を法とする逆元計算">素数を法とする逆元計算</a>が想定解
- [No.2693 Sword](https://yukicoder.me/problems/no/2693)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#動的計画法">動的計画法</a>が想定解
- [No.2924 <===Super Spaceship String===>](https://yukicoder.me/problems/no/2924)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#配列の構築後のランダム削除・挿入をスタックの構築で処理">配列の構築後のランダム削除・挿入をスタックの構築で処理</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#スタック">スタック</a>が想定解
- [No.2946 Puyo](https://yukicoder.me/problems/no/2946)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#多点BFS">多点BFS</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#素集合データ構造">素集合データ構造</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#連結成分取得">連結成分取得</a>が想定解
- [No.3178 free sort](https://yukicoder.me/problems/no/3178)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#素数を法とする二項係数計算">素数を法とする二項係数計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#階乗による多項係数計算">階乗による多項係数計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#階乗による二項係数計算">階乗による二項係数計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#階乗逆元計算">階乗逆元計算</a>が想定解
- [No.3584 Camouflage Mole](https://yukicoder.me/problems/no/3178)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#素数を法とする二項係数計算">素数を法とする二項係数計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#階乗による二項係数計算">階乗による二項係数計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#階乗逆元計算">階乗逆元計算</a>が想定解（ただし1年より前まで遡ると★1.5の[No.3178 free sort](https://yukicoder.me/problems/no/3178)で出題済み）
- [No.3656 Game Scores and Costs](https://yukicoder.me/problems/no/3656)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#優先度付きキュー">優先度付きキュー</a>が想定解
- [No.3677 Global Checksum](https://yukicoder.me/problems/no/3677)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#高速入力">高速入力</a>が想定解
- [No.3847 Triple Balls Removal](https://yukicoder.me/problems/no/3847)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#配列の構築後のランダム削除・挿入をスタックの構築で処理">配列の構築後のランダム削除・挿入をスタックの構築で処理</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#スタック">スタック</a>が想定解（ただし1年より前まで遡ると★1.5の[No.2924 <===Super Spaceship String===>](https://yukicoder.me/problems/no/2924)で出題済み）
- [No.3889 Mr. Bible (Easy Version)](https://yukicoder.me/problems/no/3889)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#imos法">imos法</a>が想定解（ただし1年より前まで遡ると★1.5の[No.2879 Range Flip Queries](https://yukicoder.me/problems/no/2879)で出題済み）

##### ★★

- [No.2739 Time is money](https://yukicoder.me/problems/no/2739)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#ダイクストラ法">ダイクストラ法</a>が想定解
- [No.3134 二分探索木](https://yukicoder.me/problems/no/3134)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#sorted set">sorted set</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#Cartesian tree">Cartesian tree</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#木の頂点の重さ計算">木の頂点の重さ計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#木の頂点の深さ計算">木の頂点の深さ計算</a>が想定解
- [No.3158 Collect Stamps](https://yukicoder.me/problems/no/3158)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#next_permutation">next_permutation</a>が想定解
- [No.3709 Unknown Treasure](https://yukicoder.me/problems/no/3709)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#二次元imos法">二次元imos法</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#二次元累積和">二次元累積和</a>が想定解
- [No.3831 01 flip](https://yukicoder.me/problems/no/3831)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#半分全列挙">半分全列挙</a>が想定解

##### ★★☆

- [No.2686 商品券の使い道](https://yukicoder.me/problems/no/2686)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#高速ゼータ変換">高速ゼータ変換</a>が想定解
- [No.2712 Play more!](https://yukicoder.me/problems/no/2712)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#ベルマン・フォード法">ベルマン・フォード法</a>が想定解
- [No.2780 The Bottle Imp](https://yukicoder.me/problems/no/2780)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#非自明なトポロジカルソート">非自明なトポロジカルソート</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#強連結成分分解">強連結成分分解</a>が想定解
- [No.2857 Div Array](https://yukicoder.me/problems/no/2857)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#非自明な行列累乗">非自明な行列累乗</a>が想定解（ただし1年より前まで遡ると★2.5の[No.2156 ぞい文字列](https://yukicoder.me/problems/no/2156)、[No.2365 Present of good number](https://yukicoder.me/problems/no/2365)で出題済み）
- [No.2879 Range Flip Queries](https://yukicoder.me/problems/no/2879)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#imos法">imos法</a>が想定解（ただし1年より前まで遡ると★1.5の[No.2154 あさかつの参加人数](https://yukicoder.me/problems/no/2154)で出題済み）
- [No.3087 University Coloring](https://yukicoder.me/problems/no/3087)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#最大全域木計算">最大全域木計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#最小全域木計算">最小全域木計算</a>が想定解（ただし1年より前まで遡ると★2.5の[No.2200 Weird Shortest Path](https://yukicoder.me/problems/no/2200)で出題済み）
- [No.3343 Distance Sum of Large Tree](https://yukicoder.me/problems/no/3343)：★3 [No.3328 岩井ツリーグラフ](https://yukicoder.me/problems/no/3328)のほぼ上位互換
- [No.3364 Push_back Operation](https://yukicoder.me/problems/no/3364)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#バケット分割">バケット分割</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#バケット分割による２解法の結合">バケット分割による２解法の結合</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#平方分割">平方分割</a>が想定解
- [No.3695 同室と別室](https://yukicoder.me/problems/no/3695)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#ポテンシャル付き素集合データ構造">ポテンシャル付き素集合データ構造</a>が想定解（ただし1年より前まで遡ると★2.5の[No.2293 無向辺 2-SAT](https://yukicoder.me/problems/no/2293)で出題済み）
- [No.3760 Streaming Schedule](https://yukicoder.me/problems/no/3760)：★3 [No.2139 K Consecutive Sushi](https://yukicoder.me/problems/no/2139)の完全上位互換
- [No.3805 Crossword Key with Cropping (Easy)](https://yukicoder.me/problems/no/3805)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#一次元データ構造の並列による二次元クエリ処理">一次元データ構造の並列による二次元クエリ処理</a>が想定解
- [No.3834 Random K Choose On Tree](https://yukicoder.me/problems/no/3834)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#木の重心計算">木の重心計算</a>が想定解

##### ★★★

- [No.2456 Stamp Art](https://yukicoder.me/problems/no/2456)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#二次元imos法">二次元imos法</a>（後に★2の[No.2739 Time is money](https://yukicoder.me/problems/no/2739)でも出題）、<a href="{{ site.url }}/yukicoder-difficulty-statistics#二次元累積和">二次元累積和</a>が想定解
- [No.2604 Initial Motion](https://yukicoder.me/problems/no/2604)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#最小費用流計算">最小費用流計算</a>が想定解
- [No.2697 Range LIS Query](https://yukicoder.me/problems/no/2697)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#遅延セグメント木">遅延セグメント木</a>が想定解
- [No.2713 Just Solitaire](https://yukicoder.me/problems/no/2713)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#最大流計算">最大流計算</a>が想定解
- [No.2903 A Round-the-World Trip with the Tent](https://yukicoder.me/problems/no/2903)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#約数ゼータ変換">約数ゼータ変換</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#約数メビウス変換">約数メビウス変換</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#メビウスの反転公式">メビウスの反転公式</a>が想定解（ただし1年より前まで遡ると★2.5の[No.2211 Frequency Table of GCD](https://yukicoder.me/problems/no/2211)、★3の[No.2075 GCD Subsequence](https://yukicoder.me/problems/no/2075)で出題済み）
- [No.3270 No Coprime Cycles](https://yukicoder.me/problems/no/3270)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#辺彩色を二部マッチングに翻訳">辺彩色を二部マッチングに翻訳</a>が想定解
- [No.3442 Good Vertex Connectivity](https://yukicoder.me/problems/no/3442)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#オイラーツアーによる最近共通祖先計算">オイラーツアーによる最近共通祖先計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#木の部分集合の連結包計算">木の部分集合の連結包計算</a>が想定解（ただしコンテスト終了後に★3.5に上方修正済み）
- [No.3443 Sum of (Tree Distances)^K 1](https://yukicoder.me/problems/no/3443)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#木の数え上げ">木の数え上げ</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#プリューファーコード">プリューファーコード</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#ケイリーの公式">ケイリーの公式</a>が想定解（ただしコンテスト終了後に★3.5に上方修正済み）
- [No.3746 Swap and LIS](https://yukicoder.me/problems/no/3746)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#Greeneの定理">Greeneの定理</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#ロビンソン・シェンステッド・クヌース対応">ロビンソン・シェンステッド・クヌース対応</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#ロビンソン・シェンステッド対応">ロビンソン・シェンステッド対応</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#最長排他的単調増加部分列長計算">最長排他的単調増加部分列長計算</a>が想定解（ただしコンテスト終了後に★3.5に上方修正済み）
- [No.3781 Erase One, Gain from the Other](https://yukicoder.me/problems/no/3781)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#最大有向部分森計算">最大有向部分森計算</a>が想定解
- [No.3825 Jump](https://yukicoder.me/problems/no/3825)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#最近共通祖先計算">最近共通祖先計算</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#ダブリング">ダブリング</a>が想定解
- [No.3826 PRiSM Net](https://yukicoder.me/problems/no/3826)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#双対グラフ">双対グラフ</a>、<a href="{{ site.url }}/yukicoder-difficulty-statistics#積の和典型">積の和典型</a>が想定解
- [No.3868 [Cherry Anniversary 6] 30本の並木道を彩る五色の櫻](https://yukicoder.me/problems/no/3868)：過去1年間同難易度帯以下で要求されなかった<a href="{{ site.url }}/yukicoder-difficulty-statistics#辺彩色を二部マッチングに翻訳">辺彩色を二部マッチングに翻訳</a>が想定解（ただし1年より前まで遡ると★3の[No.3270 No Coprime Cycles](https://yukicoder.me/problems/no/3270)で出題済み）


