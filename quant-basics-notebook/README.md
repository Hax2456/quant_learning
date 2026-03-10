# Quant Learning

这是我的量化学习项目仓库，用来记录我从零开始学习量化交易、数据处理、策略回测和可视化分析的过程。

目前这个仓库的重点是：

- 学会用 Python 处理金融时间序列数据
- 理解价格、收益率、移动平均线、波动率这些基础指标
- 用 Jupyter Notebook 做实验和可视化
- 逐步从“看数据”走到“写简单策略”和“做基础回测”

---

## Current Progress

目前已经完成：

- 搭建本地项目结构
- 创建并配置 Python 虚拟环境
- 安装基础依赖
- 完成第一个量化入门 Notebook
- 导入股票数据并进行基础处理
- 计算和观察价格、收益率、移动平均线、波动率等基础指标
- 使用 Git 初始化项目并完成第一次提交

第一次提交信息：

```bash
Initial project structure and first quant notebook
```

---

## Project Structure

```bash
quant_learning/
├── .gitignore
└── quant-basics-notebook/
    ├── README.md
    ├── requirements.txt
    ├── data/
    │   ├── raw/
    │   │   └── stock_data.csv
    │   └── processed/
    │       └── processed_stock_data.csv
    └── notebooks/
        └── 01_price_return_volatility.ipynb
```

---

## What I Have Learned So Far

在这个阶段，我主要在学下面这些内容。

### 1. Price

价格就是资产在每个时间点的市场价格，比如收盘价 `Close`。

### 2. Return

收益率表示价格相对前一个时间点变化了多少。

常见公式：

```text
return_t = (price_t / price_{t-1}) - 1
```

### 3. Moving Average

移动平均线是把最近几天的价格取平均，用来观察价格趋势。

例如 5 日均线：

```text
MA5 = 最近 5 天收盘价的平均值
```

### 4. Volatility

波动率表示价格变化有多剧烈。

- 每天涨跌很大，波动率就高
- 每天变化很小，波动率就低

---

## Environment

当前使用环境：

- Python 3.x
- Jupyter Notebook / JupyterLab
- pandas
- matplotlib

安装依赖：

```bash
pip install -r requirements.txt
```

---

## How to Run

先进入项目目录：

```bash
cd quant-basics-notebook
```

启动 Jupyter：

```bash
jupyter notebook
```

或者：

```bash
jupyter lab
```

然后打开：

```bash
notebooks/01_price_return_volatility.ipynb
```

---

## Files

### `data/raw/stock_data.csv`

原始股票数据。

### `data/processed/processed_stock_data.csv`

处理后的数据，方便后续分析和复用。

### `notebooks/01_price_return_volatility.ipynb`

第一个学习 Notebook，内容包括：

- 读取数据
- 查看基本字段
- 画价格图
- 计算收益率
- 计算移动平均线
- 计算滚动波动率
- 初步理解这些指标的含义

---

## Next Steps

接下来准备做的内容：

- 补充更规范的数据清洗流程
- 增加更多技术指标
- 写第二个 Notebook
- 尝试最基础的均线策略
- 对比策略收益和买入持有收益
- 学习简单回测逻辑
- 持续记录学习笔记和实验结果

---

## Goal

我的目标不是只会调用库函数画图，而是一步一步真正理解：

- 数据从哪里来
- 每一列代表什么
- 每个指标在交易里有什么用
- 一个简单策略是怎么从想法变成代码的
- 回测结果应该怎么看

---

## Notes

这是一个持续更新的学习型项目，后面会继续加入：

- 更多 Notebook
- 更完整的策略实验
- 回测结果分析
- 风险指标
- 项目总结
