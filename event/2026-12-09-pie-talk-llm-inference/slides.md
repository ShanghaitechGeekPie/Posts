---
theme: default
title: 大模型推理为什么这么吃显存？从 KV Cache 到本地量化
info: |
  Pie Talk · 2026-12 · 李翰泽
  从 KV Cache、显存带宽瓶颈、4-bit 分组量化到 Qwen4-35B-A3B 架构解析。
author: 李翰泽 · GeekPie Association
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: Source Han Sans SC, PingFang SC, Helvetica Neue
  mono: Menlo, SF Mono
  provider: none
colorSchema: light
---

<div class="h-[460px] flex flex-col justify-between py-2">
  <div class="meta-line">GeekPie Association · Pie Talk · 2026-12</div>
  <div>
    <div class="text-5xl font-extrabold tracking-tight leading-tight text-slate-900">
      大模型推理为什么这么吃显存？
    </div>
    <div class="text-2xl text-slate-500 font-medium mt-4">从 KV Cache 到本地量化</div>
  </div>
  <div class="flex items-center justify-between border-t border-slate-200 pt-4 text-sm text-slate-500">
    <span>主讲：李翰泽</span>
    <span>信息学院 SIST 1A-200</span>
  </div>
</div>

<!--
大家好，我是李翰泽。

开始之前先做个小调查：在自己电脑上跑过本地大模型的同学，可以举一下手吗？

好，有同学试过，没试过也没关系，以后自己折腾大概率都会遇到两个挺让人困惑的现象：第一个是，明明下了一个看着不算大的模型，结果显存一下就满了，根本装不进去；第二个是，好不容易装进去了，电脑风扇都不怎么转，机身也不怎么烫，但屏幕上的字就是蹦得很慢。

今天这不到一个小时，咱们就来把这两件事背后的原因搞明白。不需要学过深度学习，也不需要学过操作系统，知道数组是什么、大概记得矩阵怎么乘就行。

顺便先统一一下叫法：独立显卡自己专用的高速内存叫显存，苹果 Mac 上是 CPU 和 GPU 共用的统一内存，今天为了好聊，咱们统一都叫显存。先别急着讲原理，我先给大家看一组我自己笔记本上跑出来的实验结果，挺反直觉的。
-->

---

# 同一个 `1.5B` 模型，压小 `72%` 为什么反而快了 `3.25×`？

<div class="grid grid-cols-2 gap-12 pt-5">
  <div>
    <div class="text-sm font-bold text-slate-500 mb-2">模型文件体积</div>
    <div class="flex items-baseline gap-3 mb-5">
      <span class="hero-num text-6xl text-emerald-600">−72%</span>
      <span class="text-sm text-slate-500 font-mono">3.09 GB → 0.87 GB</span>
    </div>
    <svg viewBox="0 0 430 116" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
      <line x1="94" y1="8" x2="94" y2="92" stroke="#cbd5e1" stroke-width="1.2"/>
      <line x1="174" y1="8" x2="174" y2="92" stroke="#f1f5f9" stroke-width="1"/>
      <line x1="254" y1="8" x2="254" y2="92" stroke="#f1f5f9" stroke-width="1"/>
      <line x1="334" y1="8" x2="334" y2="92" stroke="#f1f5f9" stroke-width="1"/>
      <text x="84" y="31" text-anchor="end" style="font-size:12.5px;font-weight:600;fill:#64748b">16 位原版</text>
      <rect x="94" y="14" width="256" height="26" rx="4" fill="#f8fafc"/>
      <rect x="94" y="14" width="247" height="26" rx="4" fill="#94a3b8"/>
      <text x="350" y="32" style="font-family:'Menlo',ui-monospace,monospace;font-size:12.5px;font-weight:700;fill:#334155">3.09 GB</text>
      <text x="84" y="75" text-anchor="end" style="font-size:12.5px;font-weight:700;fill:#0f172a">4 位压缩版</text>
      <rect x="94" y="58" width="256" height="26" rx="4" fill="#f8fafc"/>
      <rect x="94" y="58" width="70" height="26" rx="4" fill="#059669"/>
      <text x="172" y="76" style="font-family:'Menlo',ui-monospace,monospace;font-size:12.5px;font-weight:700;fill:#059669">0.87 GB</text>
      <text x="94" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">0</text>
      <text x="174" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">1 GB</text>
      <text x="254" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">2 GB</text>
      <text x="334" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">3 GB</text>
    </svg>
  </div>

  <div class="border-l border-slate-200 pl-11">
    <div class="text-sm font-bold text-slate-500 mb-2">吐字生成速度（tok/s）</div>
    <div class="flex items-baseline gap-3 mb-5">
      <span class="hero-num text-6xl text-blue-600">3.25×</span>
      <span class="text-sm text-slate-500 font-mono">32.3 → 105.1 tok/s</span>
    </div>
    <svg viewBox="0 0 430 116" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
      <line x1="94" y1="8" x2="94" y2="92" stroke="#cbd5e1" stroke-width="1.2"/>
      <line x1="174" y1="8" x2="174" y2="92" stroke="#f1f5f9" stroke-width="1"/>
      <line x1="254" y1="8" x2="254" y2="92" stroke="#f1f5f9" stroke-width="1"/>
      <line x1="334" y1="8" x2="334" y2="92" stroke="#f1f5f9" stroke-width="1"/>
      <text x="84" y="31" text-anchor="end" style="font-size:12.5px;font-weight:600;fill:#64748b">16 位原版</text>
      <rect x="94" y="14" width="240" height="26" rx="4" fill="#f8fafc"/>
      <rect x="94" y="14" width="65" height="26" rx="4" fill="#94a3b8"/>
      <text x="167" y="32" style="font-family:'Menlo',ui-monospace,monospace;font-size:12.5px;font-weight:700;fill:#334155">32.3 tok/s</text>
      <text x="84" y="75" text-anchor="end" style="font-size:12.5px;font-weight:700;fill:#0f172a">4 位压缩版</text>
      <rect x="94" y="58" width="240" height="26" rx="4" fill="#f8fafc"/>
      <rect x="94" y="58" width="210" height="26" rx="4" fill="#2563eb"/>
      <text x="312" y="76" style="font-family:'Menlo',ui-monospace,monospace;font-size:12.5px;font-weight:700;fill:#2563eb">105.1 tok/s</text>
      <text x="94" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">0</text>
      <text x="174" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">40</text>
      <text x="254" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">80</text>
      <text x="334" y="110" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">120 tok/s</text>
    </svg>
  </div>
</div>

<div class="spec-strip">
  <span>Apple M3 Pro (18 GB)</span>
  <span>·</span>
  <span>Qwen2.5-1.5B-Instruct</span>
  <span>·</span>
  <span>本机短对话实测</span>
</div>

<!--
这是我在自己笔记本上跑出来的真实数据。两边跑的是同一个 1.5B 模型——也就是模型训练完存下来的 15 亿个小数，业内叫参数或权重。

先看左边的文件体积。上面 16 位原版占 3.09 GB；下面把每个小数压成只占 4 个二进制位的小整数后，文件直接缩到 0.87 GB，小了七成多，这很好理解。

可你看右边。单位 tok/s 是每秒生成多少个 token，中文里差不多就是一个字或常用词，后面咱们就直接说“词”或“字”了。吐字速度竟然从每秒 32 个词涨到了 105 个，快了三倍多！你想啊，把 16 位小数压成 4 位整数后，真要做乘法前总得先还原回小数吧？多干了一步还原的活，按理说应该更慢才对，为什么反而快了三倍多呢？
-->

---

# 今天我们要搞清楚的三件事

<div class="divide-y divide-slate-200 border-y border-slate-200 mt-5 text-[1.12rem] font-bold text-slate-800">
  <div class="flex items-baseline gap-6 py-4">
    <span class="font-mono text-red-600 text-base">01</span>
    <span><strong>为什么这么吃显存？</strong>名叫 <code>7B</code> 为何塞不进 <code>8 GB</code> 显卡？权重装下了，聊长了为什么还是会爆？</span>
  </div>
  <div class="flex items-baseline gap-6 py-4">
    <span class="font-mono text-red-600 text-base">02</span>
    <span><strong>为什么吐字这么慢，压小了反而变快？</strong>风扇不转速度卡在哪？<code>4-bit</code> 多一步还原为何反快 3 倍？</span>
  </div>
  <div class="flex items-baseline gap-6 py-4">
    <span class="font-mono text-blue-600 text-base">03</span>
    <span><strong>实战里该怎么用？</strong>把模型压小（量化）会踩什么坑？新架构怎么优化？自己的电脑该怎么挑模型？</span>
  </div>
</div>

<div v-click class="mt-8 pt-4 flex items-center justify-between text-sm text-slate-500 font-mono">
  <span>01 显存与 KV Cache</span>
  <span>→</span>
  <span>02 显存带宽瓶颈</span>
  <span>→</span>
  <span>03 4-bit 量化与踩坑</span>
  <span>→</span>
  <span class="text-blue-700 font-bold">04 新架构与本地选型</span>
</div>

<!--
带着这个疑问，今天我们主要搞清楚这三件事。

第一件，大模型为什么这么吃显存？为什么一个叫 7B 的模型，8 GB 显卡塞不下？而且就算把权重装进去了，对话一聊长，显存为什么还是会被撑爆？

第二件，为什么电脑风扇都不怎么转，吐字却很慢？还有刚才那个反直觉的现象：把权重压成 4 位，多了一步还原计算，为什么反而快了三倍多？

第三件，落实到实际使用上。刚才说的把小数压成低位整数，业内叫“量化”——我自己本地做量化时踩过什么坑？最新的模型架构又是怎么绕开这些限制的？最后，大家想在自己电脑上跑模型，到底该怎么挑？

[click] 这三件事，我们拆成下面四个部分一步一步往下讲。
-->

---
layout: section
---

<div class="section-header">
  <span class="section-num">PART 01 / 04</span>
</div>

# 显存里到底存了什么？

## 静态权重、注意力机制与 KV Cache

<!--
先看第一部分：打开显存看看，大模型跑起来的时候，里面到底装了哪两大块东西。
-->

---

# 第一大块：静态权重——`7B` 是 70 亿个数字，不是 `7 GB`

<div class="pt-3">
<svg viewBox="0 0 820 226" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <rect x="180" y="24" width="140" height="162" fill="rgba(5,150,105,0.045)"/>
  <line x1="180" y1="24" x2="180" y2="186" stroke="#94a3b8" stroke-width="1.2"/>
  <line x1="320" y1="16" x2="320" y2="186" stroke="#dc2626" stroke-width="1.6" stroke-dasharray="5 4"/>
  <line x1="460" y1="24" x2="460" y2="186" stroke="#f1f5f9" stroke-width="1"/>
  <line x1="600" y1="24" x2="600" y2="186" stroke="#f1f5f9" stroke-width="1"/>
  <line x1="740" y1="24" x2="740" y2="186" stroke="#f1f5f9" stroke-width="1"/>
  <line x1="180" y1="186" x2="752" y2="186" stroke="#cbd5e1" stroke-width="1.2"/>
  <text x="328" y="24" style="font-size:12px;font-weight:700;fill:#dc2626">8 GB 常见显卡上限</text>
  <text x="168" y="60" text-anchor="end" style="font-size:13.5px;font-weight:700;fill:#334155">FP32 单精度</text>
  <text x="168" y="77" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">4 字节 / 参数</text>
  <rect x="180" y="48" width="560" height="24" rx="4" fill="#f8fafc"/>
  <rect x="180" y="48" width="534" height="24" rx="4" fill="#94a3b8"/>
  <text x="724" y="65" style="font-family:'Menlo',ui-monospace,monospace;font-size:13px;font-weight:700;fill:#475569">30.5 GB</text>
  <text x="168" y="112" text-anchor="end" style="font-size:13.5px;font-weight:700;fill:#0f172a">BF16 半精度</text>
  <text x="168" y="129" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">2 字节 / 参数</text>
  <rect x="180" y="100" width="560" height="24" rx="4" fill="#f8fafc"/>
  <rect x="180" y="100" width="266" height="24" rx="4" fill="#dc2626"/>
  <text x="456" y="117" style="font-family:'Menlo',ui-monospace,monospace;font-size:13px;font-weight:700;fill:#dc2626">15.2 GB</text>
  <text x="168" y="162" text-anchor="end" style="font-size:13.5px;font-weight:800;fill:#059669">4-bit 量化</text>
  <text x="168" y="179" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#059669">~0.56 字节 / 参数</text>
  <rect x="180" y="150" width="560" height="24" rx="4" fill="#f8fafc"/>
  <rect x="180" y="150" width="75" height="24" rx="4" fill="#059669"/>
  <text x="265" y="167" style="font-family:'Menlo',ui-monospace,monospace;font-size:13px;font-weight:700;fill:#059669">~4.3 GB ✓</text>
  <text x="180" y="206" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">0</text>
  <text x="320" y="206" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#dc2626">8 GB</text>
  <text x="460" y="206" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">16 GB</text>
  <text x="600" y="206" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">24 GB</text>
  <text x="740" y="206" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">32 GB</text>
</svg>
</div>

<div class="caption mt-3 font-mono">
  按 Qwen2.5-7B 实际 7.62B 参数计 · 仅计静态权重，不含对话缓存
</div>

<!--
显存里第一大块，是模型本身的参数，叫静态权重——训好后这些小数就固定不动了。

很多人看到“7B 模型”会下意识以为它占 7 GB。其实 B 是 billion，十亿，说的是参数个数，不是字节数。比如 Qwen2.5-7B 实际有 76.2 亿个参数。占多大显存，取决于每个参数用几个字节来存。

如果用写 C 语言最熟悉的单精度浮点数，也就是图上的 FP32，一个数占 4 字节，乘起来要 30 GB 多。推理不需要这么高精度，现在一般用 16 位半精度，比如图上的 BF16，每个数占 2 字节，体积砍一半变成 15 GB 多。

但你看红线，15 GB 多还是远远超出常见游戏本的 8 GB 显卡。想塞进去，就得压成 4-bit 量化，每个参数只占大概半个字节出头，体积一下掉到 4.3 GB，轻松装下。具体怎么压，后面会专门讲。

静态权重算清楚了。那新问题来了：权重装进显存之后，对话一聊长为什么还是会爆呢？要搞懂显存里第二大块东西，先花一分钟补个前置知识：大模型是怎么读题和写答案的。
-->

---

# 前置知识：大模型怎么“读题”和“写答案”？

