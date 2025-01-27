# 第一阶段：筑基篇（1-2个月）
## 1. 工具掌握

Python核心：熟练NumPy/Pandas数据操作（建议完成《Python for Data Analysis》）

可视化：掌握Matplotlib/Seaborn，进阶Plotly交互可视化

数据处理：Sklearn预处理流程（Pipeline用法）、特征工程基础

必会工具：Jupyter Notebook操作技巧、Git版本控制基础

## 2. 理论基础

统计学：重点掌握假设检验、ANOVA、贝叶斯推断（参考《统计学习方法》）

机器学习：

深入理解Bias-Variance Tradeoff

掌握交叉验证的10种变体（StratifiedKFold等）

重点突破树模型（从决策树到GBDT原理推导）

推荐资源：吴恩达CS229课程+《Elements of Statistical Learning》重点章节

## 3. Kaggle入门仪式

完成Titanic/House Prices竞赛，目标进入铜牌区

精读3份金牌方案，用思维导图拆解优胜者特征工程链路

建立自己的代码库：整理数据清洗/特征生成模板

# 第二阶段：实战提升（3-4个月）
## 1. 特征工程黑魔法

时序特征：滚动统计量生成（tsfresh库实战）

实体嵌入：掌握Category Embedding技巧

自动化特征：FeatureTools深度应用

对抗验证：检测数据分布差异的实操方法

## 2. 模型精研

树模型大师课：

LightGBM源码级调参（num_leaves与max_depth关系）

CatBoost分类变量处理原理

掌握WAZED特征筛选法

深度学习：

TabNet在结构化数据中的实战

多模态模型融合技巧

PyTorch自定义损失函数实现

## 3. 竞赛策略

组队方法论：如何寻找技能互补队友（建议1建模+1特征工程+1业务分析）

时间管理：制定阶段性目标（如特征开发期/模型迭代期/融合期）

方案迭代：建立ABTest框架验证每个改进的有效性

# 第三阶段：金牌冲刺（3-4个月）
## 1. 高阶技巧

模型融合：掌握StackNet与AutoBlend技术

伪标签：安全使用未标注数据的3种策略

数据增强：SMOTE变种在表格数据中的应用

领域迁移：跨竞赛知识迁移方法（如NLP技巧在用户行为预测中的应用）

## 2. 方案设计框架

建立金牌方案checklist：
1. 是否挖掘了时序/空间关系？
2. 是否验证过特征交互的显著性？
3. 是否尝试过3种以上模型架构？
4. 是否使用对抗验证清洗数据？
5. 是否构建了差异化的模型子集？

## 3. 终局打法

### 最后72小时冲刺策略：

模型快照集成（Snapshot Ensemble）

差异性模型加权融合

置信度筛选伪标签

避免过拟合的3道防线：

跨验证集一致性检查

删除高方差特征

使用鲁棒性交叉验证

# 金牌加速包
## 1. 关键资源

代码库：kaggle/awesome-kaggle-scripts（GitHub 14k星）

理论强化：《Competitive Data Science》课程（Kaggle官方）

特征圣经：《Feature Engineering for Machine Learning》

## 2. 捷径策略

专注时序/结构化数据赛道（相比CV/NLP更易出成绩）

选择参赛人数500+的中型比赛（金牌概率更高）

关注新兴技术赛道（如LLM应用赛，早期红利期）

## 3. 心理建设

建立错题本：记录每次竞赛的3大失误

设置弹性目标：前5%→前3%→前1%阶梯式突破

定期参加团队mock竞赛（模拟真实时间压力）

每日执行模板：
8:00-9:00 精读最新竞赛方案（Arxiv/KAggle Discussion）
10:00-12:00 特征工程开发（重点突破1-2个新特征）
14:00-16:00 模型调参（使用Optuna进行自动化搜索）
17:00-18:00 方案复盘（对比当前最优baseline提升点）
20:00-21:00 参与Kaggle讨论（积累行业insights）