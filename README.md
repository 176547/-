
# MTTP: Multi-Task Transformer for Planning

本代码库为论文《基于端到端Transformer的自动驾驶轨迹规划方法研究》的官方实现代码。

## 目录结构

- `scripts/core_model.py`: 核心模型结构定义（PyTorch实现），包含 Planning Query 与 Interaction Decoder 的交互逻辑。
- `scripts/01_download_nuscenes.py`: 数据预处理、仿真环境构建及论文图5.1-5.4的可视化脚本。
- `scripts/plot_fig5_8.py`: 动态交互场景下的 Attention 权重时序演变分析脚本（图5.8）。

## 环境依赖

- Python 3.8+
- PyTorch >= 1.8.0
- NumPy
- Pandas
- Matplotlib

## 核心算法说明

核心算法位于 `scripts/core_model.py` 中，主要包含：
1. **MTTPPlanner 类**: 整体网络架构，整合了 BEV 编码器、Query 初始化及预测头。
2. **InteractionDecoder 类**: 实现了基于 Cross-Attention 的动态交互机制，允许规划模块根据环境变化实时更新规划意图。

## 运行方式

可视化复现：
```bash
python scripts/01_download_nuscenes.py
python scripts/plot_fig5_8.py
```
