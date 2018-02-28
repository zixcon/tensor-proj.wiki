### Scikit-learn(sklearn)的定位是通用机器学习库
### TensorFlow(tf)的定位主要是深度学习库

传统机器学习：利用特征工程(feature engineering)，人为对数据进行提炼清洗
深度学习：利用表示学习(representation learning)，机器学习模型自身对数据进行提炼

sklearn里面有六个主要的topic：回归，聚类，分类，降维，model selection，数据预处理。

参照：https://www.zhihu.com/question/53740695

## 适用范围
### 回归 Regression
  回归是用于估计两种变量之间关系的统计过程，回归分析可以帮助我们理解当任意一个自变量变化，另一个自变量不变时，因变量变化的典型值。最常见的是，回归分析能在给定自变量的条件下估计出因变量的条件期望。 （举个例子，在二维的坐标系中，根据已有的坐标点去推导x、y轴的函数关系，既一元n次方程。)
### 聚类 Clustering
  是在没有标记的情况下去分类数据，使数据变得有意义， 如果已知分类分类的个数，Kmeans算法会更容易得出效果。
### 分类
  用作训练预测已经标记的数据集的类别. 监督学习的代表。

## scikit-learn 主要提供了以下功能：
1. 测试数据集，sklearn.datasets模块提供了乳腺癌、kddcup 99、iris、加州房价等诸多开源的数据集
2. 降维(Dimensionality Reduction)：为了特征筛选、统计可视化来减少属性的数量。
3. 特征提取(Feature extraction)： 定义文件或者图片中的属性。特征筛选(Feature selection)： 为了建立监督学习模型而识别出有真实关系的属性。
4. 按算法功能分类，
4.1 分为监督学习：分类（classification）和回归（regression），
4.2 以及非监督学习：聚类（clustering）。sklearn提供了很全面的算法实现，详细算法清单http：//http://scikit-learn.org/stable/modules/classes.html。
5. 聚类(Clustring)： 使用KMeans之类的算法去给未标记的数据分类。
6. 交叉验证(Cross Validation)：去评估监督学习模型的性能。
7. 参数调优(Parameter Tuning)：去调整监督学习模型的参数以获得最大效果。
8. 流型计算(Manifold Learning)：去统计和描绘多维度的数据

## Scikit-learn进行计算的主要步骤
1. 数据获取、预处理。
2. 可选的降维过程.因为原始数据的维度比较大， 所以需要先找出真正跟预测目标相关的属性。
3. 学习以及预测的过程。
4. 反复学习的过程。增加样本、调优参数、换算法各种方式去提供预测的准确率。