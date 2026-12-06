---
theme: default
title: Git、Jujutsu 与开源贡献：以 nixpkgs 为例
info: |
  Pie Talk · 2026-12-01
  先建立与工具无关的 commit graph 心智模型，再用 git 与 jj 两种方式操作这张图，
  最后以 nixpkgs 为例走一遍完整的贡献流程。
author: prince213
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: Noto Sans CJK SC, Noto Sans SC, Noto Sans
  mono: JetBrains Mono, Noto Sans Mono CJK SC
  provider: none
class: text-center
---

# Git、Jujutsu 与开源贡献

### 以 nixpkgs 为例

<div class="pt-12 opacity-70">
Pie Talk · 2026-12-01
</div>

<!--
开场：大家好，今天聊版本控制和怎么给开源项目做贡献。
-->

---

# 今天的内容

<v-clicks>

1. **心智模型**：commit 与 graph（与工具无关）
2. **两种工具**：git 与 jujutsu (jj)，操作同一张图
3. **塑造历史**：rebase、squash
4. **Commit message** 与 **trailers**
5. **案例**：给 nixpkgs 提一个 PR
   - bookmark / branch → pull request → review → change request → merge
6. Demo & Q&A

</v-clicks>

---

# 为什么讲这个？

<v-clicks>

- 今天的开源协作几乎都发生在 **forge** 上：GitHub、GitLab、Codeberg / Forgejo
- 门槛往往不是代码，而是 **流程**
  - fork？branch？rebase？force push？「请 squash 一下」？
- **nixpkgs** 是个好例子
  - GitHub 上最活跃的仓库之一：10 万+ 软件包，数千名贡献者，每天大量 PR
  - 完整的 PR → CI → review → merge 流程，在其他项目中也普遍适用

</v-clicks>

---
layout: section
---

# Part 1
## 心智模型：commit 与 graph

<div class="opacity-60 pt-4">与工具无关</div>

---

# Commit 是一个快照

<div class="grid grid-cols-2 gap-8">
<div>

一个 commit 包含：

- 整个项目文件树的 **快照**（snapshot）
- 指向 **parent(s)** 的引用
- 元数据：author、committer、时间、message

<v-click>

由内容计算出的 **hash** 标识

→ 改动任何一点 ⇒ 新的 hash

</v-click>

<v-click>

⚠️ commit **不是 diff**<br>
diff 是在两个快照之间 **计算** 出来的

</v-click>

</div>
<div>

```text
commit 5b97878e
├── tree     ──► 整个目录的快照
├── parent   ──► 07d99ee2
├── author   Alice <alice@example.com>
├── committer Alice <alice@example.com>
└── message  hello: 2.12.1 -> 2.12.2
```

</div>
</div>

---

# Commit 组成一张图（DAG）

每个 commit 指向它的 parent → **有向无环图**（Directed Acyclic Graph）

```mermaid {scale: 1.6}
gitGraph
  commit id: "A"
  commit id: "B"
  branch feature
  checkout feature
  commit id: "C"
  commit id: "D"
  checkout main
  commit id: "E"
  merge feature id: "M"
  commit id: "F"
```

<v-clicks>

- **线性历史**：A → B
- **分叉**：B 之后出现两条独立的工作线（C–D 与 E）
- **合并**：M 有 **两个** parent

</v-clicks>

---

# 名字只是指针

<div class="grid grid-cols-2 gap-8">
<div>

```mermaid {scale: 0.85}
graph RL
  C((C)) --> B((B)) --> A((A))
  D((D)) --> B
  main[/main/] -.-> C
  feat[/feature/] -.-> D
  here[/"我在这里<br>HEAD / @"/] -.-> D
  classDef ptr fill:#fde68a,stroke:#b45309,color:#000
  class main,feat,here ptr
```

<div class="text-xs opacity-60 text-center">实线箭头：指向 parent；虚线：指针</div>

</div>
<div>

<v-clicks>

- **branch / bookmark / tag**：指向某个 commit 的 **标签**
  - 创建一个 branch ≈ 写一个文件，几乎零成本
