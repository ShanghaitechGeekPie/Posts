---
title: "GeekPie_HPC 在 SC20 国际超算大赛获亚洲第三，并受邀发表 IEEE TPDS 论文"
layout: blog
category: news
cover: ./team.webp
date: "2020-11-30"
author: GeekPie
summary: SC20 国际大学生超算大赛首次全线上举行，GeekPie_HPC 历经 72 小时云端超算鏖战取得亚洲第三、中国第三、上海第一、全球第九的佳绩；赛后团队更受并行与分布式系统期刊 IEEE TPDS 邀请发表 MemXCT 复现评论论文。
source: 上海科技大学信息科学与技术学院
sourceUrl: https://sist.shanghaitech.edu.cn/2020/1130/c2858a58022/page.htm
draft: false
tags:
  - GeekPie
  - GeekPie_HPC
  - 超算
  - SC
  - 高性能计算
---

2020 年 11 月，**SC20 国际大学生超算大赛**（SC20 Virtual Student Cluster Competition）首次全面转为全线上云端赛制。由上海科技大学信息学院 6 名本科生 —— **杨易为**（队长，2018 级）与 2017 级队员 **孟奕璇**、**柳煜辰**、**吴天元**、**徐子钧**、**徐开元** 组成的 **GeekPie_HPC** 代表队，与 MIT、ETH Zurich、UIUC、UT-Austin、UCSD、NTU、清华、北大、上海交大等全球 19 所知名高校代表队连续奋战 72 小时，最终斩获**亚洲参赛队第三名（全球总排名第九名）、中国大陆第三、上海高校第一**的优异成绩。

![SC20 GeekPie_HPC 参赛团队合影](./team.webp)

### 72 小时云上超算首秀

受疫情影响，SC20 首次将赛制从“限定功耗搭建实体集群”革新为在微软 Azure 高性能计算云上以**限定总计算费用**（3200 美元、末期追加至 3700 美元）完成所有赛题。团队需在 72 小时内完成 Benchmark 基准测试、CESM 大气模拟、GROMACS 生物分子动力学模拟、MemXCT 新型 X 射线 CT 影像重建及神秘应用 MiniVite 图分析任务：

- **MemXCT 与 MiniVite 双项全场第二**：由 **孟奕璇** 和 **柳煜辰** 主导调优，跑出全场前列性能；
- **IO500 存储基准测试全程第三**：由 **徐子钧** 负责完成。

![72 小时不间断线上超算比拼现场](./scene.webp)

![开赛期间实时系统负载与集群监测看板](./monitor.webp)

### 复现研究登上 *IEEE TPDS*

尤为难得的是，赛后 **GeekPie_HPC** 凭借在 SC20 期间对 *MemXCT* 重构算法在多组大型 CT 数据集与异构多级缓冲参数上的严谨验证和强扩展性量化剖析，正式获并行与分布式系统领域期刊 ***IEEE Transactions on Parallel and Distributed Systems*（IEEE TPDS）** 邀请撰写复现评论论文（Critique Paper），题为 ***Reproducibility: Performance Evaluation of MemXCT on Azure CycleCloud Platform***。

![CompXCT 与 MemXCT 算法架构与内存优化流程对比图](./memxct.webp)

> 延伸阅读：[《上科大本科生超算队受邀撰写 SC20 复现赛题评论论文》](https://sist.shanghaitech.edu.cn/2021/1129/c2858a166289/page.htm)