<div class="pt-1">
<svg viewBox="0 0 820 254" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="pl-arr" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#475569" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <marker id="pl-b" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <rect x="6" y="16" width="152" height="122" rx="8" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.2"/>
  <text x="82" y="36" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#64748b">输入问题（切分成词）</text>
  <rect x="16" y="45" width="40" height="22" rx="4" fill="#ffffff" stroke="#cbd5e1"/><text x="36" y="60" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#0f172a">小红</text>
  <rect x="61" y="45" width="40" height="22" rx="4" fill="#ffffff" stroke="#cbd5e1"/><text x="81" y="60" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#0f172a">养了</text>
  <rect x="106" y="45" width="42" height="22" rx="4" fill="#ffffff" stroke="#cbd5e1"/><text x="127" y="60" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#0f172a">一只</text>
  <rect x="16" y="74" width="46" height="22" rx="4" fill="#eff6ff" stroke="#93c5fd"/><text x="39" y="89" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#1d4ed8">橘猫</text>
  <rect x="68" y="74" width="36" height="22" rx="4" fill="#eff6ff" stroke="#93c5fd"/><text x="86" y="89" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#1d4ed8">它</text>
  <rect x="110" y="74" width="38" height="22" rx="4" fill="#ffffff" stroke="#cbd5e1"/><text x="129" y="89" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#0f172a">的</text>
  <rect x="16" y="103" width="132" height="22" rx="4" fill="#ffffff" stroke="#cbd5e1"/><text x="82" y="118" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#334155">毛 · 是 · 什么 · 颜色？</text>
  <line x1="160" y1="77" x2="180" y2="77" stroke="#475569" stroke-width="1.4" marker-end="url(#pl-arr)"/>
  <rect x="184" y="38" width="110" height="78" rx="8" fill="#ffffff" stroke="#334155" stroke-width="1.4"/>
  <text x="239" y="69" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#0f172a">Embedding</text>
  <text x="239" y="90" text-anchor="middle" style="font-size:11px;fill:#64748b">每词查成向量</text>
  <text x="239" y="106" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;fill:#64748b">1536 个数</text>
  <line x1="296" y1="77" x2="316" y2="77" stroke="#475569" stroke-width="1.4" marker-end="url(#pl-arr)"/>
  <rect x="330" y="18" width="296" height="128" rx="10" fill="#f8fafc" stroke="#e2e8f0" stroke-width="1.2"/>
  <rect x="325" y="13" width="296" height="128" rx="10" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.2"/>
  <rect x="320" y="8" width="296" height="128" rx="10" fill="#ffffff" stroke="#94a3b8" stroke-width="1.4"/>
  <text x="468" y="29" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#475569">×28 层相同结构 (Qwen2.5-1.5B)</text>
  <rect x="336" y="42" width="124" height="80" rx="7" fill="#eff6ff" stroke="#2563eb" stroke-width="1.5"/>
  <text x="398" y="63" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#1e40af">Attention</text>
  <circle cx="372" cy="84" r="3" fill="#2563eb"/><circle cx="389" cy="84" r="3" fill="#2563eb"/><circle cx="406" cy="84" r="3" fill="#2563eb"/><circle cx="423" cy="84" r="3" fill="#2563eb"/>
  <path d="M 372 84 Q 397 70 423 84 M 389 84 Q 406 74 423 84 M 372 84 Q 389 95 406 84" stroke="#2563eb" stroke-width="1.2" fill="none"/>
  <text x="398" y="110" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#1d4ed8">跨词交换信息</text>
  <line x1="462" y1="82" x2="480" y2="82" stroke="#475569" stroke-width="1.4" marker-end="url(#pl-arr)"/>
  <rect x="486" y="42" width="114" height="80" rx="7" fill="#f8fafc" stroke="#475569" stroke-width="1.4"/>
  <text x="543" y="63" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#0f172a">FFN</text>
  <g stroke="#475569" stroke-width="1.6" stroke-linecap="round">
    <line x1="515" y1="76" x2="515" y2="93"/><line x1="534" y1="76" x2="534" y2="93"/>
    <line x1="553" y1="76" x2="553" y2="93"/><line x1="572" y1="76" x2="572" y2="93"/>
  </g>
  <text x="543" y="110" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#334155">逐词独立计算</text>
  <line x1="628" y1="77" x2="656" y2="77" stroke="#475569" stroke-width="1.4" marker-end="url(#pl-arr)"/>
  <rect x="662" y="38" width="150" height="78" rx="8" fill="#0f172a"/>
  <text x="737" y="64" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#ffffff">输出打分</text>
  <text x="737" y="84" text-anchor="middle" style="font-size:11px;fill:#94a3b8">挑出概率最高的词 →</text>
  <text x="737" y="104" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#38bdf8">吐出第 1 字 “橘”</text>
  <g v-click>
    <rect x="6" y="166" width="394" height="78" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.4"/>
    <text x="22" y="191" style="font-size:13.5px;font-weight:800;fill:#065f46">阶段 1 · 读题（Prefill）</text>
    <text x="22" y="213" style="font-size:12px;fill:#047857">整句问题全是现成的，所有词一口气冲进 28 层算完</text>
    <text x="22" y="233" style="font-size:11.5px;font-weight:700;fill:#059669">读完题，吐出答案的第一个字 “橘”</text>
    <rect x="418" y="166" width="394" height="78" rx="8" fill="#eff6ff" stroke="#2563eb" stroke-width="1.4"/>
    <text x="434" y="191" style="font-size:13.5px;font-weight:800;fill:#1e40af">阶段 2 · 写答案（Decode）</text>
    <text x="434" y="213" style="font-size:12px;fill:#1d4ed8">把 “橘” 拼回末尾预测 “色”，再拼 “色” 预测 “的”</text>
    <text x="434" y="233" style="font-size:11.5px;font-weight:700;fill:#2563eb">后一字依赖前一字，只能一个字一个字往外蹦</text>
  </g>
</svg>
</div>

<!--
现在主流大模型底层都叫 Transformer，咱们用一句话跟着它走一遍。假设我问：“小红养了一只橘猫，它的毛是什么颜色？”

这句话会先拆成一个个词，再查一张词表——图上的 Embedding——把每个词变成一串数字，叫词向量。拿 Qwen2.5-1.5B 举例，每个词对应 1536 个数，也就是 1536 维向量，网络一共堆了 28 层。

接下来，这些向量要一层层穿过这 28 层。每一层只干两件事：蓝色的 Attention 让词和词互相看一看、交换上下文信息；灰色的 FFN 装着很大块的权重矩阵，每个词在里面各算各的，不跟别的词交流。28 层走完，最后一个位置打分吐出第一个字“橘”。

[click] 从发问题到写完答案，分成两个完全不同的阶段：第一阶段 Prefill 就像“读题”，整句问题都是现成的，所有词一口气冲进 28 层一起算完，吐出“橘”；第二阶段 Decode 就像“写答案”，把“橘”拼回末尾预测“色”，再预测“的”。因为后一个字依赖前一个字，只能一个字一个字往外蹦。

下面我们钻进蓝色的 Attention 里，看看模型是怎么读懂“它”指的就是“橘猫”的。
-->

---

# Attention 怎么工作：`Q, K, V` 与多头注意力

<div class="pt-1">
<svg viewBox="0 0 820 238" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="qkv-hi" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <marker id="qkv-lo" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#94a3b8" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <marker id="qkv-out" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#0f172a" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <rect x="262" y="4" width="320" height="36" rx="18" fill="#0f172a"/>
  <text x="422" y="27" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#ffffff">处理 “它” · Q<tspan dy="3" style="font-size:9.5px">它</tspan><tspan dy="-3">：“前面指的是谁？”</tspan></text>
  <g v-click>
    <path d="M 326 40 C 260 60, 145 58, 107 78" fill="none" stroke="#cbd5e1" stroke-width="1.3" marker-end="url(#qkv-lo)"/>
    <path d="M 374 40 C 330 60, 260 60, 236 78" fill="none" stroke="#cbd5e1" stroke-width="1.2" marker-end="url(#qkv-lo)"/>
    <path d="M 422 40 C 402 60, 378 60, 366 78" fill="none" stroke="#cbd5e1" stroke-width="1.2" marker-end="url(#qkv-lo)"/>
    <path d="M 468 40 C 482 58, 492 60, 496 78" fill="none" stroke="#2563eb" stroke-width="2.6" marker-end="url(#qkv-hi)"/>
    <path d="M 512 40 C 556 58, 608 60, 626 78" fill="none" stroke="#cbd5e1" stroke-width="1.2" marker-end="url(#qkv-lo)"/>
    <text x="8" y="114" style="font-size:12.5px;font-weight:800;fill:#475569">K 标签</text>
    <rect x="60" y="83" width="94" height="54" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="107" y="102" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#334155">K<tspan dy="3" style="font-size:9.5px">小红</tspan></text>
    <text x="107" y="122" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;fill:#64748b">12%</text>
    <rect x="72" y="128" width="70" height="4" rx="2" fill="#e2e8f0"/><rect x="72" y="128" width="10" height="4" rx="2" fill="#94a3b8"/>
    <rect x="189" y="83" width="94" height="54" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="236" y="102" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#334155">K<tspan dy="3" style="font-size:9.5px">养了</tspan></text>
    <text x="236" y="122" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;fill:#64748b">5%</text>
    <rect x="201" y="128" width="70" height="4" rx="2" fill="#e2e8f0"/><rect x="201" y="128" width="5" height="4" rx="2" fill="#94a3b8"/>
    <rect x="319" y="83" width="94" height="54" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="366" y="102" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#334155">K<tspan dy="3" style="font-size:9.5px">一只</tspan></text>
    <text x="366" y="122" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;fill:#64748b">6%</text>
    <rect x="331" y="128" width="70" height="4" rx="2" fill="#e2e8f0"/><rect x="331" y="128" width="6" height="4" rx="2" fill="#94a3b8"/>
    <rect x="443" y="80" width="106" height="60" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
    <text x="496" y="100" text-anchor="middle" style="font-size:13.5px;font-weight:800;fill:#1e40af">K<tspan dy="3" style="font-size:10px">橘猫</tspan></text>
    <text x="496" y="121" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:14.5px;font-weight:700;fill:#2563eb">72%</text>
    <rect x="455" y="129" width="82" height="5" rx="2.5" fill="#dbeafe"/><rect x="455" y="129" width="59" height="5" rx="2.5" fill="#2563eb"/>
    <rect x="579" y="83" width="94" height="54" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="626" y="102" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#334155">K<tspan dy="3" style="font-size:9.5px">它</tspan></text>
    <text x="626" y="122" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;fill:#64748b">5%</text>
    <rect x="591" y="128" width="70" height="4" rx="2" fill="#e2e8f0"/><rect x="591" y="128" width="5" height="4" rx="2" fill="#94a3b8"/>
    <rect x="690" y="82" width="122" height="56" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="751" y="102" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#334155">Softmax 归一化</text>
    <text x="751" y="121" text-anchor="middle" style="font-size:10.5px;fill:#64748b">指数放大高分→%</text>
  </g>
  <g v-click>
    <text x="8" y="185" style="font-size:12.5px;font-weight:800;fill:#059669">V 内容</text>
    <line x1="107" y1="137" x2="107" y2="161" stroke="#cbd5e1" stroke-width="1.1"/>
    <line x1="236" y1="137" x2="236" y2="161" stroke="#cbd5e1" stroke-width="1.1"/>
    <line x1="366" y1="137" x2="366" y2="161" stroke="#cbd5e1" stroke-width="1.1"/>
    <line x1="496" y1="140" x2="496" y2="161" stroke="#2563eb" stroke-width="1.8"/>
    <line x1="626" y1="137" x2="626" y2="161" stroke="#cbd5e1" stroke-width="1.1"/>
    <rect x="60" y="162" width="94" height="36" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="107" y="184" text-anchor="middle" style="font-size:11.5px;fill:#64748b">V<tspan dy="2.5" style="font-size:8.5px">小红</tspan><tspan dy="-2.5"> × 0.12</tspan></text>
    <rect x="189" y="162" width="94" height="36" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="236" y="184" text-anchor="middle" style="font-size:11.5px;fill:#64748b">V<tspan dy="2.5" style="font-size:8.5px">养了</tspan><tspan dy="-2.5"> × 0.05</tspan></text>
    <rect x="319" y="162" width="94" height="36" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="366" y="184" text-anchor="middle" style="font-size:11.5px;fill:#64748b">V<tspan dy="2.5" style="font-size:8.5px">一只</tspan><tspan dy="-2.5"> × 0.06</tspan></text>
    <rect x="443" y="162" width="106" height="36" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.6"/>
    <text x="496" y="184" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#065f46">V<tspan dy="2.5" style="font-size:9px">橘猫</tspan><tspan dy="-2.5"> × 0.72</tspan></text>
    <rect x="579" y="162" width="94" height="36" rx="6" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="626" y="184" text-anchor="middle" style="font-size:11.5px;fill:#64748b">V<tspan dy="2.5" style="font-size:8.5px">它</tspan><tspan dy="-2.5"> × 0.05</tspan></text>
    <path d="M 107 198 L 107 222 L 682 222" fill="none" stroke="#0f172a" stroke-width="1.7" marker-end="url(#qkv-out)"/>
    <line x1="236" y1="198" x2="236" y2="222" stroke="#94a3b8" stroke-width="1.1"/>
    <line x1="366" y1="198" x2="366" y2="222" stroke="#94a3b8" stroke-width="1.1"/>
    <line x1="496" y1="198" x2="496" y2="222" stroke="#059669" stroke-width="1.8"/>
    <line x1="626" y1="198" x2="626" y2="222" stroke="#94a3b8" stroke-width="1.1"/>
    <rect x="690" y="162" width="122" height="70" rx="8" fill="#0f172a"/>
    <text x="751" y="191" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#ffffff">加权求和 Σ</text>
    <text x="751" y="214" text-anchor="middle" style="font-size:12px;font-weight:600;fill:#6ee7b7">“它 = 橘猫”</text>
  </g>
</svg>
</div>

<div v-click class="mt-2 pt-2.5 border-t border-slate-200 flex items-center justify-between gap-2 text-xs whitespace-nowrap">
  <span class="font-bold text-slate-700">多头（Multi-Head）= 12 个观察员并行看：</span>
  <span class="px-2 py-1 rounded bg-blue-50 text-blue-800 font-semibold">头1·指代（它→橘猫）</span>
  <span class="px-2 py-1 rounded bg-slate-100 text-slate-700 font-semibold">头2·归属（谁养→小红）</span>
  <span class="px-2 py-1 rounded bg-slate-100 text-slate-700 font-semibold">头3·数量（一只→橘猫）</span>
  <span class="text-slate-400 font-mono">…</span>
</div>

<!--
模型处理到“它”这个词时，得先搞清楚：“它”指的到底是前面谁？

Attention 的思路很像在资料库里查东西。每个词向量进来后，分别乘上三组权重矩阵，算出三个新向量：Q 代表“我要问什么”，K 代表“我身上的标签”，V 代表“我携带的内容”。

[click] 大模型有个铁规矩：每个词只能往回看，不能偷看后面的词。所以“它”拿着自己的 Q，去和自己以及前面每个词的 K 做匹配、打分，再过一个叫 Softmax 的函数，它用指数把高分迅速拉开差距，换算成加起来等于 100% 的注意力比例，所以“橘猫”一下子占到了 72%。

[click] 算出比例后，就按比重去读每个词的 V、加权加起来。算完的新向量融合了前文信息，模型就知道“它”指的就是“橘猫”。

[click] 一句话里往往同时有多种关系，所以 Transformer 会把这 1536 维拆成多个“头”并行看——1.5B 模型拆成 12 个头，每个头管 128 维，就像 12 个观察员，有的盯指代，有的盯归属，有的盯数量。这就是多头注意力，Multi-Head。

这套机制很强，可等模型进入“写答案”阶段、一个字一个字往外蹦时，麻烦就冒出来了。
-->

---

# 写答案的麻烦：不存历史，每蹦 1 个字都要重算？