- **当前位置**：git 叫 `HEAD`，jj 叫 `@`
- 指针可以 **移动**；commit 本身不变

</v-clicks>

</div>
</div>

---

# Remote：同一张图的另一份拷贝

```mermaid {scale: 0.8}
graph LR
  U[("upstream<br>NixOS/nixpkgs")] -- fetch --> L["本地仓库<br>(你的电脑)"]
  L -- push --> O[("origin<br>你的 fork")]
  O -- "pull request" --> U
  classDef r fill:#dbeafe,stroke:#1d4ed8,color:#000
  class U,O r
```

<v-clicks>

- **upstream**：项目的官方仓库（你通常没有写权限）
- **origin**：你在 GitHub 上的 **fork**（你有写权限）
- **同步** = 交换 commit + 移动指针
  - `fetch`：把远端的新 commit 拿到本地，更新 `upstream/main` 之类的 **remote-tracking 指针**
  - `push`：把本地 commit 发到远端，并移动远端的指针

</v-clicks>

---

# 改写历史 = 创建新的 commit

<div class="grid grid-cols-2 gap-8">
<div>

```mermaid {scale: 0.7}
graph RL
  C2(("C′")) --> B2(("B′")) --> E((E))
  E --> A((A))
  C((C)) --> B((B)) --> A
  feat[/feature/] -.-> C2
  classDef old fill:#eee,stroke:#bbb,color:#aaa,stroke-dasharray: 4 4
  classDef ptr fill:#fde68a,stroke:#b45309,color:#000
  classDef new fill:#bbf7d0,stroke:#15803d,color:#000
  class B,C old
  class feat ptr
  class B2,C2 new
```

</div>
<div>

<v-clicks>

- commit **不可变**
- 「修改历史」其实是：
  1. 创建 **新的** commit（B′、C′，hash 不同）
  2. 把指针移过去
- 旧 commit 仍然存在（直到被 GC）→ 出错了也 **能找回来**
- 远端已有旧指针 → 需要 **force push**

</v-clicks>

</div>
</div>

<v-click>

> **黄金法则**：自己的工作随便改；**别人已经基于它工作的历史不要改**

</v-click>

---
layout: section
---

# Part 2
## 两种操作这张图的方式

<div class="opacity-60 pt-4">git & jujutsu</div>

---

# git

<div class="grid grid-cols-2 gap-8">
<div>

- 事实标准：所有 forge、文档、CONTRIBUTING 都说 git 的语言
- 额外的概念：**index（暂存区）**
- **branch 会随新 commit 自动前进**
- 当前 branch 由 `HEAD` 指向；不在 branch 上 = 「detached HEAD」

</div>
<div>

```mermaid {scale: 0.75}
graph TB
  W["working tree<br>工作区"] -- "git add" --> I["index<br>暂存区"]
  I -- "git commit" --> R["repository<br>commit graph"]
  R -- "git switch / restore" --> W
```

</div>
</div>

---

# git 常用命令

```bash
git clone <url>                    # 拷贝整张图
git switch -c feat upstream/main   # 新建 branch 并切换过去
git status                         # 工作区 / 暂存区状态
git add -p                         # 按块选择要暂存的修改
git commit -m "msg"                # 暂存区 → 新 commit，branch 前进
git log --graph --oneline --all    # 看图
git fetch upstream                 # 同步远端
git push -u origin feat            # 推送并设置 upstream tracking
```

<v-click>

**安全网**：`git reflog`，记录了 `HEAD` 曾经指向过的每个位置

```bash
git reflog                         # 找到「出事前」的 commit
git reset --hard HEAD@{2}          # 回去
```

</v-click>

---

# jujutsu (jj)

<div class="grid grid-cols-[3fr_2fr] gap-8">
<div>

- 一个较新的 VCS，**底层存储就是 git**
  - 可以直接用于任何 git 仓库，push 到 GitHub
- **colocate** 模式：同一个目录里 jj 和 git 都能用

```bash
jj git clone --colocate <url>   # 新 clone
jj git init --colocate          # 在已有 git 仓库中启用 jj
```

<v-click>

同一张 commit graph，**一套更一致的操作方式**

</v-click>

</div>
<div>

