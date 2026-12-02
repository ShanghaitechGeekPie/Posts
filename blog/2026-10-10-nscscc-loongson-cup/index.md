---
title: "硬核造芯！GeekPie 战队在 2026 全国“龙芯杯” CPU 设计大赛斩获二等奖与三等奖"
layout: blog
category: news
cover: ./loongson-team.webp
date: "2026-10-10"
author: GeekPie
summary: 2026 年全国大学生计算机系统能力大赛 CPU 设计赛（龙芯杯）全国总决赛落幕，GeekPie_ 与 GeekPie_2 两支本科生队伍凭借自研 SpinalHDL 乱序处理器与完整 Linux 5.14 X11 桌面系统，分获团体赛二等奖与三等奖。
source: 上海科技大学信息科学与技术学院 / 科道书院公众号
sourceUrl: https://sist.shanghaitech.edu.cn/2026/1010/c2858a1127936/page.htm
draft: false
tags:
  - GeekPie
  - GeekPie_HardCore
  - 龙芯杯
  - LoongArch
  - SpinalHDL
  - 芯片设计
  - FPGA
---

近日，2026 年全国大学生计算机系统能力大赛 CPU 设计赛（“龙芯杯”）全国总决赛圆满落幕。在全国超过 70 所院校、100 余支参赛队伍的激烈角逐中，由上海科技大学信息科学与技术学院本科生与 **GeekPie_ 技术协会（GeekPie_HardCore 方向）** 成员组成的两支参赛队伍同场突破、双双斩获全国大奖，分别夺得**团体赛二等奖**与**团体赛三等奖**。

![参赛队伍合影（左一潘佑邦、左二李翰泽、中伍行、右二蒋韫泽、右一张皓天）](./loongson-team.webp)

## 获奖团队与指导教师

两支参赛队伍在信息科学与技术学院**刘思廷教授**的悉心指导下完成处理器微结构设计、Linux 系统适配与 FPGA 联调：

- **`GeekPie_` 队（团体赛二等奖）**：信息学院 2024 级计算机科学专业本科生 **李翰泽**（队长，大二）、**伍行**（大二）、**潘佑邦**（大二）、**刘补石**（大二）
- **`GeekPie_2` 队（团体赛三等奖）**：**张皓天**（队长，大一）、**蒋韫泽**（大一）、**宁梓栋**（大二）、**宋梓冬**（大二）

![2026 全国大学生计算机系统能力大赛 CPU 设计赛获奖证书](./loongson-cert.webp)

## 技术方案：从 SpinalHDL 乱序核到 Linux 5.14 全栈开源

“龙芯杯”全国大学生计算机系统能力大赛由教育部高等学校计算机类专业教学指导委员会主办、龙芯中科技术股份有限公司协办（官网：[nscscc.com](https://www.nscscc.com/)）。参赛队伍需要基于国产龙芯架构（LoongArch）自主设计 CPU 及其片上计算系统，并在 FPGA 平台上完成操作系统启动、实际应用运行与性能评测，全面考察计算机体系结构、数字集成电路、操作系统与软硬件协同调试能力。

在本届比赛中，GeekPie 团队完成了从处理器微结构到上层可视化系统的全栈自研，并将核心硬件与内核工程以开源形式沉淀下来：

1. **SpinalHDL 乱序处理器核心（开源仓库：[`nscscc-cpu`](https://github.com/Maotechh/nscscc-cpu)）**：基于 **Scala / SpinalHDL** 面向 **LA32R 指令集**自主设计乱序执行处理器核心，核心流水线配置为 **取指 4、译码/重命名/分派 3、执行发射 4、写回 5、顺序提交 3**，锁定 `TLBNUM=32` 顶层接口契约，并结合 Yosys 综合检查、Chiplab 与 Vivado 自动化验证门禁完成完整 SoC 硬件实现。
2. **Linux 5.14 内核与桌面全栈点亮（开源仓库：[`nscscc-linux-kernel`](https://github.com/Maotechh/nscscc-linux-kernel)）**：针对实验箱 128 MiB DDR 与外设环境完成 **Linux 5.14** 内核及可复现 Buildroot initramfs 移植，打通 100 MHz UART、NT35510 `480×800 RGB565` framebuffer（`/dev/fb0`）、PS/2 键鼠、UE11 USB Full-Speed Host/HID 鼠标设备与网络栈（同时支持 NFSv3 根文件系统启动），在无 GPU 与 OpenGL 依赖下流畅启动 `X.Org + Fluxbox + XTerm` 轻量 X11 桌面与自部署交互应用。

![参赛队伍作品在 FPGA 平台上成功运行 Linux 操作系统、可视化桌面与交互应用](./loongson-linux-demo.webp)

## 课程筑基与极客社团传帮带

本届比赛 `GeekPie_` 与 `GeekPie_2` 两支全大一、大二低年级本科生队伍能够在全国百余支劲旅中脱颖而出，正得益于学院系统课程教学与 **GeekPie_ 社团（GeekPie_HardCore 方向）** 长期实战文化的深度协同。

信息学院《计算机体系结构》课程帮助同学们建立起处理器微架构与软硬件协同的系统观；而 GeekPie_ 社团内长期开展的嵌入式硬件、FPGA 与系统编程传帮带，则让高年级与低年级同学能够在真实硬件工程中紧密协作、快速迭代，把课堂上的体系结构原理真正跑通在自己的硅前 RTL 与开源 Linux 系统之上。

---

> 延伸阅读：科道书院微信公众号同步报道见 [《科道书院 GeekPie 社团荣获 2026 全国大学生计算机系统能力大赛 CPU 设计“龙芯杯”赛多个奖项》](https://mp.weixin.qq.com/s/CTrfbpxOsLTqIlLUzOdIIg)。
