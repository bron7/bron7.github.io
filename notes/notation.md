---
layout: null
---
<!doctype html><html lang="zh-CN"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>常用符号表示 · Akun</title><style>:root{--ink:#273a3f;--muted:#6d8082;--accent:#277d80;--line:#dfebe9}*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:#f3f7f6;color:var(--ink);font:16px/1.95 system-ui,"Microsoft YaHei",sans-serif}main{max-width:880px;margin:38px auto 70px;background:#fff;padding:clamp(26px,5vw,68px);border:1px solid var(--line);box-shadow:0 12px 40px #24433c0a;border-radius:8px}a{color:var(--accent);text-decoration:none}a:hover{text-decoration:underline}main>p:first-child a{display:inline-block;font-size:14px;font-weight:600;margin-bottom:15px}h1{font-size:clamp(30px,5vw,42px);letter-spacing:-.03em;line-height:1.3;margin:20px 0 24px}h2{font-size:25px;margin:2.4em 0 .8em;padding-bottom:.45em;border-bottom:1px solid var(--line)}h3,h4{color:#315b5c;margin:1.8em 0 .5em;font-size:19px}p{margin:1em 0;color:#445c60}li{margin:.65em 0;padding-left:.15em}ul,ol{padding-left:1.5em}img{display:block;max-width:100%;height:auto;margin:25px auto;border-radius:6px}code{background:#edf4f3;border-radius:3px;padding:.15em .35em}blockquote{margin:24px 0;padding:12px 22px;background:#f1f8f6;border-left:3px solid #56a29a}nav.note-toc{background:#f2f8f7;border:1px solid var(--line);padding:20px 24px;border-radius:6px;margin:32px 0}nav.note-toc strong{display:block;color:#355d5d;margin-bottom:8px}nav.note-toc div{display:flex;flex-wrap:wrap;gap:5px 18px}nav.note-toc a{font-size:14px}.math{color:#1d666a}mjx-container{max-width:100%;overflow-x:auto;overflow-y:hidden}@media(max-width:600px){main{margin:0;border:0;border-radius:0;padding:24px 20px}h2{font-size:22px}}</style><script>window.MathJax={tex:{inlineMath:[['\\(','\\)']]},svg:{fontCache:'global'}};</script><script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script></head><body><main markdown="1">

[← 返回主页](/#notes)

# 常用符号表示

每条前面的主要符号已依据[《动手学深度学习》的符号表](https://zh.d2l.ai/chapter_notation/)补充；原笔记正文中个别缺失的公式仍待补全。

# 符号

在一部横跨线性代数、微积分、概率论、优化与现代神经网络架构的著作中，清晰一致的符号体系能让数学思想与代码之间的对应一目了然。全书遵循统一的排版层级：小写斜体字母（）表示标量，粗体小写字母（）表示向量，粗体大写字母（）表示矩阵，无衬线大写字母（）表示高阶张量，花体字母（）表示集合，大写斜体字母（）表示随机变量。

在下面的参考列表中，以“某……”表述的条目表示通用的排版约定（例如，“：某标量”意味着小写斜体字母通常表示标量），而直接写明具体名称的条目则表示具有特定固定含义的符号，例如“：实数集”。

由于字母表有限，少数常用字母在不同子领域中承担了不止一种含义。在每一种情况下，符号的语法形式与上下文都能明确消歧：例如，sigmoid 函数  带有括号参数，标准差  带有随机变量下标，奇异值  带有索引并作用于矩阵，而扩散模型的噪声调度  则以时间  为下标。下文对可能产生歧义的符号均作了明确说明。引入较多领域专用符号的章节也会在开篇附有专门的符号表，包括优化（[表 23.1](https://zh.d2l.ai/chapter_mdl-optimization/#tbl-mdl-opt-notation)）、信息论（[表 25.1.1](https://zh.d2l.ai/chapter_mdl-information-theory/mdl-information-theory.html#tbl-mdl-it-notation)）、动力学（[表 26.1](https://zh.d2l.ai/chapter_mdl-dynamics/#tbl-mdl-dyn-notation)）、强化学习（[表 14.1.1](https://zh.d2l.ai/chapter_reinforcement-learning/mdp.html#tbl-rl-notation)）、生成对抗网络（[表 16.1](https://zh.d2l.ai/chapter_generative-adversarial-networks/#tbl-gan-notation)）以及扩散模型（[表 17.2.1](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html#tbl-diffusion-notation)）。本章最后几节汇总了若干进阶主题的核心符号。

## 数值对象

- <span class="math">&#92;(x&#92;)</span>：某标量
- <span class="math">&#92;(&#92;mathbf{x}&#92;)</span>：某向量（默认为列向量）
- <span class="math">&#92;((x_1, &#92;ldots, x_n)&#92;)</span>：行内书写的、元素为  的列向量；正文中矩阵的某一行也采用相同写法，如“行  和 ”
- <span class="math">&#92;(&#92;mathbf{X}&#92;)</span>：某矩阵
- <span class="math">&#92;(&#92;mathsf{X}&#92;)</span>：多于两个轴的某张量
- <span class="math">&#92;(&#92;mathbf{I}&#92;)</span>：维度由上下文确定的单位矩阵（主对角线元素为 、其余位置均为  的方阵）
- <span class="math">&#92;(&#92;mathbf{0}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{1}&#92;)</span>：维度由上下文确定的全零向量与全一向量
- <span class="math">&#92;(x_i&#92;)</span>：向量  的  个元素
- <span class="math">&#92;(x_{ij}&#92;)</span>、<span class="math">&#92;([&#92;mathbf{X}]_{i,j}&#92;)</span>：矩阵  第  行第  列的元素

## 集合论

- <span class="math">&#92;(&#92;mathcal{X}&#92;)</span>：某集合
- <span class="math">&#92;(&#92;mathbb{R}&#92;)</span>：实数集
- <span class="math">&#92;(&#92;mathbb{R}^n&#92;)</span>： 维实向量集合
- <span class="math">&#92;(&#92;mathbb{R}^{a&#92;times b}&#92;)</span>： 行  列实矩阵集合
- <span class="math">&#92;(|&#92;mathcal{X}|&#92;)</span>：集合  的基数（元素个数）
- <span class="math">&#92;(&#92;mathcal{A}&#92;cup&#92;mathcal{B}&#92;)</span>：集合  与  的并集
- <span class="math">&#92;(&#92;mathcal{A}&#92;cap&#92;mathcal{B}&#92;)</span>：集合  与  的交集
- <span class="math">&#92;(&#92;mathcal{A}&#92;setminus&#92;mathcal{B}&#92;)</span>：集合差（属于  但不属于  的元素）

## 函数与运算符

- <span class="math">&#92;(f(&#92;cdot)&#92;)</span>：某函数
- <span class="math">&#92;(&#92;log(&#92;cdot)&#92;)</span>：自然对数（以  为底）
- <span class="math">&#92;(&#92;log_2(&#92;cdot)&#92;)</span>：以  为底的对数
- <span class="math">&#92;(&#92;exp(&#92;cdot)&#92;)</span>：指数函数
- <span class="math">&#92;(&#92;sigma(&#92;cdot)&#92;)</span>：logistic sigmoid 函数，
- <span class="math">&#92;(&#92;mathrm{softmax}(&#92;mathbf{o})&#92;)</span>：softmax 向量，其各元素为 
- <span class="math">&#92;(&#92;mathbf{1}(&#92;cdot)&#92;)</span>：指示函数，当布尔参数为真时等于 ，否则为 （通过带有参数来与全一向量  区分）
- <span class="math">&#92;(&#92;operatorname{argmax}_x f(x)&#92;)</span>、<span class="math">&#92;(&#92;operatorname{argmin}_x f(x)&#92;)</span>：使  取得最大值或最小值的 
- <span class="math">&#92;(&#92;sum&#92;)</span>：对一组元素求和
- <span class="math">&#92;(&#92;prod&#92;)</span>：对一组元素求积
- <span class="math">&#92;(O(&#92;cdot)&#92;)</span>：相差常数因子以内的渐近上界，如  次运算的开销
- <span class="math">&#92;(&#92;propto&#92;)</span>：正比于（两边相差一个与所关注变量无关的常数因子）
- <span class="math">&#92;(&#92;stackrel{&#92;textrm{def}}{=}&#92;)</span>：按定义等于（用于定义左侧符号）

## 线性代数

- <span class="math">&#92;((&#92;cdot)^&#92;top&#92;)</span>：向量或矩阵的转置
- <span class="math">&#92;(&#92;mathbf{X}^{-1}&#92;)</span>：方阵  的逆矩阵
- <span class="math">&#92;(&#92;mathbf{X}^{+}&#92;)</span>：矩阵  的Moore–Penrose 伪逆
- <span class="math">&#92;(&#92;langle &#92;mathbf{x}, &#92;mathbf{y} &#92;rangle&#92;)</span>：向量  与  的内积（点积），也写作 
- <span class="math">&#92;(&#92;odot&#92;)</span>：Hadamard（按元素）积
- <span class="math">&#92;([&#92;cdot, &#92;cdot]&#92;)</span>：向量或矩阵的连结
- <span class="math">&#92;(&#92;|&#92;cdot&#92;|_p&#92;)</span>： 向量范数
- <span class="math">&#92;(&#92;|&#92;cdot&#92;|&#92;)</span>：欧几里得（）范数
- <span class="math">&#92;(&#92;|&#92;mathbf{X}&#92;|_2&#92;)</span>：矩阵  的谱范数（算子范数），等于其最大奇异值
- <span class="math">&#92;(&#92;|&#92;mathbf{X}&#92;|_F&#92;)</span>：矩阵  的 Frobenius 范数，等于其所有元素的  范数
- <span class="math">&#92;(&#92;|&#92;mathbf{X}&#92;|_*&#92;)</span>：矩阵  的核范数（迹范数），等于其所有奇异值之和
- <span class="math">&#92;(&#92;operatorname{diag}(&#92;mathbf{x})&#92;)</span>：主对角线元素为向量  各分量的对角矩阵
- <span class="math">&#92;(&#92;operatorname{rank}&#92;mathbf{X}&#92;)</span>、<span class="math">&#92;(&#92;operatorname{tr}&#92;mathbf{X}&#92;)</span>、<span class="math">&#92;(&#92;det&#92;mathbf{X}&#92;)</span>：矩阵  的秩、迹和行列式
- <span class="math">&#92;(&#92;lambda_i&#92;)</span>、<span class="math">&#92;(&#92;lambda_{&#92;max}(&#92;mathbf{X})&#92;)</span>：方阵的某特征值，以及对称矩阵  的最大特征值
- <span class="math">&#92;(&#92;sigma_i(&#92;mathbf{X})&#92;)</span>：矩阵  的  大奇异值（不要与 sigmoid 函数  混淆）
- <span class="math">&#92;(&#92;kappa(&#92;mathbf{X})&#92;)</span>：矩阵  的条件数，等于其最大非零奇异值与最小非零奇异值之比
- <span class="math">&#92;(&#92;rho(&#92;mathbf{X})&#92;)</span>：方阵  的谱半径，等于其所有特征值中最大的绝对值（模）（不要与下方的相关系数  混淆）
- <span class="math">&#92;(&#92;mathbf{X}&#92;succeq 0&#92;)</span>、<span class="math">&#92;(&#92;mathbf{X}&#92;succ 0&#92;)</span>：对称矩阵  为半正定矩阵（）或正定矩阵（）

## 微积分

- <span class="math">&#92;(&#92;frac{dy}{dx}&#92;)</span>、<span class="math">&#92;(f'(x)&#92;)</span>： 关于  的导数，以及  在  处的导数
- <span class="math">&#92;(&#92;frac{&#92;partial y}{&#92;partial x}&#92;)</span>： 关于  的偏导数
- <span class="math">&#92;(&#92;nabla_{&#92;mathbf{x}} y&#92;)</span>：标量  关于向量  的梯度
- <span class="math">&#92;(&#92;mathbf{J}&#92;)</span>、<span class="math">&#92;(&#92;frac{&#92;partial &#92;mathbf{f}}{&#92;partial &#92;mathbf{x}}&#92;)</span>：向量值函数  关于  的雅可比矩阵
- <span class="math">&#92;(&#92;nabla^2 f&#92;)</span>： 的海森矩阵，包含其所有二阶偏导数
- <span class="math">&#92;(&#92;nabla &#92;cdot &#92;mathbf{f}&#92;)</span>、<span class="math">&#92;(&#92;Delta f&#92;)</span>：向量场  的散度，以及标量函数  的拉普拉斯算子
- <span class="math">&#92;(&#92;int_a^b f(x) &#92;,dx&#92;)</span>： 关于  从  到  的定积分
- <span class="math">&#92;(&#92;int f(x) &#92;,dx&#92;)</span>： 关于  的不定积分（原函数）

## 概率论与信息论

- <span class="math">&#92;(X&#92;)</span>：某随机变量
- <span class="math">&#92;(P&#92;)</span>：某概率分布
- <span class="math">&#92;(X &#92;sim P&#92;)</span>：随机变量  服从分布 
- <span class="math">&#92;(P(X=x)&#92;)</span>：随机变量  取值  这一事件所对应的概率
- <span class="math">&#92;(P(X &#92;mid Y)&#92;)</span>：给定  时  的条件概率分布
- <span class="math">&#92;(p(&#92;cdot)&#92;)</span>：与分布  关联的概率密度函数（PDF）或概率质量函数（PMF）
- <span class="math">&#92;(&#92;mathbb{E}[X]&#92;)</span>：随机变量  的期望
- <span class="math">&#92;(&#92;mathbb{E}_{x &#92;sim P}[f(x)]&#92;)</span>： 从分布  中采样时  的期望
- <span class="math">&#92;(X &#92;perp Y&#92;)</span>：随机变量  与  统计独立
- <span class="math">&#92;(X &#92;perp Y &#92;mid Z&#92;)</span>：给定  时随机变量  与  条件独立
- <span class="math">&#92;(&#92;sigma&#92;)</span>、<span class="math">&#92;(&#92;sigma_X&#92;)</span>：一般意义下的某标准差，以及具体随机变量  的标准差
- <span class="math">&#92;(&#92;textrm{Var}(X)&#92;)</span>：随机变量  的方差，等于 
- <span class="math">&#92;(&#92;textrm{Cov}(X, Y)&#92;)</span>：随机变量  与  的协方差
- <span class="math">&#92;(&#92;boldsymbol{&#92;Sigma}&#92;)</span>：某协方差矩阵
- <span class="math">&#92;(&#92;rho(X, Y)&#92;)</span>： 与  之间的Pearson 相关系数，等于 
- <span class="math">&#92;(&#92;mathcal{N}(&#92;mu, &#92;sigma^2)&#92;)</span>：均值为 、方差为  的一元高斯（正态）分布； 表示其多元形式
- <span class="math">&#92;(H(X)&#92;)</span>、<span class="math">&#92;(h(X)&#92;)</span>：离散随机变量  的香农熵，以及连续随机变量  的微分熵
- <span class="math">&#92;(I(X; Y)&#92;)</span>：随机变量  与  之间的互信息
- <span class="math">&#92;(D_{&#92;textrm{KL}}(P&#92;|Q)&#92;)</span>：从分布  到分布  的Kullback–Leibler（KL）散度（相对熵）

## 数据、模型与训练

- <span class="math">&#92;(n&#92;)</span>：数据集中的样本数量
- <span class="math">&#92;(d&#92;)</span>：输入特征的数量（单个样本的维度）
- <span class="math">&#92;(&#92;mathbf{x}^{(i)}&#92;)</span>、<span class="math">&#92;(y^{(i)}&#92;)</span>： 个样本的特征向量和目标标签
- <span class="math">&#92;(&#92;mathcal{D}&#92;)</span>：某数据集，例如 
- <span class="math">&#92;(&#92;mathbf{X} &#92;in &#92;mathbb{R}^{n &#92;times d}&#92;)</span>：某设计矩阵或小批量矩阵，每行对应一个样本
- <span class="math">&#92;(&#92;mathcal{B}&#92;)</span>：包含  个样本的小批量
- <span class="math">&#92;(&#92;hat{y}&#92;)</span>：模型对目标  的预测值
- <span class="math">&#92;(&#92;mathbf{w}&#92;)</span>、<span class="math">&#92;(b&#92;)</span>：线性模型的权重向量和标量偏置
- <span class="math">&#92;(&#92;mathbf{W}^{(&#92;ell)}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{b}^{(&#92;ell)}&#92;)</span>：第  层的权重矩阵和偏置向量，例如 
- <span class="math">&#92;(&#92;theta&#92;)</span>、<span class="math">&#92;(&#92;boldsymbol{&#92;theta}&#92;)</span>：模型的参数（汇总为单个向量时写作粗体 ）
- <span class="math">&#92;(l&#92;)</span>、<span class="math">&#92;(&#92;ell&#92;)</span>：单个样本的损失函数
- <span class="math">&#92;(L&#92;)</span>：在整个数据集或一个小批量上取平均的经验损失
- <span class="math">&#92;(&#92;eta&#92;)</span>：基于梯度的优化器的学习率（步长）
- <span class="math">&#92;(&#92;lambda&#92;)</span>： 权重衰减惩罚项  的正则化强度
- <span class="math">&#92;(t&#92;)</span>、<span class="math">&#92;(T&#92;)</span>：离散或连续时间步 ，以及序列的总长度 
- <span class="math">&#92;(&#92;mathbf{x}_t&#92;)</span>、<span class="math">&#92;(&#92;mathbf{h}_t&#92;)</span>：时间步  处的输入和隐状态

## 注意力机制与 Transformer

- <span class="math">&#92;(&#92;mathbf{q}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{k}_i&#92;)</span>、<span class="math">&#92;(&#92;mathbf{v}_i&#92;)</span>：查询向量，以及第  项对应的键向量和值向量（[10.1 查询、键和值](https://zh.d2l.ai/chapter_attention/queries-keys-values.html)）
- <span class="math">&#92;(a(&#92;mathbf{q}, &#92;mathbf{k})&#92;)</span>：某注意力评分函数，例如缩放点积注意力中的 
- <span class="math">&#92;(&#92;alpha(&#92;mathbf{q}, &#92;mathbf{k}_i)&#92;)</span>：分配给第  个键的注意力权重，通过对所有键的评分应用 softmax 函数得到
- <span class="math">&#92;(&#92;mathbf{Q}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{K}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{V}&#92;)</span>：分别由  个查询、 个键和  个值按行堆叠而成的矩阵，缩放点积注意力将其映射为 （[10.2 注意力评分与掩码](https://zh.d2l.ai/chapter_attention/attention-scoring.html)）
- <span class="math">&#92;(d&#92;)</span>、<span class="math">&#92;(d_v&#92;)</span>：查询与键的维度（宽度），以及值的维度 
- <span class="math">&#92;(H&#92;)</span>、<span class="math">&#92;(d_h&#92;)</span>：注意力头的数量和每个头的维度，（[10.3 自注意力与多头注意力](https://zh.d2l.ai/chapter_attention/multihead-attention.html)）

## 状态空间模型

这些符号在 [12 状态空间模型](https://zh.d2l.ai/chapter_recurrent-modern/) 中引入。

- <span class="math">&#92;(&#92;mathbf{A}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{B}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{C}&#92;)</span>、<span class="math">&#92;(D&#92;)</span>：状态空间模型的状态转移矩阵、输入投影、输出读出和直通（跳跃）项（[连续时间动力学](https://zh.d2l.ai/chapter_recurrent-modern/ssm.html#sec-state-space)）
- <span class="math">&#92;(N&#92;)</span>：每个通道的潜在状态维度
- <span class="math">&#92;(&#92;lambda_n&#92;)</span>：对角状态矩阵的  个对角元素（衰减率），其对应的状态分量每步按  衰减
- <span class="math">&#92;(&#92;Delta&#92;)</span>、<span class="math">&#92;(&#92;Delta_t&#92;)</span>：离散化步长（[离散化](https://zh.d2l.ai/chapter_recurrent-modern/ssm.html#sec-zoh)），以及 Mamba 中依赖输入的（选择性）对应量（[12.5 选择性状态空间模型](https://zh.d2l.ai/chapter_recurrent-modern/mamba.html)）
- <span class="math">&#92;(&#92;mathbf{S}_t &#92;in &#92;mathbb{R}^{d_v &#92;times d_k}&#92;)</span>：矩阵值循环状态，通过外积  更新，并用查询  读取（[12.6 矩阵状态循环](https://zh.d2l.ai/chapter_recurrent-modern/matrix-state.html)）；此处将键维度写作 ，与值维度  并列
- <span class="math">&#92;(&#92;beta_t&#92;)</span>：delta 更新规则的写入强度（学习率）（[12.7 Delta 法则](https://zh.d2l.ai/chapter_recurrent-modern/deltanet.html)）

## 强化学习

这些符号贯穿 [14 强化学习](https://zh.d2l.ai/chapter_reinforcement-learning/) 与 [15 深度强化学习](https://zh.d2l.ai/chapter_deep-reinforcement-learning/)；[表 14.1.1](https://zh.d2l.ai/chapter_reinforcement-learning/mdp.html#tbl-rl-notation) 提供了完整清单以及各符号的定义小节。

- <span class="math">&#92;(&#92;mathcal{S}&#92;)</span>、<span class="math">&#92;(&#92;mathcal{A}&#92;)</span>：状态空间与动作空间
- <span class="math">&#92;(s_t&#92;)</span>、<span class="math">&#92;(a_t&#92;)</span>、<span class="math">&#92;(r_t&#92;)</span>：时间步  处的状态、动作与标量奖励
- <span class="math">&#92;(P(s' &#92;mid s, a)&#92;)</span>：马尔可夫转移核，给出在状态  下执行动作  后转移到状态  的概率
- <span class="math">&#92;(r(s, a)&#92;)</span>：在状态  下执行动作  所获得的期望即时奖励
- <span class="math">&#92;(&#92;gamma&#92;)</span>：折扣因子，
- <span class="math">&#92;(&#92;tau&#92;)</span>、<span class="math">&#92;(R(&#92;tau)&#92;)</span>：一条轨迹  及其折扣回报 
- <span class="math">&#92;(&#92;pi(a &#92;mid s)&#92;)</span>：随机策略，给出在状态  下选择动作  的概率；对于确定性策略， 表示所选动作
- <span class="math">&#92;(&#92;pi_&#92;theta&#92;)</span>、<span class="math">&#92;(J(&#92;theta)&#92;)</span>：以  为参数的参数化策略，及其期望折扣回报
- <span class="math">&#92;(V^&#92;pi(s)&#92;)</span>、<span class="math">&#92;(Q^&#92;pi(s, a)&#92;)</span>：策略  下的状态价值函数与动作价值函数（分别表示从状态  出发的期望回报，以及在状态  执行动作  后的期望回报）
- <span class="math">&#92;(V^*&#92;)</span>、<span class="math">&#92;(Q^*&#92;)</span>：最优状态价值函数与最优动作价值函数
- <span class="math">&#92;(A^&#92;pi(s, a)&#92;)</span>：优势函数，
- <span class="math">&#92;(&#92;delta_t&#92;)</span>：第  步的时序差分（TD）误差
- <span class="math">&#92;(&#92;epsilon&#92;)</span>：-贪心动作选择中的探索概率

## 生成对抗网络

这些符号属于 [16 生成对抗网络](https://zh.d2l.ai/chapter_generative-adversarial-networks/)；[表 16.1](https://zh.d2l.ai/chapter_generative-adversarial-networks/#tbl-gan-notation) 列出了全部符号及其定义小节和文献中的常见替代写法。

- <span class="math">&#92;(p&#92;)</span>、<span class="math">&#92;(q&#92;)</span>、<span class="math">&#92;(m&#92;)</span>：真实数据密度、生成器的模型密度，以及两者的等权混合分布 
- <span class="math">&#92;(x &#92;sim p&#92;)</span>、<span class="math">&#92;(x' &#92;sim q&#92;)</span>：从数据分布中采样的真实样本，以及从生成器中采样的合成样本
- <span class="math">&#92;(y&#92;)</span>：样本的二元来源标签（真实数据为 ，生成样本为 ）
- <span class="math">&#92;(z&#92;)</span>、<span class="math">&#92;(G&#92;)</span>：潜在噪声变量与生成器网络，生成样本 
- <span class="math">&#92;(D&#92;)</span>：评判器（或判别器）输出的真实度 logit，使得  表示样本  为真实的估计概率
- <span class="math">&#92;(V&#92;)</span>：极小极大对数损失博弈的价值函数
- <span class="math">&#92;(&#92;rho = p/q&#92;)</span>、<span class="math">&#92;(&#92;lambda = &#92;log &#92;rho&#92;)</span>：似然比（密度比）与对数密度比
- <span class="math">&#92;(&#92;eta = p/(p + q)&#92;)</span>：样本为真实的贝叶斯最优类别后验概率（注意，在 [16 生成对抗网络](https://zh.d2l.ai/chapter_generative-adversarial-networks/) 中，优化器步长写作  而非 ）
- <span class="math">&#92;(f&#92;)</span>、<span class="math">&#92;(D_f&#92;)</span>：某散度函数及其 -散度
- <span class="math">&#92;(&#92;Phi&#92;)</span>、<span class="math">&#92;(d_{&#92;mathrm{Rp}}&#92;)</span>：配对（相对论）目标函数及其在最优评判器处的取值
- <span class="math">&#92;(&#92;gamma&#92;)</span>、<span class="math">&#92;(R_1&#92;)</span>、<span class="math">&#92;(R_2&#92;)</span>：梯度惩罚权重，以及分别在真实数据（）和生成样本（）上计算的零中心梯度惩罚
- <span class="math">&#92;(c&#92;)</span>：某条件变量，例如类别标签或文本提示

## 扩散模型

这些符号属于 [17 扩散模型](https://zh.d2l.ai/chapter_diffusion-models/)，并与 [26 动力学：微分方程与生成流](https://zh.d2l.ai/chapter_mdl-dynamics/)（[表 26.1](https://zh.d2l.ai/chapter_mdl-dynamics/#tbl-mdl-dyn-notation)）的约定一致。全书采用单一统一的时间方向：干净数据位于 ，纯噪声位于 ，生成采样器从  反向积分至 。（注意，部分流匹配论文采用相反约定，见 [17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)。）该章在 [表 17.2.1](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html#tbl-diffusion-notation) 中汇总了其全部符号以及相关论文中常见的替代记号。

- <span class="math">&#92;(&#92;mathbf{x}_0&#92;)</span>、<span class="math">&#92;(&#92;boldsymbol{&#92;epsilon}&#92;)</span>：干净数据点与独立的标准高斯噪声向量，
- <span class="math">&#92;(&#92;mathbf{x}_t = &#92;alpha_t &#92;mathbf{x}_0 + &#92;sigma_t &#92;boldsymbol{&#92;epsilon}&#92;)</span>：沿高斯概率路径在时间  处的含噪状态
- <span class="math">&#92;(&#92;alpha_t&#92;)</span>、<span class="math">&#92;(&#92;sigma_t&#92;)</span>：沿该路径的信号调度系数与噪声调度系数（不同于学习率或数据的标准差）
- <span class="math">&#92;(&#92;bar&#92;alpha_t = &#92;alpha_t^2&#92;)</span>、<span class="math">&#92;(&#92;beta(t)&#92;)</span>：方差保持路径的平方信号系数及其速率（[17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)）
- <span class="math">&#92;(k&#92;)</span>、<span class="math">&#92;(T&#92;)</span>、<span class="math">&#92;(&#92;beta_k&#92;)</span>：DDPM 马尔可夫链的某一步、总步数以及第  步加入的方差（[17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)）
- <span class="math">&#92;(&#92;lambda_t = &#92;log(&#92;alpha_t^2 / &#92;sigma_t^2)&#92;)</span>：对数信噪比（log-SNR），从干净数据（）处的  单调递减至纯噪声（）处的 
- <span class="math">&#92;(p_t&#92;)</span>、<span class="math">&#92;(&#92;nabla &#92;log p_t&#92;)</span>：时间  处  的边缘密度及其分数函数
- <span class="math">&#92;(&#92;hat{&#92;mathbf{x}}_0&#92;)</span>、<span class="math">&#92;(&#92;hat{&#92;boldsymbol{&#92;epsilon}}&#92;)</span>：去噪网络预测的后验期望  与 
- <span class="math">&#92;(&#92;mathbf{u}_t&#92;)</span>、<span class="math">&#92;(&#92;mathbf{u}_{&#92;boldsymbol{&#92;theta}}&#92;)</span>、<span class="math">&#92;(&#92;hat{&#92;mathbf{u}}&#92;)</span>：沿路径输运样本的概率流速度场、以  为参数并训练用于近似该速度场的神经网络，以及该网络预测的速度
- <span class="math">&#92;(&#92;bar{&#92;mathbf{x}} = &#92;mathbf{x}_t / &#92;alpha_t&#92;)</span>、<span class="math">&#92;(&#92;bar&#92;sigma = &#92;sigma_t / &#92;alpha_t&#92;)</span>：坐标变换，在此坐标下每条高斯路径均可写作 ，采样器也在此坐标中推进步长（[17.3 积分采样](https://zh.d2l.ai/chapter_diffusion-models/integration.html)）；此处的横线表示除以 ，而非  中的平方含义
- <span class="math">&#92;(&#92;mathbf{v} = &#92;alpha_t &#92;boldsymbol{&#92;epsilon} - &#92;sigma_t &#92;mathbf{x}_0&#92;)</span>：-预测中的目标向量（[17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)）
- <span class="math">&#92;(&#92;tilde{&#92;mathbf{u}}&#92;)</span>：无分类器引导的速度场（[无分类器引导](https://zh.d2l.ai/chapter_diffusion-models/image-diffusion.html#sec-diffusion-images-guided)）
- <span class="math">&#92;(&#92;bar{&#92;mathbf{u}}(&#92;mathbf{x}_t, s, t)&#92;)</span>、<span class="math">&#92;(&#92;mathbf{u}_{&#92;textrm{ref}}&#92;)</span>：时间  与  之间的平均速度，以及用于少步蒸馏损失中的参考速度（教师模型的预测  或条件速度 ）（[17.8 少步生成](https://zh.d2l.ai/chapter_diffusion-models/few-step.html)）
- <span class="math">&#92;(c&#92;)</span>、<span class="math">&#92;(&#92;gamma&#92;)</span>：某条件信号与引导尺度（[无分类器引导](https://zh.d2l.ai/chapter_diffusion-models/image-diffusion.html#sec-diffusion-images-guided)）

</main><script>(function(){const main=document.querySelector('main');const sections=[...main.querySelectorAll('h2')];if(!sections.length)return;const nav=document.createElement('nav');nav.className='note-toc';nav.setAttribute('aria-label','文章目录');const label=document.createElement('strong');label.textContent='目录';nav.appendChild(label);const links=document.createElement('div');sections.forEach((heading,i)=>{heading.id=heading.id||'section-'+i;const a=document.createElement('a');a.href='#'+heading.id;a.textContent=heading.textContent;links.appendChild(a)});nav.appendChild(links);sections[0].before(nav)})();</script></body></html>