<v-click>

```text
$ jj log
@  zuknpopv demo 63fbafcb
│  c: add
○  wvqrrrow demo 07d99ee2
│  b: add
○  tsukvwzr demo main cf86b2f6
│  init
◆  zzzzzzzz root() 00000000
```

</v-click>

</div>
</div>

---

# jj 的核心想法（1）

<div class="grid grid-cols-2 gap-8">
<div>

### 工作副本就是一个 commit

- `@` = 正在编辑的 commit
- 每次运行 jj 命令时自动 snapshot
- **没有暂存区**，没有「dirty」状态
- 写好了就 `jj describe -m` 加说明，`jj new` 开始下一个

</div>
<div>

### Change ID vs Commit ID

```text
○  wvqrrrow demo 07d99ee2
   ^^^^^^^^      ^^^^^^^^
   change ID     commit ID
```

- **commit ID**：内容 hash，每次改写都会变
- **change ID**：**稳定**，改写后不变
- 用 change ID 指代「这个修改」：
  `jj edit wvqr`、`jj squash --into wvqr`

</div>
</div>

---

# jj 的核心想法（2）

<v-clicks>

- **Bookmark 不会自动移动**
  - 相当于 branch，但你需要显式地移动它：`jj bookmark set feat -r @-`
- **后代自动 rebase**
  - 修改一个旧的 commit，在它之上的所有 commit 自动跟着 rebase
- **冲突是一等公民**
  - 冲突可以被记录进 commit 里，之后再解决，不会卡住你的操作
- **Operation log**
  - 对仓库的 **每一次操作** 都被记录下来
  - `jj op log` 查看，`jj undo` 撤销，不用再害怕「搞坏了」

</v-clicks>

---

# 同一张图，两套词汇

| 概念 | git | jj |
|---|---|---|
| 当前位置 | `HEAD` | `@` |
| 命名指针 | branch（自动前进） | bookmark（手动移动） |
| 开始新工作 | `git switch -c feat main` | `jj new main` |
| 记录修改 | `git add` + `git commit` | 自动 snapshot + `jj describe` / `jj commit` |
| 修改上一个 commit | `git commit --amend` | 直接改文件（`@` 自动更新） |
| 看图 | `git log --graph` | `jj log` |
| 拉取 / 推送 | `git fetch` / `git push` | `jj git fetch` / `jj git push` |
| 撤销 | `git reflog` + `git reset` | `jj undo` |

---
layout: section
---

# Part 3
## 塑造历史：rebase 与 squash

---

# Rebase：把 commit 挪到新的 base 上

<div class="grid grid-cols-2 gap-6">
<div>

**之前**：upstream 前进了

```mermaid {scale: 1.25}
gitGraph
  commit id: "A"
  commit id: "B"
  branch feat
  commit id: "C"
  commit id: "D"
  checkout main
  commit id: "E"
  commit id: "F"
```

</div>
<div>

**之后**：C、D 被「重放」到 F 之上

```mermaid {scale: 1.25}
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "E"
  commit id: "F"
  branch feat
  commit id: "C′"
  commit id: "D′"
```

</div>
</div>

<div class="grid grid-cols-2 gap-6">

```bash
# jj（后代自动跟随）
jj git fetch
jj rebase -b feat -o main@upstream
```

```bash
# git（先 checkout 要 rebase 的 branch）
git switch feat
git fetch upstream
git rebase upstream/main
```

</div>

---

# Merge vs Rebase

<div class="grid grid-cols-2 gap-8">
<div>

### Merge

- 创建一个有 **两个 parent** 的 merge commit
- 保留 **真实** 的历史
- 不改写已有 commit，不需要 force push

</div>
<div>

### Rebase

- 把 commit 重放到新的 base 上
- 得到 **线性** 的历史，**新的 hash**
- 改写了历史 → 需要 force push

</div>
</div>

<v-click>

<br>

在 PR 中常见的做法：

- 用 **rebase** 让自己的 PR 跟上最新的 upstream
- 最终由维护者用 **merge**（或 squash / rebase）合入

</v-click>

---

# Squash / Fixup：把修改并入已有 commit

