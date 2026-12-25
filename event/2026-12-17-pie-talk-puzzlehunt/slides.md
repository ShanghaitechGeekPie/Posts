---
theme: default
title: How to PuzzleCTF - Lec 1
author: Jerry1031
mdc: true
fonts:
  sans: Noto Sans CJK SC, Noto Sans SC, Noto Sans
  mono: JetBrains Mono, Noto Sans Mono CJK SC
  provider: none
colorSchema: dark
---

# How to PuzzleCTF
## 第一讲：如何解题？——从媒介隐匿到跨界破译

Jerry1031

---

# 什么是“谜题”？

提问：提到“**谜题**”两个字，大家脑海里浮现的第一印象是什么？

<v-clicks>

- **解谜游戏**：对信息或情节进行分析，发掘线索解决各种谜题的益智健脑游戏
  - 《锈湖》《逆转裁判》大众意义上的解谜；
  - 《Baba is You》《见证者》逻辑解谜；
  - 《巴别塔圣歌》《外星来信》语言学解谜；
  - 《纪念碑谷》视错觉解谜……
- 文字谜题：灯谜，纵横字谜……
- 纸笔谜题：数独，数回，搭桥，点灯，接水管……
- 公务员考试的图形题……

</v-clicks>

<v-clicks>

以**信息隐藏与规则破译**为内核的谜题世界

谜题可以分成两大类：广义和狭义

</v-clicks>

---

# 狭义的谜题

狭义的谜题是 **Puzzlehunt 或 CTF 比赛中的一道具体赛题**。可大，可小；可复杂，可简单。

举两个轻松小例子，来源是国内最大的谜题社区“北大谜协”每周五的《谜色星期五》系列谜题

---

## 剪刀