<div class="pt-2">
<svg viewBox="0 0 820 254" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <pattern id="recomp-hatch" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
      <rect width="8" height="8" fill="#fef2f2"/>
      <line x1="0" y1="0" x2="0" y2="8" stroke="#fecaca" stroke-width="2.5"/>
    </pattern>
  </defs>
  <text x="6" y="34" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#64748b">读完题</text>
  <rect x="66" y="12" width="154" height="34" rx="5" fill="#0f172a"/>
  <text x="143" y="34" text-anchor="middle" style="font-size:12.5px;font-weight:700;fill:#ffffff">小红养了橘猫…颜色？</text>
  <text x="232" y="34" style="font-size:13px;font-weight:800;fill:#2563eb">→ 橘</text>
  <text x="6" y="88" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#64748b">写第2字</text>
  <rect x="66" y="66" width="154" height="34" rx="5" fill="url(#recomp-hatch)" stroke="#f87171" stroke-width="1.3"/>
  <text x="143" y="88" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">整段问题 · 重算</text>
  <rect x="228" y="66" width="60" height="34" rx="5" fill="#0f172a"/>
  <text x="258" y="88" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#ffffff">橘</text>
  <text x="300" y="88" style="font-size:13px;font-weight:800;fill:#2563eb">→ 色</text>
  <text x="6" y="142" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#64748b">写第3字</text>
  <rect x="66" y="120" width="154" height="34" rx="5" fill="url(#recomp-hatch)" stroke="#f87171" stroke-width="1.3"/>
  <text x="143" y="142" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">整段问题 · 重算</text>
  <rect x="228" y="120" width="60" height="34" rx="5" fill="url(#recomp-hatch)" stroke="#f87171" stroke-width="1.3"/>
  <text x="258" y="142" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">橘·重算</text>
  <rect x="296" y="120" width="60" height="34" rx="5" fill="#0f172a"/>
  <text x="326" y="142" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#ffffff">色</text>
  <text x="368" y="142" style="font-size:13px;font-weight:800;fill:#2563eb">→ 的</text>
  <text x="6" y="196" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#64748b">写第4字</text>
  <rect x="66" y="174" width="154" height="34" rx="5" fill="url(#recomp-hatch)" stroke="#f87171" stroke-width="1.3"/>
  <text x="143" y="196" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">整段问题 · 重算</text>
  <rect x="228" y="174" width="60" height="34" rx="5" fill="url(#recomp-hatch)" stroke="#f87171" stroke-width="1.3"/>
  <text x="258" y="196" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">橘·重算</text>
  <rect x="296" y="174" width="60" height="34" rx="5" fill="url(#recomp-hatch)" stroke="#f87171" stroke-width="1.3"/>
  <text x="326" y="196" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">色·重算</text>
  <rect x="364" y="174" width="60" height="34" rx="5" fill="#0f172a"/>
  <text x="394" y="196" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#ffffff">的</text>
  <text x="436" y="196" style="font-size:13px;font-weight:800;fill:#2563eb">→ 。</text>
  <rect x="66" y="226" width="14" height="10" rx="2" fill="url(#recomp-hatch)" stroke="#f87171"/><text x="86" y="235" style="font-size:11.5px;fill:#dc2626">重复计算的旧词</text>
  <rect x="198" y="226" width="14" height="10" rx="2" fill="#0f172a"/><text x="218" y="235" style="font-size:11.5px;fill:#334155">本步新增词</text>
  <line x1="484" y1="12" x2="484" y2="240" stroke="#e2e8f0" stroke-width="1.4"/>
  <text x="654" y="34" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#dc2626">写第 1,000 个词，就要重算前 999 个词</text>
  <text x="654" y="56" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">单步两两匹配 ~50 万次，写第 1,001 个词又重来</text>
  <g v-click>
    <g transform="translate(592,102)">
      <text x="64" y="-24" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#64748b">← 能看到的词 →</text>
      <text x="15" y="-8" text-anchor="middle" style="font-size:11px;fill:#475569">小红</text>
      <text x="49" y="-8" text-anchor="middle" style="font-size:11px;fill:#475569">橘猫</text>
      <text x="83" y="-8" text-anchor="middle" style="font-size:11px;fill:#475569">橘</text>
      <text x="117" y="-8" text-anchor="middle" style="font-size:11px;fill:#475569">色</text>
      <text x="-10" y="15" text-anchor="end" style="font-size:11px;font-weight:600;fill:#475569">小红</text>
      <text x="-10" y="42" text-anchor="end" style="font-size:11px;font-weight:600;fill:#475569">橘猫</text>
      <text x="-10" y="69" text-anchor="end" style="font-size:11px;font-weight:600;fill:#475569">橘</text>
      <text x="-10" y="96" text-anchor="end" style="font-size:11px;font-weight:600;fill:#475569">色</text>
      <rect x="0" y="0" width="30" height="22" rx="3" fill="#2563eb"/><rect x="34" y="0" width="30" height="22" rx="3" fill="#f8fafc" stroke="#e2e8f0"/><rect x="68" y="0" width="30" height="22" rx="3" fill="#f8fafc" stroke="#e2e8f0"/><rect x="102" y="0" width="30" height="22" rx="3" fill="#f8fafc" stroke="#e2e8f0"/>
      <rect x="0" y="27" width="30" height="22" rx="3" fill="#2563eb"/><rect x="34" y="27" width="30" height="22" rx="3" fill="#2563eb"/><rect x="68" y="27" width="30" height="22" rx="3" fill="#f8fafc" stroke="#e2e8f0"/><rect x="102" y="27" width="30" height="22" rx="3" fill="#f8fafc" stroke="#e2e8f0"/>
      <rect x="0" y="54" width="30" height="22" rx="3" fill="#2563eb"/><rect x="34" y="54" width="30" height="22" rx="3" fill="#2563eb"/><rect x="68" y="54" width="30" height="22" rx="3" fill="#2563eb"/><rect x="102" y="54" width="30" height="22" rx="3" fill="#f8fafc" stroke="#e2e8f0"/>
      <rect x="0" y="81" width="30" height="22" rx="3" fill="#2563eb"/><rect x="34" y="81" width="30" height="22" rx="3" fill="#2563eb"/><rect x="68" y="81" width="30" height="22" rx="3" fill="#2563eb"/><rect x="102" y="81" width="30" height="22" rx="3" fill="#2563eb"/>
    </g>
    <text x="654" y="236" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#0f172a">单向规则：旧词看不见新词 → 逐层 K, V 永不变</text>
  </g>
</svg>
</div>

<!--
看看写答案阶段会发生什么。

读完题以后，模型吐出了第一个字“橘”。接下来要预测第二个字“色”，如果什么都不存，模型就得把前面整段问题和“橘”合在一起，从头再算一遍；写第三个字“的”的时候，问题、“橘”、“色”又全得重算一遍。

左边带红色斜线的部分，全在重复干活。你想一下，聊到第 1000 个词，前面 999 个词全得跟着重算，单这一步两两匹配就要做 50 万次，而且这还只是 1 层 1 个头；写第 1001 个词又得从头再来。对话稍微长一点，显卡全在做无用功。

[click] 可前面的旧词，真的有必要重算吗？看右边这张表，每一行代表当前正在算的词，蓝格子代表它能看见哪些词。

因为模型写字是单向的，排在前面的词只能往左看，永远看不见后面新写出来的词。第 1 层里旧词的结果不变，传到第 2 层还是不变，一直传到第 28 层，每一层算出来的 K 和 V 都和当初一模一样，永远不会变。

既然算一次就够了、以后再也不会变，最自然的做法就是把它存下来，别再重算了。
-->

---

# 算过的别重算：`KV Cache` 只存 `K, V`，每层各存一份

<div class="grid grid-cols-[1.45fr_1fr] gap-7 pt-2 items-center">
  <div>
    <svg viewBox="0 0 510 268" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <marker id="kv-b" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
          <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
        </marker>
      </defs>
      <text x="195" y="22" text-anchor="middle" style="font-size:12px;font-weight:600;fill:#64748b">历史词：小红 · 养了 · … · 橘</text>
      <text x="424" y="22" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#2563eb">本步新增：色</text>
      <line x1="48" y1="32" x2="500" y2="32" stroke="#e2e8f0" stroke-width="1"/>
      <text x="20" y="76" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:16px;font-weight:700;fill:#64748b">Q</text>
      <rect x="48" y="48" width="290" height="44" rx="6" fill="#f8fafc" stroke="#cbd5e1" stroke-dasharray="4 3"/>
      <text x="193" y="75" text-anchor="middle" style="font-size:12.5px;fill:#94a3b8">历史词的 Q 用完即弃</text>
      <rect x="352" y="46" width="146" height="48" rx="7" fill="#0f172a"/>
      <text x="425" y="74" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#ffffff">只算 Q<tspan dy="3" style="font-size:9.5px">色</tspan><tspan dy="-3"> 查前文</tspan></text>
      <path d="M 380 94 C 360 110, 326 112, 300 120" fill="none" stroke="#2563eb" stroke-width="1.6" marker-end="url(#kv-b)"/>
      <line x1="425" y1="94" x2="425" y2="118" stroke="#2563eb" stroke-width="1.6" marker-end="url(#kv-b)"/>
      <text x="20" y="154" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:16px;font-weight:700;fill:#2563eb">K</text>
      <rect x="48" y="124" width="290" height="48" rx="6" fill="#f8fafc" stroke="#475569" stroke-width="1.4"/>
      <text x="193" y="152" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#0f172a">已缓存 [ K<tspan dy="3" style="font-size:9.5px">小红</tspan><tspan dy="-3">, …, K</tspan><tspan dy="3" style="font-size:9.5px">橘</tspan><tspan dy="-3"> ]</tspan></text>
      <rect x="352" y="124" width="146" height="48" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.6"/>
      <text x="425" y="152" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#1d4ed8">+ 追加 K<tspan dy="3" style="font-size:9.5px">色</tspan></text>
      <text x="20" y="226" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:16px;font-weight:700;fill:#059669">V</text>
      <rect x="48" y="196" width="290" height="48" rx="6" fill="#f8fafc" stroke="#475569" stroke-width="1.4"/>
      <text x="193" y="224" text-anchor="middle" style="font-size:13px;font-weight:700;fill:#0f172a">已缓存 [ V<tspan dy="3" style="font-size:9.5px">小红</tspan><tspan dy="-3">, …, V</tspan><tspan dy="3" style="font-size:9.5px">橘</tspan><tspan dy="-3"> ]</tspan></text>
      <rect x="352" y="196" width="146" height="48" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.6"/>
      <text x="425" y="224" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#047857">+ 追加 V<tspan dy="3" style="font-size:9.5px">色</tspan></text>
    </svg>
  </div>

  <div v-click class="border-l border-slate-200 pl-6">
    <svg viewBox="0 0 330 268" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <marker id="ml-up" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5" markerHeight="5" orient="auto">
          <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
        </marker>
        <marker id="ml-rw" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5" markerHeight="5" orient="auto">
          <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#475569" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
        </marker>
        <marker id="ml-lw" viewBox="0 0 8 8" refX="1.5" refY="4" markerWidth="5" markerHeight="5" orient="auto">
          <path d="M 7 1.5 L 1.5 4 L 7 6.5" fill="none" stroke="#475569" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
        </marker>
      </defs>
      <rect x="150" y="232" width="170" height="32" rx="16" fill="#0f172a"/>
      <text x="235" y="253" text-anchor="middle" style="font-size:12.5px;font-weight:700;fill:#ffffff">仅送入 “色” (1 个词)</text>
      <line x1="235" y1="232" x2="235" y2="210" stroke="#2563eb" stroke-width="1.8" marker-end="url(#ml-up)"/>
      <rect x="4" y="164" width="122" height="42" rx="6" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.3"/>
      <text x="65" y="183" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#334155">L1 KV 缓存</text>
      <text x="65" y="198" text-anchor="middle" style="font-size:10px;fill:#64748b">读历史 + 追加</text>
      <line x1="130" y1="185" x2="164" y2="185" stroke="#475569" stroke-width="1.4" marker-start="url(#ml-lw)" marker-end="url(#ml-rw)"/>
      <rect x="168" y="164" width="134" height="42" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.5"/>
      <text x="235" y="183" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#1e40af">Layer 1</text>
      <text x="235" y="199" text-anchor="middle" style="font-size:11px;fill:#3b82f6">Attn + 独立 FFN</text>
      <line x1="235" y1="164" x2="235" y2="142" stroke="#2563eb" stroke-width="1.8" marker-end="url(#ml-up)"/>
      <rect x="4" y="96" width="122" height="42" rx="6" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.3"/>
      <text x="65" y="115" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#334155">L2 KV 缓存</text>
      <text x="65" y="130" text-anchor="middle" style="font-size:10px;fill:#64748b">读历史 + 追加</text>
      <line x1="130" y1="117" x2="164" y2="117" stroke="#475569" stroke-width="1.4" marker-start="url(#ml-lw)" marker-end="url(#ml-rw)"/>
      <rect x="168" y="96" width="134" height="42" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.5"/>
      <text x="235" y="115" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#1e40af">Layer 2</text>
      <text x="235" y="131" text-anchor="middle" style="font-size:11px;fill:#3b82f6">Attn + 独立 FFN</text>
      <text x="235" y="84" text-anchor="middle" style="font-size:16px;font-weight:800;fill:#94a3b8">⋮</text>
      <line x1="235" y1="68" x2="235" y2="48" stroke="#2563eb" stroke-width="1.8" marker-end="url(#ml-up)"/>
      <rect x="150" y="10" width="170" height="34" rx="17" fill="#059669"/>
      <text x="235" y="32" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#ffffff">Layer 28 → 吐出 “的”</text>
    </svg>
  </div>
</div>

<!--
把历史词算过的 K 和 V 存进显存里，这就是大家常听到的 KV Cache，也就是显存里占空间的另一大块东西。

先看左边：每个词明明算出了 Q、K、V 三样，为什么只存 K 和 V，不存 Q 呢？因为 Q 是用来提问的。前面那些词的问题，在它们自己那一步就问完了，后面再也不会有人去读旧词的 Q。但 K 和 V 不一样，后面每蹦出一个新词，都要回头去匹配旧词的 K、读取旧词的 V。所以轮到“色”的时候，只算它自己的 Q 去查缓存，再把新算出来的 K 和 V 追加到缓存末尾就行。

[click] 再看右边。缓存得每一层各存一份，因为第 1 层算完的输出会送进第 2 层继续加工，每一层的 K 和 V 都不一样，28 层模型就得存 28 份。而且旧词连 FFN 也不用重算，因为 FFN 本来就是每个词各算各的、互相不交叉，新来的“色”自己从下往上穿过 28 层，每层读一下这一层的缓存、再把自己的追加进去，就够了。

到这里，重复计算的浪费算是省掉了。但新的问题立刻冒出来了：每生成一个新词，这 28 份缓存都要往后长一截。对话一长，它到底会吃掉多少显存呢？我们来算一下。
-->

---

# 存起来的新问题：老架构下 `KV Cache` 比模型大 4 倍

<div class="text-center text-base my-1">

$$\text{每词 KV} = \underbrace{2}_{K,\ V} \times \text{层数} \times \text{KV 套数} \times \text{每头维度} \times \underbrace{2\text{ Bytes}}_{\text{BF16}}$$

</div>

<div class="pt-4">
<svg viewBox="0 0 820 148" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <line x1="224" y1="8" x2="224" y2="132" stroke="#cbd5e1" stroke-width="1.2"/>
  <text x="212" y="42" text-anchor="end" style="font-size:13.5px;font-weight:700;fill:#334155">Llama-2-7B 静态权重</text>
  <text x="212" y="59" text-anchor="end" style="font-size:11.5px;fill:#64748b">（压成 4-bit 后）</text>
  <rect x="224" y="26" width="520" height="30" rx="4" fill="#f8fafc"/>
  <rect x="224" y="26" width="115" height="30" rx="4" fill="#475569"/>
  <text x="350" y="46" style="font-family:'Menlo',ui-monospace,monospace;font-size:13px;font-weight:700;fill:#334155">~3.8 GB</text>
  <text x="212" y="102" text-anchor="end" style="font-size:13.5px;font-weight:800;fill:#dc2626">同配置 32K 词 KV Cache</text>
  <text x="212" y="119" text-anchor="end" style="font-size:11.5px;fill:#dc2626">（32 层 · 32 套全存）</text>
  <rect x="224" y="86" width="520" height="32" rx="4" fill="#dc2626"/>
  <text x="728" y="107" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:13px;font-weight:700;fill:#ffffff">17.2 GB（524 KB / 词 · 比模型本身大 4 倍！）</text>
</svg>
</div>

<div class="caption mt-3 font-mono">
  Llama-2-7B 架构：2 × 32 层 × 32 套 × 128 维 × 2 B = 524,288 B ≈ 524 KB / 词 · 32K (32,768 词) = 17.2 GB
</div>

<!--
这个容量公式就在上面，层数越多、每层存的 KV 套数越多，每个词占的空间就越大。

拿早年经典的 Llama-2-7B 代进去，因为老架构里 32 个头每个都要单独存一套 KV，算下来仅仅多 1 个词，显存里就要多占半兆左右。

你看下面两根柱子。Llama-2-7B 压成 4-bit 后权重才 3.8 GB 左右，可按这种老架构聊到 32K 个词——也就是三万两千多词，大概几十页论文——光 KV Cache 就会长到 17.2 GB，比压缩后的模型大四倍多。权重装进去了，聊着聊着照样撑爆显存。

那怎么办呢？第一个本能反应肯定都是：能不能少存一点？
-->

---

# 怎么少存一点？多个观察员共用资料库（`MHA → MQA → GQA`）

