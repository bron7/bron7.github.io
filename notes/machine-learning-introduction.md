---
layout: null
---
<!doctype html><html lang="zh-CN"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>机器学习前言 · Akun</title><style>:root{--ink:#273a3f;--muted:#6d8082;--accent:#277d80;--line:#dfebe9}*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:#f3f7f6;color:var(--ink);font:16px/1.95 system-ui,"Microsoft YaHei",sans-serif}main{max-width:880px;margin:38px auto 70px;background:#fff;padding:clamp(26px,5vw,68px);border:1px solid var(--line);box-shadow:0 12px 40px #24433c0a;border-radius:8px}a{color:var(--accent);text-decoration:none}a:hover{text-decoration:underline}main>p:first-child a{display:inline-block;font-size:14px;font-weight:600;margin-bottom:15px}h1{font-size:clamp(30px,5vw,42px);letter-spacing:-.03em;line-height:1.3;margin:20px 0 24px}h2{font-size:25px;margin:2.4em 0 .8em;padding-bottom:.45em;border-bottom:1px solid var(--line)}h3,h4{color:#315b5c;margin:1.8em 0 .5em;font-size:19px}p{margin:1em 0;color:#445c60}li{margin:.65em 0;padding-left:.15em}ul,ol{padding-left:1.5em}img{display:block;max-width:100%;height:auto;margin:25px auto;border-radius:6px}code{background:#edf4f3;border-radius:3px;padding:.15em .35em}blockquote{margin:24px 0;padding:12px 22px;background:#f1f8f6;border-left:3px solid #56a29a}nav.note-toc{background:#f2f8f7;border:1px solid var(--line);padding:20px 24px;border-radius:6px;margin:32px 0}nav.note-toc strong{display:block;color:#355d5d;margin-bottom:8px}nav.note-toc div{display:flex;flex-wrap:wrap;gap:5px 18px}nav.note-toc a{font-size:14px}.math{color:#1d666a}mjx-container{max-width:100%;overflow-x:auto;overflow-y:hidden}@media(max-width:600px){main{margin:0;border:0;border-radius:0;padding:24px 20px}h2{font-size:22px}}</style></head><body><main markdown="1">

[← 返回主页](/#notes)

# 机器学习前言

学习记录，参考[《动手学深度学习》](https://zh.d2l.ai/chapter_introduction/)。

#### 1.机器学习的定义：

*机器学习*研究的是如何让算法通过经验——通常是观测数据或与环境的交互——在某项任务上不断改进。基于规则的网店除非开发者重写代码，否则面对第一百万位客户时的表现与面对第一位客户时毫无二致；而机器学习系统则会从数据中持续优化自身行为。本书讲授*深度学习*的基础与实践——这一类多层学习方法正推动着语言、视觉、语音、科学探索与决策等领域的现代突破。

#### 2.关键组件：

1. 可供学习的**数据**。（数据集是一组*样本*（也称为*数据点*或*实例*）的集合。每个样本都带有称为*特征*（或*输入*、*协变量*）的数值属性，在监督学习问题中还带有一个称为*标签*的指定目标。）
2. 规定如何将输入变换为输出的**模型**。（*模型*是将一种类型的输入变换为另一种类型预测结果的参数化计算映射。深度学习模型自底向上串联起许多参数化的线性与非线性变换层——*深度*学习之名正源于此——其规模小到仅用两个数字确定一条直线，大到前沿语言模型中的数千亿个*权重*。）
3. 量化模型表现优劣的**目标函数**。（*模型*是将一种类型的输入变换为另一种类型预测结果的参数化计算映射。）
4. 调整模型参数以改进目标函数的**优化算法**。（本书中几乎所有模型都由*梯度下降*的变体训练而成：每一步都计算对每个参数施加微小扰动会如何改变损失，然后沿下坡方向迈出一步。由于每一步都在数百万甚至数万亿训练样本上求平均会慢得令人难以接受，我们在每次更新时改用随机采样的一个小规模样本*小批量*来估计梯度，这种算法称为*随机梯度下降*（SGD））

#### 3.机器学习问题的类型：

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



















































</main><script>(function(){const main=document.querySelector('main');const sections=[...main.querySelectorAll('h2')];if(!sections.length)return;const nav=document.createElement('nav');nav.className='note-toc';nav.setAttribute('aria-label','文章目录');const label=document.createElement('strong');label.textContent='目录';nav.appendChild(label);const links=document.createElement('div');sections.forEach((heading,i)=>{heading.id=heading.id||'section-'+i;const a=document.createElement('a');a.href='#'+heading.id;a.textContent=heading.textContent;links.appendChild(a)});nav.appendChild(links);sections[0].before(nav)})();</script></body></html>