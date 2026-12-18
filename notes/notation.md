---
layout: null
---
<!doctype html><html lang="zh-CN"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>常用符号表示 · Akun</title><style>body{margin:0;background:#f6f9f8;color:#263b40;font:16px/1.9 system-ui,"Microsoft YaHei",sans-serif}main{max-width:820px;margin:40px auto;background:#fff;padding:clamp(24px,5vw,60px)}a{color:#277d80}img{max-width:100%;height:auto}h1,h2,h3,h4{color:#24484c;margin-top:2em}code{background:#edf4f3}</style><script>window.MathJax={tex:{inlineMath:[['\\(','\\)']]},svg:{fontCache:'global'}};</script><script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script></head><body><main markdown="1">

[← 返回主页](/#notes)

# 常用符号表示

每条前面的主要符号已依据[《动手学深度学习》的符号表](https://zh.d2l.ai/chapter_notation/)补充；原笔记正文中个别缺失的公式仍待补全。

# 符号

在一部横跨线性代数、微积分、概率论、优化与现代神经网络架构的著作中，清晰一致的符号体系能让数学思想与代码之间的对应一目了然。全书遵循统一的排版层级：小写斜体字母（）表示标量，粗体小写字母（）表示向量，粗体大写字母（）表示矩阵，无衬线大写字母（）表示高阶张量，花体字母（）表示集合，大写斜体字母（）表示随机变量。

在下面的参考列表中，以“某……”表述的条目表示通用的排版约定（例如，“：某标量”意味着小写斜体字母通常表示标量），而直接写明具体名称的条目则表示具有特定固定含义的符号，例如“：实数集”。

由于字母表有限，少数常用字母在不同子领域中承担了不止一种含义。在每一种情况下，符号的语法形式与上下文都能明确消歧：例如，sigmoid 函数  带有括号参数，标准差  带有随机变量下标，奇异值  带有索引并作用于矩阵，而扩散模型的噪声调度  则以时间  为下标。下文对可能产生歧义的符号均作了明确说明。引入较多领域专用符号的章节也会在开篇附有专门的符号表，包括优化（[表 23.1](https://zh.d2l.ai/chapter_mdl-optimization/#tbl-mdl-opt-notation)）、信息论（[表 25.1.1](https://zh.d2l.ai/chapter_mdl-information-theory/mdl-information-theory.html#tbl-mdl-it-notation)）、动力学（[表 26.1](https://zh.d2l.ai/chapter_mdl-dynamics/#tbl-mdl-dyn-notation)）、强化学习（[表 14.1.1](https://zh.d2l.ai/chapter_reinforcement-learning/mdp.html#tbl-rl-notation)）、生成对抗网络（[表 16.1](https://zh.d2l.ai/chapter_generative-adversarial-networks/#tbl-gan-notation)）以及扩散模型（[表 17.2.1](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html#tbl-diffusion-notation)）。本章最后几节汇总了若干进阶主题的核心符号。

## 数值对象

- <span class="math">\(x\)</span>：某标量
- <span class="math">\(\mathbf{x}\)</span>：某向量（默认为列向量）
- <span class="math">\((x_1, \ldots, x_n)\)</span>：行内书写的、元素为  的列向量；正文中矩阵的某一行也采用相同写法，如“行  和 ”
- <span class="math">\(\mathbf{X}\)</span>：某矩阵
- <span class="math">\(\mathsf{X}\)</span>：多于两个轴的某张量
- <span class="math">\(\mathbf{I}\)</span>：维度由上下文确定的单位矩阵（主对角线元素为 、其余位置均为  的方阵）
- <span class="math">\(\mathbf{0}\)</span>、<span class="math">\(\mathbf{1}\)</span>：维度由上下文确定的全零向量与全一向量
- <span class="math">\(x_i\)</span>：向量  的  个元素
- <span class="math">\(x_{ij}\)</span>、<span class="math">\([\mathbf{X}]_{i,j}\)</span>：矩阵  第  行第  列的元素

## 集合论

- <span class="math">\(\mathcal{X}\)</span>：某集合
- <span class="math">\(\mathbb{R}\)</span>：实数集
- <span class="math">\(\mathbb{R}^n\)</span>： 维实向量集合
- <span class="math">\(\mathbb{R}^{a\times b}\)</span>： 行  列实矩阵集合
- <span class="math">\(|\mathcal{X}|\)</span>：集合  的基数（元素个数）
- <span class="math">\(\mathcal{A}\cup\mathcal{B}\)</span>：集合  与  的并集
- <span class="math">\(\mathcal{A}\cap\mathcal{B}\)</span>：集合  与  的交集
- <span class="math">\(\mathcal{A}\setminus\mathcal{B}\)</span>：集合差（属于  但不属于  的元素）

## 函数与运算符

- <span class="math">\(f(\cdot)\)</span>：某函数
- <span class="math">\(\log(\cdot)\)</span>：自然对数（以  为底）
- <span class="math">\(\log_2(\cdot)\)</span>：以  为底的对数
- <span class="math">\(\exp(\cdot)\)</span>：指数函数
- <span class="math">\(\sigma(\cdot)\)</span>：logistic sigmoid 函数，
- <span class="math">\(\mathrm{softmax}(\mathbf{o})\)</span>：softmax 向量，其各元素为 
- <span class="math">\(\mathbf{1}(\cdot)\)</span>：指示函数，当布尔参数为真时等于 ，否则为 （通过带有参数来与全一向量  区分）
- <span class="math">\(\operatorname{argmax}_x f(x)\)</span>、<span class="math">\(\operatorname{argmin}_x f(x)\)</span>：使  取得最大值或最小值的 
- <span class="math">\(\sum\)</span>：对一组元素求和
- <span class="math">\(\prod\)</span>：对一组元素求积
- <span class="math">\(O(\cdot)\)</span>：相差常数因子以内的渐近上界，如  次运算的开销
- <span class="math">\(\propto\)</span>：正比于（两边相差一个与所关注变量无关的常数因子）
- <span class="math">\(\stackrel{\textrm{def}}{=}\)</span>：按定义等于（用于定义左侧符号）

## 线性代数

- <span class="math">\((\cdot)^\top\)</span>：向量或矩阵的转置
- <span class="math">\(\mathbf{X}^{-1}\)</span>：方阵  的逆矩阵
- <span class="math">\(\mathbf{X}^{+}\)</span>：矩阵  的Moore–Penrose 伪逆
- <span class="math">\(\langle \mathbf{x}, \mathbf{y} \rangle\)</span>：向量  与  的内积（点积），也写作 
- <span class="math">\(\odot\)</span>：Hadamard（按元素）积
- <span class="math">\([\cdot, \cdot]\)</span>：向量或矩阵的连结
- <span class="math">\(\|\cdot\|_p\)</span>： 向量范数
- <span class="math">\(\|\cdot\|\)</span>：欧几里得（）范数
- <span class="math">\(\|\mathbf{X}\|_2\)</span>：矩阵  的谱范数（算子范数），等于其最大奇异值
- <span class="math">\(\|\mathbf{X}\|_F\)</span>：矩阵  的 Frobenius 范数，等于其所有元素的  范数
- <span class="math">\(\|\mathbf{X}\|_*\)</span>：矩阵  的核范数（迹范数），等于其所有奇异值之和
- <span class="math">\(\operatorname{diag}(\mathbf{x})\)</span>：主对角线元素为向量  各分量的对角矩阵
- <span class="math">\(\operatorname{rank}\mathbf{X}\)</span>、<span class="math">\(\operatorname{tr}\mathbf{X}\)</span>、<span class="math">\(\det\mathbf{X}\)</span>：矩阵  的秩、迹和行列式
- <span class="math">\(\lambda_i\)</span>、<span class="math">\(\lambda_{\max}(\mathbf{X})\)</span>：方阵的某特征值，以及对称矩阵  的最大特征值
- <span class="math">\(\sigma_i(\mathbf{X})\)</span>：矩阵  的  大奇异值（不要与 sigmoid 函数  混淆）
- <span class="math">\(\kappa(\mathbf{X})\)</span>：矩阵  的条件数，等于其最大非零奇异值与最小非零奇异值之比
- <span class="math">\(\rho(\mathbf{X})\)</span>：方阵  的谱半径，等于其所有特征值中最大的绝对值（模）（不要与下方的相关系数  混淆）
- <span class="math">\(\mathbf{X}\succeq 0\)</span>、<span class="math">\(\mathbf{X}\succ 0\)</span>：对称矩阵  为半正定矩阵（）或正定矩阵（）

## 微积分

- <span class="math">\(\frac{dy}{dx}\)</span>、<span class="math">\(f'(x)\)</span>： 关于  的导数，以及  在  处的导数
- <span class="math">\(\frac{\partial y}{\partial x}\)</span>： 关于  的偏导数
- <span class="math">\(\nabla_{\mathbf{x}} y\)</span>：标量  关于向量  的梯度
- <span class="math">\(\mathbf{J}\)</span>、<span class="math">\(\frac{\partial \mathbf{f}}{\partial \mathbf{x}}\)</span>：向量值函数  关于  的雅可比矩阵
- <span class="math">\(\nabla^2 f\)</span>： 的海森矩阵，包含其所有二阶偏导数
- <span class="math">\(\nabla \cdot \mathbf{f}\)</span>、<span class="math">\(\Delta f\)</span>：向量场  的散度，以及标量函数  的拉普拉斯算子
- <span class="math">\(\int_a^b f(x) \,dx\)</span>： 关于  从  到  的定积分
- <span class="math">\(\int f(x) \,dx\)</span>： 关于  的不定积分（原函数）

## 概率论与信息论

- <span class="math">\(X\)</span>：某随机变量
- <span class="math">\(P\)</span>：某概率分布
- <span class="math">\(X \sim P\)</span>：随机变量  服从分布 
- <span class="math">\(P(X=x)\)</span>：随机变量  取值  这一事件所对应的概率
- <span class="math">\(P(X \mid Y)\)</span>：给定  时  的条件概率分布
- <span class="math">\(p(\cdot)\)</span>：与分布  关联的概率密度函数（PDF）或概率质量函数（PMF）
- <span class="math">\(\mathbb{E}[X]\)</span>：随机变量  的期望
- <span class="math">\(\mathbb{E}_{x \sim P}[f(x)]\)</span>： 从分布  中采样时  的期望
- <span class="math">\(X \perp Y\)</span>：随机变量  与  统计独立
- <span class="math">\(X \perp Y \mid Z\)</span>：给定  时随机变量  与  条件独立
- <span class="math">\(\sigma\)</span>、<span class="math">\(\sigma_X\)</span>：一般意义下的某标准差，以及具体随机变量  的标准差
- <span class="math">\(\textrm{Var}(X)\)</span>：随机变量  的方差，等于 
- <span class="math">\(\textrm{Cov}(X, Y)\)</span>：随机变量  与  的协方差
- <span class="math">\(\boldsymbol{\Sigma}\)</span>：某协方差矩阵
- <span class="math">\(\rho(X, Y)\)</span>： 与  之间的Pearson 相关系数，等于 
- <span class="math">\(\mathcal{N}(\mu, \sigma^2)\)</span>：均值为 、方差为  的一元高斯（正态）分布； 表示其多元形式
- <span class="math">\(H(X)\)</span>、<span class="math">\(h(X)\)</span>：离散随机变量  的香农熵，以及连续随机变量  的微分熵
- <span class="math">\(I(X; Y)\)</span>：随机变量  与  之间的互信息
- <span class="math">\(D_{\textrm{KL}}(P\|Q)\)</span>：从分布  到分布  的Kullback–Leibler（KL）散度（相对熵）

## 数据、模型与训练

- <span class="math">\(n\)</span>：数据集中的样本数量
- <span class="math">\(d\)</span>：输入特征的数量（单个样本的维度）
- <span class="math">\(\mathbf{x}^{(i)}\)</span>、<span class="math">\(y^{(i)}\)</span>： 个样本的特征向量和目标标签
- <span class="math">\(\mathcal{D}\)</span>：某数据集，例如 
- <span class="math">\(\mathbf{X} \in \mathbb{R}^{n \times d}\)</span>：某设计矩阵或小批量矩阵，每行对应一个样本
- <span class="math">\(\mathcal{B}\)</span>：包含  个样本的小批量
- <span class="math">\(\hat{y}\)</span>：模型对目标  的预测值
- <span class="math">\(\mathbf{w}\)</span>、<span class="math">\(b\)</span>：线性模型的权重向量和标量偏置
- <span class="math">\(\mathbf{W}^{(\ell)}\)</span>、<span class="math">\(\mathbf{b}^{(\ell)}\)</span>：第  层的权重矩阵和偏置向量，例如 
- <span class="math">\(\theta\)</span>、<span class="math">\(\boldsymbol{\theta}\)</span>：模型的参数（汇总为单个向量时写作粗体 ）
- <span class="math">\(l\)</span>、<span class="math">\(\ell\)</span>：单个样本的损失函数
- <span class="math">\(L\)</span>：在整个数据集或一个小批量上取平均的经验损失
- <span class="math">\(\eta\)</span>：基于梯度的优化器的学习率（步长）
- <span class="math">\(\lambda\)</span>： 权重衰减惩罚项  的正则化强度
- <span class="math">\(t\)</span>、<span class="math">\(T\)</span>：离散或连续时间步 ，以及序列的总长度 
- <span class="math">\(\mathbf{x}_t\)</span>、<span class="math">\(\mathbf{h}_t\)</span>：时间步  处的输入和隐状态

## 注意力机制与 Transformer

- <span class="math">\(\mathbf{q}\)</span>、<span class="math">\(\mathbf{k}_i\)</span>、<span class="math">\(\mathbf{v}_i\)</span>：查询向量，以及第  项对应的键向量和值向量（[10.1 查询、键和值](https://zh.d2l.ai/chapter_attention/queries-keys-values.html)）
- <span class="math">\(a(\mathbf{q}, \mathbf{k})\)</span>：某注意力评分函数，例如缩放点积注意力中的 
- <span class="math">\(\alpha(\mathbf{q}, \mathbf{k}_i)\)</span>：分配给第  个键的注意力权重，通过对所有键的评分应用 softmax 函数得到
- <span class="math">\(\mathbf{Q}\)</span>、<span class="math">\(\mathbf{K}\)</span>、<span class="math">\(\mathbf{V}\)</span>：分别由  个查询、 个键和  个值按行堆叠而成的矩阵，缩放点积注意力将其映射为 （[10.2 注意力评分与掩码](https://zh.d2l.ai/chapter_attention/attention-scoring.html)）
- <span class="math">\(d\)</span>、<span class="math">\(d_v\)</span>：查询与键的维度（宽度），以及值的维度 
- <span class="math">\(H\)</span>、<span class="math">\(d_h\)</span>：注意力头的数量和每个头的维度，（[10.3 自注意力与多头注意力](https://zh.d2l.ai/chapter_attention/multihead-attention.html)）

## 状态空间模型

这些符号在 [12 状态空间模型](https://zh.d2l.ai/chapter_recurrent-modern/) 中引入。

- <span class="math">\(\mathbf{A}\)</span>、<span class="math">\(\mathbf{B}\)</span>、<span class="math">\(\mathbf{C}\)</span>、<span class="math">\(D\)</span>：状态空间模型的状态转移矩阵、输入投影、输出读出和直通（跳跃）项（[连续时间动力学](https://zh.d2l.ai/chapter_recurrent-modern/ssm.html#sec-state-space)）
- <span class="math">\(N\)</span>：每个通道的潜在状态维度
- <span class="math">\(\lambda_n\)</span>：对角状态矩阵的  个对角元素（衰减率），其对应的状态分量每步按  衰减
- <span class="math">\(\Delta\)</span>、<span class="math">\(\Delta_t\)</span>：离散化步长（[离散化](https://zh.d2l.ai/chapter_recurrent-modern/ssm.html#sec-zoh)），以及 Mamba 中依赖输入的（选择性）对应量（[12.5 选择性状态空间模型](https://zh.d2l.ai/chapter_recurrent-modern/mamba.html)）
- <span class="math">\(\mathbf{S}_t \in \mathbb{R}^{d_v \times d_k}\)</span>：矩阵值循环状态，通过外积  更新，并用查询  读取（[12.6 矩阵状态循环](https://zh.d2l.ai/chapter_recurrent-modern/matrix-state.html)）；此处将键维度写作 ，与值维度  并列
- <span class="math">\(\beta_t\)</span>：delta 更新规则的写入强度（学习率）（[12.7 Delta 法则](https://zh.d2l.ai/chapter_recurrent-modern/deltanet.html)）

## 强化学习

这些符号贯穿 [14 强化学习](https://zh.d2l.ai/chapter_reinforcement-learning/) 与 [15 深度强化学习](https://zh.d2l.ai/chapter_deep-reinforcement-learning/)；[表 14.1.1](https://zh.d2l.ai/chapter_reinforcement-learning/mdp.html#tbl-rl-notation) 提供了完整清单以及各符号的定义小节。

- <span class="math">\(\mathcal{S}\)</span>、<span class="math">\(\mathcal{A}\)</span>：状态空间与动作空间
- <span class="math">\(s_t\)</span>、<span class="math">\(a_t\)</span>、<span class="math">\(r_t\)</span>：时间步  处的状态、动作与标量奖励
- <span class="math">\(P(s' \mid s, a)\)</span>：马尔可夫转移核，给出在状态  下执行动作  后转移到状态  的概率
- <span class="math">\(r(s, a)\)</span>：在状态  下执行动作  所获得的期望即时奖励
- <span class="math">\(\gamma\)</span>：折扣因子，
- <span class="math">\(\tau\)</span>、<span class="math">\(R(\tau)\)</span>：一条轨迹  及其折扣回报 
- <span class="math">\(\pi(a \mid s)\)</span>：随机策略，给出在状态  下选择动作  的概率；对于确定性策略， 表示所选动作
- <span class="math">\(\pi_\theta\)</span>、<span class="math">\(J(\theta)\)</span>：以  为参数的参数化策略，及其期望折扣回报
- <span class="math">\(V^\pi(s)\)</span>、<span class="math">\(Q^\pi(s, a)\)</span>：策略  下的状态价值函数与动作价值函数（分别表示从状态  出发的期望回报，以及在状态  执行动作  后的期望回报）
- <span class="math">\(V^*\)</span>、<span class="math">\(Q^*\)</span>：最优状态价值函数与最优动作价值函数
- <span class="math">\(A^\pi(s, a)\)</span>：优势函数，
- <span class="math">\(\delta_t\)</span>：第  步的时序差分（TD）误差
- <span class="math">\(\epsilon\)</span>：-贪心动作选择中的探索概率

## 生成对抗网络

这些符号属于 [16 生成对抗网络](https://zh.d2l.ai/chapter_generative-adversarial-networks/)；[表 16.1](https://zh.d2l.ai/chapter_generative-adversarial-networks/#tbl-gan-notation) 列出了全部符号及其定义小节和文献中的常见替代写法。

- <span class="math">\(p\)</span>、<span class="math">\(q\)</span>、<span class="math">\(m\)</span>：真实数据密度、生成器的模型密度，以及两者的等权混合分布 
- <span class="math">\(x \sim p\)</span>、<span class="math">\(x' \sim q\)</span>：从数据分布中采样的真实样本，以及从生成器中采样的合成样本
- <span class="math">\(y\)</span>：样本的二元来源标签（真实数据为 ，生成样本为 ）
- <span class="math">\(z\)</span>、<span class="math">\(G\)</span>：潜在噪声变量与生成器网络，生成样本 
- <span class="math">\(D\)</span>：评判器（或判别器）输出的真实度 logit，使得  表示样本  为真实的估计概率
- <span class="math">\(V\)</span>：极小极大对数损失博弈的价值函数
- <span class="math">\(\rho = p/q\)</span>、<span class="math">\(\lambda = \log \rho\)</span>：似然比（密度比）与对数密度比
- <span class="math">\(\eta = p/(p + q)\)</span>：样本为真实的贝叶斯最优类别后验概率（注意，在 [16 生成对抗网络](https://zh.d2l.ai/chapter_generative-adversarial-networks/) 中，优化器步长写作  而非 ）
- <span class="math">\(f\)</span>、<span class="math">\(D_f\)</span>：某散度函数及其 -散度
- <span class="math">\(\Phi\)</span>、<span class="math">\(d_{\mathrm{Rp}}\)</span>：配对（相对论）目标函数及其在最优评判器处的取值
- <span class="math">\(\gamma\)</span>、<span class="math">\(R_1\)</span>、<span class="math">\(R_2\)</span>：梯度惩罚权重，以及分别在真实数据（）和生成样本（）上计算的零中心梯度惩罚
- <span class="math">\(c\)</span>：某条件变量，例如类别标签或文本提示

## 扩散模型

这些符号属于 [17 扩散模型](https://zh.d2l.ai/chapter_diffusion-models/)，并与 [26 动力学：微分方程与生成流](https://zh.d2l.ai/chapter_mdl-dynamics/)（[表 26.1](https://zh.d2l.ai/chapter_mdl-dynamics/#tbl-mdl-dyn-notation)）的约定一致。全书采用单一统一的时间方向：干净数据位于 ，纯噪声位于 ，生成采样器从  反向积分至 。（注意，部分流匹配论文采用相反约定，见 [17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)。）该章在 [表 17.2.1](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html#tbl-diffusion-notation) 中汇总了其全部符号以及相关论文中常见的替代记号。

- <span class="math">\(\mathbf{x}_0\)</span>、<span class="math">\(\boldsymbol{\epsilon}\)</span>：干净数据点与独立的标准高斯噪声向量，
- <span class="math">\(\mathbf{x}_t = \alpha_t \mathbf{x}_0 + \sigma_t \boldsymbol{\epsilon}\)</span>：沿高斯概率路径在时间  处的含噪状态
- <span class="math">\(\alpha_t\)</span>、<span class="math">\(\sigma_t\)</span>：沿该路径的信号调度系数与噪声调度系数（不同于学习率或数据的标准差）
- <span class="math">\(\bar\alpha_t = \alpha_t^2\)</span>、<span class="math">\(\beta(t)\)</span>：方差保持路径的平方信号系数及其速率（[17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)）
- <span class="math">\(k\)</span>、<span class="math">\(T\)</span>、<span class="math">\(\beta_k\)</span>：DDPM 马尔可夫链的某一步、总步数以及第  步加入的方差（[17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)）
- <span class="math">\(\lambda_t = \log(\alpha_t^2 / \sigma_t^2)\)</span>：对数信噪比（log-SNR），从干净数据（）处的  单调递减至纯噪声（）处的 
- <span class="math">\(p_t\)</span>、<span class="math">\(\nabla \log p_t\)</span>：时间  处  的边缘密度及其分数函数
- <span class="math">\(\hat{\mathbf{x}}_0\)</span>、<span class="math">\(\hat{\boldsymbol{\epsilon}}\)</span>：去噪网络预测的后验期望  与 
- <span class="math">\(\mathbf{u}_t\)</span>、<span class="math">\(\mathbf{u}_{\boldsymbol{\theta}}\)</span>、<span class="math">\(\hat{\mathbf{u}}\)</span>：沿路径输运样本的概率流速度场、以  为参数并训练用于近似该速度场的神经网络，以及该网络预测的速度
- <span class="math">\(\bar{\mathbf{x}} = \mathbf{x}_t / \alpha_t\)</span>、<span class="math">\(\bar\sigma = \sigma_t / \alpha_t\)</span>：坐标变换，在此坐标下每条高斯路径均可写作 ，采样器也在此坐标中推进步长（[17.3 积分采样](https://zh.d2l.ai/chapter_diffusion-models/integration.html)）；此处的横线表示除以 ，而非  中的平方含义
- <span class="math">\(\mathbf{v} = \alpha_t \boldsymbol{\epsilon} - \sigma_t \mathbf{x}_0\)</span>：-预测中的目标向量（[17.2 高斯路径：扩散与流匹配](https://zh.d2l.ai/chapter_diffusion-models/gaussian-paths.html)）
- <span class="math">\(\tilde{\mathbf{u}}\)</span>：无分类器引导的速度场（[无分类器引导](https://zh.d2l.ai/chapter_diffusion-models/image-diffusion.html#sec-diffusion-images-guided)）
- <span class="math">\(\bar{\mathbf{u}}(\mathbf{x}_t, s, t)\)</span>、<span class="math">\(\mathbf{u}_{\textrm{ref}}\)</span>：时间  与  之间的平均速度，以及用于少步蒸馏损失中的参考速度（教师模型的预测  或条件速度 ）（[17.8 少步生成](https://zh.d2l.ai/chapter_diffusion-models/few-step.html)）
- <span class="math">\(c\)</span>、<span class="math">\(\gamma\)</span>：某条件信号与引导尺度（[无分类器引导](https://zh.d2l.ai/chapter_diffusion-models/image-diffusion.html#sec-diffusion-images-guided)）

</main></body></html>