<div class="pt-1">
<svg viewBox="0 0 820 198" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <rect x="8" y="2" width="224" height="192" rx="8" fill="#f8fafc" stroke="#e2e8f0"/>
  <text x="120" y="24" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#475569">MHA（1 对 1 独享）</text>
  <text x="120" y="40" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#64748b">12 个观察员 (Q)</text>
  <g fill="#ffffff" stroke="#94a3b8" stroke-width="1.2">
    <rect x="26" y="48" width="12" height="18" rx="2.5"/><rect x="42" y="48" width="12" height="18" rx="2.5"/><rect x="58" y="48" width="12" height="18" rx="2.5"/><rect x="74" y="48" width="12" height="18" rx="2.5"/>
    <rect x="90" y="48" width="12" height="18" rx="2.5"/><rect x="106" y="48" width="12" height="18" rx="2.5"/><rect x="122" y="48" width="12" height="18" rx="2.5"/><rect x="138" y="48" width="12" height="18" rx="2.5"/>
    <rect x="154" y="48" width="12" height="18" rx="2.5"/><rect x="170" y="48" width="12" height="18" rx="2.5"/><rect x="186" y="48" width="12" height="18" rx="2.5"/><rect x="202" y="48" width="12" height="18" rx="2.5"/>
  </g>
  <g stroke="#cbd5e1" stroke-width="1.2">
    <line x1="32" y1="66" x2="32" y2="128"/><line x1="48" y1="66" x2="48" y2="128"/><line x1="64" y1="66" x2="64" y2="128"/><line x1="80" y1="66" x2="80" y2="128"/>
    <line x1="96" y1="66" x2="96" y2="128"/><line x1="112" y1="66" x2="112" y2="128"/><line x1="128" y1="66" x2="128" y2="128"/><line x1="144" y1="66" x2="144" y2="128"/>
    <line x1="160" y1="66" x2="160" y2="128"/><line x1="176" y1="66" x2="176" y2="128"/><line x1="192" y1="66" x2="192" y2="128"/><line x1="208" y1="66" x2="208" y2="128"/>
  </g>
  <g fill="#fef2f2" stroke="#dc2626" stroke-width="1.2">
    <rect x="26" y="128" width="12" height="24" rx="2.5"/><rect x="42" y="128" width="12" height="24" rx="2.5"/><rect x="58" y="128" width="12" height="24" rx="2.5"/><rect x="74" y="128" width="12" height="24" rx="2.5"/>
    <rect x="90" y="128" width="12" height="24" rx="2.5"/><rect x="106" y="128" width="12" height="24" rx="2.5"/><rect x="122" y="128" width="12" height="24" rx="2.5"/><rect x="138" y="128" width="12" height="24" rx="2.5"/>
    <rect x="154" y="128" width="12" height="24" rx="2.5"/><rect x="170" y="128" width="12" height="24" rx="2.5"/><rect x="186" y="128" width="12" height="24" rx="2.5"/><rect x="202" y="128" width="12" height="24" rx="2.5"/>
  </g>
  <text x="120" y="177" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">12 Q → 12 KV（最占地方）</text>
  <g v-click>
    <rect x="248" y="2" width="224" height="192" rx="8" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="360" y="24" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#475569">MQA（全员共用 1 套）</text>
    <text x="360" y="40" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#64748b">12 个观察员 (Q)</text>
    <g fill="#ffffff" stroke="#94a3b8" stroke-width="1.2">
      <rect x="266" y="48" width="12" height="18" rx="2.5"/><rect x="282" y="48" width="12" height="18" rx="2.5"/><rect x="298" y="48" width="12" height="18" rx="2.5"/><rect x="314" y="48" width="12" height="18" rx="2.5"/>
      <rect x="330" y="48" width="12" height="18" rx="2.5"/><rect x="346" y="48" width="12" height="18" rx="2.5"/><rect x="362" y="48" width="12" height="18" rx="2.5"/><rect x="378" y="48" width="12" height="18" rx="2.5"/>
      <rect x="394" y="48" width="12" height="18" rx="2.5"/><rect x="410" y="48" width="12" height="18" rx="2.5"/><rect x="426" y="48" width="12" height="18" rx="2.5"/><rect x="442" y="48" width="12" height="18" rx="2.5"/>
    </g>
    <g fill="none" stroke="#94a3b8" stroke-width="1.15">
      <path d="M 272 66 C 272 98, 360 98, 360 128"/><path d="M 288 66 C 288 98, 360 98, 360 128"/>
      <path d="M 304 66 C 304 98, 360 98, 360 128"/><path d="M 320 66 C 320 98, 360 98, 360 128"/>
      <path d="M 336 66 C 336 98, 360 98, 360 128"/><path d="M 352 66 C 352 98, 360 98, 360 128"/>
      <path d="M 368 66 C 368 98, 360 98, 360 128"/><path d="M 384 66 C 384 98, 360 98, 360 128"/>
      <path d="M 400 66 C 400 98, 360 98, 360 128"/><path d="M 416 66 C 416 98, 360 98, 360 128"/>
      <path d="M 432 66 C 432 98, 360 98, 360 128"/><path d="M 448 66 C 448 98, 360 98, 360 128"/>
    </g>
    <rect x="326" y="128" width="68" height="24" rx="5" fill="#475569"/>
    <text x="360" y="145" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#ffffff">唯一 KV</text>
    <text x="360" y="177" text-anchor="middle" style="font-size:12px;fill:#64748b">砍太狠，表达力略降</text>
  </g>
  <g v-click>
    <rect x="488" y="2" width="324" height="192" rx="8" fill="#eff6ff" fill-opacity="0.45" stroke="#93c5fd" stroke-width="1.5"/>
    <text x="650" y="24" text-anchor="middle" style="font-size:13.5px;font-weight:800;fill:#1d4ed8">GQA（分组共享 · 主流）</text>
    <text x="650" y="40" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#2563eb">12 个观察员 (Q)</text>
    <g fill="#2563eb">
      <rect x="514" y="48" width="16" height="20" rx="3.5"/><rect x="534" y="48" width="16" height="20" rx="3.5"/><rect x="554" y="48" width="16" height="20" rx="3.5"/>
      <rect x="574" y="48" width="16" height="20" rx="3.5"/><rect x="594" y="48" width="16" height="20" rx="3.5"/><rect x="614" y="48" width="16" height="20" rx="3.5"/>
      <rect x="670" y="48" width="16" height="20" rx="3.5"/><rect x="690" y="48" width="16" height="20" rx="3.5"/><rect x="710" y="48" width="16" height="20" rx="3.5"/>
      <rect x="730" y="48" width="16" height="20" rx="3.5"/><rect x="750" y="48" width="16" height="20" rx="3.5"/><rect x="770" y="48" width="16" height="20" rx="3.5"/>
    </g>
    <g fill="none" stroke="#2563eb" stroke-width="1.3">
      <path d="M 522 68 C 522 98, 572 98, 572 128"/><path d="M 542 68 C 542 98, 572 98, 572 128"/><path d="M 562 68 C 562 98, 572 98, 572 128"/>
      <path d="M 582 68 C 582 98, 572 98, 572 128"/><path d="M 602 68 C 602 98, 572 98, 572 128"/><path d="M 622 68 C 622 98, 572 98, 572 128"/>
      <path d="M 678 68 C 678 98, 728 98, 728 128"/><path d="M 698 68 C 698 98, 728 98, 728 128"/><path d="M 718 68 C 718 98, 728 98, 728 128"/>
      <path d="M 738 68 C 738 98, 728 98, 728 128"/><path d="M 758 68 C 758 98, 728 98, 728 128"/><path d="M 778 68 C 778 98, 728 98, 728 128"/>
    </g>
    <rect x="542" y="128" width="60" height="24" rx="5" fill="#0f172a"/>
    <text x="572" y="145" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#ffffff">KV 1</text>
    <rect x="698" y="128" width="60" height="24" rx="5" fill="#0f172a"/>
    <text x="728" y="145" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#ffffff">KV 2</text>
    <text x="650" y="177" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#1d4ed8">12 Q → 2 KV（省 83% 缓存）</text>
  </g>
</svg>
</div>

<div class="mt-2.5 grid grid-cols-[1.35fr_1fr] gap-5 items-center pt-2.5 border-t border-slate-200">
  <div v-click class="rounded-md bg-slate-50 border border-slate-200 px-3.5 py-2 font-mono text-[0.76rem] leading-relaxed text-slate-700">
    <div class="text-slate-400 text-[0.7rem] font-sans mb-0.5">硬盘上 Qwen2.5-1.5B 模型文件（.safetensors）里的真实矩阵尺寸：</div>
    <div class="whitespace-nowrap"><strong class="text-blue-700 font-sans">算 Q 的矩阵</strong> <span class="text-slate-400 text-[0.68rem]">(q_proj)</span> [<strong>1536</strong>, 1536] <span class="text-slate-500">→ 12 头 × 128</span></div>
    <div class="whitespace-nowrap"><strong class="text-emerald-700 font-sans">算 K 的矩阵</strong> <span class="text-slate-400 text-[0.68rem]">(k_proj)</span> [<strong>&nbsp;256</strong>, 1536] <span class="text-emerald-700 font-semibold">→ &nbsp;2 头 × 128 (1/6)</span></div>
  </div>
  <div v-click class="text-xs space-y-1.5 font-mono">
    <div class="text-slate-500 font-sans font-semibold">同为 7B · 聊 32K 词的 KV 体积：</div>
    <div class="text-red-600 font-bold">Llama-2-7B (32层·MHA 32套)：17.2 GB</div>
    <div class="text-blue-700 font-bold">Qwen2.5-7B (28层·GQA 4套)：1.88 GB（缩至 1/9）</div>
  </div>
</div>

<!--
每个注意力头就像一个独立观察员，多个提问角度很有用，但 12 个观察员真的需要配 12 套独立的资料库吗？

最左边是传统的 MHA，一人配一套专属资料库，太占地方。

[click] 那能不能 12 个人各自提问，但全员共用同一套资料库？这就是 MQA，多查询注意力。虽然大家查的是同一套资料库，但 12 个人各自拿的 Q 不同、问的问题不一样，查出来的关注点自然也各不相同。不过 12 个头被迫共用一套标签，表达力难免会下降。

[click] 于是大家取了个折中：分组共享，比如每 6 个观察员共用一套资料库。这就是现在主流的 GQA，分组查询注意力，缓存一下子省掉八成多。

[click] 打开硬盘上 Qwen2.5-1.5B 的真实权重文件，一眼就能看出来。左下角蓝色的是算 Q 的矩阵，输出 1536 维，绿色的是算 K 的矩阵，只输出 256 维，正好缩成了六分之一，对应 12 个 Q 头共用 2 套 KV，和上面完全对得上。

[click] 落到 7B 模型聊 32K 词，差距更直观：老架构 Llama-2 要 17.2 GB，换到层数略少、加上 GQA 只存 4 套 KV 的 Qwen2.5-7B，直接降到 1.88 GB，缩小到原来的九分之一不到。

好，MQA 和 GQA 砍的都是 KV 的份数。但如果聊到几十万词，就算只剩几套总量还是很大。能不能换个方向，让每一份本身变小呢？
-->

---

# 份数砍完了，还能把每一份压得更小吗？（DeepSeek `MLA`）

<div class="pt-4">
<svg viewBox="0 0 820 198" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="mla-b" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <marker id="mla-g" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#059669" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <rect x="10" y="20" width="194" height="148" rx="8" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.4" stroke-dasharray="5 3"/>
  <text x="107" y="54" text-anchor="middle" style="font-size:13.5px;font-weight:800;fill:#0f172a">“橘猫” 词向量</text>
  <text x="107" y="82" text-anchor="middle" style="font-size:11.5px;fill:#64748b">传统做法展开成几十套 K, V</text>
  <text x="107" y="106" text-anchor="middle" style="font-size:11.5px;fill:#64748b">源头相同，存在大量重复</text>
  <text x="107" y="140" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">✕ 不再先展开全存显存</text>
  <line x1="210" y1="94" x2="292" y2="94" stroke="#2563eb" stroke-width="2" marker-end="url(#mla-b)"/>
  <text x="251" y="79" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#2563eb">乘小矩阵压缩</text>
  <rect x="302" y="58" width="166" height="72" rx="12" fill="#0f172a"/>
  <text x="385" y="89" text-anchor="middle" style="font-size:14px;font-weight:800;fill:#ffffff">短潜向量 c</text>
  <text x="385" y="112" text-anchor="middle" style="font-size:11.5px;fill:#94a3b8">缓存只存一份精简笔记</text>
  <text x="385" y="156" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12.5px;font-weight:700;fill:#059669">缓存压到 &lt; 原来 1/10</text>
  <g v-click>
    <path d="M 474 94 C 520 94, 520 42, 574 42" fill="none" stroke="#059669" stroke-width="1.6" marker-end="url(#mla-g)"/>
    <line x1="474" y1="94" x2="574" y2="94" stroke="#059669" stroke-width="1.6" marker-end="url(#mla-g)"/>
    <path d="M 474 94 C 520 94, 520 146, 574 146" fill="none" stroke="#059669" stroke-width="1.6" marker-end="url(#mla-g)"/>
    <text x="524" y="26" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#059669">用时各自还原</text>
    <rect x="582" y="22" width="224" height="38" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.4"/>
    <text x="694" y="46" text-anchor="middle" style="font-size:12.5px;font-weight:700;fill:#065f46">头 1 读法 → 专属 K₁, V₁</text>
    <rect x="582" y="75" width="224" height="38" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.4"/>
    <text x="694" y="99" text-anchor="middle" style="font-size:12.5px;font-weight:700;fill:#065f46">头 2 读法 → 专属 K₂, V₂</text>
    <rect x="582" y="128" width="224" height="38" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.4"/>
    <text x="694" y="152" text-anchor="middle" style="font-size:12.5px;font-weight:700;fill:#065f46">头 N 读法 → 专属 Kₙ, Vₙ</text>
    <text x="694" y="188" text-anchor="middle" style="font-size:11.5px;fill:#64748b">随模型联合训练，效果接近完整 MHA</text>
  </g>
</svg>
</div>

<!--
还是拿“橘猫”这个词来说。传统做法是根据它的词向量算出几十个头的 K 和 V，再原样存进缓存。可你想啊，这几十套 K 和 V 看着好像互相独立，源头其实只有一个——全都是从“橘猫”这同一个词向量算出来的，里面肯定有大量重复。

那既然源头只有一份，我们能不能先乘一个小矩阵，把“橘猫”浓缩成一条很短的向量——叫潜向量——只把这份精简笔记存进显存里呢？这么一来，缓存体积就能降到原来的十分之一以下。

[click] 真正算注意力的时候，每个观察员再乘自己专属的小矩阵，把这份笔记展开还原成自己要的 K 和 V。大家虽然存的都是同一份笔记，但每个头有自己的读法，还原出来的 K 和 V 依然各不相同，比 MQA 灵活得多。

压到十分之一，信息肯定会有损耗，怎么保证模型不变傻呢？妙就妙在压缩和展开的小矩阵是跟着模型从头一起训练出来的，模型自己学会了只把最有用的信息塞进这条短笔记里、把废话扔掉，所以实测效果非常接近完整 MHA。

这就是 DeepSeek 提出的 MLA，多头潜在注意力。真实的工程实现还会利用矩阵技巧省掉展开开销，今天咱们理解“存精简笔记、用时各自读”这个意思就够了。

好，静态权重和 KV 缓存都弄清楚了。我们把它们放进一台真实笔记本里，看看显存什么时候会被撑满。
-->

---

# 放到一台 `18 GB` 笔记本上：显存何时会被撑满？

<div class="pt-1">
<svg viewBox="0 0 820 250" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <rect x="484" y="24" width="80" height="190" fill="rgba(217,119,6,0.075)"/>
  <rect x="564" y="24" width="80" height="190" fill="rgba(220,38,38,0.05)"/>
  <line x1="204" y1="24" x2="204" y2="214" stroke="#cbd5e1" stroke-width="1.2"/>
  <line x1="304" y1="24" x2="304" y2="214" stroke="#f1f5f9" stroke-width="1"/>
  <line x1="404" y1="24" x2="404" y2="214" stroke="#f1f5f9" stroke-width="1"/>
  <line x1="484" y1="20" x2="484" y2="214" stroke="#d97706" stroke-width="1.6" stroke-dasharray="5 4"/>
  <line x1="564" y1="20" x2="564" y2="214" stroke="#dc2626" stroke-width="2"/>
  <line x1="204" y1="214" x2="646" y2="214" stroke="#cbd5e1" stroke-width="1.2"/>
  <text x="478" y="15" text-anchor="end" style="font-size:11px;font-weight:700;fill:#d97706">~14 GB 可用线</text>
  <text x="524" y="15" text-anchor="middle" style="font-size:10px;font-weight:700;fill:#b45309">系统 ~4 GB</text>
  <text x="570" y="15" style="font-size:11px;font-weight:800;fill:#dc2626">18 GB 物理内存</text>
  <text x="660" y="15" style="font-size:11px;font-weight:700;fill:#64748b">合计与状态</text>
  <text x="204" y="230" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;fill:#64748b">0</text>
  <text x="304" y="230" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;fill:#64748b">5 GB</text>
  <text x="404" y="230" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;fill:#64748b">10 GB</text>
  <text x="484" y="230" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#d97706">14</text>
  <text x="564" y="230" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#dc2626">18</text>
  <text x="644" y="230" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;fill:#64748b">22 GB</text>
  <rect x="204" y="238" width="11" height="11" rx="2" fill="#1e293b"/><text x="220" y="248" style="font-size:11px;fill:#475569">静态权重</text>
  <rect x="284" y="238" width="11" height="11" rx="2" fill="#dc2626"/><text x="300" y="248" style="font-size:11px;fill:#475569">KV Cache</text>
  <text x="194" y="52" text-anchor="end" style="font-size:12px;font-weight:700;fill:#0f172a">Qwen 7B 16位 (GQA) · 32K</text>
  <rect x="204" y="35" width="304" height="24" rx="2" fill="#1e293b"/>
  <rect x="508" y="35" width="38" height="24" rx="2" fill="#dc2626"/>
  <text x="356" y="51" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#ffffff">15.2 GB</text>
  <text x="527" y="51" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10px;font-weight:700;fill:#ffffff">1.9</text>
  <text x="660" y="52" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#d97706">17.1 GB · ⚠ 触发 Swap</text>
  <g v-click>
    <text x="194" y="96" text-anchor="end" style="font-size:12px;font-weight:700;fill:#0f172a">Qwen 7B 4-bit (GQA) · 32K</text>
    <rect x="204" y="79" width="86" height="24" rx="2" fill="#1e293b"/>
    <rect x="290" y="79" width="38" height="24" rx="2" fill="#dc2626"/>
    <text x="247" y="95" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#ffffff">4.3</text>
    <text x="309" y="95" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10px;font-weight:700;fill:#ffffff">1.9</text>
    <text x="660" y="96" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#059669">6.2 GB · ✓ 很宽裕</text>
  </g>
  <g v-click>
    <text x="194" y="140" text-anchor="end" style="font-size:12px;font-weight:800;fill:#dc2626">Llama-2-7B 4-bit (MHA) · 32K</text>
    <rect x="204" y="123" width="76" height="24" rx="2" fill="#1e293b"/>
    <rect x="280" y="123" width="344" height="24" rx="2" fill="#dc2626"/>
    <text x="242" y="139" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#ffffff">3.8</text>
    <text x="452" y="139" text-anchor="middle" style="font-size:11px;font-weight:800;fill:#ffffff">KV Cache 17.2 GB</text>
    <text x="660" y="140" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#dc2626">21.0 GB · ✕ 撑爆显存</text>
  </g>
  <g v-click>
    <line x1="20" y1="165" x2="808" y2="165" stroke="#e2e8f0" stroke-width="1.2" stroke-dasharray="4 3"/>
    <text x="194" y="196" text-anchor="end" style="font-size:12px;font-weight:700;fill:#1e40af">Qwen 1.5B 16位 · 短对话</text>
    <rect x="204" y="179" width="62" height="24" rx="2" fill="#1e293b"/>
    <text x="235" y="195" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#ffffff">3.1</text>
    <text x="278" y="196" style="font-size:11.5px;font-weight:700;fill:#2563eb">还空着近 11 GB，为何只跑 32 tok/s？</text>
    <text x="660" y="196" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#2563eb">3.09 GB · ✓ 空间很空</text>
  </g>
