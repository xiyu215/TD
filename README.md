# TD

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

强化学习**时序差分（Temporal Difference, TD）**方法在 3×4 `GridWorld` 网格世界上的完整学习代码集合，覆盖策略评估、On-Policy / Off-Policy SARSA 以及 Q-Learning。

## 文件说明

| 文件 / 目录 | 算法 / 说明 | 默认回合数 |
| --- | --- | --- |
| `td_eval.py` | TD(0) 策略评估，在随机均匀策略下估计各状态价值函数 `V(s)` 并可视化 | 1000 |
| `sarsa.py` | On-Policy SARSA（`deque(maxlen=2)` 缓存相邻两步转移），按 $\varepsilon$-greedy 策略迭代改进 | 10000 |
| `sarsa_off_policy.py` | Off-Policy SARSA，引入行为策略 `b` 与目标策略 `pi` 的重要性采样权重 $\rho$ 修正 TD 目标 | 10000 |
| `q_learning.py` | 标准 Q-Learning，显式区分贪心目标策略 `pi` 与 $\varepsilon$-greedy 行为策略 `b` | 10000 |
| `q_learning_simple.py` | 简化版 Q-Learning，直接按 $\varepsilon$-greedy 采样动作并用 `max Q(s', a')` 更新 | 10000 |
| `common/` | 3×4 网格世界环境（`gridworld.py`）、价值/策略渲染模块（`gridworld_render.py`）与 `greedy_probs` 等工具（`utils.py`） | - |

## 网格世界设定

`common/gridworld.py` 定义了一个 3×4 网格环境：

- **起点**：`(2, 0)`
- **终点**：`(0, 3)`（奖励 `+1.0`）
- **陷阱**：`(1, 3)`（奖励 `-1.0`）
- **墙壁**：`(1, 1)`（不可进入）
- **动作空间**：上（0）、下（1）、左（2）、右（3）

## 运行

```bash
uv sync
uv run q_learning.py
```

按需替换文件名即可运行其他算法（如 `td_eval.py`、`sarsa.py`、`sarsa_off_policy.py`、`q_learning_simple.py`），训练结束后会自动弹出 matplotlib 窗口展示状态价值 `V` 或动作价值 `Q` 及对应策略方向。

## 环境依赖

| 依赖 | 版本 |
| --- | --- |
| Python | >= 3.13 |
| numpy | >= 2.5.5 |
| matplotlib | >= 3.11.2 |
