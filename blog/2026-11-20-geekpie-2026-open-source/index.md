---
title: "从 TechPie 到校园 MCP：2026 GeekPie_ 开源校园工具全家桶盘点"
layout: blog
category: tech
cover: ./opensource-cover.webp
date: "2026-11-20"
author: GeekPie
summary: 盘点 2026 年 GeekPie_ 社团与核心成员在 GitHub 持续产出的开源工程：全平台校园客户端 TechPie、EAMS 选课重构脚本 BetterEAMS、校园 MCP 与大模型工具链，以及龙芯杯 LA32R 乱序核与 Linux 5.14 全栈开源仓库。
source: GitHub @ShanghaitechGeekPie
sourceUrl: https://github.com/ShanghaitechGeekPie
draft: false
tags:
  - GeekPie
  - 开源
  - TechPie
  - BetterEAMS
  - MCP
  - 龙芯杯
---

技术社团最直观的语言，往往写在代码提交记录里。回望 2026 年，**GeekPie_** 团队与社团成员在 [GitHub 开源组织（@ShanghaitechGeekPie）](https://github.com/ShanghaitechGeekPie) 及核心骨干个人仓库中持续输出，从日常选课查课表、AI Agent 基础设施到国产指令集乱序 CPU 与 Linux 内核移植，围绕 **“用工程能力改善校园体验、用开源代码沉淀硬核积累”** 交出了一份极具 Geek 质感的年度全栈答卷。

## 1. 校园高频效率工具：TechPie 与 BetterEAMS

- [**TechPie**](https://techpie.geekpie.club/)（仓库：[HeZeBang/TechPie-flutter](https://github.com/HeZeBang/TechPie-flutter)，基于 Dart / Flutter，迭代至 `v1.0.8`）：面向全校师生的跨平台校园服务客户端，全面覆盖 **iOS、macOS、Windows、Android、HarmonyOS 与 Linux**，并适配 **Apple Watch 与鸿蒙手表**：
  - **课表与考试日程**：自动定位当前教学周，整合学期考试安排，支持自定义课程并一键导出标准 `.ics` 日历；
  - **Deadlines 与桌面小组件**：自动聚合 Gradescope 与课程作业截止时间，配备倒计时进度条与 iOS / macOS 多尺寸桌面小组件；
  - **校园卡与场馆服务**：支持在线/离线付款码与手表端抬腕支付、体育场馆（羽毛球、网球、匹克球）原生预约以及 ELRC 课程录播播放，并通过 GeekPie SSO 与 eGate 会话自动保活免去反复登录。
- [**BetterEAMS**](https://github.com/Maotechh/BetterEAMS)（14 Stars）：社团成员开源的 Tampermonkey 用户脚本，专门将上科大传统 EAMS 选课页面重构为清晰高效的现代化选课工作台——提供实时可视化课表网格、多维度课程筛选、培养方案缺口提示（plan-gap hints）、课程收藏夹以及直接对接原生 EAMS 接口的选退课操作。

## 2. AI Agent 与校内大模型工具链

顺应 2026 年校内 AI Agent 与 CLI 编码助手的普及浪潮，GeekPie 成员第一时间打通了校园系统与大语言模型之间的关键一公里：

- [**shanghaitech-mcp**](https://github.com/ShanghaitechGeekPie/shanghaitech-mcp)（TypeScript，2026 年 11 月开源）：面向上海科技大学校园系统的 **MCP（Model Context Protocol）Server**，封装 IDS 统一身份认证与校园平台接口，让支持 MCP 的 AI 客户端安全可控地辅助处理校园信息查询任务；
- [**dsh-shanghaitech**](https://github.com/Maotechh/dsh-shanghaitech)（TypeScript）：面向校内同学的 DeepSeek Harness 社区预配置包，预置上海科技大学 GenAI Responses API 参数与标准规则，填入个人校内 API Key 即可开箱使用；
- [**GeekPie-code**](https://github.com/ShanghaitechGeekPie/GeekPie-code)：社团面向终端工作流探索打造的 GeekPie 编码 CLI 工具。

## 3. 硬核系统与芯片：GeekPie_HardCore 龙芯杯与 FPGA 开源栈

除了上层软件，面向体系结构、数字硬件与操作系统的底层实践也通过完整开源沉淀了下来，直接支撑起 GeekPie 在今年 [2026 全国“龙芯杯” CPU 设计大赛](/posts/blog/2026-10-10-nscscc-loongson-cup) 中的双双获奖：

- [**nscscc-cpu**](https://github.com/Maotechh/nscscc-cpu)：2026 龙芯杯 LA32R 乱序处理器开源工程，基于 **Scala / SpinalHDL** 构建，采用 **取指 4、译码/重命名/分派 3、执行发射 4、写回 5、顺序提交 3** 流水线架构与 `TLBNUM=32` 顶层接口，并配有自动化综合门禁与仿真验证流水线；
- [**nscscc-linux-kernel**](https://github.com/Maotechh/nscscc-linux-kernel)：面向 LA32R FPGA 实验平台（128 MiB DDR）定制移植的 **Linux 5.14 内核与 Buildroot initramfs** 工程，打通 100 MHz UART、NT35510 `480×800 RGB565` framebuffer（`/dev/fb0`）、PS/2 键鼠、UE11 USB Full-Speed Host/HID 外设及网络（支持 NFSv3 root 启动），并在无 GPU 条件下构建出 `X.Org + Fluxbox + XTerm` 轻量 X11 桌面环境；
- [**vivado-parallels-arm64-rosetta**](https://github.com/Maotechh/vivado-parallels-arm64-rosetta)：为苹果芯片（ARM64 Mac）开发者整理的 Parallels Ubuntu + Rosetta x86_64 转译环境安装运行 AMD Vivado 完整开源方案。

## 4. 校园网络、手册与选课评价基建

围绕校内网络体验与新生信息平权，GeekPie 长期维护的公共基建项目今年同样保持高频迭代：

- [**geektrust**](https://github.com/ShanghaitechGeekPie/geektrust)（Go）：面向校园远程内网访问开发的轻量级 **开源 aTrust VPN 替代实现**，命令行友好、跨平台轻量运行；
- [**net-loginer**](https://github.com/ShanghaitechGeekPie/net-loginer) 与 [**enable-shanghaitech-ipv6**](https://github.com/ShanghaitechGeekPie/enable-shanghaitech-ipv6)：分别解决新版校园网自动验证登录与本地可用 IPv6 环境快速配置问题；
- [**shanghaitech-mirror-frontend**](https://github.com/ShanghaitechGeekPie/shanghaitech-mirror-frontend)：持续维护与焕新上科大开源软件镜像站前端页面，保障校内软件包与系统镜像的高速分发；
- [**WikiTech（上科手册）**](https://github.com/ShanghaitechGeekPie/WikiTech) 与 [**fresh（新生生存手册）**](https://github.com/ShanghaitechGeekPie/fresh)：由社团多位核心成员协同维护，持续沉淀上科大选课攻略、生活指南与技术入门手册；
- **CourseBench 与 DDL 矩阵**（[`coursebench-next`](https://github.com/ShanghaitechGeekPie/coursebench-next)、[`coursebench-script`](https://github.com/ShanghaitechGeekPie/coursebench-script)、[`NextDDL`](https://github.com/ShanghaitechGeekPie/NextDDL)）：持续打磨课程评价社区架构、选课系统内嵌脚本与跨平台 DDL 追踪平台。

## 5. 把极客精神写进活动现场

GeekPie 的每一次线下亮相，都带着自己的代码印记：

- [**VibeCodinPie**](https://github.com/ShanghaitechGeekPie/VibeCodinPie)（JavaScript）：今年 3 月 [Pi Day 极客派对](/posts/blog/2026-03-13-piday) 的全场人气互动系统——观众扫码输入自然语言灵感后，AI 实时生成 Strudel Live Coding 代码并在现场音箱和大屏上实时奏响电子乐；
- [**GeekPie-Member-Card**](https://github.com/ShanghaitechGeekPie/GeekPie-Member-Card)（Python）：2026 年 10 月招新季面向新成员开源的程序化 **3D 成员卡模型** 工程；
- [**2026Club-cluture-festival-assets**](https://github.com/ShanghaitechGeekPie/2026Club-cluture-festival-assets)（Python）：2026 社团文化节期间沉淀下的展示物料脚本工程。

---

代码写在校内，价值开源向全校。欢迎访问 [github.com/ShanghaitechGeekPie](https://github.com/ShanghaitechGeekPie) 浏览完整仓库清单，随时通过 Issue 或 PR 加入 GeekPie_ 的共创行列！
