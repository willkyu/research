---
title: "SensorLLM: Aligning Large Language Models with Motion Sensors for Human Activity Recognition"
authors: ["Zechen Li","Shohreh Deldari","Linyao Chen","Hao Xue","Flora D. Salim"]
description: ""
type: paper
citekey: ""
year: "2025"
tags: ["Computer-Science-Computation-and-Language"]
source_url: ""
status: unread
date: "2026-11-30"
draft: false
citation-key: ""
zotero-key: "L8BBCIJI"
parent: 'SensorLLM: Aligning Large Language Models with Motion Sensors for Human Activity Recognition'
collections:
    - 'wearable sensors'
$version: 0
$libraryID: 1
$itemKey: 9YT6DQWU

---
# SensorLLM: Aligning Large Language Models with Motion Sensors for Human Activity Recognition
## 一句话概括

以[[HAR Human Activity Recognition|HAR]]任务为主要目标，希望解决加入LLM会带来的一系列问题。利用统计信息与自定义模板（又是模板）生成QA Pairs，从而对齐Sensor Embedding与LLM的语言空间（单通道）。然后用该alignment module针对HAR任务调整（多通道）。

## 研究问题

将LLM引入HAR有以下问题：
1. **Numerical encoding issues**，语言模型的tokenizer是为文本设计的，难以有效处理数值数据。可能会将连续数值视为相互独立的token，无法保留时间依赖关系。
2. **Sequence length constraints**，复杂的数值序列往往超过 LLM 的最大上下文长度，导致序列截断、信息丢失以及计算成本增加。
3. **Multivariate complexity**，LLM 通常以单变量形式处理输入，因此难以在保留通道间依赖关系的同时，对多变量传感器数据进行编码。
4. **Prompt engineering challenges**，如何设计有效的 Prompt，使 LLM 能够理解数值传感器读数、检测变化趋势并识别人体活动，仍然是一个挑战。


## 方法

![[Pasted image 20261130120927.png]]

$$
\boxed{ \begin{aligned} 
	\text{Stage 1: }& \min_{\theta_{\mathrm{MLP}}}\mathcal L_{\mathrm{gen}} \\
	\text{Stage 2: }& \min_{\theta_{\mathrm{cls}}}\mathcal L_{\mathrm{cls}}
\end{aligned} } 
$$

## Loss

### Stage1

**Causal Language Modeling Loss**

$$
\mathcal{L}_\text{gen}=-\sum^{N-1}_{i=0}\log P(z^t_i\vert Z_{t<i},Z_s)
$$

### Stage2

**Classification Cross-Entropy Loss**

$$
\mathcal{L}_\text{cls}=-\sum^{M-1}_{i=0}y_i\log\hat{y}_i 
$$


## 数据与实验

数据来源、评价指标、比较基线与关键条件。

## 关键结果与证据

记录对应页码、章节、图表或公式编号。

## 局限与适用范围

区分作者报告的局限与自己的判断。

## 与已有研究的关系

- 相关论文：
- 相关概念：
- 相关研究方向：

## 我的判断与待核实问题

## 下一步

- [ ] 核对关键结论与原文
- [ ] 核对文献元数据和来源链接
- [ ] 补充论文与概念之间的双链

## 原有笔记内容

Comment: Accepted by EMNLP 2025 Main Conference

