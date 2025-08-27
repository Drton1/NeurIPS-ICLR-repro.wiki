# [论文名称] 复现笔记

## 1. 论文信息
- **标题**: A Simple Framework for Contrastive Learning of Visual Representations  
- **会议**: ICML 2020  
- **作者**: Ting Chen, Simon Kornblith, Mohammad Norouzi, Geoffrey Hinton  
- **论文链接**: [arXiv:2002.05709](https://arxiv.org/abs/2002.05709)  
- **官方代码/复现链接**: [Google Research SimCLR](https://github.com/google-research/simclr)

---

## 2. 复现设置
- **数据集**: CIFAR-10 / ImageNet-100 (说明你选择了什么数据集)  
- **模型结构**: ResNet-50 (encoder) + MLP (projection head)  
- **硬件**: RTX 5070 Ti Laptop / 12 GB 显存  
- **框架**: PyTorch 2.x  

---

## 3. 方法核心
- **总体框架**: encoder + projection head + 对比学习 loss  
- **关键公式**: InfoNCE Loss  

公式：
$$
L = - \log \frac{\exp(sim(z_i, z_j) / \tau)}{\sum_k \exp(sim(z_i, z_k) / \tau)}
$$

其中：
- $z_i, z_j$ = 正样本对
- $z_k$ = 负样本
- $\tau$ = 温度参数

---

## 4. 实验过程
- **预处理**: 数据增强 (随机裁剪、颜色扰动、Gaussian blur)  
- **超参数**: batch size = 256, learning rate = 0.001, optimizer = Adam  
- **训练过程**: 共 200 epochs, 学习率调度 cosine decay  

---

## 5. 遇到的问题 & 解决方法
1. **问题**: CUDA out of memory  
   - **解决**: batch size 从 256 → 64，并启用 gradient accumulation。  

2. **问题**: loss 不收敛  
   - **解决**: 学习率过大 → 调小到 0.001  

3. **问题**: InfoNCE loss 公式不理解  
   - **解决**: 查对比学习资料，发现就是 cross-entropy softmax。  

---

## 6. 实验结果
- **原论文结果**: CIFAR-10 top-1 accuracy ~ 90%  
- **我复现的结果**: 85%  
- **差距分析**: 训练时间短 + batch size 太小  

---

## 7. 总结 & 下一步
- **总结**: 理解了对比学习核心机制（InfoNCE loss + 数据增强 + encoder）。  
- **下一步**: 尝试 GraphCL (ICLR 2020)，把 SimCLR 思路迁移到图数据。  
