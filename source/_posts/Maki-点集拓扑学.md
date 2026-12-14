---
title: Topology
date: 2023-03-26 19:55:24
toc: true
categories: 数学
tags:
    - Math
---


### Course About
**介绍了拓扑空间、连续映射、经典的拓扑不变量以及一些重要的拓扑学定理。**

### Links
  * [课程主页](https://www.maki-math.com/#/courses/83)
  * [课程视频](https://www.bilibili.com/video/BV1NG4y1k7DM/)

<!--more-->

### 第1讲 R上的通常拓扑
* 这节课的开始大致为我们讲述了点集拓扑的背景和点集拓扑学研究的对象，这门课将从$R$上的通常拓扑开始，从具体到抽象一步步地为我们揭开拓扑的本质。
* 拓扑空间是一个集合
* 拓扑空间中开集的集合->{开集} 被称为拓扑
* 点集拓扑学的研究对象是拓扑空间，拓扑，连续映射，同胚映射，拓扑不变量等
* 本节课建立在$R$上的通常拓扑下
#### `定义1.1` 
$ 若x\in R, \varepsilon > 0,则以x为圆心,\varepsilon为半径的开球，记作B(x, \varepsilon),定义为B(x, \varepsilon) = \\{ y\in R: |y - x| < \varepsilon \\}。 $
* 这个定义实际上就是$\varepsilon$-邻域的概念，它定义了一个点的“附近”，在后面我们将学习到，这种附近的定义的延伸就是$R$上的通常拓扑，如果换一种“附近”的定义，就会得到不同的拓扑。

#### `命题1.1`
$ 
若I是一个开区间，则对于任意x\in I，存在\varepsilon > 0，使得B(x, \varepsilon) \subset I。 
$
* 这是开区间的定义，意思是对于开区间的任一点，开区间会包含每一个点的小邻域
#### `定义1.2`
$ 
若 U \subset R，则 U 被称为 R 上的一个开集，若对于任意 x \in U，存在 \varepsilon > 0，使得B(x, \varepsilon) \subset U。
$
* 这是开集的定义，显然开区间都是开集，但反过来，开集不一定是开区间
#### `定义1.3`
$ 
若 A \subset R，则 x \in R 被称为 A 的一个极限点，若存在 A 中的一个数列 (a_{n}) \subset A，使得 \lim_{n \to \infty} a_{n} = x。
$
* 这是子集的极限点的定义
#### `引理1.1`
$ 
若 A \subset R，则 x \in R 是 A 的一个极限点，当且仅当，对于任意 \varepsilon > 0，都可以找到 a \in A，使得 |a - x| < \varepsilon 
$
* 这在微积分和数学分析中显然
#### `命题1.2`
$ 
若I是一个闭区间，则它包含所有I的极限点。换言之，如果x是I的一个极限点，那么x \in I。
$

#### `定义1.4`
$
若 V 是 R 的一个子集，则它被称为 R 的一个闭集，若每一个 V的极限点都在 V 中。
$
* 显然，闭区间都是闭集。

#### `命题1.3`
$
令 U 是 R 的一个子集，则 U 是 R 中的一个开集当且仅当 V = R − U是 R 中的一个闭集。
$
* 一个至关重要的结论，就是说，开集和闭集是相补的。

### 第2讲 R上的通常拓扑
* 这节课对开集和闭集的性质进行了讲解，同时也阐述了集合的内部与外部的含义
* 还是要注意本节内容都是相对于R上的通常拓扑而言
* 要更注重数学框架、逻辑推导本身，而不是只注重数学表达的名词和语言

#### `命题1.4（R中开集的性质）` 
$
1.\phi, R 都是 R 中的开集。\newline
2.若 U_{a} 对任意 a \in I 都是 R 中的开集，则 \bigcup_{a \in I} U_{a} 也是 R 中的开集。\newline
3.若 U_{1}, · · · , U_{n} 都是 R 中的开集，则 \bigcap_{i=1}^{n}U_{i} 也是 R 中的开集。
$
* `证明`
* 1显然成立
* 2是说开集对任意并封闭
* 3是说开集对有限交封闭

#### `命题1.5（R中闭集的性质）`
$
1.\phi, R 都是 R 中的闭集。\newline
2.若 U_{a} 对任意 a \in I 都是 R 中的闭集，则 \bigcap_{a \in I} U_{a} 也是 R 中的闭集。 \newline
3.若 U_{1}, · · · , U_{n} 都是 R 中的闭集，则 \bigcup_{i=1}^{n}U_{i} 也是 R 中的闭集。
$
* 1显然成立
* 2是说闭集对任意交封闭
* 3是说闭集对有限并封闭
* 闭集的性质在R上可以退出闭区间套定理
* 由德摩根律结合开集的性质，闭集的性质显然成立

`引理：De Morgan律`
$
(A \bigcap B)^{C} = A^{C} \bigcup B^{C} 
\newline
(A \bigcup B)^{C} = A^{C} \bigcap B^{C}
\newline
( \bigcap_{i = 1}^{n} A_{i})^{C} = \bigcup_{i = 1}^{n} {A_{i}}^{C}
\newline
( \bigcup_{i = 1}^{n} A_{i})^{C} = \bigcap_{i = 1}^{n} {A_{i}}^{C}
\newline
(\bigcap_{\alpha \in I}A_{\alpha})^{C} = \bigcup_{\alpha \in I} {A_{\alpha}}^{C}
\newline
(\bigcup_{\alpha \in I}A_{\alpha})^{C} = \bigcap_{\alpha \in I} {A_{\alpha}}^{C}
$

* `证明`



#### `定义 1.5`
$
令 A 是 R 的一个子集，则 A 的闭包，记作 cl(A) = \bar{A}，定义为由 A 的所有极限点构成的集合。
$

#### `引理1.2`
$
𝑉 是 R 的闭子集当且仅当 V = \bar{V}。
$

#### `定义1.6`
$
令 A 是 R 的一个子集。
\newline
1.A 的内部，记作 Int(A)，定义为 \\{  x \in R: \exists  \varepsilon > 0, B(x, \varepsilon) \subset A \\} = \\{ x \in R: \exists \varepsilon > 0, 𝐵(x, \varepsilon) \cap A^{C} = \phi \\}。
\newline
2.A 的外部，记作 Ext(A)，定义为 \\{ x \in R: \exists \varepsilon > 0, 𝐵(x, \varepsilon) \subset A^{C} \\} = \\{ x \in R: \exists \varepsilon > 0, 𝐵(x, \varepsilon) \cap A = \phi \\}。
\newline
3.A 的边界，记作 \partial (A)，定义为 \\{ x \in R: \forall \varepsilon > 0, 𝐵(x, \varepsilon) \cap A \ne 0 且 𝐵(x, \varepsilon) \cap A^{C} \ne 0 \\}。
$
* 这三个形象的定义为我们描绘了R上的通常拓扑
    

### 第3讲 R上的通常拓扑
* 这节课为我们介绍了集合的内部、外部、边界的性质
#### `引理1.3`
$
令 A 是 R 的一个子集，则 Int(A) \cap Ext(A) = \phi。
$

#### `引理1.4`
$
1.Int(A) \subset A。
\newline
2.Ext(A) \subset A = \phi。
\newline
3.Int(A) 和 Ext(A) 是两个开集。
\newline
4.A \cup \partial A = Int(A) \sqcup \partial A 是一个闭集。
$
* `证明`

#### `命题1.6`
$
令 A 是 R 的一个子集，则
\newline
1.A 是开集当且仅当 A = Int(A)。
\newline
2.\bar{A} = A \cup \partial A = Int(A) \sqcup \partial A。
\newline
3.A是闭集当且仅当 \partial A \subset A。
$

#### `命题1.7`
$
令 A 是 R 的一个子集，则
\newline
1.Int(A) 是 A 中最大的开集。
\newline
2.\bar{A} 是包含了 A 的最小的闭集。
$

#### `命题1.8`
$
令 A 是 R 的一个子集，则
\newline
1.(Int(A))^{C} = \bar{A^{C}}
\newline
2.(\bar{A})^{C} = Int(A^{C})
$
* `证明`
* $(Int(A))^{C} =  \partial A \sqcup Ext(A) = \partial (A^{C}) \sqcup Int(A^{C}) = \bar{A^{C}}$
* 由于两个结论对称，将$A$换成$A^{C}$，二式显然成立

### 第4讲 R上的连续映射
#### `定义1.7`
$
f: R \to R 被称为一个连续映射，若对于任意 x \in R 和任意 \varepsilon > 0，都存在一个 \delta > 0，\newline
使得对任意 y，只要 |x - y| < \delta ，就有 |f(x) - f(y)| < \varepsilon 
$
* 这其实等价于说
$
对R中任何一个形如B(f(x), \varepsilon) 的开球，我们都能找到一个形如 B(x, \delta) 的开球，使得f(B(x, \delta)) \subset B(f(x), \varepsilon)。
$

#### `命题1.9`
$
f: R \to R 是一个连续映射，当且仅当对任意 R 中的开子集 U，我们都有 f^{-1}(U)是R的开子集
$
* 这个定义的意思是开集的原像是开集

#### `定义1.8`
$
f : R \to R 被称为一个同胚映射，若 \newline
1.f 是一个双射。\newline
2.f 是一个连续映射。\newline
3.f^{-1} 是一个连续映射。
$
* 在R上同胚的定义由1 2可以推出3，而在一般的拓扑空间就不行了

#### `引理1.5`
$
若 f : R \to R 是一个连续的单射，则 f 要么在 R 上是严格递增的，要么在 R 上是严格递减的。
$
* 数学分析中显然

#### `命题1.10`
$
若 f : R \to R 是一个连续的双射，则 f 是一个同胚。
$

* $R^{n}$上也是成立的，但是证明要用到代数拓扑的知识

### 第5讲 度量空间
#### `定义1.9`
$
令 x \in R^{n}，而 \varepsilon > 0，则 B(x, \varepsilon) = \\{ y \in R^{n}: d(x, y) = |x − y| < \varepsilon  \\}。
$
* 这是一个赋范空间上的开球定义
* 不同空间的关系：内积->赋范(长度)->度量(距离)->拓扑
* 完备的内积空间叫做Hirbert空间
* 内积空间涉及到泛函分析的方向
* 完备的赋范空间叫做Banach空间
* 赋范空间的定义如下
$
|.|: R^{n} \to R(R^{n}是R上的赋范空间)
\newline
1.\forall x \in R^{n}, |x| \ge 0 且 \newline
|x| = 0 \Leftrightarrow  x = 0
\newline
2.c \in R, \forall x \in R^{n}, |cx| = |c||x|
\newline
3.\forall x, y \in R^{n},|x+y| \le |x|+|y|
$ 

#### `定义1.10`
$
令U 是 R^{n}的一个子集，则U被称为一个 R^{n}的开子集，若对任意 x \in U，存在一个 \varepsilon > 0，使得 B(x, \varepsilon) \subset U。
$

#### `引理1.6`
$
1.令 x, y ∈ R^{n}，则 |x + y| \le |x| + |y|。
\newline
2.令 x, y, z ∈ R^{n}，则 d(x, z) ≤ d(x, y) + d(y, z)。
$
* 这分别是赋范空间和度量空间中的三角不等式

#### `引理1.7`
$
令 x \in R^{n}，而 \varepsilon > 0，则 B(x, \varepsilon) 是一个 R^{n}的开子集。
$
* $R^{n}$上的开球都是开集

#### `定义1.11`
$
令 X 是一个非空集合，则 d : X × X \to R 被称为 X 上的一个度量，若
\newline
1.（正定性）对任意 x, y \in X，我们有 d(x, y) ≥ 0。此外，对任意 x, y \in X，我们有 d(x, y) = 0  \Leftrightarrow x = y；
\newline
2.（对称性）对任意 x, y \in X，我们有 d(x, y) = d(y, x)；
\newline
3.（三角不等式）对任意 x, y, z \in X，我们有 d(x, z) ≤ d(x, y) + 𝑑(y, z)。
\newline
进一步，我们称 (X, d) 是一个度量空间。
$
* 这是抽象后的度量空间的定义，每一个度量空间都可以引出一个拓扑

#### `定义1.12`
$
令 X 是一个集合，则 \tau \subset P (X) 是 X 上的一个拓扑，若
\newline
1.\phi, X \in \tau；
\newline
2.如果对任意 a \in I，我们有 U_{a} \in \tau，则它们的任意并也在 \tau 中,即\cup_{a \in I}U_{a} \in \tau
\newline
3.如果U_{1}...U_{i} \in \tau, 则\cap_{i=1}^{n} \in \tau
\newline
我们称 (X, \tau) 是一个拓扑空间。在不引起歧义的情况下，我们简单地称 X 是一个拓扑空间。
\newline
进一步地，A \subset X 被称为一个开集当且仅当 A \in \tau，A 被为一个闭集当且仅当 A^{C} = X - A是一个开
集。
$
* 这里提前给出拓扑的定义

#### `命题1.10`
$
假设 (X, d) 是一个度量空间，则 U \subset X 被称为一个 (X, d) 一个开子集，当且仅当对于 x \in U，存在 \varepsilon > 0，使得 B(x, \varepsilon) \subset U。
$

#### `定义1.13`
$
如上定义的开集给出了 (X, d) 的一个拓扑结构。换言之，上面定义的开集满足拓扑空间的三条公理。
$

#### `定义1.14`
$
假设 (X, d) 是一个度量空间，x \in X，A, B 是 X 的两个非空子集，则
\newline
1.A 的直径，记作 diam(A)，定义为 diam(A) = sup_{x, y \in A}d(x, y)；
\newline
2.x 和 A 的距离，记作 d(x, A)，定义为 d(x, A) = inf_{y \in A} 𝑑(𝑥, 𝑦)；
\newline
3.A 和 B 的距离，记作 d(A, B)，定义为 d(A, B) = inf_{x \in A, y \in B}d(x,y)。
$
* sup上确界
* inf下确界

#### `定义1.15`
$
我们称非空子集 A \subset X 是个有界集合，若 diam(A) < \infty
$
* 直径可以无穷，但距离不能无穷

#### `引理1.8`
$
令 A 是 X 的一个非空子集，而 x, y \in X，则 d(x, A) ≤ d(x, y) + d(y, A)。
$

#### `定义1.16`
$
令 (X, d)，(Y, d′) 是两个度量空间，则 f : X \to Y 是一个连续映射，
\newline
若对于任意 x \in X 和 \varepsilon > 0，存在一个 \delta > 0，使得对任意 y \in X，只要 d(x, y) < \delta，就有 d′(f(x), f(y)) < \varepsilon。
$

#### `命题1.12`
$
令 (X, d)，(Y, d') 是两个度量空间，则 f:X \to Y 是一个连续映射，
\newline
当且仅当对任意 Y 中的开集 U，我们有 f^{-1}(U)是 𝑋 中的一个开集。
$
* 这其实也是拓扑空间中连续映射的定义，开集的原像是开集

### 第6讲 拓扑空间
* 这节课从抽象的度量空间介绍到了更为抽象的拓扑空间，抽象的东西从“距离”变成了“附近”。
#### `定义1.17`
$
令 X 是一个集合，则 \tau \subset P (X) 是 X 上的一个拓扑，若
\newline
1.\phi, X \in \tau；
\newline
2.如果对任意 a \in I，我们有 U_{a} \in \tau，则它们的任意并也在 \tau 中,即\cup_{a \in I}U_{a} \in \tau
\newline
3.如果U_{1}...U_{i} \in \tau, 则\cap_{i=1}^{n} \in \tau
\newline
我们称 (X, \tau) 是一个拓扑空间。在不引起歧义的情况下，我们简单地称 X 是一个拓扑空间。
\newline
进一步地，A \subset X 被称为一个开集当且仅当 A \in \tau，A 被为一个闭集当且仅当 A^{C} = X - A是一个开
集。
$
* X在任意并和有限交下封闭
* P(x)是X所有子集的集合

### 第7讲 连续映射

### 第8讲 拓扑的基与子空间拓扑

### 第9讲 积拓扑与箱拓扑

### 第10讲 商拓扑与序拓扑

**(Updating...)**

