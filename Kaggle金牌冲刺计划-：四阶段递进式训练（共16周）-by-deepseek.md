# 总框架
核心路径：工具筑基 → 特征工程 → 模型精修 → 竞赛策略
里程碑：每4周突破一个Kaggle铜→银→金基准线

# 第一阶段：核心工具筑基（Week 1-4）
每日学习模板
时间分配：
▸ 工作日：19:00-22:00（深度学习时段）
▸ 周末：9:00-12:00 & 14:00-17:00（高强度实战）

## Week 1（1.26-2.1）: Python数据科学生态
1.26（周日）| 6h：环境搭建+Kaggle入门
  ✓ 晚上：精读《Python for Data Analysis》第2章

1.27（周一）| 3h：Pandas特训
  ✓ 数据索引：df.loc/iloc实战（Titanic年龄筛选）
  ✓ 分组聚合：groupby+agg生成统计特征

1.28（周二）| 3h：Numpy核心
  ✓ 向量化运算：对比for循环速度差异
  ✓ 广播机制：矩阵运算优化技巧

1.29（周三）| 3h：数据清洗实战
  ✓ 处理缺失值：多重插补法（IterativeImputer）
  ✓ 异常值检测：IsolationForest应用

1.30（周四）| 3h：可视化进阶
  ✓ Seaborn：pairplot分析特征交互
  ✓ Plotly：动态桑基图制作

1.31（周五）| 3h：Sklearn入门
  ✓ Pipeline构建：OneHot+标准化+模型联合
  ✓ 交叉验证：StratifiedKFold实现

2.1（周六）| 6h：Titanic冲刺
  ✓ 上午：复现Top10%方案（重点特征工程）  
  ✓ 下午：调参冲击Top5%（LightGBM早停法）  
  ✓ 晚上：撰写技术报告（GitHub提交）
## Week 2-4重点
Week2：机器学习基础（决策树/逻辑回归/评估指标）

Week3：特征工程黑科技（目标编码/交互特征/时序滑动）

Week4：模型调参实战（Optuna超参优化/SHAP可解释性）
（完整课表可回复"W2-4课表"获取）

# 第二阶段：特征工程大师（Week 5-8）
## 核心模块：

▶ 周一/三/五：特征工程理论（3h/天）
  - 时空特征生成（GPS坐标→区域聚类）
  - 自动特征工具（FeatureTools/tsfresh）
  - 对抗验证（Adversarial Validation）

▶ 周二/四：模型进阶（3h/天）
  - LightGBM源码级调参（生长策略/直方图算法）
  - CatBoost分类变量处理机制
  - 自定义损失函数开发

▶ 周末：实战项目（12h）
  - House Prices竞赛：
    ✓ 周六：地理特征工程（经纬度→商业区密度）
    ✓ 周日：多模型堆叠（XGBoost+神经网络）
##  阶段目标：
在结构化数据竞赛（如Elo Merchant）中进入前10%

开发个人特征库（至少20个可复用特征模板）

# 第三阶段：高阶技巧突破（Week 9-12）
必修课表：
Copy
晨间（工作日1h）：论文精读
  - 《Tabular Data: Deep Learning is Not All You Need》
  - 《Feature Engineering for Machine Learning》

晚间（工作日2h）：Kaggle杀手锏
  ✔ 伪标签技术（Pseudo Labeling安全实施）
  ✔ 模型融合（StackNet/AutoBlend）
  ✔ 数据增强（SMOTE/GAIN）

周末（12h）：时序专题
  ✓ Prophet原理剖析（趋势/季节分解）
  ✓ 多序列预测（LSTM+Attention）
  ✓ 实战：M5 Forecasting竞赛冲击Top5%
关键产出：
完成3个不同领域（结构化/时序/NLP）的银牌方案复现

总结《金牌方案迁移矩阵》（跨领域技巧转换方法）

# 第四阶段：终局之战（Week 13-16）
冲刺策略：
Copy
▶ 工作日（3h/天）：  
  - 晨间1h：Kaggle Discussion热点追踪（筛选有价值trick）  
  - 晚间2h：当前比赛方案迭代（每天至少提交2个版本）

▶ 周末（12h）：  
  ✓ 周六：终局融合（差异性模型加权+置信筛选）  
  ✓ 周日：过拟合防御（对抗验证+特征稳定性分析）

▶ 必杀组合：  
  ▸ 最后72小时冲刺模板：  
    1. 创建多版本快照（Snapshot Ensemble）  
    2. 构建双层Stacking（Meta模型用简单线性回归）  
    3. 伪标签扩增高质量样本
目标赛事选择标准：
参赛人数500-1500人（金牌竞争适中）

赛题类型：结构化数据/时间序列（避开CV/NLP红海）

比赛剩余时间>30天（有充分迭代空间）

学习监控体系：
每日：在Notion记录「三线日志」（技术收获/错误分析/明日计划）

每周日：更新技能雷达图（量化5大维度进展）

每阶段：录制15分钟总结视频（训练技术表达力）