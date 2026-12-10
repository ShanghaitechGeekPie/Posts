---
title: "Pie Talk：大模型推理为什么这么吃显存？从 KV Cache 到本地量化"
layout: event
series: pie-talk
episode: 2
cover: ./cover.webp
date: "2026-12-09"
start: "2026-12-09T15:00:00+08:00"
end: "2026-12-09T16:00:00+08:00"
duration: continuous
place: 上海科技大学信息学院 SIST 1A-200
slides: ./slides.md
video: https://public.garage.services.geekpie.club/pie-talk/2026-12-09-llm-inference/recording.mp4
captions: https://public.garage.services.geekpie.club/pie-talk/2026-12-09-llm-inference/subtitles.zh.vtt
summary: GeekPie Pie Talk 第二期技术分享，从实测「1.5B 模型 4-bit 量化后反而快 3.25×」出发，串联显存容量（静态权重与 KV Cache）、显存带宽与 Roofline 瓶颈、W4A16 分组量化与 4-bit KV 踩坑实测，以及稀疏 MoE 与 3:1 混合架构等现代推理优化。
guest:
  - Maotechh/李翰泽 · 主讲
  - ShanghaitechGeekPie/主办
tags:
  - Pie Talk
  - LLM Inference
  - KV Cache
  - Quantization
  - MLX
  - Systems
draft: false
---

**Pie Talk EP.02** 于 2026 年 12 月 9 日在上海科技大学信息学院 **SIST 1A-200** 举行，由信息学院 24 级本科生、GeekPie 技术协会主席李翰泽（[@Maotechh](https://github.com/Maotechh)）主讲。

## 分享概览

自己在笔记本或单卡电脑上跑本地大模型时，最常遇到两个直觉之外的现象：明明下载了“看着不算大”的模型，显存却瞬间爆掉；好不容易装进去后，风扇几乎不转、算力远没吃满，屏幕上的字却蹦得很慢。而且在同一台 Apple M3 Pro（18 GB）笔记本上用 `MLX` 实测 `Qwen2.5-1.5B-Instruct`，把权重从 16-bit（`3.09 GB`）压成 4-bit（`0.87 GB`）后，不仅体积缩减 72%，吐字速度还从 `32.3 tok/s` 提升到 `105.1 tok/s`（**3.25×**）。

本次分享不需要预先学过深度学习或操作系统，从“为什么越聊越爆显存”和“为什么越压缩反而越快”两条线索串起大模型推理的核心全貌：

![信息学院 SIST 1A-200 分享现场，从标题页引入大模型显存与本地量化话题](./scene-title.webp)

### 1. 显存里到底存了什么：静态权重与 KV Cache

- **静态权重不只是 `7B = 7 GB`**：以 `Qwen2.5-7B`（约 `76.2 亿` 参数）为例，FP32 需 `30.5 GB`、BF16 需 `15.2 GB`，压缩到 4-bit 后约 `4.3 GB`，才真正放得进常见的 8 GB 显卡。
- **Prefill（读题）与 Decode（写答案）**：理解输入提示词时全句可一次性并行穿过 Transformer 各层；生成答案时受因果单向约束，只能逐 token 吐出。
- **Attention 与 KV Cache**：因为历史上文算出的 `K` 与 `V` 永远不会改变，每一层将历史 `K, V` 缓存在显存中避免重复重算（`Q` 用完即弃，无需缓存）。
- **为什么越聊越爆**：早年 **MHA**（`Llama-2-7B` 32 头独立缓存）在 32K 上下文下仅 KV Cache 就达 `17.2 GB`；现代架构转向分组共享的 **GQA**（`Qwen2.5-7B` 同条件缩至 `1.88 GB`）与 DeepSeek 提出的低秩压缩笔记方案 **MLA**。

![现场对比 7B 模型在 FP32、BF16 与 4-bit 量化下的静态显存占用](./scene-weights.webp)

### 2. 为什么吐字速度卡在显存带宽（Roofline 模型）

- **单字生成的硬件瓶颈**：GPU 片上缓存只有几 MB 到几十 MB，存不下数 GB 模型权重；Decode 阶段每写 1 个词，整套权重（以及当前 KV Cache）都必须经显存总线重新读一遍。
- **算术强度 `I ≈ 1 FLOP / Byte`**：在 `Apple M3 Pro`（150 GB/s）上，只有当算术强度超过约 `90 FLOP / Byte` 时计算单元才会吃满；Decode 时 `99%` 的算力都在干等显存传数据。
- **吐字上限公式**：`吐字上限 ≤ 显存带宽 ÷ (每步读取权重 + 当前 KV Cache)`。云端机房靠多用户凑 **Batch** 拉高算术强度；个人电脑单人推理带宽固定，唯一破局口就是把每步传的数据量压小。

### 3. 4-bit 本地量化原理与踩坑实测

- **离群值与分组量化（Group = 64）**：极端离散的权重会把整组 16 档位拉扁、毁掉正常权重精度；按每 64 个相邻权重划分一组并附加每组 scale / zero-point 后，仅以约 `4.5 bits / 参数` 的代价把误差隔离开。
- **W4A16 为什么反快 3 倍多**：主显存按 4-bit 打包传输、减少 72% 总线流量，进入芯片后利用原本闲置的计算算力在片上寄存器中即时反量化为 16-bit 完成乘加且不写回显存。
- **4-bit 权重稳，但 4-bit KV 易崩**：用 8K token 长文本实测发现，静态权重压 4-bit 稳定可靠，而动态生成的 KV Cache 中含有剧烈离群值并经 Softmax 指数放大，4-bit KV 在小模型上容易陷入重复乱码循环；个人部署建议“权重放心 4-bit，KV 优先留 16/8-bit”。

![主讲人结合个人设备实测数据讲解本地量化选型经验](./scene-speaker.webp)

### 4. 从原理看懂新架构与本地选型建议

- **Qwen4-35B-A3B 案例拆解**：通过细粒度 **稀疏 MoE**（256 个专家中每次仅由 Router 挑选最相关的 8 个参与计算 + 共享专家，将每步实际读取的权重从约 `20 GB` 降至 `~2 GB`），同时用 **3:1 混合架构**（30 层固定大小的线性摘要层 `GatedDeltaNet` + 10 层稀疏回查层 `QSA`）把 1M 超长上下文的 KV 空间压至约 `8 GB` 量级。
- **个人设备选型**：同显存预算优先选大一档的 **4-bit 量化版本**，务必为系统与对话留出余量避免触发显卡 PCIe 溢出或 Mac 硬盘 Swap；跨平台部署推荐 **Ollama**，Apple Silicon 追求更高吞吐可尝试 **MLX**。

## 相关资源

- **交互式演示文稿 & 逐页讲稿**：页面上方可直接翻阅本次分享的 Slidev 幻灯片（全套讲稿已内嵌于每页演讲者备注），也可查看 [slides.md](./slides.md) 源码。
