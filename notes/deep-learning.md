---
layout: null
---
<!doctype html><html lang="zh-CN"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>深度学习笔记 · Akun</title><style>*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:#f4f8f7;color:#294043;font:16px/1.95 system-ui,"Microsoft YaHei",sans-serif}header{background:#fff;border-bottom:1px solid #e2ecea;padding:18px 24px}header div{max-width:980px;margin:auto;display:flex;justify-content:space-between}a{color:#287e80;text-decoration:none}a:hover{text-decoration:underline}.brand{font-weight:700;color:#294043}.layout{max-width:1100px;margin:48px auto 80px;padding:0 20px;display:grid;grid-template-columns:195px minmax(0,1fr);gap:28px;align-items:start}.toc{position:sticky;top:24px;max-height:85vh;overflow:auto;color:#6b8282;font-size:14px}.toc strong{color:#315657;margin-bottom:12px}.toc>a:not(.sub){font-weight:700;margin-top:8px}.toc strong,.toc a{display:block}.toc a{padding:4px 0}.toc a.sub{padding-left:12px;font-size:13px;color:#738789}.paper{background:white;border:1px solid #e1ebe9;padding:clamp(28px,5vw,58px);box-shadow:0 12px 40px #193f3510;min-width:0}.eyebrow{color:#287e80;font-weight:700;font-size:13px;letter-spacing:.12em}h1{font-size:clamp(30px,5vw,43px);line-height:1.35}h2{font-size:26px;margin:2.4em 0 .8em;padding-bottom:.5em;border-bottom:1px solid #e3edeb;scroll-margin-top:20px}h3{font-size:19px;color:#315f60;margin:1.8em 0 .6em;scroll-margin-top:20px}p,li{color:#415b5e}li{margin:.55em 0}img{display:block;max-width:100%;height:auto;margin:25px auto}code{background:#edf4f3;padding:2px 5px}.math{color:#1d666a}mjx-container{max-width:100%;overflow-x:auto}footer{text-align:center;color:#778b8a;padding:0 20px 35px;font-size:13px}@media(max-width:720px){.layout{display:block;margin:22px auto 50px}.toc{position:static;max-height:220px;background:#eaf3f1;padding:16px;margin-bottom:18px}.paper{padding:26px 22px}}</style><script>window.MathJax={tex:{inlineMath:[['\\(','\\)']]},svg:{fontCache:'global'}};</script><script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script></head><body><header><div><a class="brand" href="/">Akun 的主页</a><a href="/#notes">返回学习笔记</a></div></header><div class="layout"><nav class="toc" aria-label="笔记目录"><strong>本文目录</strong><a href="#intro">机器学习前言</a><a class="sub" href="#definition">机器学习的定义</a><a class="sub" href="#components">关键组件</a><a class="sub" href="#types">问题的类型</a><a href="#notation">常用符号表示</a><a class="sub" href="#numbers">数值对象</a><a class="sub" href="#sets">集合论</a><a class="sub" href="#functions">函数与运算符</a><a class="sub" href="#algebra">线性代数</a><a class="sub" href="#calculus">微积分</a><a class="sub" href="#probability">概率论与信息论</a><a class="sub" href="#training">数据、模型与训练</a><a class="sub" href="#attention">注意力与 Transformer</a><a class="sub" href="#ssm">状态空间模型</a><a class="sub" href="#rl">强化学习</a><a class="sub" href="#gan">生成对抗网络</a><a class="sub" href="#diffusion">扩散模型</a></nav><main class="paper" markdown="1">

<div class="eyebrow">学习笔记 / 深度学习</div>

# 深度学习笔记