</svg>
</div>

<div class="caption mt-2">
  仅计静态权重 + KV Cache（实际运行另占约 0.3–0.5 GB 临时缓冲）
</div>

<!--
这就是我这台 18 GB 统一内存的笔记本。大家看上面这两条线。电脑虽然标着 18 GB，可系统自己就会占掉三四个 GB。真正能留给模型用的也就 14 GB 左右，就是这条橙色虚线。

看第一行。假如聊到 32K 个词，跑 16 位原版的 Qwen 7B，光深色的静态权重就要 15.2 GB。加上不到 2 GB 的 KV，一共 17.1 GB，已经跨过 14 GB 这条线了。可用空间装不下，系统只能把多出来的数据临时挪到慢得多的硬盘上，这就是触发了 Swap，整台电脑马上就会变得特别卡。

[click] 那怎么办呢？看第二行，还是同一个模型、同样聊 32K，咱们只把权重压成 4-bit。权重一下缩到 4 GB 多，连上缓存一共才 6 GB 出头，离 14 GB 还有一大截空间。

[click] 不过光把权重压小就够了吗？看第三行。换成老架构的 Llama-2-7B，权重同样压成 4-bit，才 3.8 GB。可它没用 GQA，聊到 32K，光红色的 KV 就涨到了 17.2 GB。加起来 21 GB，连 18 GB 的物理内存都撑破了。

所以你看，一上来装不装得下主要看权重有多大，聊长了会不会爆就看 KV Cache 涨得多快。

[click] 但是麻烦还不止装不装得下。你看最底下这一行，1.5B 的 16 位原版，对话很短的时候一共才占 3 GB 多，离 14 GB 还空着十来个 GB 呢。可实测每秒也就蹦 32 个词，比压缩后的版本慢了三倍多。空间明明这么空，速度到底卡在哪儿呢？
-->

---
layout: section
---

<div class="section-header">
  <span class="section-num">PART 02 / 04</span>
</div>

# 为什么吐字速度卡在显存带宽？

## 权重传输瓶颈 · 算术强度 · Roofline 模型

<!--
答案其实就卡在显存带宽上。咱们钻进芯片里看看，模型每写一个词的时候，硬件到底在忙什么。
-->

---

# 为什么每写 1 个词，都要把整套权重重新读一遍？

<div class="pt-1">
<svg viewBox="0 0 820 258" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="hw-bus" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#dc2626" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <text x="196" y="20" text-anchor="middle" style="font-size:14.5px;font-weight:800;fill:#059669">1. 并行读题 Prefill（发 500 词文章）</text>
  <rect x="24" y="36" width="118" height="94" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.5"/>
  <g fill="#059669" fill-opacity="0.22">
    <rect x="34" y="45" width="98" height="8" rx="2"/><rect x="34" y="57" width="98" height="8" rx="2"/>
    <rect x="34" y="69" width="98" height="8" rx="2"/><rect x="34" y="81" width="98" height="8" rx="2"/>
  </g>
  <text x="83" y="106" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#065f46">500 词整批</text>
  <text x="83" y="122" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#059669">[500 × 1536]</text>
  <text x="160" y="88" text-anchor="middle" style="font-size:18px;font-weight:700;fill:#94a3b8">×</text>
  <rect x="178" y="36" width="118" height="94" rx="6" fill="#f8fafc" stroke="#334155" stroke-width="1.5"/>
  <text x="237" y="68" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#0f172a">28 层权重矩阵</text>
  <text x="237" y="88" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#475569">共 1.5B · 3.09 GB</text>
  <text x="237" y="108" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#059669">只读 1 遍</text>
  <text x="314" y="88" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#94a3b8">→</text>
  <text x="360" y="81" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#059669">一次算完</text>
  <text x="360" y="100" text-anchor="middle" style="font-size:11.5px;fill:#64748b">填满 KV</text>
  <text x="196" y="154" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#059669">矩阵乘矩阵 · 读 1 遍权重给 500 词共用</text>
  <line x1="414" y1="12" x2="414" y2="164" stroke="#e2e8f0" stroke-width="1.4"/>
  <text x="622" y="20" text-anchor="middle" style="font-size:14.5px;font-weight:800;fill:#dc2626">2. 逐字写答案 Decode</text>
  <rect x="440" y="36" width="120" height="94" rx="6" fill="#ffffff" stroke="#e2e8f0" stroke-width="1.2" stroke-dasharray="4 3"/>
  <rect x="440" y="36" width="120" height="24" rx="4" fill="#dc2626"/>
  <text x="500" y="52" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#ffffff">1 词 [1 × 1536]</text>
  <text x="500" y="98" text-anchor="middle" style="font-size:11.5px;fill:#94a3b8">依赖前词，无法并行</text>
  <text x="576" y="88" text-anchor="middle" style="font-size:18px;font-weight:700;fill:#94a3b8">×</text>
  <rect x="592" y="36" width="120" height="94" rx="6" fill="#fef2f2" stroke="#dc2626" stroke-width="1.6"/>
  <text x="652" y="68" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#0f172a">28 层权重矩阵</text>
  <text x="652" y="88" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#dc2626">共 1.5B · 3.09 GB</text>
  <text x="652" y="108" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#dc2626">每步重读</text>
  <text x="728" y="88" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#94a3b8">→</text>
  <text x="774" y="81" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#dc2626">吐 1 词</text>
  <text x="774" y="100" text-anchor="middle" style="font-size:11px;fill:#64748b">无法复用</text>
  <text x="622" y="154" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#dc2626">向量乘矩阵 · 读 1 遍权重只给 1 词用</text>
  <g v-click>
    <rect x="14" y="178" width="792" height="72" rx="8" fill="#f8fafc" stroke="#e2e8f0"/>
    <rect x="28" y="190" width="218" height="48" rx="6" fill="#ffffff" stroke="#94a3b8" stroke-width="1.3"/>
    <text x="137" y="211" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#0f172a">主显存 / 统一内存</text>
    <text x="137" y="229" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#64748b">18 GB · 存放权重与 KV</text>
    <line x1="256" y1="214" x2="508" y2="214" stroke="#dc2626" stroke-width="2.2" marker-end="url(#hw-bus)"/>
    <text x="382" y="204" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;font-weight:700;fill:#dc2626">显存带宽：150 GB/s（传 3 GB ≈ 20 ms）</text>
    <text x="382" y="232" text-anchor="middle" style="font-size:11.5px;fill:#64748b">每写 1 个词，整套权重都要通过总线传输一遍</text>
    <rect x="520" y="190" width="272" height="48" rx="6" fill="#0f172a"/>
    <text x="656" y="211" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#ffffff">GPU 计算单元 &amp; 片上缓存</text>
    <text x="656" y="229" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#94a3b8">仅几 MB ~ 几十 MB，放不下 3 GB 权重</text>
  </g>
</svg>
</div>

<!--
咱们把读题和写答案这两个阶段放到一起比一比。

假设还是拿 1.5B 的 16 位原版举例，它一共 28 层、权重 3.09 GB。你发了一段 500 词的短文让模型总结。读题的时候，这 500 个词都是现成的，模型会把它们拼成一个 500 行的大矩阵，依次过完这 28 层。整套权重只要从显存里读一遍，就能给这 500 个词一起用。

可到了写答案的时候就完全反过来了。因为只能一个词一个词往外蹦，每一轮进来算的只有 1 个词，但它照样得从第 1 层算到第 28 层。等于每写 1 个词，整套 3.09 GB 的权重都得重新读一遍。

听到这儿可能有同学会纳闷，权重不是早就加载在显存里了吗，为什么每写一个词还要重读一遍？

[click] 看看下面这张硬件图就明白了。主显存虽然有 18 GB，可它只负责存数据。真正做乘法的 GPU 计算单元，旁边自带的片上缓存非常小，只有几 MB 到几十 MB，根本装不下 3 GB 多的权重。等第 1 个词过完这 28 层，前面用过的层早就被后面的层挤出去了，所以下一轮写新词的时候，整套权重只能顺着显存总线再重新传一遍。

这条总线每秒钟最多能传多少 GB，就叫显存带宽。我这台 M3 Pro 的理论带宽是每秒 150 GB，权重本身有 3 GB 多，光传一遍就得花 20 毫秒出头。哪怕芯片算乘法一丁点时间不花，一秒钟最多也写不到 50 个词。
-->

---

# 算术强度 `I`：每传输 1 字节，能做多少次运算？

<div class="text-center text-lg pt-1 pb-4">

$$I = \frac{\text{浮点运算量 (FLOPs)}}{\text{显存传输字节数 (Bytes)}}$$

</div>

<div class="grid grid-cols-2 gap-10 pt-1">
  <div class="border-t-2 border-red-500 pt-4">
    <div class="text-sm font-bold text-red-600 mb-2">Decode · 逐字写答案（1 个词 × 权重矩阵 W）</div>
    <div class="flex items-baseline gap-3 my-2">
      <span class="hero-num text-6xl text-red-600">1</span>
      <span class="text-base font-mono text-slate-500">FLOP / Byte</span>
    </div>
    <div class="text-sm font-semibold text-slate-800 mt-3 font-mono">[1 × 1536] × W → 每权重只用 1 次</div>
    <div class="text-sm text-slate-600 mt-2 leading-relaxed">
      按 16 位原版算，每个权重 <code>w</code> 占 <strong>2 字节</strong>；传进芯片后只和这 1 个词做 1 乘 + 1 加（<strong>2 次运算</strong>）→ <code>2 ÷ 2 = 1</code>
    </div>
  </div>
  <div v-click class="border-t-2 border-emerald-600 pt-4">
    <div class="text-sm font-bold text-emerald-600 mb-2">Prefill · 并行读题（500 个词 × 权重矩阵 W）</div>
    <div class="flex items-baseline gap-3 my-2">
      <span class="hero-num text-6xl text-emerald-600">~300</span>
      <span class="text-base font-mono text-slate-500">FLOP / Byte</span>
    </div>
    <div class="text-sm font-semibold text-slate-800 mt-3 font-mono">[500 × 1536] × W → 每权重复用 500 次</div>
    <div class="text-sm text-slate-600 mt-2 leading-relaxed">
      同一个 <strong>2 字节</strong> 权重传进来 1 次，依次和 500 个词做乘加（<strong>1,000 次运算</strong>）；计入这 500 词自身读写后，每字节仍有三百多次运算
    </div>
  </div>
</div>

<!--
刚才看出来了，读题是读一遍权重给 500 个词共用，写答案是每写一个词就重读一遍。那两边在效率上到底差了多少呢？计算机里有个指标叫算术强度。一次小数乘法或者加法，算 1 次浮点运算，简称 FLOP。算术强度说白了，就是每从显存传 1 个字节进芯片，平均能做多少次这样的运算。

拿矩阵乘法算一下就很清楚。每一层的核心计算，就是拿输入的词向量去乘权重矩阵 W，按 16 位原版算，每个权重占 2 个字节。

先看左边写答案的时候。因为只进来 1 个新词，矩阵里每个 2 字节的权重传进来，只能和它做 1 次乘法、再累加 1 次，一共就 2 次运算，用完就扔了。2 次运算除以 2 字节，算术强度正好等于 1。

[click] 再看右边读题的时候。500 个词拼成 500 行一起去乘 W，同一个权重传进来一次，就能依次和这 500 个词各做一次乘加。就算扣掉这 500 个词自己读写显存占的传输量，平均每传 1 个字节也还能做三百多次运算。

一边是 1，一边是三百多，差了整整三百倍。这三百倍放到真实芯片上有多夸张？看下一张图。
-->

---

# Roofline 模型：M3 Pro 有 `99%` 的算力都在干等

<div class="pt-1">
<svg viewBox="0 0 820 274" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="rf-g" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#059669" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <rect x="78" y="18" width="481" height="198" fill="rgba(220,38,38,0.038)" />
  <line x1="142.2" y1="18" x2="142.2" y2="216" stroke="#f1f5f9" stroke-width="1" />
  <line x1="559" y1="18" x2="559" y2="216" stroke="#cbd5e1" stroke-width="1.2" stroke-dasharray="4 3" />
  <line x1="670.5" y1="18" x2="670.5" y2="216" stroke="#f1f5f9" stroke-width="1" />
  <line x1="78" y1="91.9" x2="784" y2="91.9" stroke="#cbd5e1" stroke-dasharray="4 4" />
  <line x1="78" y1="34.1" x2="784" y2="34.1" stroke="#e2e8f0" stroke-dasharray="4 4" />
  <line x1="78" y1="18" x2="78" y2="216" stroke="#64748b" stroke-width="1.4" />
  <line x1="78" y1="216" x2="784" y2="216" stroke="#64748b" stroke-width="1.4" />
  <text x="18" y="118" text-anchor="middle" transform="rotate(-90 18 118)" style="font-size:12px;font-weight:700;fill:#475569">实际算力 (TFLOPS · 对数坐标)</text>
  <path d="M 78 211.8 L 559 91.9 L 784 91.9" fill="none" stroke="#2563eb" stroke-width="3" />
  <text x="92" y="38" style="font-size:12.5px;font-weight:800;fill:#dc2626">带宽受限区（卡在显存传输）</text>
  <text x="92" y="58" style="font-size:11.5px;font-weight:700;fill:#2563eb">M3 Pro (18核 GPU)：150 GB/s · ~13.5 TFLOPS</text>
  <text x="574" y="112" style="font-size:12px;font-weight:700;fill:#1e40af">算力受限区</text>
  <text x="559" y="236" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#2563eb">90 (拐点)</text>
  <text x="432" y="262" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#0f172a">算术强度 I（每传输 1 字节的运算次数 · 对数坐标）</text>
  <text x="70" y="96" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#2563eb">13.5T</text>
  <g v-click>
    <path d="M 78 167.8 L 614.3 34.1 L 784 34.1" fill="none" stroke="#94a3b8" stroke-width="1.8" stroke-dasharray="6 4" />
    <text x="780" y="25" text-anchor="end" style="font-size:11.5px;font-weight:600;fill:#64748b">RTX 4090 (1008 GB/s · 165 TFLOPS)</text>
    <text x="70" y="38" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;fill:#64748b">165T</text>
    <circle cx="142.2" cy="195.8" r="6.5" fill="#dc2626" stroke="#ffffff" stroke-width="2" />
    <text x="156" y="200" style="font-size:12.5px;font-weight:800;fill:#dc2626">Decode 写答案 (I = 1 → 仅发挥 ~1% 算力)</text>
    <circle cx="670.5" cy="91.9" r="6" fill="#0f172a" stroke="#ffffff" stroke-width="2" />
    <text x="670.5" y="76" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#0f172a">Prefill 读题（算力吃满）</text>
    <text x="142.2" y="236" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#dc2626">1</text>
    <text x="670.5" y="236" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#64748b">~300</text>
    <text x="70" y="199" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#dc2626">0.15T</text>
  </g>
  <g v-click>
    <line x1="168" y1="181" x2="364" y2="132" stroke="#059669" stroke-width="2.4" stroke-dasharray="5 3" marker-end="url(#rf-g)"/>
    <text x="292" y="138" text-anchor="middle" transform="rotate(-14 292 138)" style="font-size:12px;font-weight:800;fill:#047857">优化方向：提高算术强度（少传数据 / 多词一起算）</text>
  </g>