<div class="grid grid-cols-2 gap-6">
<div>

### jj

```bash
# 把 @ 的修改并入 parent
jj squash

# 并入任意一个 commit（用 change ID）
jj squash --into wvqr

# 交互式选择要并入的部分
jj squash -i
```

后代 commit 自动 rebase ✨

</div>
<div>

### git

```bash
# 记录一个「修正 <sha>」的 commit
git commit --fixup=<sha>

# 自动把 fixup 排到目标后面并合并
git rebase -i --autosquash upstream/main
```

`rebase -i` 的指令：
`pick` `reword` `edit` `squash` `fixup` `drop`

</div>
</div>

<v-click>

> 本地 squash ≠ forge 上的「Squash and merge」：后者把整个 PR 压成一个 commit

</v-click>

---

# 其他常见编辑

| 想做的事 | jj | git |
|---|---|---|
| 修改 commit message | `jj describe <rev>` | `git rebase -i` → `reword` |
| 拆分一个 commit | `jj split` | `git rebase -i` → `edit` → `git reset HEAD~` → 分次 commit |
| 编辑一个旧 commit | `jj edit <rev>` 或 `jj new <rev>` + `jj squash` | `git rebase -i` → `edit` |
| 丢弃一个 commit | `jj abandon <rev>` | `git rebase -i` → `drop` |
| 遇到冲突 | 冲突记录在 commit 里，随时解决 | rebase 中途停下：`--continue` / `--abort` |

---

# Cherry-pick：把某个 commit 复制到别处

<div class="grid grid-cols-2 gap-6">
<div>

```mermaid {scale: 1.1}
gitGraph
  commit id: "A"
  branch stable
  commit id: "S"
  checkout main
  commit id: "B"
  commit id: "fix"
  checkout stable
  cherry-pick id: "fix" tag: "fix′"
```

</div>
<div>

<v-clicks>

- 把 `fix` 的 **修改** 应用到另一个位置，生成一个 **新的** commit（新 hash）
- 原 commit 保持不变：这是 **复制**，不是移动
- 典型场景：**backport**，把 main 上的修复带到稳定分支

</v-clicks>

</div>
</div>

<div class="grid grid-cols-2 gap-6">

```bash
# jj：duplicate 到 stable 之上
jj duplicate <fix> -o stable
# bookmark 不会自动移动
jj bookmark set stable -r <新 change>
```

```bash
# git：在目标 branch 上 cherry-pick
git switch stable
git cherry-pick -x <sha>
# -x：添加 (cherry picked from commit <sha>)
```

</div>

<v-click>

<div class="text-sm opacity-80">

💡 jj 也能自动加上这个 trailer：配置 `templates.duplicate_description = 'concat(description, "\n(cherry picked from commit ", commit_id, ")\n")'`

</div>

</v-click>

---

# 为什么要折腾这些？

<v-clicks>

- **原子 commit**：每个 commit 只做一件事，并且 **每个都能构建**
- 好处：
  - review 更容易：一个 commit 讲一个故事
  - `git bisect` 能准确定位问题
  - `revert` / `cherry-pick` 粒度刚好
- 改写之后需要 **force push**

```bash
jj git push                    # 默认就带有安全检查（类似 --force-with-lease）
git push --force-with-lease    # 远端被别人更新过时会拒绝，比 --force 安全
```

- 再强调一次：**只改写你自己的 PR 分支**

</v-clicks>

---
layout: section
---

# Part 4
## Commit message 与 trailers

---

# 好的 commit message

<div class="grid grid-cols-2 gap-8">
<div>

```text
hello: 2.12.1 -> 2.12.2

Fixes a crash when the locale is unset.

Changelog: https://...
```

</div>
<div>

- **标题行**：简短（≲ 72 字符）
- 空一行
- **正文**：解释 **为什么**，而不只是做了什么
- 末尾：**trailers**

</div>
</div>

<v-click>

<br>

每个项目都有 **自己的约定**，先看文档。nixpkgs 的例子：

```text
hello: 2.12.1 -> 2.12.2
python3Packages.requests: init at 2.32.3
```

</v-click>

---

# Trailers

