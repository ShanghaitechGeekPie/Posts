---
title: "OpenClaw 案例分享"
layout: event
cover: ./cover.webp
date: "2026-04-08"
place: 上海科技大学教学中心 101
slides: ./slides.pdf
summary: 李翰泽（Maotechh）在教学中心 101 带来的《OpenClaw 案例分享》，结合个人助手与示波器实验数据自动化两个场景演示 Agent 落地实践。
guest:
  - Maotechh/李翰泽 · 主讲
tags:
  - AI
  - OpenClaw
  - Agent
  - 分享会
draft: false
---

2026 年 4 月 8 日，**李翰泽（Maotechh）** 在 **上海科技大学教学中心 101** 带来了 **《OpenClaw 案例分享》**。

![OpenClaw 案例分享现场（教学中心 101）](./cover.webp)

## 分享内容

本次分享围绕日常工作流与科研实验中的真实痛点，演示了两个 OpenClaw Agent 落地案例：

1. **落地案例 1：个人助手**
   - 接入 WorkBuddy 与微信 ClawBot，一句话联动调度 Apple 日历、提醒事项（`remindctl`）与备忘录；
   - 发送碎片链接即可由 Agent 自动摘要并沉淀至个人笔记，同时按日程自动生成每日（21:00）与每周（周五 18:00）复盘报告。
2. **落地案例 2：数据自动化处理——以示波器为例**
   - 针对传统实验手工调节示波器、记录波形耗时较长且人工操作一致性偏低的痛点，构建 Osc Agent；
   - 通过 **收到 Prompt → 调用 Skill 触发硬件采集 → 回传波形数据（`waveform_data.txt`、`one_cycle_data.json`）→ 自动编写分析脚本（`analyze_waveform.py`）→ 输出统计与波形分析报告** 的五步工作流，实现实验采集与后处理全自动化。
