# GraphCL (ICLR 2020) 复现笔记

## 遇到的问题
1. InfoNCE loss 不理解 → 去查论文公式 + 对比 SimCLR。
2. CUDA OOM → batch size 从 64 调到 16。

## 实验结果
- 原论文：83.5%
- 我复现：82.7%