commit message 末尾的 `Key: value` 行，机器可读

```text {all|5|6|7|8|9}
hello: 2.12.1 -> 2.12.2

Fixes a crash when the locale is unset.

Co-authored-by: Bob <bob@example.com>
Signed-off-by: Alice <alice@example.com>
Reviewed-by: Carol <carol@example.com>
Closes: #12345
(cherry picked from commit 5b97878e...)
```

<v-clicks>

- `Co-authored-by`：GitHub 会显示多个作者
- `Signed-off-by`：DCO（Developer Certificate of Origin），Linux kernel 等项目要求
- `Reviewed-by` / `Tested-by` / `Reported-by`：kernel 风格的致谢
- `Closes` / `Fixes`：关联 issue
- `(cherry picked from commit …)`：`git cherry-pick -x` 自动添加，常见于 backport

</v-clicks>

---

# 添加 trailers

<div class="grid grid-cols-2 gap-6">
<div>

### git

```bash
git commit -s            # Signed-off-by
git commit --trailer \
  "Co-authored-by: Bob <bob@example.com>"
git cherry-pick -x <sha> # (cherry picked from ...)

# 读取 trailers
git log --format='%(trailers)'
git interpret-trailers --parse < msg.txt
```

</div>
<div>

### jj

```bash
jj describe              # 在编辑器里直接写
```

```toml
# ~/.config/jj/config.toml
# 自动为新的描述加上 Signed-off-by
[templates]
commit_trailers = '''
format_signed_off_by_trailer(self)
'''
```

</div>
</div>

---
layout: section
---

# Part 5
## 案例：给 nixpkgs 贡献

---
layout: center
---

# 开始之前

<div class="text-2xl leading-relaxed">

每个项目都有自己的规则。

👉 先读项目的 **`CONTRIBUTING.md`**

<span class="text-lg opacity-70">以及 PR 模板、Code of Conduct、维护者的文档</span>

</div>

<div class="pt-8 opacity-60">
今天关注的是 <b>流程</b> 与 <b>工具</b>，不是 nixpkgs 的具体规范
</div>

---

# 全流程

```mermaid {scale: 0.65}
graph LR
  C["fork → bookmark<br>→ commit"] -- push --> PR[PR] --> CI[CI] --> R([review])
  R -- approve --> M[merge 🎉]
  R -- "request changes" --> V["修改<br>rebase / squash"]
  V -- "force push" --> CI
  classDef g fill:#bbf7d0,stroke:#15803d,color:#000
  classDef y fill:#fde68a,stroke:#b45309,color:#000
  class M g
  class V y
```

<div class="grid grid-cols-2 gap-8 pt-6 text-sm opacity-80">
<div>

**本地**：fork & clone → bookmark / branch → commit

</div>
<div>

**GitHub**：PR → CI → review ⇄ 修改 → merge

</div>
</div>

---

# 1. 准备

```bash
# 在 GitHub 上 fork NixOS/nixpkgs，然后：
jj git clone --colocate git@github.com:<you>/nixpkgs.git
cd nixpkgs
jj git remote add upstream https://github.com/NixOS/nixpkgs.git
jj git fetch --remote upstream
```

<v-click>

```bash
# 对应的 git
git clone git@github.com:<you>/nixpkgs.git
git remote add upstream https://github.com/NixOS/nixpkgs.git
git fetch upstream
```

</v-click>

<v-click>

- `origin`：你的 fork（可以 push）
- `upstream`：官方仓库（只读，PR 的目标）
- 💡 nixpkgs 很大：可以考虑 `--filter=blob:none` 之类的部分克隆

</v-click>

---

# 2. Bookmark / branch 与 commit

例子：升级一个软件包的版本

<div class="grid grid-cols-2 gap-6">
<div>

### jj

```bash
jj new master@upstream
$EDITOR pkgs/by-name/he/hello/package.nix
jj commit -m "hello: 2.12.1 -> 2.12.2"
# 等价于：jj describe -m "..." + jj new
jj bookmark create hello-update -r @-
```

</div>
<div>

### git