</svg>
</div>

<!--
这张图叫 Roofline 模型，也叫屋顶线图，因为这条折线长得很像斜屋顶和平屋顶。横轴就是刚才算出来的算术强度，纵轴是芯片实际能跑出来的算力，单位 TFLOPS 是每秒多少万亿次小数运算。因为数值跨度太大，坐标轴是按倍数画的，大家看个趋势就行。

先看代表 M3 Pro 的这条蓝线。拿它的峰值算力除以显存带宽，算出来横轴的拐点大概在 90。意思是每传 1 个字节进来，至少得做够 90 次运算，才能把计算单元喂饱。在 90 左边这道斜坡上，数据传得不够快，速度全卡在显存带宽上。过了 90，数据跟得上了，撞上芯片自己的算力上限，这条线就变平了。

[click] 现在把刚才两个阶段放上去。读题的算术强度大概 300，落在了右边的平线上，算力吃满了。可写答案的时候，算术强度只有 1，刚好是拐点 90 的九十分之一，芯片才用上 1% 左右的算力，剩下 99% 全在干等数据。哪怕换成上面灰虚线画的 RTX 4090，它的带宽是这台电脑的六倍多，写答案的时候照样趴在左边这道斜坡上。

所以平时在自己电脑上跑模型，风扇不怎么转、机身也不烫，字却蹦得很慢，真不是 GPU 算不过来，它绝大部分时间都在等显存传数据。

[click] 那想把速度拉上去，就得沿着这条绿箭头往右上走，要么少传一点数据，要么一次多算几个词。既然速度卡在带宽上，咱们列一条很简单的公式，算算每秒钟最多能吐多少个词。
-->

---

# 吐字速度上限公式与 M3 Pro 实测数据

<div class="text-center text-xl pt-1 pb-5">

$$\text{生成速度上限 (tok/s)} \le \frac{\text{显存带宽 (GB/s)}}{\text{每步读取权重 (GB)} + \text{当前 KV Cache (GB)}}$$

</div>

<div class="pt-1 text-sm">

| Apple M3 Pro (`150 GB/s`) | 每步权重 | 理论上限 | 实测速度 | 实测有效带宽 |
|---|---:|---:|---:|---|
| `Qwen2.5-1.5B` · BF16 | `3.09 GB` | `48.5 tok/s` | **`32.3 tok/s`** | `99.8 GB/s` (**66.5%**) |
| `Qwen2.5-1.5B` · 4-bit | `0.87 GB` | `172.4 tok/s` | **`105.1 tok/s`** | `91.3 GB/s` (**60.9%**) |
| `Qwen2.5-7B` · 4-bit | `4.30 GB` | `34.9 tok/s` | `估算 ~23 tok/s` | 按 ~65% 有效带宽估算 |

</div>

<div class="caption mt-4">
  短对话下 KV 很小可忽略 · 两个版本实测都只吃到理论带宽的六成多
</div>

<!--
写答案的时间基本都花在从显存读数据上了。所以每秒最多能吐多少个词，只要拿显存带宽，除以每写一个词要读的数据量，也就是静态权重加上当前的 KV Cache，算出来就是理论上限。

拿我在这台 M3 Pro 上测的 Qwen 1.5B 对照一下，因为对话很短，KV 只有几 MB，先不管它。看前两行。16 位原版权重 3 GB 多，理论上限不到每秒 50 个词，实测跑了 32。换成 4-bit 以后权重缩到不到 1 GB，理论上限涨到 170 多，实测跑了 105。

最右边这列是反推出来的有效带宽，原版大概每秒 100 GB，4-bit 大概每秒 91 GB，两个版本都只吃到了理论带宽的六成多。没跑满剩下的那三成多，主要是硬件本身很难打满理论峰值，加上系统和推理框架调度也要花一点时间。你看，显存带宽一点没变，4-bit 之所以快了三倍多，全靠每一步传的数据少了七成多。

按这六成多有效带宽估一下最后一行，大家常用的 7B 4-bit 在这台电脑上也能跑到每秒二十多个词，日常聊天已经挺流畅了。

顺着这条公式想一想，其实挺有意思的。云端机房和咱们个人电脑，提速的路子完全不一样。
-->

---

# 怎么破局？云端靠拼 `Batch` 吃满算力，个人电脑只能压小权重

<div class="grid grid-cols-2 gap-8 pt-4">
  <div class="rounded-lg border border-slate-200 bg-slate-50/70 p-5">
    <div class="text-base font-extrabold text-slate-800 mb-3">云端机房：多人拼批（Batch = 64）</div>
    <svg viewBox="0 0 330 144" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
      <g fill="#2563eb">
        <rect x="6" y="14" width="108" height="9" rx="2"/><rect x="6" y="27" width="108" height="9" rx="2"/>
        <rect x="6" y="40" width="108" height="9" rx="2"/><rect x="6" y="53" width="108" height="9" rx="2"/>
        <rect x="6" y="66" width="108" height="9" rx="2"/><rect x="6" y="79" width="108" height="9" rx="2"/>
      </g>
      <text x="60" y="110" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#1d4ed8">64 位用户词向量</text>
      <text x="138" y="56" text-anchor="middle" style="font-size:18px;font-weight:700;fill:#94a3b8">×</text>
      <rect x="162" y="12" width="156" height="78" rx="6" fill="#ffffff" stroke="#475569" stroke-width="1.4"/>
      <text x="240" y="47" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#0f172a">权重只读 1 遍</text>
      <text x="240" y="68" text-anchor="middle" style="font-size:11.5px;fill:#64748b">64 个请求共用</text>
      <text x="165" y="135" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#0f172a">算术强度 × 64 · 提升总吞吐（KV 仍独立存）</text>
    </svg>
  </div>

  <div v-click class="rounded-lg border border-emerald-200 bg-emerald-50/40 p-5">
    <div class="text-base font-extrabold text-emerald-800 mb-3">个人电脑：压小权重（Batch = 1）</div>
    <svg viewBox="0 0 330 144" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
      <rect x="6" y="40" width="108" height="22" rx="4" fill="#0f172a"/>
      <text x="60" y="55" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#ffffff">只有你 1 个人</text>
      <text x="60" y="84" text-anchor="middle" style="font-size:11.5px;fill:#64748b">没法凑人拼批</text>
      <text x="138" y="56" text-anchor="middle" style="font-size:18px;font-weight:700;fill:#94a3b8">×</text>
      <rect x="162" y="12" width="156" height="78" rx="6" fill="#f8fafc" stroke="#cbd5e1" stroke-dasharray="4 3"/>
      <rect x="162" y="60" width="156" height="30" rx="6" fill="#059669"/>
      <text x="240" y="42" text-anchor="middle" style="font-size:11.5px;fill:#94a3b8">16-bit → 压掉 72%</text>
      <text x="240" y="80" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#ffffff">4-bit 权重量化</text>
      <text x="165" y="135" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#065f46">每步传输量少七成 → 单人吐字快 3.25×</text>
    </svg>
  </div>
</div>

<!--
先看左边的云端机房。机房最关心的是总吞吐，同一时间有几十上百个人在问问题。既然权重横竖都要从显存读一遍，机房干脆把 64 个人的请求凑成一批一起算，也就是 Batch 等于 64。这样读一遍权重，就能同时给 64 个人各吐一个词，算术强度一下子涨了 64 倍。对单个用户来说出字速度差不多，但机房花同样的读数据时间，一口气干完了 64 个人的活。闲着的算力用起来了，分到每个人头上的成本也就低多了。当然每个人的对话内容不一样，KV Cache 还是得各存各的。

[click] 可你在宿舍用自己电脑跑模型，同一时间就你一个人，没法凑人拼批，你只在乎自己屏幕上出字快不快。不换电脑的话，显存带宽是硬件定死的、改不了，唯一的办法就是把每步要传的权重压小，把 16 位压成 4 位，做权重量化。

那 4-bit 量化到底怎么压才不会让模型变傻？压完还要还原，又为什么反而快了三倍多？
-->

---
layout: section
---

<div class="section-header">
  <span class="section-num">PART 03 / 04</span>
</div>

# `4-bit` 本地量化原理与踩坑实测

## 离群值与分组量化 · 还原为何反而更快 · 4-bit KV 实测

<!--
这一部分咱们先把这两个问题弄明白，最后再看一个我自己在笔记本上测 KV 量化踩过的坑。
-->

---

# `4-bit` 只有 16 个档位，1 个离群值就会拉坏整组精度

<div class="pt-2">
<svg viewBox="0 0 820 268" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <text x="12" y="18" style="font-size:13px;font-weight:800;fill:#059669">正常分布 [-0.35, +0.12, +0.28, +0.40] · 每档间隔 s = (max − min) / 15 = 0.05</text>
  <line x1="36" y1="62" x2="786" y2="62" stroke="#34d399" stroke-width="2"/>
  <g stroke="#94a3b8" stroke-width="1.2">
    <line x1="36" y1="53" x2="36" y2="71"/><line x1="86" y1="57" x2="86" y2="67"/><line x1="136" y1="57" x2="136" y2="67"/><line x1="186" y1="57" x2="186" y2="67"/>
    <line x1="236" y1="57" x2="236" y2="67"/><line x1="286" y1="55" x2="286" y2="69"/><line x1="336" y1="57" x2="336" y2="67"/><line x1="386" y1="57" x2="386" y2="67"/>
    <line x1="436" y1="57" x2="436" y2="67"/><line x1="486" y1="53" x2="486" y2="71"/><line x1="536" y1="57" x2="536" y2="67"/><line x1="586" y1="57" x2="586" y2="67"/>
    <line x1="636" y1="57" x2="636" y2="67"/><line x1="686" y1="53" x2="686" y2="71"/><line x1="736" y1="57" x2="736" y2="67"/><line x1="786" y1="53" x2="786" y2="71"/>
  </g>
  <g text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:9px;fill:#94a3b8">
    <text x="86" y="81">1</text><text x="136" y="81">2</text><text x="186" y="81">3</text><text x="236" y="81">4</text>
    <text x="286" y="81">5</text><text x="336" y="81">6</text><text x="386" y="81">7</text><text x="436" y="81">8</text>
    <text x="536" y="81">10</text><text x="586" y="81">11</text><text x="636" y="81">12</text><text x="736" y="81">14</text>
  </g>
  <circle cx="36" cy="62" r="5.5" fill="#059669" stroke="#fff" stroke-width="1.5"/>
  <circle cx="506" cy="62" r="3.5" fill="#ffffff" stroke="#059669" stroke-width="1.6"/>
  <circle cx="486" cy="62" r="5.5" fill="#059669" stroke="#fff" stroke-width="1.5"/>
  <circle cx="666" cy="62" r="3.5" fill="#ffffff" stroke="#059669" stroke-width="1.6"/>
  <circle cx="686" cy="62" r="5.5" fill="#059669" stroke="#fff" stroke-width="1.5"/>
  <circle cx="786" cy="62" r="5.5" fill="#059669" stroke="#fff" stroke-width="1.5"/>
  <text x="496" y="44" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#047857">+0.12 → #9 (误差 0.02)</text>
  <text x="676" y="44" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#047857">+0.28 → #13 (误差 0.02)</text>
  <text x="16" y="90" text-anchor="start" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#059669">#0 (-0.35)</text>
  <text x="486" y="90" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#059669">#9 (+0.10)</text>
  <text x="686" y="90" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#059669">#13 (+0.30)</text>
  <text x="808" y="90" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11px;font-weight:700;fill:#059669">#15 (+0.40)</text>
  <g v-click>
    <line x1="12" y1="112" x2="808" y2="112" stroke="#e2e8f0" stroke-width="1.2"/>
    <text x="12" y="134" style="font-size:13px;font-weight:800;fill:#dc2626">混入 1 个离群值 [-0.35, +0.12, +0.28, +15.0] · 每档间隔拉大 20 倍至 s ≈ 1.02</text>
    <text x="16" y="164" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:700;fill:#991b1b">-0.35  +0.12  +0.28</text>
    <path d="M 142 168 L 142 162 L 730 162 L 730 168" fill="none" stroke="#cbd5e1" stroke-width="1.2"/>
    <rect x="330" y="152" width="212" height="19" rx="4" fill="#f8fafc"/>
    <text x="436" y="165" text-anchor="middle" style="font-size:11px;font-weight:700;fill:#64748b">#2 ~ #14 共 13 个档位全空</text>
    <text x="808" y="164" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:10.5px;font-weight:800;fill:#dc2626">离群值 +15.0</text>
    <rect x="28" y="174" width="66" height="26" rx="4" fill="rgba(220,38,38,0.07)" stroke="#fca5a5" stroke-width="1.2"/>
    <line x1="36" y1="187" x2="786" y2="187" stroke="#fca5a5" stroke-width="2"/>
    <g stroke="#cbd5e1" stroke-width="1.2">
      <line x1="36" y1="178" x2="36" y2="196" stroke="#dc2626" stroke-width="1.8"/>
      <line x1="86" y1="178" x2="86" y2="196" stroke="#d97706" stroke-width="1.8"/>
      <line x1="136" y1="182" x2="136" y2="192"/><line x1="186" y1="182" x2="186" y2="192"/><line x1="236" y1="182" x2="236" y2="192"/>
      <line x1="286" y1="182" x2="286" y2="192"/><line x1="336" y1="182" x2="336" y2="192"/><line x1="386" y1="182" x2="386" y2="192"/>
      <line x1="436" y1="182" x2="436" y2="192"/><line x1="486" y1="182" x2="486" y2="192"/><line x1="536" y1="182" x2="536" y2="192"/>
      <line x1="586" y1="182" x2="586" y2="192"/><line x1="636" y1="182" x2="636" y2="192"/><line x1="686" y1="182" x2="686" y2="192"/>
      <line x1="736" y1="182" x2="736" y2="192"/><line x1="786" y1="178" x2="786" y2="196" stroke="#dc2626" stroke-width="1.8"/>
    </g>
    <g text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:9px;fill:#94a3b8">
      <text x="36" y="210" style="font-weight:800;fill:#dc2626">#0</text>
      <text x="86" y="210" style="font-weight:800;fill:#d97706">#1</text>
      <text x="136" y="209">2</text><text x="186" y="209">3</text><text x="236" y="209">4</text>
      <text x="286" y="209">5</text><text x="336" y="209">6</text><text x="386" y="209">7</text>
      <text x="436" y="209">8</text><text x="486" y="209">9</text><text x="536" y="209">10</text>
      <text x="586" y="209">11</text><text x="636" y="209">12</text><text x="686" y="209">13</text><text x="736" y="209">14</text>
      <text x="786" y="210" style="font-weight:800;fill:#dc2626">#15</text>
    </g>
    <circle cx="36" cy="187" r="4.2" fill="#dc2626" stroke="#fff" stroke-width="1"/>
    <circle cx="59" cy="187" r="4.2" fill="#dc2626" stroke="#fff" stroke-width="1"/>
    <circle cx="67" cy="187" r="4.2" fill="#d97706" stroke="#fff" stroke-width="1"/>
    <circle cx="786" cy="187" r="6" fill="#dc2626" stroke="#fff" stroke-width="1.5"/>
    <path d="M 86 214 L 86 230 L 118 230" fill="none" stroke="#d97706" stroke-width="1.3"/>
    <text x="124" y="234" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#b45309">#1 (+0.67)：+0.28 被拉偏到这里</text>
    <path d="M 36 214 L 36 254 L 62 254" fill="none" stroke="#dc2626" stroke-width="1.3"/>
    <text x="68" y="258" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#dc2626">#0 (-0.35)：-0.35 与 +0.12 全挤进同一档</text>
    <text x="808" y="234" text-anchor="end" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:800;fill:#dc2626">#15 (+15.0)</text>
  </g>
</svg>
</div>

<!--
先想一下，4-bit 到底是什么概念？4 个二进制位，一共就只能表示 0 到 15 这 16 个整数。

怎么拿 16 个整数去近似一堆小数呢？最直接的做法，就是找到这批权重的最小值和最大值，把中间这段区间平均分成 15 份，划出 16 个档位。每个小数找离自己最近的档位四舍五入，以后只存 0 到 15 这个编号就行了。