> [【谜色星期五】剪刀](https://mp.weixin.qq.com/s/N1Kepfei93r_Dcl_pWzIlw)

![](./assets/m3.webp){width=450px}

答案是一个汉字。

---

![](./assets/m3s.webp){width=450px}

> 将左侧的图形看作剪刀，右侧的度数则是两个形状张开的角度。在张开的角度是90度时，正好能够形成“**咕**”这个汉字。

---

## 杯谜宴

> [【谜色星期五】杯谜宴](https://mp.weixin.qq.com/s/treP3uZxul9khsHzJ3WREw)

![](./assets/m6.webp){width=320px}

答案是一个四字母英文单词（在 Puzzlehunt 传统中，一般表示为 **(4)**）

---

![](./assets/m6s.webp){width=320px}

> 图中给出了一桶杯面的示意图，但其正面杯壁上的LOGO缺失了一部分。通过对比原先“合味道”的LOGO可以发现，缺失的部分是四个白色区域，而这四个白色区域分别形似L、O、A、D四个字母（按箭头顺序），因此答案是**LOAD**。
> 
> 值得一提的是，本题不需要搜索LOGO也可以得到答案。其实，原题的杯盖上最上方就有合味道的原LOGO哦！
> 
> 此外，“杯谜宴”谐音“杯面”。

---

## 谜题的一类：日谜

<v-clicks>

来源于日本（日本谜题），“脑筋急转弯型谜题”

- 动机：小而妙的巧合（词汇拼写、新的视角、……）
- 呈现：一张图片，内容少，设计语言鲜明
- 往往最受大家喜爱：作者的小巧思被发现后恍然大悟的瞬间

> 为什么日本人很擅长出这种题？  
> 日语是一种介于中文（汉字）和英文（片假名）间的语言，善于联想

**更多谜题的种类**：纯粹纸笔谜题（数独）、逻辑性谜题变种（在纸笔谜题上添加一些特殊的条件或提取规则）、日谜/常识型谜题、数据库型（搜索/查找）……

> 可以查看[《Puzzle Hunt入门就是这么简单！》](https://www.bilibili.com/video/BV1ho4y1P7P6/)

</v-clicks>

---

## 鉴赏：Bridge Building

正好介绍到这里了，来鉴赏一道精彩的逻辑性谜题变种。逻辑谜题：数桥

<div class="mt-4 flex flex-wrap items-start gap-8">

![](./assets/bridge.webp){width=240px}

![](./assets/bridge_ans.webp){width=240px}

</div>

---

> [Bridge Building (MITMH 2023)](https://puzzles.mit.edu/2023/interestingthings.museum/puzzles/bridge-building)

*To solve this puzzle, you need to find your backbone...*

![](./assets/backbone-hashi.webp){width=320px}

<v-clicks>

观察：每个数字都不超过 4；有的数字上有 + 和 - 上标；一条线 vs 两条线；五六个点成环，单双交替

联想到：每个点是原子，每个桥就是化学键

</v-clicks>

---

![](./assets/backbone-hashi-sol.webp){width=320px}

![](./assets/backbone-peptide.webp){width=320px}

---

### 这谁能想到啊？

正常考试肯定不会这么干，对吧！

反思：数桥 vs 碳链有机物

灵感来源：非平凡的巧合

---

## Puzzle 与普通谜题的不同之处：不走寻常路

> [#1709 奇怪的瓶子 - CCBC 12 - CCBC Archive](https://archive.cipherpuzzles.com/index.html#/problem?c=ccbc12/problems/a/p1709)

### 《奇怪的瓶子》

*这个瓶子拥有着不符合时代的审美和工艺。*

![](./assets/ccbc12-bottle.webp){width=144px}

---

从瓶口向瓶中倒水，水流会根据隔断的形状逐个填满字母对应的凹槽直至灌满瓶子。

![](./assets/a-1709.webp)

按凹槽灌满顺序读取字母可得答案：`MANDATORY REPORTING`。

---

## Puzzle 的三部分

**《奇怪的瓶子》** *这个瓶子拥有着不符合时代的审美和工艺。*

![](./assets/ccbc12-bottle.webp){width=64px}

<v-clicks>

- **标题** Title：和文章标题一样，**谜题的标题定义了谜题的主题**
- **风味文本** Flavor Text：使谜题更完整，不至于空洞；对谜题解法进行“暗示”
- **正文** Body：谜题剩下的全部内容，**不同谜题内容完全不同**
- **这个 Puzzle 还缺什么没提？** 缺的是**答案**。
  - 在这种 Puzzle 中，答案通常是一个英文词或词组。

</v-clicks>

---

## 解谜三步走：观察，执行，提取

刚才已经完成了一次解谜！

<v-clicks>

- **观察** (Observation)：在没有已知指示的情况下，解谜者需要观察谜题中的一切信息，**寻找线索的共同之处或者结构**，从而了解下一步的操作。
- **执行** (Implementation)：需要根据观察所得，**执行这些操作**（比如把一个数独填满）。取决于谜题的种类，这一步可难可易，但整体来说和熟知的谜题比较相似。
- **提取** (Extraction)：所有谜题都有一个谜底 (answer)，一般是一个英语单词或者词组。在用尽谜题的全部信息后，需要**从最终结果中提取出这样的谜底**。

</v-clicks>

<v-clicks>

如本题

- 观察：一个瓶子——**瓶子可以装水**！
- 执行：按物理规律把瓶子装水
- 提取：在装水的过程中，发现可以按照凹槽灌满顺序读取字母

在更难的题目中，可能需要多次反复执行-提取的过程。

</v-clicks>

---

## 为什么要解谜？为什么会爱上解谜？

Jane Street：量化金融公司，每月发布一个 [谜题](https://www.janestreet.com/puzzles/current-puzzle/)

2026/12: Shadowboxing

![](./assets/shadowboxing.webp){width=540px}

又是类纸笔！

---

### 恍然大悟的快乐

- **恍然大悟的瞬间**
  - Eureka Moment 尤里卡！💡
  - 平时考试的时候，你显然是不会有这个恍然大悟，这道题太有意思了的感觉的
- 完成后的成就感

谜题的一个主要特点是**规则未知**：在基础规则上附加规则。
- 如刚刚的瓶子，发现**瓶子可以装水**就是恍然大悟的瞬间，与出题者想到一块去（对上电波）就是带来的快乐所在。

[**为什么要解谜？**](https://mp.weixin.qq.com/s/0qmZyah2KG1nCVQterIqbA)

> Jane Street 这样的公司怎么会有一个谜题页面？解谜这一行为虽然看似抽象，但其本质却与我们在 Jane Street 的**工作如出一辙**。  
> 只有发现金融市场中的**新问题**，并找出（可能新颖的）**解决方法**，Jane Street 才能继续**蓬勃发展**。尽管我们有既定的策略，但也清醒地认识到，如果我们想到了一个好主意，其他人可能很快也会想到。在保持成功所必需的技能中，最重要的就是**创造性地解决问题**，或者说**解谜**。  
> 数字谜题、逻辑谜题、有明确答案和没有明确答案的谜题、有明确规则和没有明确规则的谜题 — 这些都是 Jane Street **日常生活**的一部分，因此我们选择在网站上开辟一个专门的谜题版块。此外，解开谜题的**感觉也很棒**。  
> 一言以蔽之，解答这样的谜题不仅挑战思维，也为我们的工作带来乐趣和**创新的视角**。

---

## 小结：所以什么是Puzzle？

不直接告诉你信息的题目。

| 不同点/类型   | 普通解谜游戏            | Puzzle           |
| -------- | ----------------- | ---------------- |
| **谜题结构** | 没有统一结构            | 标题，引言和正文三部分（大部分） |
| **规则**   | 给出明确规则            | 不给规则，但在题目中有“暗示”  |
| **知识范围** | 在游戏提供范围内几乎不需要额外搜索 | 需要联想与大量搜索        |
| **答案**   | 完成即胜利（填满或通关）      | 以得出单词或词组为结果      |

<v-click>

再举几个大家都比较熟悉的例子 ~~（对我们例子比较多，没啥别的可讲了，满足一下大家的做题区）~~

</v-click>

---

## Help!! 快来帮助鲨鱼娘（GeekPie 2026 招新第一题）

*帮助 deepseek 识别下面的文字吧*  
*每个部分（单词）之间使用 下划线分割，忽略大小写*

![](./assets/dsv2.webp){width=320px}

---

<v-clicks>

- 初看之下，第一行第 4 个字符和第 9 个字符完全不像常规英文字母，第 2 行里酷似小写数码管的 `d` 和 `b` 也具有迷惑性。
- 但很快能从第三行熟悉的社团名 `GEEKP?E` 锁定三折弯曲符号是 `I`，进而还原第一行 `USE ?ECHPIE` 的 `TECHPIE`，能确定右折符号为 `T`；
- 再结合第二行用小写形态规避矩形网格歧义的 `MAdEbY`（`MADE BY`），将 `I` 和 `T` 代入第四行 `W??HHEAR?`，便能解出 `USE TECHPIE MADE BY GEEKPIE WITH HEART`。

</v-clicks>

<v-clicks>

无需写一行代码的 CTF 题目：

- 这看起来并不像 CTF，而更像一道普通的谜题！
  - 在稍后会解释，Puzzlehunt 和 CTF 其实在本质上是相通的。
- 这里同时也体现了题目的“题面自解释性”，在第二讲会深入剖析。

</v-clicks>

---

## 月照纱窗

> [月照纱窗 P&KU 2](https://info.pkupuzzle.art/archive/pnku2/solutions/mi-yu-qu/yue-zhao-sha-chuang)

*月照纱窗，字字孔明诸格亮。*

![](./assets/sc1.webp){width=480px}

![](./assets/sc3.webp){width=480px}

每行是一个四字成语

<v-click>

提示：均与面部器官有关

</v-click>

---

### 月照纱窗，字字孔明诸格亮

把一个四字成语中汉字内部的**封闭孔洞部分**涂成白色，其余笔画与背景全部涂黑

![](./assets/sc2.webp){width=480px}

![](./assets/sc4.webp){width=480px}

<v-click>

Flavor Text **字字珠玑**，对其要**咬文嚼字**

</v-click>

---

### 回到原题

*月照纱窗，字字孔明诸格亮。*

![](./assets/window-moon-visual.webp){width=640px}

![](./assets/window-moon-grid.webp){width=640px}

<v-click>

嵌套结构，提取空格得到**离颜带笑欢**。

</v-click>

---

### 循序渐进的提示

PuzzleHunt 中很重要的一点便是提示的设计。

最重要的两个问题：**我毫无头绪！** 与 **该如何提取！**

<v-clicks>

- **我毫无头绪。**
  - 这是一种对汉字进行某种抽象操作的题目，你的任务是识别每一组窗格到底代表了哪个汉字。每个窗格（也就是褐色的窗框构成的不包含其它正方形的正方形）都是一个汉字。推荐从第四个大窗格开始探索。
- **何为字字孔明诸格亮？**
  - 不同汉字存在着不同程度的闭合，或许因为闭合而形成的格子成为了一扇扇窗户，可透进月光。例如，第四个格子里的左上角就是“眉”。
- **我该如何提取呢？**
  - 找到对应四字成语，并提取空缺位置，例如：第四个窗格（眉开眼笑）提取笑，而小格则是提取后进入大格中。

</v-clicks>

<v-click>

会在第二讲中略讲一下如何设计精巧的提示。

</v-click>

---

回到谜题的 **标准三部分结构（题目名称、风味文本、题目本身）** ，看看这道题的三部分都是如何精妙设计出的：

![](./assets/window-moon-visual.webp){width=240px}
![](./assets/window-moon-grid.webp){width=240px}

<v-clicks>

- 标题《月照纱窗》与风味文本“字字**孔明**诸**格亮**”巧妙化用古联“月照纱窗，个个孔明诸葛亮”，既构建了月光透过窗纸的诗意画面，又用“孔明/格亮”双关点破“汉字闭合形成的格子透进月光”这一核心规则。
- 而题目本体不仅要求从三缺一的四宫格窗框中认出如“眉开眼笑”并提取空缺处的“笑”字，更设计了精妙的嵌套递归结构。内部空缺部分的汉字也就成为了整个格子在外侧组成成语时代表的汉字。
  - 例如第二个窗格里最左下角是“天理难容”，空缺的汉字是“天”；而中等的窗格对应的成语是“暗无天日”，这里，更小部分推理出的“天”作为了成语的一部分；更大的窗格对应的成语是“厚颜无耻”，而刚刚的“无”成为了其中的一部分。
- 层层推演最终汇成五字答案【离颜带笑欢】。

</v-clicks>

---

## 什么又是 Puzzlehunt？

Puzzlehunt = Puzzle + Hunt

<v-clicks>

大家刚过了四六级想必都知道，Puzzle = 谜题，Hunt = 狩猎

Puzzlehunt = 将谜题放在一起，让玩家去追求谜题的解

构成：小题 + **元谜题**（Meta，前面的小题答案也是 Meta 中信息的一部分）
- **Meta**：“关于X的X” 或 “更高一层的X”；“之后”、“超越”、“在……之上”；自指、递归……
  - 二阶的、用于描述或研究其自身领域的概念
- Metadata 元数据：描述数据的数据
- Metaphysics：形而上学，研究存在的本质、实体、因果关系等超越物理经验的终极原理

以上便是狭义谜题（类 PuzzleHunt 题目）的所有内容了。

</v-clicks>

---

# 广义的谜题

> [《缺席式在场——解谜、孤独、伪距离感》](https://www.bilibili.com/video/BV1asSPBxEoC/)

放宽视野来看，**任何隐藏着表层之外信息的媒介，都是广义谜题的载体**。

为了领略媒介形态的丰富跨度，可按创作者是否设置“通关目标”将其划分为两大脉络：**单纯的信息隐匿**或是**具有明确目的性（通关导向）的跨媒介解谜**。

<v-clicks>

- GeekPie 招新线下题
- 网页解谜游戏
- ARG
- ……

</v-clicks>

---

## 单纯的信息隐匿

创作者将一些私密彩蛋、幽默整活或微妙的情绪藏在作品角落，不想让受众一眼看穿。同样是举几个音乐和 PV 上的例子（**媒介的多元化**）

- 视觉与三维工程上，如[《在那栀子花树还未干枯的时候》](https://www.bilibili.com/video/BV12kbkzREov/)（[创作谈](https://sblz.dev/posts/zhizishu/)），作者在视频全程调用 Blender 的 Python API 编写自动化脚本，歌词部分拼字（见 0:08 的 `达`=`辶`+`大`）；末尾用摩斯电码生成密文
  ```python
  def set_and_keyframe_lighter_property(
          objects_in_dope_sheet: list[bpy.types.Object], frame: int, last_string: str, light_string: str):
      bpy.context.scene.frame_current = frame
      for i, obj in enumerate(objects_in_dope_sheet):
          obj.keyframe_delete(data_path=lighter_data_path, frame=frame)
          if last_string[i] == 0 and light_string[i] == 0: continue
          obj.modifiers["Lighter"]["Socket_3"] = True if light_string[i] == '1' else False
          obj.keyframe_insert(data_path=lighter_data_path, frame=frame)
  ```
- 听觉与编曲维度，一个亚文化音乐流派“界隈曲”，在曲中用高频合成器音色直接敲击摩斯电码，在歌词与视频简介中嵌入手写密码；或是将文字与图像逆向合成为声波，将音频导入声学软件查看频谱图才能解开这些谜
    - [アブジェ](https://www.bilibili.com/video/BV1jt411X7rn/?t=160)，从 2:40 开始，注意尾段的摩斯密码；[∴∴∴∴](https://www.bilibili.com/video/BV14Z4y1z7ku/?t=110)，从 1:50 开始，多种技法的综合运用

---

## 具有明确目的性（通关导向）的跨媒介解谜

通常由单步关卡或环环相扣的多阶段谜题链构成。

### 网络解谜

以 [Nazo Game](https://nazo.one-story.top/) 为代表，成功进入新页面本身即构成天然的答案验证

<v-clicks>

> Level 1  
> 请输入答案

> Level 2  
> 请输 入答案

> Level 3  
> 请进入第四关
> （没有答案输入框了）

> `F12`

URL: https://nazo.one-story.top/nazo-3

更多内容自行体验……

</v-clicks>

---

### ARG（替代现实游戏）

包含线下/现实世界元素的解谜。
- 具备多媒介联动、虚实交融与社区协作特征的核心 ARG
- 与网页互动解谜（WIG）、伪实况、模拟恐怖跨界交织的扩展类型

随便找的一个[集合站](https://miyeji.cn/)

![](./assets/ARG.webp){width=480px}

---

### 音游解谜

背景：各大音游为了宣发，每次大版本更新前都会做出一定的综合解谜活动，如最近的 Phigros 第九章，之前的 Arcaea 4.0 更新，vivid/stasis 这种有现实取材地（日本种子岛）的……

<v-clicks>

> Arcaea 4.0 更新 回忆贴 https://tieba.baidu.com/p/9273860372  
> 更新半个月前官号突然发了一条谜语动态。然后推特开始出现奇怪的小号转发一张arc成绩截图并且附上一个内藏加密信息的短视频。然后每当推有人发送满足条件的歌曲成绩截图时就会多一个小号并且关注上一个账号（具体解密过程可以去b站找），最后当小号形成关注链之后官方发布了4.0的pv，其中没有直接透露任何一首收录曲目。然后更新当天就是上午挤爆服务器，进曲包发现四首隐藏（。下午疯狂解密并被全新6k配置创飞。每次一个隐藏曲被解开中间的盒子就会打开一点，结合解包时有一个加密无法破解的曲目大家就猜可能这次会有一个12。然后当时的testify解锁条件有一个和全服都相关的进度条，归零之后才会变成现在解锁前的红色血条。我印象中好像是晚上九点左右进度条清零，解锁ttf之后对立就变成玻璃碴子了；；，所有非联动对立角色全部消失，联动角色里对立的名字变成乱码（当时没有办法恢复对立），如果是iOS版本的话当时还会把游戏图标由失欲对立变成宿命光。几天之后有人发现之前3.0的时候用于提供风暴解锁密码的网址（ps：3.0刚更新的时候色号对应的解锁任务并不是通过色号而是在官方信息解密候获得的网址中获取一个实时更新的密码并输入）中出现“Are you alone”的对话，点击no之后会跳转到油管一个私密视频。
> ……

举一个较为古早的例子：2020 年的《Phigros：十七的宝藏》系列解谜事件

</v-clicks>

---

#### Phigros：十七的宝藏

![](./assets/phigros-17.webp){width=180px}

没太研究，不说太详细了

- 从最初仅在文字细节上设谜的 Puzzle，到后续关联的收藏品，包含从文本不可见字符提取转译摩斯电码、辨认画面黑字为 ISBN 国际标准书号并顺藤摸瓜锁定海外出版社网站，再到密码学破译、音频提取、程序逆向分析与网页复现的完整链条。
- 回看音游解谜中用到的这些看似神秘的分析手段，其实绝大部分正是 CTF Misc 杂项与 Web 入门中最基础的标准操作

---

## 横纵二维分类法

“横”=探索，“纵”=解码

<v-clicks>

二者区别在于如何获取新信息：

- “纵”是对已有材料做深层解码化简，如破译单表代换、解开纸笔逻辑……
- “横”是依托网页与媒介特性做动态探索，如模糊搜索、按下 F12 审查元素、猜测修改 URL 路径等等……

同时
- 纵是深入探索
- 横是广泛尝试思路/试错

这和学习的过程也是类似的，广泛尝试+深入探索，**T型人才**

**横纵交织的谜题才是好谜题**

</v-clicks>

---

# 与 CTF 的联系

<v-clicks depth="2">

- **三要素差异**
  - Puzzlehunt 中标题、风味文本与题目本体界限分明且各司其职（P&KU 2 的两个区域 Meta 甚至有着小题答案本身不重要，题面或标题才是关键提取依据的设计）
  - 而传统 CTF 中风味文本常与题面本体混融为简短的靶机/附件说明，标题多半只是对题目表面的简单描述或标签，极少介入到核心解密逻辑之中
- **解题路径差异**：虽然二者本质上都是从给定信息中循着确定性规则解出确定性的答案字符串（Answer 或 Flag），且共享着庞大的密码学底座，但 Puzzlehunt 偏向“对电波”与模式归纳，而 CTF 偏向计算机工程与安全技能的综合实战。
  - Puzzlehunt 因顶层存在收束多题答案的 **Meta（元谜题）**，倒挂塑造出了以语义词组为导向的解题共识（如 ISIS 流程即 识别—排序—索引—求解范式在某种意义上成了 Puzzlehunt 的传统）；
  - 传统 CTF Misc 则多呈“文件/密文 → 技术化简 → 导出子题面 → 再化简”的单向纵向剥离结构。

</v-clicks>

---

## 是的，我们正在融合

如今两边有着融合的趋势，CTF 赛场开始吸收 Puzzlehunt 的精巧引导与 ARG 精神；与此同时，Puzzlehunt 也在积极拥抱极客代码与亚文化硬核交互。

<v-clicks depth="1">

- 例如 GeekPie 2025 招新赛线下题《KALEID×SCOPE》让选手走遍校园搜集 6 张撕裂海报上的二维码拼合代码；
- 再如 GeekPie 2026 招新赛线下题《GEEKPIE BOXXX》既要用 CTF 技术手段扫描点位获取坐标，又必须像做 Puzzlehunt 一样读懂风味文本中“第二近”的隐藏筛选约束，再结合 ARG 属性实地跑图验证
- Puzzlehunt 中，如中科大 US-TC（Unity Sanity - Treasure Chase）解谜比赛中涌现出的音游题、Minecraft 题与编程辅助分析题，其中使用了一些 CTF 中的工具与方法
  - 倒也很符合中科大的属性了……

</v-clicks>

---

### 鉴赏：KALEID×SCOPE

掏出我们最熟悉的 2025/2026 两年招新的线下题

> [❖ 𝐊𝐀𝐋𝐄𝐈𝐃×𝐒𝐂𝐎𝐏𝐄 ❖](https://acm.shanghaitech.edu.cn/d/G3eKP1E_2025/p/A0009) 与 [题解](https://acm.shanghaitech.edu.cn/d/G3eKP1E_2025/p/A0009/solution)  

![](./assets/kaleidscope-poster.webp){width=240px}

---

### 鉴赏：GEEKPIE BOXXX

> [GEEKPIE BOXXX](https://acm.shanghaitech.edu.cn/d/G3eKP1E_2026/p/A0007) 与 [题解](https://acm.shanghaitech.edu.cn/d/G3eKP1E_2026/p/A0007/solution)

![](./assets/geekpie-boxxx-loading-2.webp){width=400px}

---

### 鉴赏：五彩斑斓的黑白

> [CCBC 13/14 五彩斑斓的黑白](https://archive.cipherpuzzles.com/index.html#/problem?c=ccbc13/problems/CCBC-14/24)

![](./assets/colorful-bw.webp)

---

源码节选：
```
hsl(0,85%,95%)
hsl(138,83%,95%)
hsl(1,69%,95%)
hsl(219,32%,95%)
hsl(5,72%,95%)
hsl(221,85%,95%)
hsl(7,69%,95%)
hsl(222,32%,95%)
...
```

<v-clicks>

- 首先通过浏览器开发者工具可以查看格子代码，会看到每个格子的背景色是用 HSL 格式写的。
- 其中亮度（L）要么 10%，要么 95%，就是为了画出题目中的鱼，所以可知应该没有多余的信息了。
- 色相（H）分布比较均匀，几乎 0-360 都有，所以暂时也看不出什么。
- 剩下中间的饱和度（S）的分布比较特殊，最低值为 32，最高值为 86。
- 这是 ASCII 代码，翻译成字符后可以得到一句不断重复的提示：`USE HUE AS THE ANGLE, PLOT 1820 POINTS ON UNIT CIRCLE, THEN CONNECT THEM IN THE GIVEN ORDER`.

</v-clicks>

---

<v-clicks>

也就是说，我们要把色相的数字当成角度，按顺序在一个圆上连线。

![](./assets/colorful-bw-planes.webp){width=360px}

可以看出答案是 PLANES。

**课后思考题：如何根据答案构造出这道题目？**

</v-clicks>

---

### 鉴赏：赛博电子艺术家

> [P&KU 1 赛博电子艺术家](https://pnku1.pkupuzzle.art/puzzle/7) 与 [解析](https://puzzle-and-key-universe.gitbook.io/archive/p-and-ku1-tales-of-observer/mi-ti-jie-xi-yu-fu-yan/xun-lu-mi-tu-zhe-de-pang-huang/sai-bo-dian-zi-yi-shu-jia)

<v-clicks>

- 按照右边的提示输入 `admin` 和 `nimda`（**PH**）
- `F12` 删除或隐藏元素（**CTF**）
- 藏头诗“秘密在图里”（**PH**）
- 寻找图片 EXIF 信息（GPS经纬度，制造商）（**CTF**）
- 按照“白天和夜晚”分开，再根据“藏头”指示取首字母（**PH**）
- 图种，将 RAR 文件藏在 JPG 中（**CTF**）
- Whitespace 编程语言（**CTF**）
- `magnet` = 磁链（**PH**）
- Audacity 分析音频频谱（**CTF**）
- 40位十六进制数 = 磁链（**PH**）
- qwe（电脑键位）解密（**PH/CTF**）

</v-clicks>

PH 与 CTF 二者相互交织，甚至**在本质上是相通的**。

---

## 回到标题：什么是 PuzzleCTF？

PH 与 CTF 二者相互交织，甚至**在本质上是相通的**。

<v-clicks>

Puzzlehunt 与 CTF 共享同一解谜内核，但在思维上与计算机技术上则各有侧重
- CTF 中的 Misc 就是电波逻辑属性弱化 + 计算机代码工程属性加强的 Puzzlehunt
- 古典与现代密码学等知识体系在两边完全互通
- 下一讲以笔者的《拼凑的断章》题目为例进行进一步分析

所以，**PuzzleCTF** 既有 PH 的解谜属性，又有 CTF 的技术要求，如
- 要写一些代码进行提取的 PH 题目（《五彩斑斓的黑白》，……）
- 要理解 Flavor Text 暗示的 CTF 线下题（《GEEKPIE BOXXX》，《拼凑的断章》，……）
- 将二者完全结合起来的题目（《赛博电子艺术家》）

既可以是一道题目，又可以扩展到一整场比赛

> 梦想：出这样的一整场比赛……

</v-clicks>

---

# 总结与下期预告（如果有的话）

（AI 写的）

<v-clicks>

两讲内容在结构上呈镜像互文关系：第一讲带领听众以**解题者**身份完成从辨识谜题，拆解多元媒介到打通 Puzzlehunt 与 CTF 认知壁垒的破冰之旅；第二讲则翻转至幕后，带领听众以**出题者**的视角剖析一道好题如何从最初的动机想法一步步转化为玩家眼前的精美题面。

出题者的创作顺序是从动机正向走向呈现，而解题者的体验顺序恰恰相反，最先遇到的的是表层的呈现，再逆流剥开实现、走通解题路径，最终触达出题者的核心动机并产生顿悟共鸣。

**So?**

## 第二讲：如何出题？——基于五阶段法的命题工程防 Agent 设计

# 谢谢大家！

Any Questions?

</v-clicks>

---

# 参考资料

## 视频

- (2023)【Puzzle Hunt入门就是这么简单！（上）【上海交大推理协会】】 https://www.bilibili.com/video/BV1ho4y1P7P6/
- (2025)【【PKU谜协例会】COL: 解与构——谜题的审美与创作】 https://www.bilibili.com/video/BV14EtczTEoP/
- (2025)【【PKU谜协例会】COL: 伪距离感】 https://www.bilibili.com/video/BV1asSPBxEoC/

## Puzzlehunt

- CCBC 12 https://archive.cipherpuzzles.com/index.html#/index?c=ccbc12/index
- P&KU 1 https://pnku1.pkupuzzle.art/
- P&KU 2 https://pnku2.pkupuzzle.art/#/game
  - https://puzzle-and-key-universe.gitbook.io/archive
- MITMH 2023 https://puzzles.mit.edu/2023/

---

## CTF

- Hello GeekPie_ 2025 https://acm.shanghaitech.edu.cn/d/G3eKP1E_2025/contest/68ccc0be9fcacb71a4f0798e
- Hello GeekPie_ 2026 https://acm.shanghaitech.edu.cn/d/G3eKP1E_2026/contest/6aab72a558153e3a926d7afc

## 网络解谜

- Phigros: 十七的宝藏 (2020) https://www.bilibili.com/opus/683441438631919657
- Nazo Game https://nazo.one-story.top/

## 歌曲

- (2024) 在那栀子花树还未干枯的时候 https://www.bilibili.com/video/BV12kbkzREov/
  - 栀子树下的创作谈 https://sblz.dev/posts/zhizishu/
- (2018) アブジェ https://www.bilibili.com/video/BV1jt411X7rn/
- (2021) ∴∴∴∴ https://www.bilibili.com/video/BV14Z4y1z7ku/