```bash
git switch -c hello-update upstream/master
$EDITOR pkgs/by-name/he/hello/package.nix
git add -p
git commit -m "hello: 2.12.1 -> 2.12.2"
```

</div>
</div>

<v-click>

<br>

✅ push 之前 **在本地构建、测试**：例如 `nix-build -A hello`

</v-click>

---

# 3. Pull request

```bash
jj git push -b hello-update     # 或：jj git push -c @-（自动生成 bookmark 名）
git push -u origin hello-update # git
```

<v-clicks>

- 在 GitHub 上打开 PR：**你的 fork 的 branch** → **upstream 的 base branch**
- 认真填写 **描述 / PR 模板**：做了什么、为什么、怎么测试的
- 还没做完？开一个 **Draft PR**
- 打开 PR 之后，自动化开始工作：
  - **CI** 自动检查
  - **bot** 打 label、请求相关维护者 review

</v-clicks>

---

# 4. Review 与 comments

<div class="grid grid-cols-2 gap-8">
<div>

GitHub 上的三种 review：

- 💬 **Comment**：一般性意见
- ✅ **Approve**：同意合入
- ❌ **Request changes**：需要修改

</div>
<div>

<v-clicks>

- **Inline comment**：针对某一行代码
- **Suggestion**：直接给出修改建议，作者可一键「Commit suggestion」
- 讨论形成 **thread**，解决后 **resolve**
- 保持礼貌、就事论事
- **任何人都可以 review**，不只是维护者

</v-clicks>

</div>
</div>

---

# 5. 处理 change requests

不要堆叠「address review」commit，**修正原来的 commit**

<div class="grid grid-cols-2 gap-6">
<div>

### jj

```bash
jj new <change>      # 在要修改的 commit 上新开一个
$EDITOR ...          # 按 review 意见修改
jj squash            # 并入 <change>，后代自动 rebase
jj git fetch
jj rebase -b hello-update -o master@upstream # 需要时
jj git push -b hello-update
```

</div>
<div>

### git

```bash
$EDITOR ...
git add -p
git commit --fixup=<sha>
git fetch upstream
git rebase -i --autosquash upstream/master
git push --force-with-lease
```

</div>
</div>

<v-click>

💡 force push 后，GitHub 会显示「Compare」链接，方便 reviewer 看两次之间的差异

</v-click>

---

# 6. Merge

<v-clicks>

- 有 **commit 权限** 的人在 approve + CI 通过后合入
- GitHub 的三种合入方式：

| 方式 | 结果 |
|---|---|
| **Merge commit** | 保留 PR 中的所有 commit，加一个 merge commit |
| **Squash and merge** | 整个 PR 压成一个 commit |
| **Rebase and merge** | 把 commit 逐个重放到 base 上 |

- nixpkgs 主要使用 **merge commit**
  → 你精心整理的原子 commit 会 **原样** 进入历史
  → 这就是为什么要认真 rebase / squash

</v-clicks>

---

# 一些建议

<v-clicks>

- PR **小而专注**；每个 commit 只做一件逻辑上的事
- commit message 讲清楚 **为什么**
- 及时回应 review；耐心等待，必要时礼貌地 ping
- **去 review 别人的 PR**：最好的学习方式，也是建立信任的方式
- 友善待人：遵守 Code of Conduct

</v-clicks>

---

# 回顾 & 资源

<div class="grid grid-cols-2 gap-8">
<div>

### 回顾

1. **图**：commit 是快照，组成 DAG
2. **指针**：branch / bookmark / `HEAD` / `@`
3. **工具**：git 与 jj 操作同一张图
4. **流程**：fork → PR → review → merge
5. **文化**：读文档、原子 commit、友善

</div>
<div>

### 资源

- [Pro Git](https://git-scm.com/book)
- [Jujutsu 文档](https://jj-vcs.github.io/jj/)
- [Steve's Jujutsu Tutorial](https://steveklabnik.github.io/jujutsu-tutorial/)
- [nixpkgs CONTRIBUTING.md](https://github.com/NixOS/nixpkgs/blob/master/CONTRIBUTING.md)

</div>
</div>

---
layout: center
class: text-center
---

# 谢谢！

## Q&A
