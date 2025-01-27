# 基础EDA(以Titanic案例为例)

## 1. 数据概览
目标：了解数据集的基本信息和结构。
* 查看数据前几行：了解数据的整体结构和样例。

```train_data.head()```
* 数据维度：输出行数和列数。

```train_data.shape```
* 列名:

```train_data.columns```
* 基本统计信息：
查看数值列的统计信息（均值、标准差、最大值、最小值等）。

```train_data.describe()```
* 数据类型和缺失值检查：
查看每列的数据类型和缺失值数量。

```train_data.info()```

## 2. 缺失值分析
目标：发现和处理缺失值。
* 查看缺失值总数：返回每列缺失值的数量。

```train_data.isnull().sum()```
* 可视化缺失值：热力图展示缺失值分布。

```import seaborn as sns
import matplotlib.pyplot as plt
sns.heatmap(train_data.isnull(), cbar=False, cmap='viridis')
plt.show()
```

* 处理缺失值：
  * 如果缺失值较多，可使用以下方法：
    1. 删除缺失值：
```train_data = train_data.dropna()```
    2. 填充缺失值：
      * 用均值、中位数或众数填充：
```train_data['Age'].fillna(train_data['Age'].median(), inplace=True)```

## 3. 单变量分析
 目标：分析每个变量的分布和特性。
* 数值型变量分布：查看数值变量（如 Age）的分布和集中趋势。
```
sns.histplot(train_data['Age'], kde=True, bins=30)
plt.show()
```

* 类别型变量分布：用柱状图展示类别变量（如 Sex、Pclass）的分布。

```
train_data['Sex'].value_counts().plot(kind='bar')
plt.show()
```

## 4.双变量分析
目标：发现特征与目标变量之间的关系。

* 类别变量 vs. 目标变量：显示不同类别对目标变量（如 Survived）的影响。

```
sns.barplot(x='Pclass', y='Survived', data=train_data)
plt.show()
```

* 数值变量 vs. 目标变量：查看 Age 与生存率之间的关系。

```
sns.boxplot(x='Survived', y='Age', data=train_data)
plt.show()
```

## 5.多变量关系分析
目标：检查变量间的相关性。
* 相关性矩阵：展示数值型变量间的相关性。

```
corr = train_data.corr()
sns.heatmap(corr, annot=True, cmap='coolwarm')
plt.show()
```

* 类别型变量交叉分析：

```pd.crosstab(train_data['Sex'], train_data['Pclass'])```

## 6. 数据分布异常值检测
目标：发现异常值。
* 箱线图检测异常值：识别极端高价票（如 Fare 中的异常值）。
```
sns.boxplot(x=train_data['Fare'])
plt.show()
```

## 7. 数据分组分析
目标：按特定分组分析数据: 
* 按类别分组计算均值：查看每个船舱等级的生存率。

```train_data.groupby('Pclass')['Survived'].mean()```

* 多列分组统计：
```train_data.groupby(['Pclass', 'Sex'])['Survived'].mean()```

## 8. 可视化提升洞察
目标：用图表展示数据，发现潜在规律。
* 生存率分布：

```
sns.countplot(x='Survived', data=train_data)
plt.show()
```

* 生存率与性别交互关系：

```
sns.barplot(x='Sex', y='Survived', hue='Pclass', data=train_data)
plt.show()
```

* 生存率与年龄分布：

```
sns.kdeplot(train_data.loc[train_data['Survived'] == 1, 'Age'], label='Survived', shade=True)
sns.kdeplot(train_data.loc[train_data['Survived'] == 0, 'Age'], label='Not Survived', shade=True)
plt.legend()
plt.show()
```
## 总结：EDA 的目的
了解数据结构：确定数据的大小、类型和分布特征。

发现数据问题：检查缺失值、异常值或可能的数据错误。

挖掘潜在模式：探索特征之间以及特征和目标变量之间的关系。

指导后续步骤：为特征工程和模型选择提供依据。