如果这批数分布比较紧凑，像上面绿色这一行都在 -0.35 到 0.40 之间，相邻两档只差 0.05。比如 0.12 落进 9 号档代表 0.10，误差才 0.02，精度非常高。

[click] 可真实的大模型权重里，偶尔会混进极少数特别大的数，叫离群值。比如我这里夸张一点，里面突然冒出一个 15。为了把这个 15 也包进去，整个范围一下被拉宽了 20 倍，每档间隔从 0.05 变成了 1.02。

你看下面的结果，中间 13 个档位全空着，一个数都没落进去，三个正常数全挤进了最左边第 0 到第 1 档这一格里。原来 -0.35 和 0.12 这两个连正负号都相反的数，被硬挤进了同一个 0 号档，彻底分不开了，0.28 也被拉偏成了 0.67。

那干脆把这个 15 一刀砍成 0.40 行不行呢？还真不行。哪怕只有少数几个特别大的权重，里面往往也藏着很关键的信息，硬砍掉的话，模型效果会明显变差。不能硬砍，又不能让它把所有数都拖垮，怎么办呢？
-->

---

# 分组量化：每 64 个权重单独划分档位

<div class="pt-2">
<svg viewBox="0 0 820 132" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <rect x="12" y="14" width="188" height="62" rx="6" fill="#f8fafc" stroke="#059669" stroke-width="1.4"/>
  <text x="106" y="38" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#065f46">Group 0 (64 权重)</text>
  <text x="106" y="59" text-anchor="middle" style="font-size:11.5px;fill:#059669">分布紧凑 · 档位细密</text>
  <rect x="214" y="14" width="188" height="62" rx="6" fill="#f8fafc" stroke="#059669" stroke-width="1.4"/>
  <text x="308" y="38" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#065f46">Group 1 (64 权重)</text>
  <text x="308" y="59" text-anchor="middle" style="font-size:11.5px;fill:#059669">分布紧凑 · 档位细密</text>
  <rect x="416" y="14" width="188" height="62" rx="6" fill="#fef2f2" stroke="#dc2626" stroke-width="1.8"/>
  <text x="510" y="38" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#dc2626">Group 2 (含 +15.0)</text>
  <text x="510" y="59" text-anchor="middle" style="font-size:11.5px;fill:#991b1b">误差隔离在组内 63 个数</text>
  <rect x="618" y="14" width="190" height="62" rx="6" fill="#f8fafc" stroke="#059669" stroke-width="1.4"/>
  <text x="713" y="38" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#065f46">Group 3 (64 权重)</text>
  <text x="713" y="59" text-anchor="middle" style="font-size:11.5px;fill:#059669">不受干扰 · 档位细密</text>
  <g v-click="1">
    <line x1="106" y1="76" x2="106" y2="90" stroke="#94a3b8" stroke-width="1"/>
    <text x="106" y="108" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#475569">16-bit (s₀, b₀)</text>
    <line x1="308" y1="76" x2="308" y2="90" stroke="#94a3b8" stroke-width="1"/>
    <text x="308" y="108" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#475569">16-bit (s₁, b₁)</text>
    <line x1="510" y1="76" x2="510" y2="90" stroke="#dc2626" stroke-width="1.2"/>
    <text x="510" y="108" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#dc2626">16-bit (s₂, b₂)</text>
    <line x1="713" y1="76" x2="713" y2="90" stroke="#94a3b8" stroke-width="1"/>
    <text x="713" y="108" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#475569">16-bit (s₃, b₃)</text>
  </g>
</svg>
</div>

<div v-click="1">
<div class="text-center text-lg pt-3 pb-3">

$$w \approx s \times q + b \qquad\qquad \text{平均位宽} = 4 + \frac{16\ (s) + 16\ (b)}{64} = \mathbf{4.5\ \text{bits / 参数}}$$

</div>

<div class="caption text-center font-mono">
  4.5 / 16 = 28.1% → 体积实际缩小约 72%（而非理论的 75%）
</div>
</div>

<!--
其实思路很简单，别让整张大矩阵共用一套档位，咱们切小了分组来定。比如每 64 个相邻的权重分成一组，每组各定各的范围。

这样就算标红的 Group 2 里混进了一个 15，受影响的也只有这一组里的 63 个数，旁边其他组照样能保持很细的间隔。

[click] 代价就是每组得额外多存两个 16 位数，一个记每档隔多宽，一个记起点在哪，用的时候按下面这个式子就能近似还原回原来的小数。

这两个数分到 64 个参数上其实没多占多少空间，平均下来每个参数大约 4.5 bit，整体体积依然能缩小七成多。工程上常选 64 个一组，就是因为切太小，这些辅助数太占地方，切太大，一个离群值又会带偏太多正常的数。

怎么压才能保住精度清楚了。但这里有个很反直觉的事，算乘法之前还要先做一遍还原，多了一步计算，为什么吐字反而能快三倍多呢？
-->

---

# `W4A16`：多了一步还原计算，为什么反而快了 3 倍多？

<div class="pt-4">
<svg viewBox="0 0 820 176" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-g" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#059669" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <marker id="w4-b" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <rect x="10" y="44" width="156" height="82" rx="8" fill="#f8fafc" stroke="#334155" stroke-width="1.4"/>
  <text x="88" y="77" text-anchor="middle" style="font-size:13.5px;font-weight:800;fill:#0f172a">主显存</text>
  <text x="88" y="100" text-anchor="middle" style="font-size:12px;fill:#64748b">4-bit 打包整数</text>
  <line x1="172" y1="85" x2="314" y2="85" stroke="#059669" stroke-width="2.6" marker-end="url(#w4-g)"/>
  <text x="243" y="68" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#059669">总线传输 −72%</text>
  <text x="243" y="108" text-anchor="middle" style="font-size:11.5px;fill:#64748b">真正的速度瓶颈</text>
  <rect x="324" y="14" width="486" height="142" rx="10" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.3" stroke-dasharray="5 3"/>
  <text x="567" y="36" text-anchor="middle" style="font-size:12px;font-weight:700;fill:#475569">GPU 芯片内部（当场还原、用完即弃，不写回显存）</text>
  <rect x="342" y="52" width="218" height="76" rx="7" fill="#eff6ff" stroke="#2563eb" stroke-width="1.6"/>
  <text x="451" y="83" text-anchor="middle" style="font-size:13.5px;font-weight:800;fill:#1e40af">片上寄存器反量化</text>
  <text x="451" y="107" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:12px;fill:#2563eb">w = s × q + b</text>
  <line x1="566" y1="90" x2="606" y2="90" stroke="#2563eb" stroke-width="1.8" marker-end="url(#w4-b)"/>
  <rect x="614" y="52" width="178" height="76" rx="7" fill="#0f172a"/>
  <text x="703" y="83" text-anchor="middle" style="font-size:13.5px;font-weight:800;fill:#ffffff">16-bit 乘加单元</text>
  <text x="703" y="107" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#94a3b8">W4A16 融合计算</text>
</svg>
</div>

<div class="caption mt-4 text-center font-mono">
  W4 = 权重以 4-bit 存放与传输　·　A16 = 中间激活值与计算保持 16-bit
</div>

<!--
要搞清楚为什么不慢反快，得看还原这一步到底是在哪儿做的。

看这张图。因为计算机里没有 4 位整数类型，主显存里是把多个 4-bit 编号打包进常规整数里存的，通过总线传进芯片的传输量一下子少了七成多。

等数据进了 GPU 内部，芯片会在离计算单元最近的片上寄存器里当场把它们还原回 16 位小数，这一步叫反量化，紧接着送进乘加单元把乘法算完。用完就扔，不写回显存，不然空间和传输量就白省了。

你看底下这行缩写，W4 就是权重按 4 位来存、按 4 位来传，A16 的 A 是激活值，也就是层与层之间往下传的词向量。它和计算都保持 16 位，合起来就叫 W4A16。

其实一想就明白了。写答案的时候，GPU 99% 的算力本来就在那儿干等着。现在匀一点闲着的算力出来做反量化，几乎不额外花时间，却把最卡脖子的显存传输砍掉了七成多，速度自然就快了三倍多。

讲到这儿大家可能会想，既然权重压成 4-bit 既省显存又能提速，那对话聊长的时候，能不能把 KV Cache 也压成 4-bit 呢？我真在笔记本上试了一下。
-->

---

# 权重能压 `4-bit`，那 `KV Cache` 也能压 `4-bit` 吗？

<div class="caption mb-2 font-mono">
  8,239 词长文本实测（Qwen2.5-1.5B 4-bit）：长对话下每步多读 0.24 GB KV，速度从 105.1 降至 78.2 tok/s → 试试压低 KV 位宽
</div>

