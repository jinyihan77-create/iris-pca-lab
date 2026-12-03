# 鸢尾花 PCA 降维

人工智能原理实践 1。用协方差矩阵的特征分解，将 Iris 数据集的 150 个样本从 4 维投影到 2 维。前两个主成分的累计解释方差为 97.7685%，重构均方误差为 0.02534107 cm²。

| 作业 | 文件 |
| --- | --- |
| 实验代码与详细注释 | [实践 1 Notebook](01_实践1_鸢尾花降维_详细注释.ipynb) |
| 源码工具函数与可运行范例 | [学习笔记 Notebook](02_PCA源码工具函数_学习笔记.ipynb) |
| AI 辅助完成的 HTML5 可视化 | [单文件 HTML 源码](03_鸢尾花PCA降维可视化.html) |

在 GitHub 中打开 Notebook 可查看保存的运行输出。要重新运行，请在 Python 3 环境安装 JupyterLab、NumPy、scikit-learn 和 Matplotlib，学习笔记中的读图示例还需 OpenCV。

```powershell
python -m pip install jupyterlab numpy scikit-learn matplotlib opencv-python
python -m jupyterlab
```

下载 HTML 文件后，用浏览器双击打开。可在原始与降维后的散点图中对比同一样本，并调整保留的主成分数量查看重构结果。
