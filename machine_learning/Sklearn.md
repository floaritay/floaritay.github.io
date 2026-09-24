# 目录

- [0       1.00      1.00      1.00        19](#0-100-100-100-19)
- [1       1.00      1.00      1.00        13](#1-100-100-100-13)
- [2       1.00      1.00      1.00        13](#2-100-100-100-13)
- [1 主要用法](#1-主要用法)
- [2 数据预处理（清理，特征工程，可视化）](#2-数据预处理清理特征工程可视化)
- [3 数据集划分与基本信息](#3-数据集划分与基本信息)
- [4 错误率与精度&查准率、查全率与F1](#4-错误率与精度查准率查全率与f1)
- [5 MSE](#5-mse)
- [6 过拟合、欠拟合、偏差与方差](#6-过拟合欠拟合偏差与方差)

---
# 简介
Sklearn（全称 scikit-learn）是一个开源的机器学习库  
在 Sklearn 中，机器学习的流程遵循一定的模式：数据加载、数据预处理、训练模型、评估模型 和 调优模型  

- **数据加载**：使用 Sklearn 或其他库加载数据集，例如通过 datasets.load_iris() 加载经典的鸢尾花数据集，或使用 train_test_split() 分割数据  
  
- **数据预处理**：根据数据的类型，可能需要进行标准化、去噪、缺失值填充等操作  
  
- **选择算法和训练模型**：选择适合的算法（如逻辑回归、支持向量机等），使用 .fit() 方法对模型进行训练  
  
- **模型评估**：使用交叉验证或单一训练/测试集来评估模型的准确性、召回率、F1分数等性能指标  
  
- **模型优化**：使用网格搜索（GridSearchCV）或随机搜索（RandomizedSearchCV）对模型进行超参数优化，提高模型性能    
  
Sklearn 提供了大量经典的机器学习算法    
- **分类算法**：如逻辑回归、支持向量机（SVM）、K近邻（KNN）、朴素贝叶斯，集成分类：随机森林、Adaboost、GradientBoosting、Bagging、ExtraTrees。  
  
- **回归算法**：如线性回归、岭回归、Lasso回归、决策树回归、SVM回归、KNN回归。  集成回归：随机森林、Adaboost、GradientBoosting、Bagging、ExtraTrees。
  
- **聚类算法**：如 K均值、层次聚类、DBSCAN 等  
  
- **降维算法**：如主成分分析（PCA）、t-SNE 等  
  
- **模型选择与评估**：交叉验证、网格搜索、模型评估指标等  
  
Sklearn 可以很好地与 NumPy、SciPy、Pandas 等 Python 数据处理库兼容，支持多种数据格式（如 NumPy 数组、Pandas DataFrame）进行输入和输出  

## 常见的模块和类
- 分类（Classification）    
  - sklearn.linear_model.LogisticRegression：逻辑回归  
  - sklearn.svm.SVC：支持向量机分类  
  - sklearn.neighbors.KNeighborsClassifier：K近邻分类  
  - sklearn.ensemble.RandomForestClassifier：随机森林分类  
- 回归（Regression）
  - sklearn.linear_model.LinearRegression：线性回归
  - sklearn.linear_model.Ridge：岭回归
  - sklearn.ensemble.RandomForestRegressor：随机森林回归
- 聚类（Clustering）
  - sklearn.cluster.KMeans：K均值聚类
  - sklearn.cluster.DBSCAN：基于密度的空间聚类
- 降维（Dimensionality Reduction）
  - sklearn.decomposition.PCA：主成分分析（PCA）
  - sklearn.decomposition.NMF：非负矩阵分解
- 模型选择（Model Selection）
  - sklearn.model_selection.train_test_split：将数据集划分为训练集和测试集
  - sklearn.model_selection.GridSearchCV：网格搜索，寻找最佳超参数
- 数据预处理（Preprocessing）
  - sklearn.preprocessing.StandardScaler：标准化
  - sklearn.preprocessing.MinMaxScaler：最小-最大标准化
  - sklearn.preprocessing.OneHotEncoder：独热编码

---

# 基础
5大方面：数据表示、模型类型、预处理方法、评估指标、模型调优

**数据表示：数据集和特征**  
- 数据集（Dataset）  
  在 scikit-learn 中，数据通常通过两个主要的对象来表示： 特征矩阵 和 目标向量
  - 特征矩阵（Feature Matrix）：每一行代表一个数据样本，每一列代表一个特征。它是一个二维的数组或矩阵，通常使用 NumPy 数组或 pandas DataFrame 来存储
  - 目标向量（Target Vector）：它表示每个样本的目标（即输出标签），通常是一个一维数组

>```python
>import numpy as np
>X = np.array([[1.0, 2.0], [2.0, 3.0], [3.0, 4.0]]) #3 个样本，每个样本有 2 个特征
>```  
>
>- 特征和标签
>  - 特征（Features）：是数据集中用于训练模型的输入变量。在上面的例子中，X 是特征矩阵，包含了所有的输入变量  
>  - 标签（Labels）：是机器学习模型的目标输出。在监督学习中，标签是我们希望模型预测的结果。在上面的例子中，y 是标签或目标向量，包含了每个样本的类别  
>
>- 数据集分割  
>  在实际应用中，通常需要将数据集分割成训练集和测试集
>  - train_test_split() 
>```python
>from sklearn.model_selection import train_test_split
>X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)
>```
  
**模型与算法**  
- 监督学习（Supervised Learning）：在监督学习中，模型在训练时会利用带标签的数据进行学习，这些标签是我们希望模型预测的结果  
  常见的监督学习任务包括分类和回归。
  - 分类（Classification）：将数据点分配到预定的类别中。例如，判断邮件是垃圾邮件还是非垃圾邮件  
  - 回归（Regression）：预测连续值输出。例如，预测房价、气温等  
- 无监督学习（Unsupervised Learning）：无监督学习是指没有标签数据，模型仅通过输入数据本身的特征进行学习  
  常见的无监督学习任务包括聚类和降维。
  - 聚类（Clustering）：将数据分组，使得同一组中的数据具有相似性。常见的聚类算法包括 K-Means、DBSCAN 等
  - 降维（Dimensionality Reduction）：减少数据中的特征数量，通常用于数据压缩或可视化。常见的降维方法有 PCA（主成分分析）和 t-SNE（t-分布随机邻域嵌入）等
- 预处理与特征工程
  - 标准化（Standardization）：特征的尺度统一，使得每个特征都具有零均值和单位方差
  - 归一化（Normalization）：将特征的值缩放到一个固定范围（通常是 0 到 1）  
  - 类别变量编码：将类别型数据转换为数值型数据（如 one-hot 编码）  

>```python
>from sklearn.preprocessing import StandardScaler
>scaler = StandardScaler()
>X_scaled = scaler.fit_transform(X)
>
>from sklearn.preprocessing import MinMaxScaler
>scaler = MinMaxScaler()
>X_normalized =   scaler.fit_transform(X)
>```
  
**模型评估与验证**
- 交叉验证（Cross-validation）   
  交叉验证是一种常见的模型评估方法，尤其是在数据量有限的情况下  
  通过将数据分成多个子集，每次使用一个子集作为验证集，其余作为训练集，重复多次训练和评估模型，最终计算模型的平均性能  

>```python
>from sklearn.model_selection import cross_val_score
>scores = cross_val_score(clf, X, y, cv=5)  # 5-fold cross-validation 5折交叉验证
>print("Cross-validation scores:", scores)
>```
- 常见评估指标
  - 分类任务的评估指标
    - 准确率（Accuracy）：预测正确的样本占所有样本的比例
    - 精确率（Precision）：正类预测中，实际正类的比例
    - 召回率（Recall）：实际正类中，正确预测的比例
    - F1 分数：精确率和召回率的调和平均数
  - 回归任务的评估指标：
    - 均方误差（MSE）：预测值与真实值的平方差的平均值。
    - 决定系数（R²）：衡量模型对数据变异的解释能力

>```python
>from sklearn.metrics import accuracy_score, classification_report
>print("Accuracy:", accuracy_score(y_test, y_pred))
>print("Classification Report:\n", classification_report(y_test, y_pred))
>
>from sklearn.metrics import mean_squared_error, r2_score
>print("MSE:", mean_squared_error(y_test, y_pred))
>print("R²:", r2_score(y_test, y_pred))
>```

**模型选择与调优**
- 网格搜索（Grid Search）  
  网格搜索是一种常用的超参数调优方法，它通过遍历所有可能的参数组合来寻找最佳的超参数组合  

>```python
>from sklearn.model_selection import GridSearchCV
>
>param_grid = {'max_depth': [3, 5, 7], 'min_samples_split': [2, 5, 10]}
>grid_search = GridSearchCV(DecisionTreeClassifier(), param_grid, cv=5)
>grid_search.fit(X_train, y_train)
>print("Best parameters:", grid_search.best_params_)
>```  
>- 随机搜索（Random Search）  
>  随机搜索是一种通过随机选择超参数的组合来搜索最优超参数的方法，它比网格搜索效率高    
>```python
>from sklearn.model_selection import RandomizedSearchCV
>from scipy.stats import randint
>
>param_dist = {'max_depth': [3, 5, 7], 'min_samples_split': randint(2, 10)}
>random_search = RandomizedSearchCV(DecisionTreeClassifier(), param_dist, n_iter=10, cv=5)
>random_search.fit(X_train, y_train)
>print("Best parameters:", random_search.best_params_)
>```

---

# 数据预处理
## 缺失值
- 检查缺失值
- 填充缺失值 
  - 填充均值（Mean）：适用于数值型数据。
  - 填充中位数（Median）：对于含有离群值的数据集，使用中位数可能更有效。
  - 填充最频繁值（Mode）：适用于类别型数据。


```python
import pandas as pd
from sklearn.impute import SimpleImputer

data={
    'name':['Amy','Jhon'],
    'age': [15,18]
}
df = pd.DataFrame(data)
print(df.isnull().sum()) # 查看每一列缺失值的数量
df_cleaned = df.dropna()  # 删除包含缺失值的行

# 对于数值型数据，使用均值填充
imputer = SimpleImputer(strategy='mean')  # 可选：'mean', 'median', 'most_frequent'
df_imputed = imputer.fit_transform(df)  # 填充缺失值
# df_imputed = SimpleImputer(strategy='mean').fit_transfrom(df)
```

## 数据缩放
- 标准化（Standardization）：将数据转换为均值为0、标准差为1的分布。适用于大多数机器学习算法  
- 归一化（Normalization）：将数据缩放到指定范围(通常是 [0, 1])  
  
为什么需要标准化和归一化？  
标准化：对于距离度量（如 K 最近邻、支持向量机等）非常重要，因为特征的尺度不一致可能导致某些特征对模型的影响过大。标准化能确保每个特征对模型有相同的贡献  
归一化：有些算法（如神经网络、梯度下降优化算法等）对输入数据的范围非常敏感，归一化有助于加速收敛 


## 类别变量编码   
机器学习模型通常无法直接处理字符串类型的类别变量，因此需要将类别变量转化为数值型数据  
- 标签编码  
  标签编码将每个类别映射到一个唯一的整数  
  适用于类别之间有顺序关系的情况（例如，低、中、高）  

>```python
>from sklearn.preprocessing import LabelEncoder
># 或者OrdinalEncoder
># 假设我们有一个类别变量 y
>label_encoder = LabelEncoder()
>y_encoded = label_encoder.fit_transform(y)  # 将类别变量转换为整数
>``` 
>- 独热编码  
>  独热编码将每个类别转换为一个二进制的向量，适用于类别之间没有顺序关系的情况（例如，颜色、国家等）  
>  OneHotEncoder 可以将类别变量转化为独热编码  
>```python
>from sklearn.preprocessing import OneHotEncoder
># 假设我们有一个类别变量 X
>encoder = OneHotEncoder(sparse=False)  # sparse=False 返回一个密集矩阵
>X_encoded = encoder.fit_transform(X)  # 将类别变量转换为独热编码
>
># 在 pandas 中，也可以使用 get_dummies() 函数进行独热编码：
>X_encoded = pd.get_dummies(X)
>```

## 特征选择  
  通过选择最重要的特征来提高模型的性能，并减少计算成本  
- 基于模型的特征选择
  使用一些机器学习模型（如决策树或随机森林）来评估特征的重要性，从而进行特征选择  

>```python
>from sklearn.ensemble import RandomForestClassifier
>
># 训练一个随机森林模型
>clf = RandomForestClassifier()
>clf.fit(X_train, y_train)
>
># 获取特征重要性
>importances = clf.feature_importances_
>print(importances)
>```
- 递归特征消除（Recursive Feature Elimination，RFE）  
  RFE 是一种通过递归的方式，逐步删除最不重要的特征，从而选择最优特征的方法   
  RFE 可以帮助我们自动选择重要特征   

>```python
>from sklearn.feature_selection import RFE
>
># 使用线性模型进行递归特征消除
>rfe = RFE(clf, n_features_to_select=3)  # 保留 3 个最重要的特征
>X_rfe = rfe.fit_transform(X_train, y_train)
>```


## 特征工程
通过对现有特征进行处理、组合或构造新的特征，以提高模型的表现  
特征工程的常见方式包括：  
- 特征组合：将两个或更多的特征组合成一个新特征  
- 特征转换：对特征进行对数变换、平方根变换等，以解决数据的非线性问题  
- 特征创建：根据现有数据创建新的特征，例如从时间戳中提取出日期、月份、星期等  

## 特征提取
旨在从原始特征中提取出新的、更具表达力的特征  
常见的特征提取方法包括: 主成分分析（PCA） 和 线性判别分析（LDA）  
- 主成分分析（PCA）  
  PCA 是一种常用的降维技术，它通过线性变换将数据从高维空间映射到低维空间，使得新特征（主成分）尽可能保留数据的方差  
  PCA 特别适用于特征数量过多的情况，可以有效降低计算复杂度  
  PCA 主要用于两种场景：  
  降维：当特征过多时，使用 PCA 降维可以减少计算成本，同时保留数据的主要信息  
  可视化：将高维数据映射到 2D 或 3D 空间，帮助我们可视化数据结构  

>```python
>from sklearn.decomposition import PCA
>
># 假设 X 是特征矩阵
>pca = PCA(n_components=2)  # 降维到 2 个主成分
>X_pca = pca.fit_transform(X)
>```
- 线性判别分析（LDA）  
  LDA 是一种监督学习的降维方法，它旨在找到一个线性组合，使得不同类别之间的距离最大化，类别内的距离最小化  
  LDA 通常用于分类任务中  

>```python
>from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
>
># 假设 X 是特征矩阵，y 是目标变量
>lda = LinearDiscriminantAnalysis(n_components=2)  # 降维到 2 个线性判别组件
>X_lda = lda.fit_transform(X, y)
>``` 

## 处理不平衡数据
在分类问题中，如果数据集的各类别样本数量差异较大，可能会导致模型偏向预测多数类，从而影响模型的性能  
常见的处理方法包括：  
- 上采样（Over-sampling）  
通过增加少数类样本的数量，使得数据集更加平衡   
常见的方法是使用 SMOTE（Synthetic Minority Over-sampling Technique） 算法   

>```python
>from imblearn.over_sampling import SMOTE
>
>smote = SMOTE()
>X_resampled, y_resampled = smote.fit_resample(X_train, y_train)
>```
- 下采样（Under-sampling）  
通过减少多数类样本的数量，使得数据集更加平衡  

>```python
>from imblearn.under_sampling import RandomUnderSampler
>
>undersampler = RandomUnderSampler()
>X_resampled, y_resampled = undersampler.fit_resample(X_train, y_train)
>```
---

# 模型
## 分类模型
### 逻辑回归（Logistic Regression）
逻辑回归是一种经典的线性分类模型。它通过将线性回归的输出通过逻辑函数（sigmoid）映射到 0 和 1 之间，从而预测事件的概率  


```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_iris
from sklearn.linear_model import LogisticRegression 

iris=load_iris()
X=pd.DataFrame(iris.data,columns=iris.feature_names)
y=pd.Series(iris.target)
print(X.head()) # 查看前五行

# 假设 X 是特征矩阵，y 是标签
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

model = LogisticRegression()
model.fit(X_train, y_train)

# 预测
y_pred = model.predict(X_test)
```

### K-近邻（K-Nearest Neighbors, KNN）
K-近邻（KNN）是一种基于实例的学习方法，预测时通过计算待预测样本与训练集中所有样本的距离，选取距离最近的 K 个邻居，并根据邻居的标签进行预测  
主要参数:  
- K：选择的邻居数量  
- 距离度量：常用欧氏距离，也可以使用曼哈顿距离、闵可夫斯基距离等  


```python
from sklearn.neighbors import KNeighborsClassifier

# 假设 X 是特征矩阵，y 是标签
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

model = KNeighborsClassifier(n_neighbors=3)
model.fit(X_train, y_train)

# 预测
y_pred = model.predict(X_test)
```

### 支持向量机（Support Vector Machine, SVM）
支持向量机是一种强大的分类模型，尤其适用于高维数据  
SVM 的基本思想是找到一个超平面，使得不同类别的样本点之间的间隔最大化  
对于非线性可分的数据，SVM 通过核技巧将数据映射到高维空间，找到一个分隔超平面  

核函数:  
- 线性核：适用于线性可分的数据
- 高斯径向基核（RBF）：适用于非线性数据
- 多项式核：适用于具有多项式关系的数据


```python
from sklearn.svm import SVC

X_train,X_test,y_train,y_test=train_test_split(X,y,test_size=0.3,random_state=42)

model=SVC(kernel='linear')
model.fit(X_train,y_train)

y_pred=model.predict(X_test)
```

### 决策树与随机森林（Decision Tree & Random Forest）
决策树是一种树形结构的分类模型，通过对数据进行分裂，最终将数据划分到不同的类别  
随机森林则是通过构建多棵决策树，并通过投票或平均来决定最终的预测结果  
决策树通过选择最优的特征进行数据划分，选择准则通常是 `信息增益` 或 `基尼系数`  
随机森林通过多棵决策树的集成来减少过拟合，并提高模型的准确性。它通过引入随机性（如随机选择特征、随机选择数据子集）来增加模型的多样性  


```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier

# 假设 X 是特征矩阵，y 是标签
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# 决策树
dt_model = DecisionTreeClassifier()
dt_model.fit(X_train, y_train)

# 随机森林
rf_model = RandomForestClassifier(n_estimators=100)
rf_model.fit(X_train, y_train)

# 预测
dt_pred = dt_model.predict(X_test)
rf_pred = rf_model.predict(X_test)
```

## 回归模型
### 线性回归（Linear Regression）
线性回归通过拟合一条直线来预测目标变量。其核心假设是特征与目标变量之间存在线性关系


```python
from sklearn.linear_model import LinearRegression

# 假设 X 是特征矩阵，y 是目标变量
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

model = LinearRegression()
model.fit(X_train, y_train)

# 预测
y_pred = model.predict(X_test)
```

### 岭回归（Ridge Regression）
岭回归是线性回归的一个变种，使用 `L2 正则化` 来约束模型的复杂度，避免过拟合  
通过惩罚回归系数的大小，岭回归能更好地处理多重共线性问题  


```python
from sklearn.linear_model import Ridge

model = Ridge(alpha=1.0) # alpha 是正则化参数
model.fit(X_train, y_train)

# 预测
y_pred = model.predict(X_test)
```

### Lasso 回归（Lasso Regression）
Lasso 回归也是线性回归的一种形式，它使用 `L1 正则化` 来对回归系数进行惩罚  
与岭回归不同，Lasso 会将一些回归系数压缩到零，从而实现特征选择  


```python
from sklearn.linear_model import Lasso

model = Lasso(alpha=0.1) # alpha 是正则化参数
model.fit(X_train, y_train)

# 预测
y_pred = model.predict(X_test)
```

## 聚类模型
### K-均值（K-Means）
K-均值是一种常见的聚类算法，目标是将数据分为 K 个簇，通过最小化每个数据点与其簇中心的距离来优化簇划分  


```python
from sklearn.cluster import KMeans

model = KMeans(n_clusters=3)
model.fit(X)

# 获取聚类标签
labels = model.predict(X)
```

### DBSCAN（密度聚类）
DBSCAN（Density-Based Spatial Clustering of Applications with Noise）是一种基于密度的聚类算法，它通过寻找密度相对较高的区域来进行聚类，不需要事先指定簇的数量  


```python
from sklearn.cluster import DBSCAN

model=DBSCAN(eps=0.5,min_samples=5)
model.fit(X)

# 获取聚类标签
labels = model.labels_
```

### 层次聚类（Hierarchical Clustering）
层次聚类是一种通过递归地合并或分割簇的方式进行聚类的方法  
常用的层次聚类方法有 凝聚型聚类（Agglomerative）和 分裂型聚类（Divisive）  


```python
from sklearn.cluster import AgglomerativeClustering

model=AgglomerativeClustering(n_clusters=3)
labels=model.fit_predict(X)
```

# 模型评估与调优
## 精度、召回率、F1 分数
对于分类模型  
我们通常使用精度、召回率、F1 分数等指标来评估模型性能  


```python
from sklearn.metrics import accuracy_score, recall_score, f1_score

accuracy = accuracy_score(y_test, y_pred)
recall = recall_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred)

print(f"Accuracy: {accuracy}")
print(f"Recall: {recall}")
print(f"F1 Score: {f1}")
```

`classification_report`  提供了精度、召回率、F1 分数和支持度（每个类别的样本数）等信息  
`confusion_matrix`  混淆矩阵用于显示分类模型在各个类别上的表现，特别是如何将正类预测为负类，反之亦然  
`roc_auc_score`  ROC AUC（接收者操作特征曲线下面积）是评估分类模型性能的指标，尤其适用于不平衡数据集。AUC 值越高，模型性能越好  


```python
from sklearn.metrics import classification_report

print(classification_report(y_test, y_pred))
#               precision    recall  f1-score   support(样本数)

#            0       1.00      1.00      1.00        19
#            1       1.00      1.00      1.00        13
#            2       1.00      1.00      1.00        13

#     accuracy(准确率)                        1.00        45
#    macro avg(宏平均)    1.00      1.00      1.00        45
# weighted avg(加权平均)  1.00      1.00      1.00        45

from sklearn.metrics import confusion_matrix

print(confusion_matrix(y_test, y_pred))
# [[19  0  0]
#  [ 0 13  0]
#  [ 0  0 13]]  
# n*n的混淆矩阵，n个类别
# 行表示 真实类别
# 列表示 预测类别
# 对角线上的数字表示 预测正确 的样本数
# 非对角线上的数字表示 预测错误 的样本数

from sklearn.metrics import roc_auc_score

# y_test 是真实标签，y_pred_proba 是模型预测的概率值!!
# print(f"ROC AUC Score: {roc_auc_score(y_test, y_pred_proba)}")
```

## 均方误差（MSE） 和 决定系数（R²）
对于回归问题  
`mean_squared_error`  均方误差是回归模型的常见评估标准，计算预测值与真实值之间的平方误差的均值  
`r2_score`  决定系数 R² 用于衡量模型对数据的拟合程度，值越接近 1，表示模型拟合得越好


```python
from sklearn.metrics import mean_squared_error,r2_score

print(f"Mean Squared Error: {mean_squared_error(y_test, y_pred)}")

print(f"R² Score: {r2_score(y_test, y_pred)}")
```

## 交叉验证（cross_val_score）
将数据集分成多个子集（折叠），并多次训练和测试模型来获得更稳定、可靠的评估结果  

- K折交叉验证：将数据分成 K 个折叠，依次选择其中一个折叠作为测试集，其他 K-1 个折叠作为训练集，重复 K 次，最后计算 K 次的结果平均值    
- 留一法交（Leave-One-Out Cross-Validation, LOOCV）：每次只保留一个数据点作为测试集，剩余的作为训练集。这种方法非常耗时，但可以用于小数据集    
- 分层K折交叉验证：在 K-fold 中，确保每个折叠中的类别分布与整个数据集相似，适用于类别不平衡的情况  


```python
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()

# 进行 5 折交叉验证
scores = cross_val_score(model, X, y, cv=5)
print(f"Cross-validation scores: {scores}") # 返回每一折的评分
```

## 网格搜索（GridSearchCV）
- param_grid：待调优的超参数网格，通常是一个字典，键是参数名，值是参数的候选值
- cv：交叉验证的折数，通常设置为 5 或 10


```python
from sklearn.model_selection import GridSearchCV
from sklearn.svm import SVC

# 定义参数网格
parameters = {'kernel': ['linear', 'rbf'], 'C': [1, 10, 100]}
# 指定需要调优的超参数及其候选值:  
# kernel：   SVM的核函数类型，测试线性核（'linear'）和高斯核（'rbf'）。
# C：        正则化参数，测试值为 1、10 和 100（控制模型的复杂度与训练误差的权衡）
model = SVC()

# 网格搜索
grid_search = GridSearchCV(model, parameters, cv=5) # 5折交叉验证
grid_search.fit(X, y)

# 输出最佳参数
print(f"Best parameters: {grid_search.best_params_}") # 返回网格搜索中表现最好的超参数组合
print(f"Best score: {grid_search.best_score_}") # 返回最佳参数组合下的交叉验证得分
```

## 随机搜索（RandomizedSearchCV）
一种更高效的超参数调优方法，它通过从超参数空间中随机选择一定数量的组合进行评估，从而加速调优过程  
适用于超参数空间较大时，可以节省计算时间  
- param_distributions：待调优的超参数分布，通常是一个字典，值可以是分布对象（如 scipy.stats 中的分布）或者离散的值列表。
- n_iter：随机搜索的迭代次数，即随机选择的超参数组合数量


```python
from sklearn.model_selection import RandomizedSearchCV
from sklearn.svm import SVC
from scipy.stats import uniform

# 加载数据
data = load_iris()
X, y = data.data, data.target

# 创建模型
model = SVC()

# 定义超参数分布
param_distributions = {'C': uniform(0, 10), 'kernel': ['linear', 'rbf']}

# 执行随机搜索
random_search = RandomizedSearchCV(model, param_distributions, n_iter=10, cv=5)
random_search.fit(X, y)

# 输出最佳参数和最佳得分
print(f"Best parameters: {random_search.best_params_}")
print(f"Best score: {random_search.best_score_}")
```

---
# 管道（Pipeline）
在机器学习项目中，数据处理、特征工程、模型训练、评估等步骤往往是互相依赖的，这些步骤的顺序和协调性对于最终模型的性能至关重要   
Pipeline 是 scikit-learn 中用于组织和简化这些步骤的一个重要工具   
通过 Pipeline，我们可以将数据预处理与模型训练整合在一起，从而简化工作流并提高代码的可复用性   

Pipeline 是一个可按顺序执行多个数据处理步骤和模型训练步骤的工具  
Pipeline由多个步骤（step）组成，每个步骤是一个元组，包含一个名称和一个对象  
每个对象通常是一个 转换器（Transformer） 或 估计器（Estimator），其中：  
- `转换器（Transformer）` 是执行数据转换的对象，比如数据预处理（例如归一化、标准化、特征选择等）
- `估计器（Estimator）` 是用于训练模型的对象，例如分类器或回归器  
  
Pipeline 使得将多个步骤整合为一个可重用的工作流变得简单，并且可以确保数据处理过程的一致性，避免因代码重复或手动处理导致的错误  


```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_iris

# 加载数据
data = load_iris()
X, y = data.data, data.target

# 将数据集划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建 Pipeline
pipeline = Pipeline([
    ('scaler', StandardScaler()),  # 数据标准化,注意加逗号
    ('svc', SVC())  # 支持向量机分类器
])

# 训练模型
pipeline.fit(X_train, y_train)

# 预测结果
y_pred = pipeline.predict(X_test)

# 打印模型精度
print(f"Model accuracy: {pipeline.score(X_test, y_test)}")

# 首先执行数据预处理步骤（如标准化），然后传递处理后的数据给模型进行训练。
# 这个过程可以通过 pipeline.fit() 一步完成，pipeline.predict() 进行预测时，数据也会按照相同的顺序通过管道中的每个步骤
```


```python
## 是否使用Pipeline对比

# Without Pipeline (需要多次执行预处理)
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train) # 防止数据泄露，训练集标准化不能用到测试集
X_test_scaled = scaler.transform(X_test) # 同理，所以要分开计算

model = SVC()
model.fit(X_train_scaled, y_train)
y_pred = model.predict(X_test_scaled)

# With Pipeline (一步完成)
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('svc', SVC())
])

pipeline.fit(X_train, y_train)
y_pred = pipeline.predict(X_test)
```

## 调参与优化
当我们使用 Pipeline 时，可以直接进行超参数调优  
通过结合 GridSearchCV 或 RandomizedSearchCV，可以优化管道中的每一个步骤的超参数  


```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_iris
from sklearn.model_selection import GridSearchCV


# 加载数据
data = load_iris()
X, y = data.data, data.target

# 将数据集划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建 Pipeline
pipeline = Pipeline([
    ('scaler', StandardScaler()),  # 数据标准化
    ('svc', SVC())  # 支持向量机分类器
])

# 训练模型
pipeline.fit(X_train, y_train)

# 定义超参数网格
param_grid = {
    'svc__C': [0.1, 1, 10],  # 调整 SVC 中的 C 参数
    'svc__kernel': ['linear', 'rbf']  # 调整 kernel 参数
}

# 创建 GridSearchCV 对象
grid_search = GridSearchCV(pipeline, param_grid, cv=5)

# 执行超参数调优
grid_search.fit(X_train, y_train)

# 输出最佳参数和得分
print(f"Best parameters: {grid_search.best_params_}")
print(f"Best score: {grid_search.best_score_}")
```

结合 Pipeline 和交叉验证


```python
from sklearn.datasets import load_iris
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.svm import SVC
from sklearn.model_selection import cross_val_score

data=load_iris()
X,y=data.data,data.target

X_train,X_test,y_train,y_test=train_test_split(X,y,test_size=0.3,random_state=42)

pipeline=Pipeline([
    ('scaler',StandardScaler()),
    ('svc',SVC())
])

pipeline.fit(X_train,y_train)

cv_scores = cross_val_score(pipeline,X,y,cv=5)

print(f"Cross-validation scores: {cv_scores}")
print(f"Mean cross-validation score: {cv_scores.mean()}")

```

---
# 自定义模型与功能
除了使用现成的模型和预处理功能外，用户还可以根据自己的需求创建自定义的模型、转换器和功能  
通常涉及继承 scikit-learn 的基类，如 BaseEstimator 和 TransformerMixin，然后实现特定的 fit 和 predict 方法  
## 自定义转换器（Transformer）
转换器是用于对数据进行转换的组件，例如标准化、特征选择等。自定义转换器可以继承 TransformerMixin，并实现 fit 和 transform 方法  
- fit 方法：通常用于学习数据的属性（如均值、方差、特征选择标准等）  
  fit 方法返回转换器本身，以便可以进行链式调用  
- transform 方法：应用已学习的属性，对数据进行转换或处理  


```python
import numpy as np
from sklearn.base import BaseEstimator, TransformerMixin
# 实现一个自定义的标准化转换器
class CustomScaler(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        """
        计算每个特征的均值和标准差
        """
        self.mean_ = np.mean(X, axis=0)
        self.std_ = np.std(X, axis=0)
        return self  # 返回对象本身

    def transform(self, X):
        """
        标准化数据
        """
        return (X - self.mean_) / self.std_

# 测试自定义转换器
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split

# 加载数据
data = load_iris()
X, y = data.data, data.target
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建自定义转换器对象
scaler = CustomScaler()

# 使用自定义标准化
scaler.fit(X_train) # 只能fit(X_train)并应用到测试集,避免数据泄露
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)

print("Scaled training data:\n", X_train_scaled)

# fit 方法计算训练数据的均值和标准差，并保存这些值
# transform 方法根据 fit 中计算的均值和标准差来转换数据
```

## 自定义估计器（Estimator）
估计器是指模型本身，如回归器、分类器等  
自定义估计器需要继承 BaseEstimator 类，并实现 fit 和 predict 方法  
- fit 方法：用于训练模型，计算需要的参数（如权重、偏置等）
- predict 方法：基于训练好的参数对输入数据进行预测


```python
from sklearn.base import  BaseEstimator
import numpy as np

class SimpleClassifier(BaseEstimator):
    def fit(self,X,y):
        """
        训练模型：计算每个特征的均值
        """
        self.mean_=np.mean(X,axis=0)
        return self
    def predict(self,X):
        """
        基于均值进行分类：如果特征值大于均值,则预测为 1,否则为 0
        """
        return (X>self.mean_).astype(int)

# 测试自定义分类器
X_train = np.array([[1.5, 2.5], [2.0, 3.0], [3.5, 4.5], [4.0, 5.0]])
y_train = np.array([0, 0, 1, 1])

# 创建自定义分类器对象
classifier = SimpleClassifier()

# 训练模型
classifier.fit(X_train, y_train)

# 进行预测
X_test = np.array([[2.5, 3.5], [1.0, 2.0]])
y_pred = classifier.predict(X_test)

print("Predictions:", y_pred)    
# fit 方法计算训练数据的均值并将其存储在 self.mean_ 中
# predict 方法通过比较测试数据与均值的大小，做出分类预测
```

## 使用管道
scikit-learn 允许将自定义转换器和估计器作为管道的步骤  
这使得可以将数据预处理和模型训练过程整合成一个工作流  
自定义模型和功能可以像内建的转换器和估计器一样，与管道一起工作  


```python
import numpy as np
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.pipeline import Pipeline

# 利用前面俩个例子的自定义转换器和估计器

# 测试自定义分类器
X_train = np.array([[1.5, 2.5], [2.0, 3.0], [3.5, 4.5], [4.0, 5.0]])
y_train = np.array([0, 0, 1, 1])

# 创建管道，包含自定义的标准化和分类器
pipeline = Pipeline([
    ('scaler', CustomScaler()),  # 自定义标准化
    ('classifier', SimpleClassifier())  # 自定义分类器
])

# 训练管道
pipeline.fit(X_train, y_train)

X_test = np.array([[2.5, 3.5], [1.0, 2.0]])
# 预测
y_pred = pipeline.predict(X_test)
print("Predictions:", y_pred)
```

- BaseEstimator：是所有 scikit-learn 估计器的基类  
  它提供了 get_params() 和 set_params() 方法，这使得自定义估计器能够与 GridSearchCV 等工具配合工作  
- TransformerMixin：是所有 scikit-learn 转换器的基类  
  它提供了 fit_transform() 方法，使得转换器能够与 Pipeline 一起使用  
  
通过继承这两个基类，我们可以非常方便地创建自己的自定义模型和功能，并且可以利用 scikit-learn 的工具（如 GridSearchCV 和 Pipeline）进行调优和评估。


```python
from sklearn.base import BaseEstimator, TransformerMixin
import numpy as np
from sklearn.pipeline import Pipeline
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split

class CustomEstimator(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        # 模拟一个简单的"模型"：计算每个特征的均值
        self.mean_ = np.mean(X, axis=0)
        return self

    def transform(self, X):
        # 基于均值将数据标准化
        return X - self.mean_

    def predict(self, X):
        # 简单的预测方法：如果特征值大于均值，则预测为 1，否则为 0
        return (X > self.mean_).astype(int)

# 使用自定义估计器和转换器
# 加载数据
data = load_iris()
X, y = data.data, data.target
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建管道
pipeline = Pipeline([
    ('custom', CustomEstimator())
])

# 训练模型
pipeline.fit(X_train, y_train)
# 没有标准化
# 预测
y_pred = pipeline.predict(X_test)
print("Predictions:", y_pred)
```

---

# 模型保存与加载
在机器学习中，模型的训练过程通常是耗时的，为了避免每次重新训练模型，我们可以将训练好的模型保存下来，便于以后进行加载和预测  
scikit-learn 提供了两种常用的方式来保存和加载模型：joblib 和 pickl  
## joblib
joblib 是一个高效的 Python 序列化工具，特别适合用于保存包含大量数值数组（如 numpy 数组、scikit-learn 模型等）的对象  
相较于 pickle，joblib 在处理大规模数据时更高效  
joblib 提供了一个简单的 API 来保存和加载对象  
我们可以使用 joblib.dump() 方法将模型保存到文件中  
``joblib.dump()``  
``joblib.load()``


```python
import joblib
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC

data = load_iris()
X, y = data.data, data.target

# 划分训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建并训练模型
model = SVC(kernel='linear')
model.fit(X_train, y_train)

## 保存
# 保存模型到文件
joblib.dump(model, 'svm_model.joblib')

##加载
# 加载保存的模型
model = joblib.load('svm_model.joblib')

# 使用加载的模型进行预测
y_pred = model.predict(X_test)

# 打印预测结果
print("Predictions:", y_pred)
```

## pickle
pickle 是 Python 内置的模块，允许将 Python 对象序列化和反序列化  
虽然 joblib 更适用于处理大量数据，但 pickle 也是常用的保存和加载模型的工具，适用于一般情况  



```python
import pickle
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC

data = load_iris()
X, y = data.data, data.target

# 划分训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建并训练模型
model = SVC(kernel='linear')
model.fit(X_train, y_train)

## 保存
# 使用 pickle 保存模型
with open('svm_model.pkl', 'wb') as f:
    pickle.dump(model, f)


## 加载
with open('svm_model.pkl', 'rb') as f:
    loaded_model = pickle.load(f)

# 使用加载的模型进行预测
y_pred = loaded_model.predict(X_test)

# 打印预测结果
print("Predictions:", y_pred)    
```

## 保存和加载管道


```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
import joblib

# 创建一个管道
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('svc', SVC(kernel='linear'))
])

# 训练管道
pipeline.fit(X_train, y_train)

## 保存
# 保存管道到文件
joblib.dump(pipeline, 'pipeline_model.joblib')

## 加载
# 加载管道
loaded_pipeline = joblib.load('pipeline_model.joblib')

# 使用加载的管道进行预测
y_pred = loaded_pipeline.predict(X_test)

# 打印预测结果
print("Predictions:", y_pred)
```

## 版本管理
每次训练模型并保存时，最好为模型文件命名加上时间戳或版本号，以便区分不同版本的模型  


```python
import time

# 创建时间戳
timestamp = time.strftime("%Y%m%d-%H%M%S")

# 保存带时间戳的模型
joblib.dump(model, f'svm_model_{timestamp}.joblib')
```

## 更多
可以将保存的模型与 Web 服务、批处理作业或其他应用程序集成  
假设我们正在使用 Flask 创建一个简单的 Web 服务，通过 API 接口提供模型预测服务  

>```python
>from flask import Flask, request, jsonify
>import joblib
>import numpy as np
>
>app = Flask(__name__)
>
># 加载模型
>model = joblib.load('svm_model.joblib')
>
>@app.route('/predict', methods=['POST'])
>def predict():
>    data = request.get_json()  # 获取输入数据
>    features = np.array(data['features']).reshape(1, -1)  # 转换成适合预测的格式
>    prediction = model.predict(features)  # 使用加载的模型进行预测
>    return jsonify({'prediction': prediction.tolist()})  # 返回预测结果
>
>if __name__ == '__main__':
>    app.run(debug=True)
>```

# 示例
## 数据加载与可视化


```python
from sklearn.datasets import load_iris
import pandas as pd

# 加载鸢尾花数据集
data = load_iris()

# 转换为 DataFrame 方便查看
df = pd.DataFrame(data.data, columns=data.feature_names)
df['target'] = data.target # 添加目标列 target（0, 1, 2 分别代表三种鸢尾花）
df['species'] = df['target'].apply(lambda x: data.target_names[x]) # 添加物种名称列 species，通过映射 target_names 将数字标签转换为字符串名称

# 查看前5行数据
print(df.head())
```


```python
from sklearn.datasets import load_iris
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 加载鸢尾花数据集
data = load_iris()

# 转换为 DataFrame 方便查看
df = pd.DataFrame(data.data, columns=data.feature_names)
df['target'] = data.target
df['species'] = df['target'].apply(lambda x: data.target_names[x])

# 绘制特征之间的关系
sns.pairplot(df, hue="species") #绘制所有特征两两之间的散点图矩阵,hue="species" 表示用不同颜色区分不同物种
plt.show()
```


```python
from sklearn.datasets import load_iris
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 加载鸢尾花数据集
data = load_iris()

# 转换为 DataFrame 方便查看
df = pd.DataFrame(data.data, columns=data.feature_names)
df['target'] = data.target
df['species'] = df['target'].apply(lambda x: data.target_names[x])

# 绘制特征之间的关系
correlation_matrix = df.drop(columns=['target', 'species']).corr()
sns.heatmap(correlation_matrix, annot=True, cmap="coolwarm", fmt=".2f") # 热力图查看特征之间的相关性
plt.title("Correlation Heatmap")
plt.show()
```

## 特征选择与数据预处理


```python
from sklearn.preprocessing import StandardScaler

# 提取特征和标签
X = df.drop(columns=['target', 'species'])
y = df['target']
# 对于鸢尾花数据集，特征值已经是数值型数据，不需要太多的预处理。但是，我们可以对数据进行标准化，以提高模型的训练效果
# 标准化特征
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```


```python
from sklearn.feature_selection import SelectKBest, f_classif

# 使用卡方检验选择 2 个最相关的特征
selector = SelectKBest(f_classif, k=2)
X_new = selector.fit_transform(X_scaled, y)

# 打印选择的特征
selected_features = selector.get_support(indices=True)
print("Selected features:", X.columns[selected_features])
```

## 建立分类模型


```python
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

# 划分数据集
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)

# 初始化决策树分类器
model_dt = DecisionTreeClassifier(random_state=42)

# 训练模型
model_dt.fit(X_train, y_train)

# 预测
y_pred_dt = model_dt.predict(X_test)

# 评估模型
accuracy_dt = accuracy_score(y_test, y_pred_dt)
print(f"Decision Tree Accuracy: {accuracy_dt:.4f}")
```


```python
from sklearn.svm import SVC

# 初始化 SVM 分类器
model_svm = SVC(kernel='linear', random_state=42)

# 训练模型
model_svm.fit(X_train, y_train)

# 预测
y_pred_svm = model_svm.predict(X_test)

# 评估模型
accuracy_svm = accuracy_score(y_test, y_pred_svm)
print(f"SVM Accuracy: {accuracy_svm:.4f}")
```

## 评估模型并优化


```python
from sklearn.metrics import classification_report, confusion_matrix

# 混淆矩阵
cm = confusion_matrix(y_test, y_pred_dt)
print("Confusion Matrix (Decision Tree):")
print(cm)

# 精度、召回率、F1 分数
report = classification_report(y_test, y_pred_dt)
print("Classification Report (Decision Tree):")
print(report)
```


```python
from sklearn.model_selection import GridSearchCV

# 定义决策树的参数网格
param_grid = {
    'max_depth': [3, 5, 10, None],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4]
}

# 初始化 GridSearchCV
grid_search = GridSearchCV(estimator=DecisionTreeClassifier(random_state=42), param_grid=param_grid, cv=5)

# 训练网格搜索
grid_search.fit(X_train, y_train)

# 获取最佳参数和最佳模型
print("Best Parameters:", grid_search.best_params_)
best_model = grid_search.best_estimator_

# 预测和评估
y_pred_optimized = best_model.predict(X_test)
accuracy_optimized = accuracy_score(y_test, y_pred_optimized)
print(f"Optimized Decision Tree Accuracy: {accuracy_optimized:.4f}")
```


```python
from sklearn.model_selection import cross_val_score

# 进行 5 折交叉验证
cross_val_scores = cross_val_score(best_model, X_scaled, y, cv=5)
print(f"Cross-validation Scores: {cross_val_scores}")
print(f"Mean CV Accuracy: {cross_val_scores.mean():.4f}")
```

## 完整代码


```python
# 导入必要的库
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split, GridSearchCV, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

# 1. 数据加载
# 加载鸢尾花数据集
data = load_iris()

# 转换为 DataFrame 方便查看
df = pd.DataFrame(data.data, columns=data.feature_names)
df['target'] = data.target
df['species'] = df['target'].apply(lambda x: data.target_names[x])

# 查看前几行数据
print("数据预览：")
print(df.head())

# 2. 数据可视化
# 绘制特征之间的关系
sns.pairplot(df, hue="species")
plt.show()

# 绘制热力图查看特征之间的相关性
correlation_matrix = df.drop(columns=['target', 'species']).corr()
sns.heatmap(correlation_matrix, annot=True, cmap="coolwarm", fmt=".2f")
plt.title("Correlation Heatmap")
plt.show()

# 3. 特征选择与数据预处理
# 提取特征和标签
X = df.drop(columns=['target', 'species'])
y = df['target']

# 数据标准化
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# 4. 建立分类模型
# 划分数据集
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)

# 使用决策树分类器
model_dt = DecisionTreeClassifier(random_state=42)
model_dt.fit(X_train, y_train)

# 预测
y_pred_dt = model_dt.predict(X_test)

# 输出决策树的准确率
accuracy_dt = accuracy_score(y_test, y_pred_dt)
print(f"Decision Tree Accuracy: {accuracy_dt:.4f}")

# 使用支持向量机（SVM）分类器
model_svm = SVC(kernel='linear', random_state=42)
model_svm.fit(X_train, y_train)

# 预测
y_pred_svm = model_svm.predict(X_test)

# 输出SVM的准确率
accuracy_svm = accuracy_score(y_test, y_pred_svm)
print(f"SVM Accuracy: {accuracy_svm:.4f}")

# 5. 模型评估
# 决策树模型评估
print("\nDecision Tree Classification Report:")
print(classification_report(y_test, y_pred_dt))

print("\nDecision Tree Confusion Matrix:")
print(confusion_matrix(y_test, y_pred_dt))

# SVM模型评估
print("\nSVM Classification Report:")
print(classification_report(y_test, y_pred_svm))

print("\nSVM Confusion Matrix:")
print(confusion_matrix(y_test, y_pred_svm))

# 6. 网格搜索调优
# 定义决策树的参数网格
param_grid = {
    'max_depth': [3, 5, 10, None],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4]
}

# 初始化 GridSearchCV
grid_search = GridSearchCV(estimator=DecisionTreeClassifier(random_state=42), param_grid=param_grid, cv=5)
grid_search.fit(X_train, y_train)

# 获取最佳参数和最佳模型
print("\nBest Parameters from GridSearchCV (Decision Tree):")
print(grid_search.best_params_)

# 使用最佳模型进行预测
best_model = grid_search.best_estimator_
y_pred_optimized = best_model.predict(X_test)

# 输出优化后的决策树准确率
accuracy_optimized = accuracy_score(y_test, y_pred_optimized)
print(f"Optimized Decision Tree Accuracy: {accuracy_optimized:.4f}")

# 7. 交叉验证
# 进行 5 折交叉验证
cross_val_scores = cross_val_score(best_model, X_scaled, y, cv=5)
print("\nCross-validation Scores (Optimized Decision Tree):")
print(cross_val_scores)
print(f"Mean CV Accuracy: {cross_val_scores.mean():.4f}")
```

# 房价预测


```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split, GridSearchCV
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# 模拟数据：包含房屋的面积、房间数、楼层、建造年份、位置（类别变量），以及房价（目标变量）
data = {
    'area': [70, 85, 100, 120, 60, 150, 200, 80, 95, 110],
    'rooms': [2, 3, 3, 4, 2, 5, 6, 3, 3, 4],
    'floor': [5, 2, 8, 10, 3, 15, 18, 7, 9, 11],
    'year_built': [2005, 2010, 2012, 2015, 2000, 2018, 2020, 2008, 2011, 2016],
    'location': ['Chaoyang', 'Haidian', 'Chaoyang', 'Dongcheng', 'Fengtai', 'Haidian', 'Chaoyang', 'Fengtai', 'Dongcheng', 'Haidian'],
    'price': [5000000, 6000000, 6500000, 7000000, 4500000, 10000000, 12000000, 5500000, 6200000, 7500000]  # 房价（目标变量）
}

# 创建 DataFrame
df = pd.DataFrame(data)

# 查看数据
print("数据预览：")
print(df.head())

# 特征选择
X = df[['area', 'rooms', 'floor', 'year_built', 'location']]  # 特征数据
y = df['price']  # 目标变量

# 划分训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 数据预处理：数值特征标准化、类别特征 One-Hot 编码
numeric_features = ['area', 'rooms', 'floor', 'year_built']
categorical_features = ['location']

# 数值特征预处理：标准化
numeric_transformer = Pipeline(steps=[
    ('scaler', StandardScaler())
])

# 类别特征预处理：One-Hot 编码，设置 handle_unknown='ignore'
categorical_transformer = Pipeline(steps=[
    ('onehot', OneHotEncoder(handle_unknown='ignore'))  
    # handle_unknown='ignore'：如果测试集出现训练集中未见的类别，不会报错，而是将该样本的所有独热编码列设为0（避免预处理失败）
])

# 合并数值和类别特征的处理步骤
preprocessor = ColumnTransformer(
    transformers=[ #transformers：定义列名和对应的预处理管道。格式：(名称, 转换器, 列名列表)
        ('num', numeric_transformer, numeric_features),
        ('cat', categorical_transformer, categorical_features)
    ]
)

# 3. 建立模型
# 使用线性回归模型，结合数据预处理步骤
model_pipeline = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('regressor', LinearRegression())
])

# 训练模型
model_pipeline.fit(X_train, y_train)

# 进行预测
y_pred = model_pipeline.predict(X_test)

# 输出预测结果
print("\n预测结果：")
print(y_pred)

# 4. 模型评估：计算均方误差（MSE）和 R² 决定系数
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print("\n模型评估：")
print(f"均方误差 (MSE): {mse:.2f}")
print(f"决定系数 (R²): {r2:.2f}")

# 5. 模型优化：使用网格搜索调整超参数
# 对线性回归的超参数进行调优（仅调整 'fit_intercept'）
param_grid = {
    'regressor__fit_intercept': [True, False],  # 是否拟合截距
}

grid_search = GridSearchCV(model_pipeline, param_grid, cv=5, scoring='neg_mean_squared_error', verbose=1)
grid_search.fit(X_train, y_train)

# 输出最佳参数和结果
print("\n最佳参数：")
print(grid_search.best_params_)

# 使用最佳模型进行预测
best_model = grid_search.best_estimator_
y_pred_optimized = best_model.predict(X_test)

# 输出优化后的评估结果
mse_opt = mean_squared_error(y_test, y_pred_optimized)
r2_opt = r2_score(y_test, y_pred_optimized)

print("\n优化后的模型评估：")
print(f"均方误差 (MSE): {mse_opt:.2f}")
print(f"决定系数 (R²): {r2_opt:.2f}")
```

# ===

# 1 主要用法

**建模流程**

| 符号    | 代表含义 | 符号    | 代表含义   |
|---------|----------|---------|------------|
| X_train | 训练数据 | y_train | 训练集标签 |
| X_test  | 测试数据 | y_test  | 测试集标签 |
| X       | 完整数据 | y       | 数据标签   |
|         |          | y_pred  | 预测标签   |

1. **导入工具包**
    ```py
    from sklearn import datasets, preprocessing  
    #导入数据集，数据预处理库  
    from sklearn.model_selection import train_test_split    
    #从模型选择库导入数据切分包  
    from sklearn.linear_model import LinearRegression    
    #从线性模型库导入线性回归包  
    from sklearn.metrics import r2_score  
    #从评价指标库导入R2评价指标  
    ```

2. **导入数据集**
    ```py
    #导入内置的鸢尾花数据
    from sklearn.datasets import load_iris

    iris = load_iris()
    #定义数据、标签
    X = iris.data
    y = iris.target
    ```

**自带数据集**

| 数据集名称               | 描述           | 类型       | 维度           |
|--------------------------|----------------|------------|----------------|
| load_boston              | Boston房屋价格 | 回归       | 506\*13        |
| fetch_california_housing | 加州住房       | 回归       | 20640\*9       |
| load_diabetes            | 糖尿病         | 回归       | 442\*10        |
| load_digits              | 手写字         | 分类       | 1797\*64       |
| load_breast_cancer       | 乳腺癌         | 分类、聚类 | (357+212)\*30  |
| load_iris                | 鸢尾花         | 分类、聚类 | (50\*3)\*4     |
| load_wine                | 葡萄酒         | 分类       | (59+71+48)\*13 |
| load_linnerud            | 体能训练       | 多分类     | 20             |

3. 数据划分

    机器学习的数据，可以划分为训练集、验证集和测试集，也可以划分为训练集和测试集。

    ```py
    from sklearn.model_selection import train_test_split

    X_train, X_test, y_train, y_test = train_test_split(X,y,random_state=12,stratify=y,test_size=0.3)
    #将完整数据集的70%作为训练集，30%作为测试集，
    #并使得测试集和训练集中各类别数据的比例与原始数据集比例一致(stratify分层策略)，另外可通过设置shuffle=True 提前打乱数据。
    ```

4. 数据变换
    ```py
    #使⽤Scikit-learn进⾏数据标准化
    from sklearn.preprocessing import StandardScaler

    #构建转换器实例
    scaler = StandardScaler( )

    #拟合及转换
    scaler.fit_transform(X_train)
    ```
klearn.preprocessing模块包含了数据变换的主要操作，数据变换的方法如下：

| 预处理操作           | 库名称             |
|----------------------|--------------------|
| 标准化               | StandardScaler     |
| 最小最大标准化       | MinMaxScaler       |
| One-Hot编码          | OneHotEncoder      |
| 归一化               | Normalizer         |
| 二值化(单个特征转换) | Binarizer          |
| 标签编码             | LabelEncoder       |
| 缺失值填补           | Imputer            |
| 多项式特征生成       | PolynomialFeatures |

5. 特征选择
    ```py
    #导入特征选择库
    from sklearn import feature_selection as fs
    #保留得分排名前k的特征(top k方式)
    fs.SelectKBest(score_func, k)
    #交叉验证特征选择
    fs.RFECV(estimator, scoring=“r2”)
    # 封装式(Wrapper)，结合交叉验证的递归特征消除法，自动选择最优特征个数：
    fs.SelectFromModel(estimator)
    ```

6. 监督学习算法-回归
    ```py
    #从线性模型库导入线性回归模型
    from sklearn.linear_model import LinearRegression
    # 构建模型实例
    lr = LinearRegression(normalize=True)
    # 训练模型
    lr.fit(X_train, y_train)
    # 作出预测
    y_pred = lr.predict(X_test)
    ```
常见的回归模型

| 回归模型名称   | 库名称                     |
|----------------|----------------------------|
| 线性回归       | LinearRegression           |
| 岭回归         | Ridge                      |
| LASSO回归      | LASSO                      |
| ElasticNet回归 | ElasticNet                 |
| 决策树回归     | tree.DecisionTreeRegressor |

7. 监督学习算法-分类
    ```py
    #从树模型库导入决策树
    from sklearn.tree import DecisionTreeClassifier
    #定义模型
    clf = DecisionTreeClassifier(max_depth=5)
    #训练模型
    clf.fit(X_train, y_train)
    #使用决策树分类算法解决二分类问题，得到的是类别
    y_pred = clf.predict(X_test)
    #y_prob 为每个样本预测为“0”和“1”类的概率
    y_prob = clf.predict_proba(X_test)
    ```
常见的分类模型

| 模型名称   | 库名称                               |
|------------|--------------------------------------|
| 逻辑回归   | linear model.LogisticRearession      |
| 支持向量机 | svm.SVC                              |
| 朴素贝叶斯 | naïve_bayes.GaussianNB               |
| KNN        | neighbors.NearestNeighbors           |
| 随机森林   | ensemble.RandomForestClassifier      |
| GBDT       | ensemble.GradientBoostingClassifier  |

8. 无监督学习算法-聚类算法
    ```py
    #从聚类模型库导入kmeans  
    from sklearn.cluster import KMeans  
    #构建聚类实例  
    kmeans = KMeans(n_clusters=3, random_state=0)  
    #拟合  
    kmeans.fit(X_train)  
    #预测  
    kmeans.predict(X_test) 
    ```
常见的聚类模型

| 模型名称 | 库名称                   |
|----------|--------------------------|
| K-means  | KMeans                   |
| DBSCAN   | DBSCAN                   |
| 层次聚类 | AgglomerativeClustering  |
| 谱聚类   | SpectralClustering       |

9. 降维算法  
    Scikit-learn中降维算法都被包括在模块decomposition中，sklearn.decomposition模块本质是一个矩阵分解模块。最常见的降维方法是PCA(主成分分析)。
    ```py
    #导入PCA库
    from sklearn.decomposition import PCA
    #设置主成分数量为3，n_components代表主成分数量
    pca = PCA(n_components=3)
    #训练模型
    pca.fit(X)
    #投影后各个特征维度的方差比例(这里是三个主成分)
    print(pca.explained_variance_ratio_)
    #投影后的特征维度的方差
    print(pca.explained_variance_)
    ```

10. 评价指标
    ```py
    #从评价指标库导入准确率
    from sklearn.metrics import accuracy_score
    #计算样本的准确率
    accuracy_score(y_test, y_pred)
    #对于测试集而言，大部分函数都必须包含真实值y_test和预测值y_pred
    ```

| 评价指标             | 库名称                | 使用范围 |
|----------------------|-----------------------|----------|
| 正确率               | accuracy_score        | 分类     |
| 精确率               | precision_score       | 分类     |
| F1 值                | f1_score              | 分类     |
| 对数损失             | log_loss              | 分类     |
| 混淆矩阵             | confusion_matrix      | 分类     |
| 含多种评价的分类报告 | classification_report | 分类     |
| 均方误差MSE          | mean_squared_error    | 回归     |
| 平均绝对误差MAE      | mean_absolute_error   | 回归     |
| 决定系数R2           | r2_score              | 回归     |

11. 交叉验证
    ```py
    #从模型选择库导入交叉验证分数  
    from sklearn.model_selection import cross_val_score    
    clf = DecisionTreeClassifier(max_depth=5)  
    #使用5折交叉验证对决策树模型进行评估，使用的评分函数为F1值  
    scores = cross_val_score(clf, X_train, y_train,cv=5, scoring='f1_weighted')
    ```

12. 超参数调优  
目前主要有 3种最流行的超参数调整技术：网格搜索、随机搜索和贝叶斯搜索
    ```py
    #从模型选择库导入网格搜索
    from sklearn.model_selection import GridSearchCV
    from sklearn import svm

    svc = svm.SVC()
    #把超参数集合作为字典
    params = {'kernel': ['linear', 'rbf'], 'C': [1, 10]}
    #进行网格搜索，使用了支持向量机分类器，并进行五折交叉验证
    grid_search = GridSearchCV(svc, params, cv=5)
    #模型训练
    grid_search.fit(X_train, y_train)
    #获取模型最优超参数组合
    grid_search.best_params_

    #从模型选择库导入随机搜索
    from sklearn.model_selection import RandomizedSearchCV
    from scipy.stats import randint

    svc = svm.SVC()
    #把超参数组合作为字典
    param_dist = {'kernel': ['linear', 'rbf'], 'C': randint(1, 20)}
    #进行随机搜索
    random_search = RandomizedSearchCV(svc, param_dist, n_iter=10)
    #模型训练
    random_search.fit(X_train, y_train)
    #获取最优超参数组合
    random_search.best_params_
    ```



# 2 数据预处理（清理，特征工程，可视化）

# 3 数据集划分与基本信息

### sklearn.model_selection.train_test_split

sklearn.model_selection.train_test_split(*arrays, test_size=None, train_size=None, random_state=None, shuffle=True, stratify=None)  
参数说明：  
  
arrays：可以是列表、numpy数组、scipy稀疏矩阵或pandas的数据框  
test_size：可以为浮点、整数或None，默认为None  
- 若为浮点时，表示测试集占总样本的百分比  
- 若为整数时，表示测试样本样本数  
- 若为None时，test size自动设置成0.25  
random_state：可以为整数、RandomState实例或None，默认为None  
- 若为None时，每次生成的数据都是随机，可能不一样  
- 若为整数时，每次生成的数据都相同  
stratify：可以为类似数组或None  
- 若为None时，划分出来的测试集或训练集中，其类标签的比例也是随机的  
- 若不为None时，划分出来的测试集或训练集中，其类标签的比例同输入的数组中类标签的比例相同，可以用于处理不均衡的数据集  


```py
# 示例：使用 Python 的 scikit-learn 库进行随机划分
from sklearn.model_selection import train_test_split

# 假设 X 是特征数据，y 是标签数据
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

print(f"训练集样本数：{len(X_train)}")
print(f"测试集样本数：{len(X_test)}")

# 分层抽样划分:如果数据集的类别分布不均衡（例如，90%是A类，10%是B类），简单的随机划分可能导致训练集和测试集中各类别的比例差异很大，影响评估的公平性。
# 示例：在分类问题中使用分层抽样
from sklearn.model_selection import train_test_split

# 假设 y 是分类标签
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42) # 按照标签 y 的类别分布来进行分层抽样。

# 检查划分后的类别比例
from collections import Counter
print("原始数据类别分布：", Counter(y))
print("训练集类别分布：", Counter(y_train))
print("测试集类别分布：", Counter(y_test))

# 时间序列数据划分:用前 80% 时间的数据作为训练集，后 20% 的数据作为测试集。
split_index = int(len(X) * 0.8) # 计算80%位置的索引

X_train, X_test = X[:split_index], X[split_index:]
y_train, y_test = y[:split_index], y[split_index:]

print(f"训练集时间范围：前 {split_index} 个样本")
print(f"测试集时间范围：后 {len(X) - split_index} 个样本")

# 三数据集划分：训练集、验证集、测试集
# 示例：先划分出训练+验证集 与 测试集，再从训练+验证集中划分出验证集
X_temp, X_test, y_temp, y_test = train_test_split(X, y, test_size=0.15, random_state=42) # 先分出15%作为最终测试集
X_train, X_val, y_train, y_val = train_test_split(X_temp, y_temp, test_size=0.176, random_state=42) # 从剩下的85%中分出约15%作为验证集

# 计算比例： 0.85 * 0.176 ≈ 0.15， 最终比例约为 70:15:15
print(f"训练集：{len(X_train)}， 验证集：{len(X_val)}， 测试集：{len(X_test)}")
```


### K折交叉验证
```py
# 示例：使用5折交叉验证评估模型
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()
scores = cross_val_score(model, X, y, cv=5) # cv=5 表示5折交叉验证

print(f"各折得分：{scores}")
print(f"平均得分：{scores.mean():.4f} (+/- {scores.std()*2:.4f})") # 输出平均分和标准差
```


# 4 错误率与精度&查准率、查全率与F1

>```py
># 真实标签/目标标签
>y_true = np.array([1, 0, 1, 1, 0, 1, 1, 0, 1, 0])
>
># 预测标签   
>y_pred = np.array([1, 1, 1, 1, 0, 1, 1, 1, 1, 0])  
>TP = sum((y_pred==1)==(y_pred==y_true))
>FP = sum((y_pred==1)==(y_pred!=y_true))
>FN = sum((y_pred==0)==(y_pred!=y_true))
>TN = sum((y_pred==0)==(y_pred==y_true))
># 精度/准确率(accuracy)  
>accuracy = sum(y_true==y_pred)/len(y_true)
># 查准率(precision)  
>precision = TP / (TP + FP)
># 查全率/召回率(recall)  
>recall = TP / (TP + FN)
># F1  
>f1_score = 2 * precision * recall / (precision + recall)
>
># 也可使用sklearn库计算精度、查准率、查全率与F1:
># 精度/准确率(accuracy)  
>sklearn.metrics.accuracy_score(y_true, y_pred, *, normalize=True, sample_weight=None)
># 查准率(precision)  
>sklearn.metrics.precision_score(y_true, y_pred, *, labels=None, pos_label=1, average='binary', sample_weight=None, zero_division='warn')
># 查全率/召回率(recall)  
>sklearn.metrics.recall_score(y_true, y_pred, *, labels=None, pos_label=1, average='binary', sample_weight=None, zero_division='warn')
># F1  
>sklearn.metrics.f1_score(y_true, y_pred, *, labels=None, pos_label=1, average='binary', sample_weight=None, zero_division='warn')
># 参数含义请参考：https://scikit-learn.org
>```



```python
import numpy as np


ndarray = np.ndarray


def task(y_true: ndarray, y_pred: ndarray):
    
    '''
    二分类任务,正标签为1,负标签为0
    y_true: 数组1*n, 真实标签
    y_pred: 数组1*n, 预测标签
    '''

    TP = sum((y_pred==1)==(y_pred==y_true))
    FP = sum((y_pred==1)==(y_pred!=y_true))
    FN = sum((y_pred==0)==(y_pred!=y_true))
    TN = sum((y_pred==0)==(y_pred==y_true))
    
    precision = TP / (TP + FP)
    
    '''
    任务描述：根据公式实现查全率(recall)和F1
    '''
    ########## Begin ##########
    recall = TP / (TP + FN)
    f1_score = 2 * precision * recall / (precision + recall)

    ########## End ##########
    
    return precision, recall, f1_score

```

# 5 MSE
均方误差 - 适用于回归问题（预测连续值，如房价、温度）

均方误差计算的是所有样本的预测值与真实值之差的平方的平均值


```python
import numpy as np

# 假设我们有 5 个样本的真实值和预测值
y_true = np.array([3, -0.5, 2, 7, 4])      # 真实值
y_pred = np.array([2.5, 0.0, 2, 8, 5])     # 预测值

# 手动计算 MSE
n = len(y_true)
squared_errors = (y_true - y_pred) ** 2    # 计算每个样本的平方误差
mse_manual = np.sum(squared_errors) / n    # 求和并取平均
print(f"手动计算的 MSE: {mse_manual}")

# 使用 sklearn 库函数验证
from sklearn.metrics import mean_squared_error
mse_sklearn = mean_squared_error(y_true, y_pred)
print(f"Sklearn 计算的 MSE: {mse_sklearn}")
```

# 6 过拟合、欠拟合、偏差与方差

# 线性回归

## LinearRegression()

LinearRegression的构造函数中有两个常用的参数可以设置：  
fit_intercept：是否有截据，如果没有则直线过原点，默认为Ture。  
normalize：    是否将数据归一化,默认为False。  

LinearRegression类中的fit函数用于训练模型，fit函数有两个向量输入：  
X：大小为`样本数量*特征数量`的ndarray，存放训练样本  
Y：值为整型，大小为`样本数量`的ndarray，存放训练样本的标签值(目标)  

LinearRegression类中的predict函数用于预测，返回预测值，predict函数有一个向量输入：  
X：大小为`样本数量*特征数量`的ndarray，存放预测样本  

LinearRegression的使用代码如下：  
lr = LinearRegression()  
lr.fit(X_train, Y_train)  
predict = lr.predict(X_test)  


```python
import pandas as pd
from sklearn.linear_model import LinearRegression

# 获取已经划分好的训练数据和标签
train_data = pd.read_csv('./step3/train_data.csv')
train_label = pd.read_csv('./step3/train_label.csv')['target']

# 获取已经划分好的测试数据
test_data = pd.read_csv('./step3/test_data.csv')

# 初始化线性回归模型
lr = LinearRegression(fit_intercept=True, normalize=False)  

# 训练模型
lr.fit(train_data, train_label)

# 对测试集进行预测
predict = lr.predict(test_data)

# 将预测结果保存到 CSV 文件中
result = pd.DataFrame(predict, columns=['result'])
result.to_csv('./step3/result.csv', index=False)
# pd.DataFrame() 是Pandas库中用于创建DataFrame对象的函数。DataFrame是Pandas中的一种数据结构，它以表格形式存储数据，类似于Excel中的工作表或SQL数据库中的表。
# columns=['result'] 是一个参数，用于指定DataFrame中列的名称
# to_csv() 是DataFrame对象的一个方法，用于将DataFrame的内容保存到一个CSV文件中
# index=False 是一个参数，用于指定是否将DataFrame的索引（行标签）保存到CSV文件中。index=False，意味着不保存


```

# 逻辑回归

逻辑回归是通过回归的思想来解决二分类问题的算法。

sigmoid函数的公式为：
σ(t)=1/(1+e^−t)

numpy.exp()函数可以实现 e 的幂运算


```python
import numpy as np
def sigmoid(t):
    '''
    完成sigmoid函数计算
    t: 负无穷到正无穷的实数
    return: 转换后的概率值
    可以考虑使用np.exp()函数
    '''
    #********** Begin **********#
    t=1/(1+np.exp(-t))
    return t
    #********** End **********#
```

## LogisticRegression()

LogisticRegression可以实现多分类。LogisticRegression的构造函数中有三个常用的参数可以设置：  
solver：{'newton-cg' ,  'lbfgs',  'liblinear',  'sag',  'saga'}， 分别为几种优化算法。默认为liblinear；  
C：正则化系数的倒数，默认为 1.0 ，越小代表正则化越强；  
max_iter：最大训练轮数，默认为 100 。  

和sklearn中其他分类器一样，LogisticRegression类中的fit函数用于训练模型，fit函数有两个向量输入：  
X：大小为 `样本数量*特征数量` 的ndarray，存放训练样本；  
Y：值为整型，大小为 `样本数量` 的ndarray，存放训练样本的分类标签。  

LogisticRegression类中的predict函数用于预测，返回预测标签，predict函数有一个向量输入：  
X：大小为`样本数量*特征数量`的ndarray，存放预测样本。  

LogisticRegression的使用代码如下：  
logreg = LogisticRegression(solver='lbfgs',max_iter =10,C=10)  
logreg.fit(X_train, Y_train)  
result = logreg.predict(X_test)  

## 参数选择

Solver 选择：
liblinear：适用于小数据集，特别是当特征是稀疏的（即大部分特征值为零）时。它也支持 L1 正则化。
lbfgs、newton-cg 和 sag：这些求解器适用于大数据集，并且支持 L2 正则化。
lbfgs 是一个优秀的通用求解器，特别是对于 L2 惩罚和小数据集。
newton-cg 是基于牛顿法的求解器，适用于大数据集，但可能需要更多的内存。
sag 和 saga 是基于随机平均梯度的求解器，适用于大数据集和在线学习场景。

C 参数调整：
C 是正则化强度的倒数。较小的 C 值指定了更强的正则化。
如果模型过拟合（即在训练数据上表现良好，但在测试数据上表现不佳），尝试减小 C 值以增加正则化强度。
如果模型欠拟合（即在训练数据和测试数据上表现都不佳），尝试增加 C 值以减少正则化强度。
可以通过交叉验证来找到最佳的 C 值。

max_iter 参数调整：
max_iter 是求解器的最大迭代次数。
如果模型在达到最大迭代次数之前还没有收敛，可以尝试增加 max_iter 的值。
一般来说，对于大数据集和复杂的模型，可能需要更多的迭代次数来确保收敛。
但是，增加迭代次数会增加计算成本和时间。

## 手写图像识别


```python
from sklearn.linear_model import LogisticRegression

def digit_predict(train_image, train_label, test_image):
    '''
    实现功能：训练模型并输出预测结果
    :param train_sample: 包含多条训练样本的样本集,类型为ndarray,shape为[-1, 8, 8]
    :param train_label: 包含多条训练样本标签的标签集,类型为ndarray
    :param test_sample: 包含多条测试样本的测试集,类型为ndarry
    :return: test_sample对应的预测标签
    '''

    #************* Begin ************#
    #LogisticRegression 需要二维特征矩阵作为输入
    train_image_reshaped = train_image.reshape(-1, 64)
    test_image_reshaped = test_image.reshape(-1, 64)
    # 将训练集和测试集的图像数据从三维展平为二维
    # 形状从 [-1, 8, 8] 变为 [-1, 64]
    logreg = LogisticRegression(solver='lbfgs',max_iter =200,C=3)
    logreg.fit(train_image_reshaped, train_label)
    result = logreg.predict(test_image_reshaped)
    return result
    #************* End **************#
```

# 决策树

## DecisionTreeClassifier()
有两个常用的参数可以设置：  
criterion:划分节点时用到的指标。有gini（基尼系数）,entropy(信息增益)。若不设置，默认为gini  
max_depth:决策树的最大深度，如果发现模型已经出现过拟合，可以尝试将该参数调小。若不设置，默认为None  

事件越确定基尼系数越低，越模棱两可基尼系数就越高。所以基尼系数与信息熵类似，不确定性越高，基尼系数越高    

DecisionTreeClassifier类中的fit函数用于训练模型，fit函数有两个向量输入：  
X：大小为`样本数量*特征数量`的ndarray，存放训练样本  
Y：值为整型，大小为`样本数量`的ndarray，存放训练样本的分类标签  

DecisionTreeClassifier类中的predict函数用于预测，返回预测标签，predict函数有一个向量输入：  
X：大小为`样本数量*特征数量`的ndarray，存放预测样本  

DecisionTreeClassifier的使用代码如下：  
clf = tree.DecisionTreeClassifier()  
clf.fit(X_train, Y_train)  
result = clf.predict(X_test)   


```python
from sklearn.tree import DecisionTreeClassifier
from sklearn import datasets

#加载鸢尾花数据集
iris = datasets.load_iris()
#X表示特征,y表示标签
X = iris.data
y = iris.target

def iris_predict(train_sample, train_label, test_sample):
    '''
    实现功能:1.训练模型 2.预测
    :param train_sample: 包含多条训练样本的样本集,类型为ndarray
    :param train_label: 包含多条训练样本标签的标签集,类型为ndarray
    :param test_sample: 包含多条测试样本的测试集,类型为ndarry
    :return: test_sample对应的预测标签
    '''
    
    # ************* Begin ************#
    clf = DecisionTreeClassifier(criterion='entropy', max_depth=3)
    clf.fit(train_sample, train_label)
    result = clf.predict(test_sample)
    return result
    # ************* End **************#
```

## 计算原理


```python
import numpy as np
from sklearn import datasets
from collections import Counter


# 划分函数
def split(x,y,d,value):
    # x: 数据集的特征矩阵
    # y: 数据集的标签向量
    # d: 划分属性的索引，表示根据哪个特征进行划分。
    # 注意这里的索引是从0开始的，x[:,d]表示取所有样本的第d+1个特征
    index_a=(x[:,d]<=value)
    # 生成一个布尔向量，其中每个元素对应于x中的一行（一个样本），如果第d+1个特征的值小于等于value，则对应位置为True，否则为False
    index_b=(x[:,d]>value)
    # 生成另一个布尔向量，与index_a相反，如果第d+1个特征的值大于value，则对应位置为True，否则为False
    return x[index_a],x[index_b],y[index_a],y[index_b]
    # x[index_a]:根据index_a布尔向量，从x中选取满足条件(第d+1个特征的值小于等于value)的样本
    # x[index_b]:根据index_b布尔向量，从x中选取不满足条件（第d+1个特征的值大于value）的样本
    # y[index_a]:根据index_a布尔向量，从y中选取与子集A对应的标签
    # y[index_b]:根据index_b布尔向量，从y中选取与子集B对应的标签



# 信息熵的计算
def entropy(y):
    # 确保输入是numpy数组
    y = np.array(y)
    # 计算每个类别的频率
    unique_y, counts = np.unique(y, return_counts=True)
    #unique_y 包含了 y 数组中的唯一值（即类别标签），而 counts 数组则包含了与 unique_y 中每个标签相对应的计数，即该标签在 y 数组中出现的次数。
    pro = counts / len(y)
    # 计算信息熵
    res = np.sum(-pro * np.log(pro))
    return res



# 计算最优划分属性和值的函数
def try_spit(x,y):
    # x:一个NumPy数组
    # y:：一个一维数组，包含与 x 中每个样本对应的标签或目标值
    best_entropy=float("inf")
    # 初始化 best_entropy 为正无穷大，表示开始时还没有找到任何分割点
    best_d,best_v=-1,-1
    # 初始化 best_d 和 best_v 为 -1，表示还没有确定最佳分割特征和分割值
    for d in range(x.shape[1]):
        sorted_index=np.argsort(x[:,d])
        # 对该特征列的值进行排序，并获取排序后的索引
        for i in range(1,len(x)):
            if x[sorted_index[i-1],d] != x[sorted_index[i],d]:
                v=(x[sorted_index[i-1],d]+x[sorted_index[i],d])/2
                # 遍历排序后的索引，并通过索引访问特征值，尝试在每个不同的特征值之间找到最佳分割点。如果当前位置与前一个位置的特征值不同，则计算这两个值的中点作为候选分割值 v。
                x_l,x_r,y_l,y_r=split(x,y,d,v)
                e=entropy(y_l)+entropy(y_r)
                # 计算分割后的熵 e，即左半部分和右半部分标签的熵之和
                if e<best_entropy:
                    best_entropy,best_d,best_v=e,d,v
                    # 如果当前分割的熵小于 best_entropy，则更新 best_entropy、best_d 和 best_v 为当前分割的熵、特征和分割值。
    return best_entropy,best_d,best_v
    # best_entropy: 分割后的最小熵值。
    # best_d: 最佳分割特征的索引。
    # best_v: 最佳分割点的值



# 加载数据(鸢尾花)
d=datasets.load_iris()
x=d.data[:,2:] #只选择了数据集中的最后两个特征
y=d.target # 标签
# 计算出最优划分属性和最优值
best_entropy=try_spit(x,y)[0]
best_d=try_spit(x,y)[1]
best_v=try_spit(x,y)[2]
# 使用最优划分属性和值进行划分
x_l,x_r,y_l,y_r=split(x,y,best_d,best_v)
# 打印结果
print("叶子结点的熵值：")
print(entropy(y_l))
print("分支结点的熵值：")
print(entropy(y_r))
```

# Autograd

在训练一个神经网络时，梯度的计算是一个关键的步骤，它为神经网络的优化提供了关键数据  
但是在面临复杂神经网络的时候导数的计算就成为一个难题，要求人们解出复杂、高维的方程是不现实的  
这就是自动微分出现的原因，当前最流行的深度学习框架如 PyTorch、Tensorflow 等都提供了自动微分的支持，让人们只需要很少的工作就能自动计算出复杂函数的梯度  

## Pytorch 中的 Autograd

Tensor(张量) 是 PyTorch 实现多维数组计算和自动微分的关键数据结构  
当设置 .requires_grad = True 之后，在其上进行的各种操作就会被记录下来，用于后续的梯度计算，其内部实现机制被称为动态计算图(dynamic computation graph)   

autograd 机制能够记录作用于 Tensor 上的所有操作，生成一个动态计算图。图的叶子节点是输入的数据，根节点是输出的结果   
当在根节点调用 .backward() 的时候就会从根到叶应用链式法则计算梯度  
默认情况下，只有 .requires_grad 和 is_leaf 两个属性都为 True 的节点才会被计算导数，并存储到 grad 中  

### requires_grad属性

requires_grad 是 PyTorch 中Tensor的一个属性，用于指示是否需要对张量进行梯度计算  
requires_grad 属性默认为 False，默认是不需要求导的  
requires_grad=True：表示需要对这个张量进行梯度计算，且所有依赖它的节点 requires_grad 也会是 True  

### backward函数

backward() 函数是 PyTorch 中用于执行反向传播的关键函数，在需要被求导的节点上调用 backward 函数会计算梯度值到相应的节点上  
backward 需要一个重要的参数 grad_tensor，但如果节点只含有一个标量值，这个参数就可以省略  

backward 函数本身没有返回值，它计算出来的梯度存放在叶子节点的 grad 属性中  
PyTorch 文档中提到，如果 grad 属性不为空，新计算出来的梯度值会直接加到旧值上面  

为什么不直接覆盖旧的结果呢？这是因为有些 Tensor 可能有多个输出，那么就需要调用多个 backward  
叠加的处理方式使得 backward 不需要考虑之前有没有被计算过导数，只需要加上去就行了，这使得设计变得更简单
因此我们用户在反向传播之前，常常需要用 zero_grad 函数对导数手动清零，确保计算出来的是正确的结果

### 示例

>```
>import torch
># 导入了 PyTorch 库，并将 torch.Tensor 赋值给 Tensor
>Tensor = torch.Tensor
># 这样做并不是必需的，可以直接使用 torch.Tensor，但这样写可能在某些情况下使代码更简洁
>
>def task(x: Tensor) -> Tensor:
>    # 定义了一个名为 task 的函数，它接受一个 Tensor 类型的参数 x，并返回一个 Tensor 类型的值。这个函数的目的是计算并返回输入张量 x 的梯度。
>
>    y = 2*x + 6
>
>    z = y * y * 3
>    # 将 y 的平方乘以 3，得到新的张量 z。注意，这里的乘法是逐元素的，不是矩阵乘法
>
>    out = torch.mean(3*z)
>    # 将 z 乘以 3，然后计算结果的均值，得到标量 out。torch.mean 函数会计算张量中所有元素的平均值
>    
>    out.backward() #计算梯度
>    # 自动微分的核心部分。它调用 out 的 .backward() 方法，触发反向传播过程。
>    # 在反向传播过程中，PyTorch 会沿着计算图从 out 开始，逆向计算每个节点的梯度，并将梯度存储在各个张量的 .grad 属性中。
>
>    result = x.grad
>    # 从 x 的 .grad 属性中读取梯度值，并将其存储在 result 中
>    # x.grad 将包含 x 对 out 的梯度，即  ∂x/∂out
>    return result
>```


## 静态图动态图设计

目前神经网络框架分为静态图框架和动态图框架，PyTorch 和 TensorFlow、Caffe 等框架最大的区别就是他们拥有不同的计算图表现形式  
TensorFlow 使用静态图，这意味着我们先定义计算图，然后不断使用它，而在 PyTorch 中，每次都会重新构建一个新的计算图  

动态图比较方便 debug，使用者能够用任何他们喜欢的方式进行 debug，同时非常直观  
而静态图是通过先定义后运行的方式，之后再次运行的时候就不再需要重新构建计算图，所以速度会比动态图更快  

动态图：在计算的时候，就会把计算过程动态图存储起来。每次前向过程都会重新建立一个新图  
静态图：静态图需要预先定义好运算规则流程，然后把运算流程存储下来  

动态图：运算与搭建同时进行；灵活，易调节  
静态图：先搭建图，后运算；高效，不灵活  

∂w/∂y= ∂w/∂a * ∂a/∂y + ∂w/∂b *　∂b/∂y =2×w+x+1=5  

>```
>w = torch.tensor([1.],requires_grad = True)
>x = torch.tensor([2.],requires_grad = True)
>a = w+x
>b = w+1
>y = a*b
>y.backward()
>print(w.grad)
>
>输出：
>tensor([5.])
>```

为了减少内存，在反向传播结束之后，非叶子节点的梯度会被释放掉  

>```
>w = torch.tensor([1.],requires_grad = True)
>x = torch.tensor([2.],requires_grad = True)
>a = w+x
>b = w+1
>y = a*b
>y.backward()
>print(w.is_leaf,x.is_leaf,a.is_leaf,b.is_leaf,y.is_leaf)
>print(w.grad,x.grad,a.grad,b.grad,y.grad)
>
>输出：
>True True False False False
>tensor([5.]) tensor([2.]) None None None
>```
可以看到只有 x 和 w 是叶子节点，然后反向传播计算完梯度后(.backward() 之后)，只有叶子节点的梯度保存下来了  
也可以通过 .retain_grad() 来保留非任意节点的梯度值  

>```
>w = torch.tensor([1.],requires_grad = True)
>x = torch.tensor([2.],requires_grad = True)
>a = w+x
>a.retain_grad()
>b = w+1
>y = a*b
>y.backward()
>print(w.is_leaf,x.is_leaf,a.is_leaf,b.is_leaf,y.is_leaf)
>print(w.grad,x.grad,a.grad,b.grad,y.grad)
>
>输出：
>True True False False False
>tensor([5.]) tensor([2.]) tensor([2.]) None None
>```

torch.tensor 有一个属性 grad_fn,grad_fn 的作用是记录创建该张量时所用的函数，这个属性反向传播的时候会用到  
例如在上面的例子中，y.grad_fn=MulBackward0，表示 y 是通过乘法得到的,所以求导的时候就是用乘法的求导法则  
同样的，a.grad=AddBackward0 表示 a 是通过加法得到的，使用加法的求导法则  

>```
>w = torch.tensor([1.],requires_grad = True)
>x = torch.tensor([2.],requires_grad = True)
>a = w+x
>a.retain_grad()
>b = w+1
>y = a*b
>y.backward()
>print(y.grad_fn)
>print(a.grad_fn)
>print(w.grad_fn)
>
>输出：
><MulBackward0 object at 0x7f95016326d8>
><AddBackward0 object at 0x7f96b832d3c8>
>None
>```

## 正向反向传播

正向传播（forward propagation）是指对神经网络沿着从输入层到输出层的顺序，依次计算并存储模型的中间变量（包括输出）  
反向传播（back-propagation）指的是计算神经网络参数梯度的方法  
总的来说，反向传播依据微积分中的链式法则，沿着从输出层到输入层的顺序，依次计算并存储目标函数有关神经网络各层的中间变量以及参数的梯度  

### 示例

使用神经网络拟合曲线：y=x^2−2x+3，给定 x 的范围为 (0,1)。为了简便起见，该神经网络不加入正则项。

编程示例

数据：

>```
>x_train = np.array([[3.3], [4.4], [5.5], [6.71], [6.93], [4.168],
>                    [9.779], [6.182], [7.59], [2.167], [7.042],
>                    [10.791], [5.313], [7.997], [3.1]], dtype=np.float32)
>y_train = np.array([[1.7], [2.76], [2.09], [3.19], [1.694], [1.573],
>                    [3.366], [2.596], [2.53], [1.221], [2.827],
>                    [3.465], [1.65], [2.904], [1.3]], dtype=np.float32)
>x_train = torch.from_numpy(x_train)
>y_train = torch.from_numpy(y_train)
>```
使用 pytorch 搭建网络结构，代码如下：

>```
># Linear Regression Model
>class LinearRegression(nn.Module):
>    def __init__(self):
>        super(LinearRegression, self).__init__()
>        self.linear = nn.Linear(1, 1)  # input and output is 1 dimension
>    def forward(self, x):
>        out = self.linear(x)
>        return out
>```
训练网络参数，代码如下：

>```
>model = LinearRegression()
># 定义loss和优化函数
>criterion = nn.MSELoss()
>optimizer = optim.SGD(model.parameters(), lr=1e-4)
>num_epochs = 2000
>for epoch in range(num_epochs):
>    inputs = Variable(x_train)
>    target = Variable(y_train)
>    # 正向传播
>    out = model(inputs)
>    loss = criterion(out, target)
>    # 反向传播
>    optimizer.zero_grad()
>    loss.backward()
>    # 更新参数
>    optimizer.step()
>    if (epoch+1) % 20 == 0:
>        print('Epoch[{}/{}], loss: {:.6f}'
>            .format(epoch+1, num_epochs, loss.data))
>```

>```
>import torch
>from torch import nn, optim
>from torch.autograd import Variable
>import numpy as np
>
># 训练数据
>x_train = np.array([[3.3], [4.4], [5.5], [6.71], [6.93], [4.168],
>                    [9.779], [6.182], [7.59], [2.167], [7.042],
>                    [10.791], [5.313], [7.997], [3.1]], dtype=np.float32)
>
>y_train = np.array([[1.7], [2.76], [2.09], [3.19], [1.694], [1.573],
>                    [3.366], [2.596], [2.53], [1.221], [2.827],
>                    [3.465], [1.65], [2.904], [1.3]], dtype=np.float32)
>
># 将numpy数组转换为torch张量
>x_train = torch.from_numpy(x_train)
>y_train = torch.from_numpy(y_train)
>
># Linear Regression Model
>class LinearRegression(nn.Module):
>    """
>    线性回归模型类
>    """
>    def __init__(self):
>        super(LinearRegression, self).__init__()
>        self.linear = nn.Linear(1, 1)  # input and output is 1 dimension
>
>    def forward(self, x):
>        """
>        前向传播函数
>        参数:
>            x: 输入数据
>        返回:
>            out: 线性回归的输出
>        """
>        out = self.linear(x)
>        return out
>
>
>model = LinearRegression()
># 定义loss和优化函数
>criterion = nn.MSELoss()
>optimizer = optim.SGD(model.parameters(), lr=1e-4)
>
>def train():
>    """
>    训练函数
>    """
>    # 开始训练
>    num_epochs = 2000
>    for epoch in range(num_epochs):
>        inputs = Variable(x_train)
>        target = Variable(y_train)
>
>        # 正向传播
>        ########## Begin ##########
>        out = model(inputs)
>        ########## End ##########
>        
>        loss = criterion(out, target)
>        # 反向传播
>        optimizer.zero_grad()
>        ########## Begin ##########
>        loss.backward()
>        ########## End ##########
>
>        optimizer.step()
>
>        if (epoch+1) % 20 == 0:
>            print('Epoch[{}/{}], loss: {:.6f}'
>                .format(epoch+1, num_epochs, loss.data))
>    
>    return loss.data
>```

## 损失函数

一般来说，我们在进行机器学习任务时，使用的每一个算法都有一个目标函数，算法便是对这个目标函数进行优化  
特别是在分类或者回归任务中，便是使用损失函数(Loss Function)作为其目标函数，又称为代价函数(Cost Function)  

### 常见的损失函数
损失函数是用来评价模型的预测值与真实值的不一致程度，它是一个非负实值函数。通常使用 L(Y,f(x)) 来表示，损失函数越小，模型的性能就越好

- Zero-one Loss (0-1 损失)
    如果预测值与目标值不相等，那么为 1，否则为 0  
- Perceptron Loss(感知损失)

- Hinge Loss (铰链损失)
    如在 SVM 中解决几何间隔最大化问题  
- Cross Entropy (交叉熵损失函数)
    使用似然函数最大化时，其形式是进行连乘，但是为了便于处理，一般会套上 log，这样便可以将连乘转化为求和，由于 log 函数是单调递增函数，因此不会改变优化结果  
    因此 log 类型的损失函数也是一种常见的损失函数，如在 LR(Logistic Regression, 逻辑回归)中使用交叉熵(Cross Entropy)作为其损失函数 
- Square Loss (平方误差损失) 
    常用于回归中，若加和再求平均即 MSE

### 示例

>```
>import torch
>y1 = torch.randn(3, 5, requires_grad=True)
>y2 = torch.randn(3, 5)
># 均方差误差（MSELoss）
>loss = torch.nn.MSELoss()
>output = loss(y1, y2)
>print(output)
>输出：
>MSELoss:  tensor(1.8335, grad_fn=<MseLossBackward>)
>```

# 支持向量机

fit() 方法：用于训练 SVM，具体参数已经在定义 SVC对象的时候给出了，这时候只需要给出数据集X和X对应的标签y即可  
predict() 方法: 基于以上的训练，对预测样本T进行类别预测，因此只需要接收一个测试集T，该函数返回一个数组表示个测试样本的类别  


```python
from sklearn import svm # 调用sklearn实现svm算法
from sklearn.datasets import load_iris #加载sklearn库中的数据集
from sklearn.model_selection import train_test_split #划分测试集训练集
# 加载数据集
dataset = load_iris()
data_x = dataset.data #定义数据
data_y = dataset.target #定义标签
# 划分训练集和测试集
x_train,x_test,y_train,y_test = train_test_split(data_x,data_y,test_size=0.3)
#调用svm函数中的SVC核心算法
clf = svm.SVC()
clf = clf.fit(x_train,y_train) #开始训练svm模型
a = clf.predict(x_test) #开始测试
# 准确率
cnt = 0
for i in range(len(y_test)):  
    if a[i] == y_test[i]:
        cnt +=1
print(cnt/len(a))
# 评估模型
print(clf.score(x_test, y_test)) #它提供了一个缺省的评估法则来评估模型,简要的说,它用你训练好的模型在测试集上进行评分（0~1）1分代表最好
print(clf.support_vectors_)  #输出当前的支持向量
```

svm.SVC()函数中的参数设置详解  

- C: 正则化参数，float参数，默认值为1.0  
平衡分类间隔与误分类样本的容忍度，错误项的惩罚系数  
C越大，即对分错样本的惩罚程度越大，因此在训练样本中准确率越高，但是泛化能力降低，也就是对测试数据的分类准确率降低  
相反，减小C的话，容许训练样本中有一些误分类错误样本，泛化能力强  
对于训练样本带有噪声的情况，一般采用后者，把训练样本集中错误分类的样本作为噪声  

- kernel: 核函数，str参数 默认为 rbf   
可选参数有：  
linear: 线性核函数  
poly：多项式核函数  
rbf：径像核函数/高斯核  
sigmod :sigmod核函数  
precomputed: 核矩阵  
  
- gamma: 核函数系数，float参数 默认为 auto   
核函数系数，只对 rbf, poly, sigmod 有效  
控制核函数的“影响力范围”  
gamma越大：单个样本影响范围小，决策边界复杂（易过拟合）  
gamma越小：单个样本影响范围大，决策边界平滑（易欠拟合）  
如果 gamma 为 auto，代表其值为样本特征数的倒数，即1/n_features  

- coef0: 核函数独立项，float参数 默认为0.0    
核函数中的独立项，只有对 poly 和 sigmod 核函数有用，是指其中的参数c  

- probability：概率估计，bool 参数 默认为 False  
是否启用概率估计。 这必须在调用 fit() 之前启用，并且会 fit() 方法速度变慢。  
启用后可使用predict_proba()输出类别概率  

- cache_size： float参数 默认为200  
指定训练所需要的内存，以 MB 为单位，默认为200MB   

- class_weight：类别权重，字典类型或者 balance 字符串。默认为 None   
给每个类别分别设置不同的惩罚参数 C，如果没有给，则会给所有类别都给C=1，即前面参数指出的参数 C  
如果给定参数 balance，则使用y的值自动调整与输入数据中的类频率成反比的权重  

- verbose ： bool 参数 默认为 False  
是否启用详细输出。 此设置利用 libsvm 中的每个进程运行时设置，如果启用，可能无法在多线程上下文中正常工作。一般情况都设为  False，不用管它  

- max_iter ：最大迭代次数，int 参数 默认为-1  
最大迭代次数，如果为-1，表示不限制  

- random_state： int 型参数 默认为 None  
伪随机数发生器的种子,在混洗数据时用于概率估计  


```python
from sklearn import svm # 加载sklearn库来调用svm算法

X = [[0, 0], [1, 1]] #输入的数据
y = [0, 1]  #输入数据对应的类别(标签)
# 调用svm函数中的SVC核心算法
clf = svm.SVC();    
# 开始训练
clf = clf.fit(X,y)
# 测试
test_X = [[0.5, 0.5], [1.5, 1.5]] #输入需要预测的数据
print(clf.predict(test_X))       # 调用预测函数进行分类

print(clf.score(X,y)) #它提供了一个缺省的评估法则来评估模型,简要的说,它用你训练好的模型在测试集上进行评分（0~1）1分代表最好
print(clf.support_vectors_)  #输出当前的支持向量
```

# 朴素贝叶斯


```python
import numpy as np
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score
from sklearn.metrics import classification_report

data_path ='/data/bigfiles/5297379b-7cd5-4239-bcac-e2d361753393'
df = pd.read_csv(data_path, delimiter='\t',header=None)
######Begin ######

# 将label编码，替换为数值形式：ham -> 1, spam -> 0
df[0] = df[0].replace(to_replace=['spam', 'ham'], value=[0, 1])

# 完成数据划分及词向量的转化
X = df[1].values  # 邮件内容
y = df[0].values  # 标签
# 划分训练集和测试集 使用random_state=0确保结果可复现
X_train_raw,X_test_raw,y_train,y_test=train_test_split(X,y,random_state = 0)
# 初始化TfidfVectorizer，用于将文本数据转化为词向量
vectorizer = TfidfVectorizer()
# 对训练集进行fit和transform，学习词汇表并生成词向量
x_train = vectorizer.fit_transform(X_train_raw)
# 对测试集进行transform，仅使用训练集学到的词汇表生成词向量
x_test = vectorizer.transform(X_test_raw)


# 构建模型及训练
model = MultinomialNB()

#对于测试集x_test进行预测
model.fit(x_train,y_train)
# 对测试集进行预测，得到分类标签
x_pre_test=model.predict(x_test)
# 对测试集进行预测，得到每个类别的概率
x_pro_test=model.predict_proba(x_test)
#计算验证集的auc值,参数为预测值和概率估计
auc=roc_auc_score(y_test, x_pro_test[:, 1])

###### End ######

print("auc的值:{}".format(auc))
```

from sklearn.naive_bayes import MultinomialNB  
fit函数实现了朴素贝叶斯分类算法训练模型的功能，predict函数实现了法模型预测的功能   

其中fit函数的参数如下：   
X：大小为[样本数量,特征数量]的ndarry，存放训练样本  
Y：值为整型，大小为[样本数量]的ndarray，存放训练样本的分类标签  

而predict函数有一个向量输入：  
X：大小为[样本数量,特征数量]的ndarry，存放预测样本  

MultinomialNB的使用代码如下：  
clf = MultinomialNB()  
clf.fit(X_train, Y_train)  
result = clf.predict(X_test)  


```python
from sklearn.feature_extraction.text import CountVectorizer  
# 从sklearn.feature_extraction.text里导入文本特征向量化模块
from sklearn.naive_bayes import MultinomialNB


def news_predict(train_sample, train_label, test_sample):
    '''
    训练模型并进行预测,返回预测结果
    :param train_sample:原始训练集中的新闻文本,类型为ndarray
    :param train_label:训练集中新闻文本对应的主题标签,类型为ndarray
    :test_sample:原始测试集中的新闻文本,类型为ndarray
    '''

    #实例化向量化对象
    vec = CountVectorizer()
    #将训练集中的新闻向量化
    train_sample = vec.fit_transform(train_sample)
    #将测试集中的新闻向量化
    test_sample = vec.transform(test_sample)  

    clf = MultinomialNB()
    clf.fit(train_sample, train_label)
    result = clf.predict(test_sample)    
    return result
```

## 算法流程


| 编号 | 颜色 | 声音 | 纹理 | 是否为好瓜 |
| :--: | :--: | :--: | :--: | :--: |
| 1 | 绿 | 清脆 | 清晰 | 是 |
| 2 | 黄 | 浑厚 | 模糊 | 否 |
| 3 | 绿 | 浑厚 | 模糊 | 是 |
| 4 | 绿 | 清脆 | 清晰 | 是 |
| 5 | 黄 | 浑厚 | 模糊 | 是 |
| 6 | 绿 | 清脆 | 清晰 | 否 |

从表中数据可以看出：  
P(是好瓜)=4/6  
P(颜色绿|是好瓜)=3/4  
P(颜色黄|是好瓜)=1/4  
P(声音清脆|是好瓜)=1/2  
P(声音浑厚|是好瓜)=1/2  
P(纹理清晰|是好瓜)=1/2  
P(纹理模糊|是好瓜)=1/2  
P(不是好瓜)=2/6  
P(颜色绿|不是好瓜)=1/2  
P(颜色黄|是好瓜)=1/2  
P(声音清脆|不是好瓜)=1/2  
P(声音浑厚|不是好瓜)=1/2  
P(纹理清晰|不是好瓜)=1/2  
P(纹理模糊|不是好瓜)=1/2  

预测一下这个西瓜是不是好瓜  

| 颜色 | 声音 | 纹理 | 是否为好瓜 |
| :--: | :--: | :--: | :--: |
| 绿 | 清脆 | 清晰 |  ？ |

假设事件A1为好瓜，事件B为绿，事件C为清脆，事件D为清晰。则有：  

P(A1)P(B|A1)P(C|A1)P(D|A1)= 4/6 * 3/4 * 1/2 * 1/2 = 1/8  

假设事件A2为不是好瓜，则有：  

P(A2)P(B|A2)P(C|A2)P(D|A2)= 2/6 * 1/2 * 1/2 * 1/2 = 1/24  

由于 1/8 > 1/24 所以这个西瓜是好瓜。  


```python
import numpy as np

# 完成fit与predict函数,分别实现模型的训练与预测。
# 在fit函数中需要将预测时需要的概率保存到self.label_prob和self.condition_prob这两个变量
class NaiveBayesClassifier(object):
    def __init__(self):
        '''
        self.label_prob表示每种类别在数据中出现的概率
        例如,{0:0.333, 1:0.667}表示数据中类别0出现的概率为0.333,类别1的概率为0.667
        '''
        self.label_prob = {}# 用于存储每个类别的先验概率，即每个类别在训练数据中出现的概率
        '''
        self.condition_prob表示每种类别确定的条件下各个特征出现的概率
        例如训练数据集中的特征为 [[2, 1, 1],
                              [1, 2, 2],
                              [2, 2, 2],
                              [2, 1, 2],
                              [1, 2, 3]]
        标签为[1, 0, 1, 0, 1]
        那么当标签为0时第0列的值为1的概率为0.5,值为2的概率为0.5;
        当标签为0时第1列的值为1的概率为0.5,值为2的概率为0.5;
        当标签为0时第2列的值为1的概率为0,值为2的概率为1,值为3的概率为0;
        当标签为1时第0列的值为1的概率为0.333,值为2的概率为0.666;
        当标签为1时第1列的值为1的概率为0.333,值为2的概率为0.666;
        当标签为1时第2列的值为1的概率为0.333,值为2的概率为0.333,值为3的概率为0.333;
        因此self.label_prob的值如下:     
        {
            0:{
                0:{
                    1:0.5
                    2:0.5
                }
                1:{
                    1:0.5
                    2:0.5
                }
                2:{
                    1:0
                    2:1
                    3:0
                }
            }
            1:
            {
                0:{
                    1:0.333
                    2:0.666
                }
                1:{
                    1:0.333
                    2:0.666
                }
                2:{
                    1:0.333
                    2:0.333
                    3:0.333
                }
            }
        }
        '''
        self.condition_prob = {}# 用于存储在给定类别的条件下，每个特征取不同值的条件概率
    def fit(self, feature, label):
        '''
        对模型进行训练,需要将各种概率分别保存在self.label_prob和self.condition_prob中
        :param feature: 训练数据集所有特征组成的ndarray
        :param label:训练数据集中所有标签组成的ndarray
        :return: 无返回
        '''
        #********* Begin *********#
        row_num = len(feature)
        col_num = len(feature[0])
        for c in label:
            if c in self.label_prob:
                self.label_prob[c] += 1
            else:
                self.label_prob[c] = 1
        for key in self.label_prob.keys():
            self.label_prob[key] /= row_num
            self.condition_prob[key] = {}
            for i in range(col_num):
                self.condition_prob[key][i] = {}
                for k in np.unique(feature[:,i], axis=0):
                    self.condition_prob[key][i][k] = 0
        for i in range(len(feature)):
            for j in range(len(feature[i])):
                if feature[i][j] in self.condition_prob[label[i]]:
                    self.condition_prob[label[i]][j][feature[i][j]] += 1
                else:
                    self.condition_prob[label[i]][j][feature[i][j]] = 1
        for label_key in self.condition_prob.keys():
            for k in self.condition_prob[label_key].keys():
                total = 0
                for v in self.condition_prob[label_key][k].values():
                    total += v
                for kk in self.condition_prob[label_key][k].keys():
                    self.condition_prob[label_key][k][kk] /= total
        #********* End *********#


    def predict(self, feature):
        '''
        对数据进行预测,返回预测结果
        :param feature:测试数据集所有特征组成的ndarray,有多条数据
        :return:预测结果,feature中有多少条数据,就需要返回长度为多少的list或者ndarry**
        '''
        # ********* Begin *********#
        result = []
        for i,f in enumerate(feature):
            prob=np.zeros(len(self.label_prob.keys()))
            i1 = 0
            for label,label_prob in self.label_prob.items():
                prob[i1] = label_prob
                for  j  in range(len(feature[0])):
                    prob[i1] *= self.condition_prob[label][j][f[j]]
                i1 += 1
            result.append(list(self.label_prob.keys())[np.argmax(prob)])
        return np.array(result)
        #********* End *********#
```

# 聚类

## 外部指标


```python
# 导入 numpy 科学计算库
import numpy as np

# 令 m=100
m = 100

# lambda_true 表示参考模型给出的簇标记
np.random.seed(0)
lambda_true = np.random.randint(0,5,m)

# lambda_pred 表示通过聚类得到的簇标记
np.random.seed(1)
lambda_pred = np.random.randint(0,5,m)

# 计算 a,b,c,d
a = b = c = d = 0
for j in range(m):
    for i in range(j):
        if lambda_true[i]==lambda_true[j] and lambda_pred[i]==lambda_pred[j]:
            a = a + 1
        elif lambda_true[i]==lambda_true[j] and lambda_pred[i]!=lambda_pred[j]:
            b = b + 1
        elif lambda_true[i]!=lambda_true[j] and lambda_pred[i]==lambda_pred[j]:
            c = c + 1
        else:
            d = d + 1
        

# 计算 Jaccard 系数
JC = a / ( a + b + c)

# 计算 FM 指数

FM = np.sqrt( (a**2) / ( (a+b) * (a+c) ) )

# 计算 Rand 指数

RI = ( 2 * (a+b) ) / ( m * (m-1) )

# 打印结果
print("Jaccard 系数为{},FM 指数为{},Rand 指数为{}".format(JC, FM, RI))
```

## 内部指标
样本内平均距离，最远距离，
样本间最近距离，中心点距离

## K-Means算法
from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=2)
.fit(X)
.predict(y)

n_clusters 参数用于指定聚类的数量


```python
# 从 sklearn.cluster 导入 KMeans
from sklearn.cluster import KMeans
import numpy as np

# 加载数据集
X = np.array([[1, 2], [2, 2.2], [3, 1.5], [2, 1.8], [1, 1.4], [1, 2.5], [1, 1], [10, 2], [10, 2.5], [9, 2.3], [10, 2.4], [9.5, 2.1]])

# 1：创建 KMeans 对象，令 n_clusters=2
kmeans = KMeans(n_clusters=2)

# 2：调用 fit 函数执行训练过程
kmeans.fit(X)

# 3：调用 predict 函数进行预测，预测的数据为 [0,0], [8,2], [10,3]
y=np.array(([0,0], [8,2], [10,3]))
y_pred = kmeans.predict(y)

# 打印结果
print(y_pred)
# [0 1 1]
```

## 应用示例


```python
from sklearn.datasets import load_iris
from sklearn.cluster import KMeans
from sklearn.model_selection import train_test_split
import numpy as np

# 加载鸢尾花数据集
iris = load_iris()
x = iris['data']
y = iris['target']

# 将数据集分为训练集和测试集
np.random.seed(0)
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.1)

# 1：创建 KMeans 对象,令 n_clusters=4
kmeans = KMeans(n_clusters=4)

# 2：调用 fit 函数执行训练过程
kmeans.fit(x_train)

# 3：调用 predict 函数进行预测 
y_pred = kmeans.predict(x_test) 

# 打印结果
print("真实结果：\n", y_test)
print("预测结果：\n", y_pred)

# 计算 a,b,c,d
a = b = c = d = 0
m = 15
for j in range(m):
    for i in range(j):
        if y_test[i]==y_test[j] and y_pred[i]==y_pred[j]:
            a = a + 1
        elif y_test[i]==y_test[j] and y_pred[i]!=y_pred[j]:
            b = b + 1
        elif y_test[i]!=y_test[j] and y_pred[i]==y_pred[j]:
            c = c + 1
        else:
            d = d + 1
        
# 根据公式计算 Jaccard 系数
JC = a / (a + b + c)

# 根据公式计算 FM 指数
FM = np.sqrt(a ** 2 / ((a + b) * (a + c)))

# 根据公式计算 Rand 指数
RI = 2 * (a + b) / (m * (m - 1))

# 打印结果
print("Jaccard 系数为{},FM 指数为{},Rand 指数为{}".format(JC, FM, RI))
```