## 机器学习前言
{: #intro }

学习记录，参考[《动手学深度学习》](https://zh.d2l.ai/chapter_introduction/)。

### 1.机器学习的定义：
{: #definition }

*机器学习*研究的是如何让算法通过经验——通常是观测数据或与环境的交互——在某项任务上不断改进。基于规则的网店除非开发者重写代码，否则面对第一百万位客户时的表现与面对第一位客户时毫无二致；而机器学习系统则会从数据中持续优化自身行为。本书讲授*深度学习*的基础与实践——这一类多层学习方法正推动着语言、视觉、语音、科学探索与决策等领域的现代突破。

### 2.关键组件：
{: #components }

1. 可供学习的**数据**。（数据集是一组*样本*（也称为*数据点*或*实例*）的集合。每个样本都带有称为*特征*（或*输入*、*协变量*）的数值属性，在监督学习问题中还带有一个称为*标签*的指定目标。）
2. 规定如何将输入变换为输出的**模型**。（*模型*是将一种类型的输入变换为另一种类型预测结果的参数化计算映射。深度学习模型自底向上串联起许多参数化的线性与非线性变换层——*深度*学习之名正源于此——其规模小到仅用两个数字确定一条直线，大到前沿语言模型中的数千亿个*权重*。）
3. 量化模型表现优劣的**目标函数**。（*模型*是将一种类型的输入变换为另一种类型预测结果的参数化计算映射。）
4. 调整模型参数以改进目标函数的**优化算法**。（本书中几乎所有模型都由*梯度下降*的变体训练而成：每一步都计算对每个参数施加微小扰动会如何改变损失，然后沿下坡方向迈出一步。由于每一步都在数百万甚至数万亿训练样本上求平均会慢得令人难以接受，我们在每次更新时改用随机采样的一个小规模样本*小批量*来估计梯度，这种算法称为*随机梯度下降*（SGD））

### 3.机器学习问题的类型：
{: #types }

3.1 监督学习：

![image-20261216160630684](/assets/notes/image-20261216160630684.png)

3.2回归：每当目标是连续数值，回答“*多少*？”或“*多大*？”时，任务就是*回归*。例如，根据 `[square footage, bedrooms, bathrooms, walk-minutes to downtown]`（房屋面积、卧室数、卫生间数、步行至市中心分钟数）估算房屋售价：曼哈顿可能是 `[600, 1, 1, 60]`，而匹兹堡可能是 `[3000, 4, 3, 10]`。预测住院时长、手术耗时或未来六小时降水量都遵循同一模板。由于未观测因素总会引入随机波动，预测值很少恰好命中目标；正如我们将看到的，最小化平方误差等价于将这些残差建模为高斯噪声。

3.3 分类：从本质上讲，现代*语言模型*就是一个建立在约 100，000个词元词表上的多类分类器，反复回答同一个问题：*给定截至目前的文本，下一个词元是什么？*（[图](https://zh.d2l.ai/chapter_introduction/#fig-next-token)）。从该分布中采样一个词元、将其追加到提示词末尾，然后不断重复，便能逐词元地生成连贯的文章、公式或代码。

![image-20261216160959094](/assets/notes/image-20261216160959094.png)

3.4 检测，分割与打标签：

3.5 搜索，排序与推荐：在搜索与检索任务中，目标是针对查询为候选项打分，并将最相关的条目排在最前——无论是网页排序，还是从文档集合中检索参考段落以让语言模型的回答有据可依。*推荐系统*在此基础上加入了*个性化*：综合利用显式反馈（星级评分）和隐式信号（点击、观看时长、跳过曲目），将数以百万计的电影、歌曲或商品精准匹配给个体口味。朴素的预测式推荐系统潜藏着微妙陷阱。反馈数据存在*删失*偏差，因为人们远更倾向于给自己深爱或厌恶的电影打分，而忽略平庸之作。更棘手的是，上线后的推荐会改变用户接下来看到的内容，从而形成*反馈循环*：热门条目仅仅因为获得曝光就积累了更多点击，反过来又促使重新训练的模型更卖力地推送它们。

3.6 序列学习：

![image-20261216161454168](/assets/notes/image-20261216161454168.png)

3.7  无监督学习与自监督学习：

- **聚类与子空间估计**：在没有预定义类别的情况下，将照片或客户行为归入内聚的簇；或寻找低维坐标（*主成分分析*与非线性流形），以捕捉高维观测数据的本质自由度。
- **表示学习**：将离散符号或多模态对象嵌入欧几里得空间，使语义关系化作几何关系，经典例子便是向量类比：`"Rome"`  `"Italy"`  `"France"`  `"Paris"`。
- **生成建模**：*判别*模型将高维数据映射到标签（输入照片，输出 `"cat"`），而*生成*模型则充分学习数据分布，从而合成逼真的新样本（[图](https://zh.d2l.ai/chapter_introduction/#fig-discriminative-generative)）。继*变分自编码器* ([Kingma 和 Welling 2014年](https://zh.d2l.ai/references.html#ref-Kingma.Welling.2014); [Rezende 等 2014年](https://zh.d2l.ai/references.html#ref-rezende2014stochastic))、*生成对抗网络* ([Goodfellow 等 2014年](https://zh.d2l.ai/references.html#ref-Goodfellow.Pouget-Abadie.Mirza.ea.2014)) 和*归一化流* ([Dinh 等 2014年](https://zh.d2l.ai/references.html#ref-dinh2014nice), [2017年](https://zh.d2l.ai/references.html#ref-dinh2017density)) 的早期突破之后，如今*扩散*模型与流匹配模型 ([Sohl-Dickstein 等 2015年](https://zh.d2l.ai/references.html#ref-sohl2015deep); [Song 和 Ermon 2019年](https://zh.d2l.ai/references.html#ref-song2019generative); [Ho 等 2020年](https://zh.d2l.ai/references.html#ref-ho2020denoising); [Song 等 2021年](https://zh.d2l.ai/references.html#ref-song2021score)) 通过学习将随机噪声逐步转化为结构化数据，已能生成高分辨率图像、音频、视频乃至分子结构。

自监督学习：

![image-20261216161932981](/assets/notes/image-20261216161932981.png)

3.8 与环境交互：

![image-20261216162016635](/assets/notes/image-20261216162016635.png)



3.9 强化学习与智能体：

![image-20261216162101695](/assets/notes/image-20261216162101695.png)

## 常用符号表示
{: #notation }

每条前面的主要符号已依据[《动手学深度学习》的符号表](https://zh.d2l.ai/chapter_notation/)补充；原笔记正文中个别缺失的公式仍待补全。


在一部横跨线性代数、微积分、概率论、优化与现代神经网络架构的著作中，清晰一致的符号体系能让数学思想与代码之间的对应一目了然。全书遵循统一的排版层级：小写斜体字母（）表示标量，粗体小写字母（）表示向量，粗体大写字母（）表示矩阵，无衬线大写字母（）表示高阶张量，花体字母（）表示集合，大写斜体字母（）表示随机变量。

在下面的参考列表中，以“某……”表述的条目表示通用的排版约定（例如，“：某标量”意味着小写斜体字母通常表示标量），而直接写明具体名称的条目则表示具有特定固定含义的符号，例如“：实数集”。

由于字母表有限，少数常用字母在不同子领域中承担了不止一种含义。在每一种情况下，符号的语法形式与上下文都能明确消歧：例如，sigmoid 函数  带有括号参数，标准差  带有随机变量下标，奇异值  带有索引并作用于矩阵，而扩散模型的噪声调度  则以时间  为下标。下文对可能产生歧义的符号均作了明确说明。引入较多领域专用符号的章节也会在开篇附有专门的符号表，包括优化（[表 23.1](https://zh.d2l.ai/chapter_mdl-optimization/#tbl-mdl-opt-notation)）、信息论（[表 25.1.1](https://zh.d2l.ai/chapter_mdl-information-theory/mdl-information-theory.html#tbl-mdl-it-notation)）、动力学（[表 26.1](https://zh.d2l.ai/chapter_mdl-dynamics/#tbl-mdl-dyn-notation)）、强化学习（[表 14.1.1](https://zh.d2l.ai/chapter_reinforcement-learning/mdp.html#tbl-rl-notation)）、生成对抗网络（[表 16.1](https://zh.d2l.ai/chapter_generative-adversarial-networks/#tbl-gan-notation)）以及扩散模型（[表 17.2.1](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html#tbl-diffusion-notation)）。本章最后几节汇总了若干进阶主题的核心符号。

### 数值对象
{: #numbers }

- <span class="math">&#92;(x&#92;)</span>：某标量
- <span class="math">&#92;(&#92;mathbf{x}&#92;)</span>：某向量（默认为列向量）
- <span class="math">&#92;((x_1, &#92;ldots, x_n)&#92;)</span>：行内书写的、元素为  的列向量；正文中矩阵的某一行也采用相同写法，如“行  和 ”
- <span class="math">&#92;(&#92;mathbf{X}&#92;)</span>：某矩阵
- <span class="math">&#92;(&#92;mathsf{X}&#92;)</span>：多于两个轴的某张量
- <span class="math">&#92;(&#92;mathbf{I}&#92;)</span>：维度由上下文确定的单位矩阵（主对角线元素为 、其余位置均为  的方阵）
- <span class="math">&#92;(&#92;mathbf{0}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{1}&#92;)</span>：维度由上下文确定的全零向量与全一向量
- <span class="math">&#92;(x_i&#92;)</span>：向量  的  个元素
- <span class="math">&#92;(x_{ij}&#92;)</span>、<span class="math">&#92;([&#92;mathbf{X}]_{i,j}&#92;)</span>：矩阵  第  行第  列的元素

### 集合论
{: #sets }

- <span class="math">&#92;(&#92;mathcal{X}&#92;)</span>：某集合
- <span class="math">&#92;(&#92;mathbb{R}&#92;)</span>：实数集
- <span class="math">&#92;(&#92;mathbb{R}^n&#92;)</span>： 维实向量集合
- <span class="math">&#92;(&#92;mathbb{R}^{a&#92;times b}&#92;)</span>： 行  列实矩阵集合
- <span class="math">&#92;(|&#92;mathcal{X}|&#92;)</span>：集合  的基数（元素个数）
- <span class="math">&#92;(&#92;mathcal{A}&#92;cup&#92;mathcal{B}&#92;)</span>：集合  与  的并集
- <span class="math">&#92;(&#92;mathcal{A}&#92;cap&#92;mathcal{B}&#92;)</span>：集合  与  的交集
- <span class="math">&#92;(&#92;mathcal{A}&#92;setminus&#92;mathcal{B}&#92;)</span>：集合差（属于  但不属于  的元素）

### 函数与运算符
{: #functions }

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

### 线性代数
{: #algebra }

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

### 微积分
{: #calculus }

- <span class="math">&#92;(&#92;frac{dy}{dx}&#92;)</span>、<span class="math">&#92;(f'(x)&#92;)</span>： 关于  的导数，以及  在  处的导数
- <span class="math">&#92;(&#92;frac{&#92;partial y}{&#92;partial x}&#92;)</span>： 关于  的偏导数
- <span class="math">&#92;(&#92;nabla_{&#92;mathbf{x}} y&#92;)</span>：标量  关于向量  的梯度
- <span class="math">&#92;(&#92;mathbf{J}&#92;)</span>、<span class="math">&#92;(&#92;frac{&#92;partial &#92;mathbf{f}}{&#92;partial &#92;mathbf{x}}&#92;)</span>：向量值函数  关于  的雅可比矩阵
- <span class="math">&#92;(&#92;nabla^2 f&#92;)</span>： 的海森矩阵，包含其所有二阶偏导数
- <span class="math">&#92;(&#92;nabla &#92;cdot &#92;mathbf{f}&#92;)</span>、<span class="math">&#92;(&#92;Delta f&#92;)</span>：向量场  的散度，以及标量函数  的拉普拉斯算子
- <span class="math">&#92;(&#92;int_a^b f(x) &#92;,dx&#92;)</span>： 关于  从  到  的定积分
- <span class="math">&#92;(&#92;int f(x) &#92;,dx&#92;)</span>： 关于  的不定积分（原函数）

### 概率论与信息论
{: #probability }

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

### 数据、模型与训练
{: #training }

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

### 注意力机制与 Transformer
{: #attention }

- <span class="math">&#92;(&#92;mathbf{q}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{k}_i&#92;)</span>、<span class="math">&#92;(&#92;mathbf{v}_i&#92;)</span>：查询向量，以及第  项对应的键向量和值向量（[10.1 查询、键和值](https://zh.d2l.ai/chapter_attention/queries-keys-values.html)）
- <span class="math">&#92;(a(&#92;mathbf{q}, &#92;mathbf{k})&#92;)</span>：某注意力评分函数，例如缩放点积注意力中的 
- <span class="math">&#92;(&#92;alpha(&#92;mathbf{q}, &#92;mathbf{k}_i)&#92;)</span>：分配给第  个键的注意力权重，通过对所有键的评分应用 softmax 函数得到
- <span class="math">&#92;(&#92;mathbf{Q}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{K}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{V}&#92;)</span>：分别由  个查询、 个键和  个值按行堆叠而成的矩阵，缩放点积注意力将其映射为 （[10.2 注意力评分与掩码](https://zh.d2l.ai/chapter_attention/attention-scoring.html)）
- <span class="math">&#92;(d&#92;)</span>、<span class="math">&#92;(d_v&#92;)</span>：查询与键的维度（宽度），以及值的维度 
- <span class="math">&#92;(H&#92;)</span>、<span class="math">&#92;(d_h&#92;)</span>：注意力头的数量和每个头的维度，（[10.3 自注意力与多头注意力](https://zh.d2l.ai/chapter_attention/multihead-attention.html)）

### 状态空间模型
{: #ssm }

这些符号在 [12 状态空间模型](https://zh.d2l.ai/chapter_recurrent-modern/) 中引入。

- <span class="math">&#92;(&#92;mathbf{A}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{B}&#92;)</span>、<span class="math">&#92;(&#92;mathbf{C}&#92;)</span>、<span class="math">&#92;(D&#92;)</span>：状态空间模型的状态转移矩阵、输入投影、输出读出和直通（跳跃）项（[连续时间动力学](https://zh.d2l.ai/chapter_recurrent-modern/ssm.html#sec-state-space)）
- <span class="math">&#92;(N&#92;)</span>：每个通道的潜在状态维度
- <span class="math">&#92;(&#92;lambda_n&#92;)</span>：对角状态矩阵的  个对角元素（衰减率），其对应的状态分量每步按  衰减
- <span class="math">&#92;(&#92;Delta&#92;)</span>、<span class="math">&#92;(&#92;Delta_t&#92;)</span>：离散化步长（[离散化](https://zh.d2l.ai/chapter_recurrent-modern/ssm.html#sec-zoh)），以及 Mamba 中依赖输入的（选择性）对应量（[12.5 选择性状态空间模型](https://zh.d2l.ai/chapter_recurrent-modern/mamba.html)）
- <span class="math">&#92;(&#92;mathbf{S}_t &#92;in &#92;mathbb{R}^{d_v &#92;times d_k}&#92;)</span>：矩阵值循环状态，通过外积  更新，并用查询  读取（[12.6 矩阵状态循环](https://zh.d2l.ai/chapter_recurrent-modern/matrix-state.html)）；此处将键维度写作 ，与值维度  并列
- <span class="math">&#92;(&#92;beta_t&#92;)</span>：delta 更新规则的写入强度（学习率）（[12.7 Delta 法则](https://zh.d2l.ai/chapter_recurrent-modern/deltanet.html)）

### 强化学习
{: #rl }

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

### 生成对抗网络
{: #gan }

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

### 扩散模型
{: #diffusion }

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

</main></div><footer>© Akun 的主页 · 学习笔记</footer></body></html>