<div class="grid grid-cols-2 gap-8 pt-2">
  <div class="rounded-lg border border-emerald-200 bg-emerald-50/35 px-5 py-4">
    <div class="flex items-center justify-between border-b border-emerald-200/70 pb-2 mb-3">
      <span class="text-sm font-extrabold text-emerald-800">8-bit KV（16-bit 也正常）</span>
      <span class="font-mono text-xs font-bold text-emerald-700">输出正常</span>
    </div>
    <div class="text-[0.9rem] leading-relaxed text-slate-700 space-y-1.5">
      <div><strong>1. KV Cache 的存储空间限制：</strong>由于每个步骤生成一个 token，需要不断加载更大的 KV Cache，这导致了显存带宽的限制，特别是在处理长上下文时。</div>
      <div><strong>2. KV Cache 的不断增长：</strong>随着输入长度的增加，需要不断增长的 KV Cache，这增加了计算的复杂性和时间成本，限制了推理的长度。</div>
      <div><strong>3. 显存带宽的瓶颈：</strong>显存带宽是……</div>
    </div>
  </div>
  <div v-click class="rounded-lg border border-red-200 bg-red-50/35 px-5 py-4">
    <div class="flex items-center justify-between border-b border-red-200/70 pb-2 mb-3">
      <span class="text-sm font-extrabold text-red-700">4-bit KV</span>
      <span class="font-mono text-xs font-bold text-red-600">陷入乱码死循环</span>
    </div>
    <div class="font-mono text-[0.9rem] leading-relaxed text-red-900/90 space-y-1.5">
      <div>分化词 ...</div>
      <div>(分部分 &nbsp;&nbsp; 词 ( &nbsp; 词 ( &nbsp; 词 (词 (</div>
      <div>词 ( 词 ( &nbsp;词 (词 ( 词 (词 (词 ,的 &nbsp;的的的</div>
      <div>令牌的 部分量通道 &nbsp; 词 ( 词 ( 的的的的部</div>
      <div>分的的的部分量 &nbsp;&nbsp;&nbsp; 词 词 (</div>
    </div>
  </div>
</div>

<div v-click class="mt-4 grid grid-cols-2 gap-8 text-sm text-slate-600">
  <div><strong>静态权重：</strong>整体更温和，每 64 个分组隔开离群值（训好后固定）</div>
  <div><strong>KV Cache：</strong>现场实时生成，K 天生含极端离群值，且进指数 Softmax 放大误差</div>
</div>

<!--
为了测长对话的 KV，我给 1.5B 的 4-bit 模型塞了一篇八千多词的笔记让它总结。八千多词的 KV 大概占 0.24 GB。每写一个词都要多读这部分数据，吐字速度就从短对话时的每秒 105 掉到了 78，这也是大模型经常越聊越慢的原因。

那咱们试试把 KV 的位宽也压低。左边是压到 8-bit 的结果，和 16-bit 一样，还能正常分点总结。

[click] 右边压成 4-bit，模型一下子就失控了，开始不断重复“词、括号、的的的”，直接掉进了乱码循环里。

同样都是压成 4-bit，为什么权重压完好好的，KV 一压就崩了呢？

[click] 看底下这两点。静态权重是训好之后固定的，数值本来就比较平稳，压缩的时候提前按 64 个一组就能把少数离群值隔开，误差很小。但 KV 是聊天时现场算出来的，而且 K 里面经常冒出特别夸张的离群值。现场硬压进 4-bit，同组里其他 63 个数一下就被压扁了。

更要命的是，算注意力的时候 K 打完分还要过一个指数函数 Softmax，一点点误差都会被指数放大。在 1.5B 这种小模型上，偏了一步就会滚雪球，几步下来就彻底乱套了。

所以平时自己部署本地模型，静态权重放心用 4-bit，KV 优先留 16-bit，显存实在紧张最多压到 8-bit。不过模型训完之后再去压缩，压到 4-bit 也就差不多到头了。要是模型大到几百亿参数、对话长到上百万词，光靠压位宽还是扛不住，就得改模型架构本身了。
-->

---
layout: section
---

<div class="section-header">
  <span class="section-num section-num-blue">PART 04 / 04</span>
</div>

# 从原理到实战：看懂一个新架构

## `Qwen4-35B-A3B`：稀疏 `MoE` 与 `3:1` 混合架构

<!--
最后咱们拿一个架构革新很大的新模型当例子，Qwen4-35B-A3B，看看现代大模型是怎么在架构层面同时解决速度和长文显存问题的。
-->

---

# 如果按传统架构硬跑 `Qwen4-35B-A3B`，会卡在哪两处？

<div class="grid grid-cols-2 gap-10 pt-8 mt-4">
  <div class="rounded-lg border border-red-200 bg-red-50/35 p-7">
    <div class="text-xs font-mono font-bold text-red-600 uppercase tracking-wider mb-3">瓶颈 01 · 速度太慢</div>
    <div class="hero-num text-6xl text-red-600">~5 tok/s</div>
    <div class="text-base font-extrabold text-slate-900 mt-5">35B 压成 4-bit 仍有 ~20 GB，每步全读</div>
    <div class="text-sm text-slate-600 mt-2 leading-relaxed">
      换一台 36 GB 内存、同样 150 GB/s 的 M3 Pro，按六成多有效带宽估算，每秒也就吐大约 5 个词
    </div>
  </div>
  <div v-click class="rounded-lg border border-red-200 bg-red-50/35 p-7">
    <div class="text-xs font-mono font-bold text-red-600 uppercase tracking-wider mb-3">瓶颈 02 · 长文 KV 太大</div>
    <div class="hero-num text-6xl text-red-600">~86 GB</div>
    <div class="text-base font-extrabold text-slate-900 mt-5">40 层 GQA 存满 1M (约 105 万) 词上下文</div>
    <div class="text-sm text-slate-600 mt-2 leading-relaxed">
      每头 256 维：<code class="whitespace-nowrap">2×40层×2头×256维×2B = 81.9 KB/词</code>，连一张 80 GB 的 H100 都装不下
    </div>
  </div>
</div>

<!--
Qwen4-35B-A3B 总共有 350 亿个参数，而且支持 1M，也就是一百多万词的超长上下文。咱们先假装它还是传统架构，每写一个词 350 亿参数全都要读一遍，看看它会卡在哪儿。

先看左边，速度就不行了。350 亿参数哪怕压成 4-bit，也要占 20 GB 左右，我这台 18 GB 笔记本根本塞不下。就算换一台 36 GB 内存、同带宽的 M3 Pro 装进去，每步都要传 20 GB 数据，一秒钟也就蹦 5 个词左右，慢得根本没法用。

[click] 再看右边，超长上下文的缓存也彻底爆了。它有 40 层，哪怕已经用了 GQA、每层只存 2 套 KV，真存满一百多万词，光 KV Cache 也要占掉 86 GB，连机房里一张 80 GB 的 H100 显卡都装不下。

速度慢到没法用，百万词缓存连 H100 都装不下，那 Qwen4 到底是怎么解决的呢？咱们一个一个看。
-->

---

# 突破速度瓶颈：稀疏 `MoE`——总参 `35B`，每步只读约 `3B`

<div class="pt-1">
<svg viewBox="0 0 820 228" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="moe-arr" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#475569" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <marker id="moe-b" viewBox="0 0 8 8" refX="6.5" refY="4" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 1 1.5 L 6.5 4 L 1 6.5" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>
  <rect x="10" y="78" width="106" height="66" rx="7" fill="#f8fafc" stroke="#334155" stroke-width="1.4"/>
  <text x="63" y="107" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#0f172a">Attention</text>
  <text x="63" y="126" text-anchor="middle" style="font-size:11.5px;fill:#64748b">每步必读</text>
  <line x1="118" y1="111" x2="148" y2="111" stroke="#475569" stroke-width="1.5" marker-end="url(#moe-arr)"/>
  <rect x="154" y="81" width="88" height="60" rx="7" fill="#eff6ff" stroke="#2563eb" stroke-width="1.6"/>
  <text x="198" y="106" text-anchor="middle" style="font-size:13px;font-weight:800;fill:#1e40af">Router</text>
  <text x="198" y="126" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;fill:#2563eb">选 Top-8</text>
  <path d="M 242 94 L 266 94 L 266 40 L 292 40" fill="none" stroke="#475569" stroke-width="1.4" marker-end="url(#moe-arr)"/>
  <line x1="244" y1="116" x2="292" y2="116" stroke="#2563eb" stroke-width="1.5" marker-end="url(#moe-b)"/>
  <text x="426" y="16" text-anchor="middle" style="font-size:12px;font-weight:800;fill:#0f172a">把最占参数的 FFN 拆为：1 通用 + 256 专科专家</text>
  <rect x="300" y="27" width="252" height="22" rx="4" fill="#0f172a"/>
  <text x="426" y="42" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#ffffff">1 个通用共享专家</text>
  <g fill="#e2e8f0">
    <rect x="300" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="56.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="65.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="65.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="75.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="84.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="84.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="94.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="103.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="103.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="113.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="122.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="122.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="132.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="141.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="141.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="151.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="160.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="160.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="170.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="179.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="179.5" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="316" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="332" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="364" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="412" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="428" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="460" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="492" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="189.0" width="12" height="6.5" rx="1.5"/><rect x="540" y="189.0" width="12" height="6.5" rx="1.5"/>
    <rect x="300" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="316" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="332" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="348" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="364" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="380" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="396" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="412" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="428" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="444" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="460" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="476" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="492" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="508" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="524" y="198.5" width="12" height="6.5" rx="1.5"/><rect x="540" y="198.5" width="12" height="6.5" rx="1.5"/>
  </g>
  <g fill="#2563eb">
    <rect x="332" y="56.0" width="12" height="6.5" rx="1.5"/><rect x="476" y="75.0" width="12" height="6.5" rx="1.5"/><rect x="396" y="94.0" width="12" height="6.5" rx="1.5"/><rect x="524" y="113.0" width="12" height="6.5" rx="1.5"/><rect x="348" y="132.0" width="12" height="6.5" rx="1.5"/><rect x="444" y="151.0" width="12" height="6.5" rx="1.5"/><rect x="508" y="170.0" width="12" height="6.5" rx="1.5"/><rect x="380" y="189.0" width="12" height="6.5" rx="1.5"/>
  </g>
  <path d="M 556 38 L 574 38 L 574 128 L 556 128 M 574 88 L 584 88" fill="none" stroke="#64748b" stroke-width="1.4"/>
  <circle cx="593" cy="88" r="10" fill="#f8fafc" stroke="#334155" stroke-width="1.3"/>
  <text x="593" y="92" text-anchor="middle" style="font-size:12.5px;font-weight:800;fill:#0f172a">Σ</text>
  <text x="426" y="222" text-anchor="middle" style="font-size:11.5px;font-weight:700;fill:#2563eb">248 个灰格不用传输（每步实际只读 ~2 GB）</text>
  <g v-click>
    <line x1="618" y1="22" x2="618" y2="210" stroke="#e2e8f0" stroke-width="1.4"/>
    <rect x="636" y="34" width="170" height="72" rx="7" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="721" y="68" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:26px;font-weight:700;fill:#059669">~45–50</text>
    <text x="721" y="92" text-anchor="middle" style="font-size:11.5px;fill:#64748b">tok/s · 36 GB M3 Pro</text>
    <rect x="636" y="122" width="170" height="72" rx="7" fill="#f8fafc" stroke="#e2e8f0"/>
    <text x="721" y="156" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:26px;font-weight:700;fill:#2563eb">~150+</text>
    <text x="721" y="180" text-anchor="middle" style="font-size:11.5px;fill:#64748b">tok/s · RTX 4090 (1008 GB/s)</text>
  </g>
</svg>
</div>

<!--
先看它怎么解决速度慢的问题。名字里的 A3B，A 是 Active 激活的意思，总参数虽然有 35B，但每写一个词实际只激活大约 3B。

为什么能这么干呢？在传统模型里，每一层 Attention 后面那块最占参数的 FFN，本来就是每个词各算各的。你想啊，写代码和翻译古文用到的知识其实没什么重合，凭什么每蹦一个词，都要把全部 35B 参数从显存里读一遍呢？

针对这个问题，业内早就提出了 MoE，混合专家架构，现在已经是很多大模型的标配了。具体到 Qwen4-35B-A3B，它切得非常细，把原来一大块 FFN 切成 1 个每步都上的通用共享专家，外加 256 个专科专家。每来一个词，前面的路由器 Router 快速打个分，再从 256 个里挑出最相关的 8 个出来干活，就是图里亮起来的蓝格子。剩下 248 个灰格子，这一步压根不用从显存传进芯片。

[click] 这么一来，每写一个词要传的数据量从 20 GB 降到了 2 GB 左右，速度马上就回来了。36 GB 的 M3 Pro 能跑到每秒四五十个词，放到带宽每秒 1000 GB 的 4090 上，轻松就能跑过每秒 150 个词。

不过别忘了，你提前不知道下一个词会挑中谁，这 256 个专家平时还是得老老实实全都装在显存里等着。所以 MoE 省的是每步传的数据量，显存该占 20 GB 还是得占 20 GB。

速度问题解决了，再看它怎么处理那 86 GB 的超长上下文缓存。
-->

---

# 突破长文瓶颈：`3:1` 混合架构把百万词 KV 压到 `~8 GB`

<div class="pt-2">
<svg viewBox="0 0 820 116" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
  <path d="M 12 34 L 12 26 L 80 26 L 80 34" fill="none" stroke="#2563eb" stroke-width="1.4"/>
  <text x="46" y="18" text-anchor="middle" style="font-family:'Menlo',ui-monospace,monospace;font-size:11.5px;font-weight:700;fill:#2563eb">3 : 1</text>
  <text x="102" y="18" style="font-size:12px;font-weight:700;fill:#64748b">× 10 组 = 共 40 层（仅 10 层蓝条需要保存 KV Cache）</text>
  <g>
    <rect x="12" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="30" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="48" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="66" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="93" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="111" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="129" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="147" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="174" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="192" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="210" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="228" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="255" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="273" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="291" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="309" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="336" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="354" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="372" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="390" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="417" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="435" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="453" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="471" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="498" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="516" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="534" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="552" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="579" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="597" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="615" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="633" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="660" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="678" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="696" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="714" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
    <rect x="741" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="759" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="777" y="42" width="14" height="64" rx="3" fill="#cbd5e1"/><rect x="795" y="42" width="14" height="64" rx="3" fill="#2563eb"/>
  </g>
</svg>
</div>

<div class="grid grid-cols-2 gap-10 pt-4">
  <div v-click class="border-t-2 border-slate-400 pt-3">
    <div class="text-base font-extrabold text-slate-800">30 层 <code>GatedDeltaNet</code>（定长摘要层）</div>
    <ul class="text-sm text-slate-600 mt-2 space-y-1.5 list-disc pl-4">
      <li>不按词拉长列表，原地更新一块固定大小的摘要状态</li>
      <li>显存占用恒定：写到 100 万词也只占几十 MB</li>
      <li>短板：很早以前提过的精确人名、数字容易变模糊</li>
    </ul>
  </div>
  <div v-click class="border-t-2 border-blue-600 pt-3">
    <div class="text-base font-extrabold text-blue-700">10 层 <code>QSA</code>（稀疏注意力，专门回查细节）</div>
    <ul class="text-sm text-slate-600 mt-2 space-y-1.5 list-disc pl-4">
      <li><strong>省空间</strong>：仅 10 层存 KV（<code>86 → 21.5 GB</code>），配合训练期低比特 KV 压回 <strong>~8 GB</strong></li>
      <li><strong>省传输</strong>：轻量索引器初筛，每步只读最相关约 <code>2,048</code> 词精算</li>
    </ul>
  </div>
</div>

<!--
不管少存几套 KV，还是把每一份压窄，只要还得给每个词单存一条记录，100 万个词叠起来照样装不下，每步也读不动。

长上下文这边，Qwen4 的架构革新就更大了，干脆让大部分层根本不存 KV。它把 40 层按 3 比 1 混搭，每 3 层灰色配 1 层蓝色。

[click] 灰色这 30 层叫 GatedDeltaNet，名字不用背，当成“定长摘要层”就行。它不像传统注意力那样，每来一个词就在后面追加一条记录。它只留一块固定大小的空间，来一个新词，就把信息揉进这块摘要里更新一下。哪怕写到 100 万词，也永远只占几十 MB。缺点就是不停往同一块地方覆盖，很早以前提过的具体人名和数字容易变模糊。

[click] 所以每隔 3 层，模型就插 1 层蓝色的稀疏注意力 QSA，专门负责精确回查细节。

因为只有这 10 层需要存 KV，100 万词的缓存一下子砍掉四分之三，从 86 GB 掉到了 21.5 GB。而且它不是训完再硬压，是训练的时候就带着低比特 KV 一起学出来的，不会像强行硬压那样出乱码，最后压到了 8 GB 左右。

8 GB 显存倒是装下了，可每写一个词都要把这 8 GB 全读一遍，速度不还是会被拖垮吗？其实 QSA 查的时候根本不会全扫。假设最开头提过“小红养了一只橘猫”，后面贴了几百页代码和论文，最后突然问“小红养的是什么？”换成是你，肯定不会把中间几百页全重看一遍，而是先扫一眼找到开头，再仔细看那几行。QSA 也一样，先用个很轻的索引器挑出最相关的大约两千个词，再只对这两千个词做完整计算，每步要读的数据少了几百倍。

好，原理和新架构都聊完了，最后回到大家自己的电脑，平时想跑本地模型到底该怎么挑呢？
-->

---

# 回到你的书桌：常见电脑本地跑模型怎么选？

<div class="pt-2 text-[0.94rem]">
  <table>
    <thead>
      <tr>
        <th class="w-[36%]">设备可用显存 / 内存</th>
        <th class="w-[24%]">推荐主力规格</th>
        <th>超出上限后的表现</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="whitespace-nowrap"><strong>8 GB 游戏本独显</strong> <span class="text-slate-400 text-xs">(留 ~6.5 GB)</span></td>
        <td class="whitespace-nowrap"><code>7B / 8B · 4-bit</code> <span class="text-slate-500 text-xs">(~4.5 GB)</span></td>
        <td class="text-slate-600">溢出走主板内存与 PCIe 通道，掉到个位数 tok/s</td>
      </tr>
      <tr>
        <td class="whitespace-nowrap"><strong>16 / 18 GB Mac</strong> <span class="text-slate-400 text-xs">(留 ~12–14 GB)</span></td>
        <td class="whitespace-nowrap"><code>14B · 4-bit</code> <span class="text-slate-500 text-xs">(~9 GB)</span></td>
        <td class="text-slate-600">硬跑 32B 会触发 SSD Swap，整机严重卡顿</td>
      </tr>
      <tr>
        <td class="whitespace-nowrap"><strong>24 GB RTX 4090</strong></td>
        <td class="whitespace-nowrap"><code>32B · 4-bit</code> <span class="text-slate-500 text-xs">(~19 GB)</span></td>
        <td class="text-slate-600">70B 装不下；跑 32B 时若对话过长同样会爆显存</td>
      </tr>
      <tr>
        <td><strong>64 GB MacBook Pro (Max) / Studio</strong><div class="text-slate-400 text-xs">400–546 GB/s 统一内存带宽</div></td>
        <td class="whitespace-nowrap"><code>32B · 4-bit</code> <span class="text-emerald-700 text-xs font-bold">主力</span></td>
        <td class="text-slate-600">装得下 <code>70B 4-bit</code> (~40 GB)，但带宽限制仅 <code class="whitespace-nowrap">~7–10 tok/s</code></td>
      </tr>
    </tbody>
  </table>
</div>

<div class="caption mt-5">
  各档推荐均已预留约 8K 对话余量；工具推荐：跨平台上手用 <code>Ollama</code>，Mac 追求更快速度用 <code>MLX</code>。
</div>

<!--
我把今天讲的这些规律，按大家手边最常见的几档电脑整理成了一张表，每一档都已经给系统和日常对话留了余量。

先看中间这列，推荐的全都是 4-bit。显存一样大的时候，优先选参数大一号的 4-bit。比如 16 GB 以上的电脑，跑 14B 4-bit 也就占 9 GB 左右，比 15 GB 的 7B 原版聪明得多。而且占的显存更少，每步传的数据少，出字反而更快。

再看最右边这列，千万别把显存塞满。独立显卡一旦塞满了，多出来的数据会退到主板内存里，得跨过慢得多的 PCIe 插槽来回传。Mac 塞满了会触发硬盘 Swap。不管哪一种，速度都会掉到个位数，甚至卡死。

还有最底下这行 64 GB 的 Mac，选模型别光看内存够不够大，还得看带宽。它内存确实装得下 40 GB 的 70B 4-bit，可就算带宽已经到了每秒四五百 GB，每写一个词都要读 40 GB，实际跑起来一秒也就七到十个词，日常用还是选 32B 更顺手。

工具的话，跨平台图省心就用 Ollama，一行命令就能跑起来。用苹果 Mac 想跑得更快，推荐试试 MLX。
-->

---

# 总结 & Q&A

<div class="divide-y divide-slate-200 border-y border-slate-200 mt-4 text-[1.06rem] font-semibold text-slate-800">
  <div class="flex items-baseline gap-5 py-3.5">
    <span class="font-mono text-red-600 text-sm font-bold">01</span>
    <span><strong>显存容量</strong>：模型大小看 <code>参数量 × 位宽</code>；<code>KV Cache</code> 每层存一份，靠 <code>GQA</code> 少存几套、<code>MLA</code> 压缩单份体积</span>
  </div>
  <div class="flex items-baseline gap-5 py-3.5">
    <span class="font-mono text-red-600 text-sm font-bold">02</span>
    <span><strong>显存带宽</strong>：单人写答案算术强度 <code>I = 1</code>，吐字上限 ≤ <strong>显存带宽 ÷ (每步权重 + 当前 KV)</strong></span>
  </div>
  <div class="flex items-baseline gap-5 py-3.5">
    <span class="font-mono text-red-600 text-sm font-bold">03</span>
    <span><strong>本地量化</strong>：<code>W4A16</code> 用闲置算力当场还原、省下 72% 传输量；权重放心用 <code>4-bit</code>，KV 优先留 <code>16/8-bit</code></span>
  </div>
  <div class="flex items-baseline gap-5 py-3.5">
    <span class="font-mono text-blue-600 text-sm font-bold">04</span>
    <span><strong>前沿架构</strong>：<code>Qwen4-35B-A3B</code> 用 <strong>稀疏 MoE</strong> 省传输、<strong>3:1 混合架构</strong> 控百万词 KV</span>
  </div>
</div>

<div class="mt-8 flex items-center justify-between text-xs text-slate-500">
  <div class="flex flex-wrap items-center gap-x-5 gap-y-1 font-mono">
    <a href="https://kipp.ly/p/transformer-inference-arithmetic">Inference Arithmetic</a>
    <a href="https://horace.io/brrr_intro.html">Go Brrrr</a>
    <a href="https://arxiv.org/abs/2305.13245">GQA</a>
    <a href="https://arxiv.org/abs/2405.04434">DeepSeek-V2 (MLA)</a>
    <a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen4-35B-A3B</a>
  </div>
  <div class="text-sm font-extrabold text-slate-900 whitespace-nowrap ml-4">
    谢谢大家 · Q &amp; A
  </div>
</div>

<!--
好，最后把今天讲过的所有技术快速串一遍，你会发现这些缩写其实一点也不吓人。

最开始，写答案是一个字一个字蹦的。每步重算前文太浪费了，怎么办？KV Cache，算过的历史存下来。

存下来之后，聊长了显存又爆了，怎么办？GQA 少存几套，MLA 把每一份压成精简笔记。

装进显存了，吐字还是慢，为什么呢？因为每写一个词都要把整套权重重传一遍，GPU 99% 的算力都在干等。

那又怎么办？在个人电脑上，用 4-bit 分组量化砍掉七成多传输量，再拿闲着的算力当场还原，速度反而快了三倍多。不过记住一点，权重放心压 4-bit，KV 尽量留 16 位或者 8 位。

到了架构层面，拿革新很大的 Qwen4 来说，它用稀疏 MoE 让每步只传一小部分权重，又直接改成 3 比 1 混合架构，把百万词的缓存也压了下来。

以后再看到什么新的大模型推理技术，别被名字唬住，就看它到底是在省显存空间，还是在省每步传的数据量，看清这个，大概率马上就能明白。

下面放了今天的参考资料。以上就是全部内容，谢谢大家，有问题随时举手！
-->
