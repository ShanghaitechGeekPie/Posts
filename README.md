# GeekPie_ Posts

GeekPie_ 官网（[geekpie.club](https://geekpie.club)）的活动与博客内容仓库。

## 目录结构

- `blog/<YYYY-MM-DD>-<slug>/index.md`：极客日志、技术教程、竞赛捷报与活动回顾
- `event/<YYYY-MM-DD>-<slug>/index.md`：社团活动预告、比赛通知与 Seminar（同时同步到 `/calendar` 与 `/api/geekpie-events.ics`）
- 文章内嵌图片与附件放在同一目录下，正文推荐使用 `./image.webp` 相对路径引用（支持图片说明作为 `alt` 文本展示在图注中）；为兼顾高清加载速度与仓库体积，图片建议优先使用 `.webp`（摄影图高画质压缩、截图或像素图使用无损 WebP）

## Blog Frontmatter 规范

`category` 可选值：
- `tech`：**技术分享**（教程、WriteUp、工程实践、开源架构解析等）
- `news`：**荣誉报道**（竞赛获奖、黑客松、学院/学校/书院报道归档等）
- `recap`：**活动回顾**（Pi Day、Workshop、黑客松现场回顾等）
- `announcement`：**社团动态**（公告、新年献词、换届招新等）

### 学院 / 书院 / 官微推文迁移模板

将微信推文改写为站内 Markdown 归档时，可复制以下模板：

```yaml
---
title: "文章标题"
layout: blog
category: news # 可选：tech | news | recap | announcement
cover: ./cover.jpg # 可选：卡片与列表封面图（16:9 横图效果最佳）
date: 2026-04-10
author: GeekPie
summary: 一句话摘要，会显示在首页卡片、列表页与 RSS 描述中。
source: 上海科技大学信息学院公众号 # 可选：原推文来源名称，将在文章顶部展示转载/改编说明
sourceUrl: https://mp.weixin.qq.com/s/xxxx # 可选：原推文链接
draft: false # 设为 true 时不会出现在首页、RSS 与 Sitemap 中，但可在 /posts/blog 页面标记“草稿”预览
tags:
  - GeekPie
  - 竞赛
---
```

## Event Frontmatter 模板

```yaml
---
title: "活动名称"
layout: event
cover: ./poster.png # 可选：活动封面海报
date: 2026-03-09
start: 2026-03-11T11:00:00+08:00 # 建议附带 +08:00 时区，供活动日历与 .ics 订阅使用
end: 2026-03-13T15:00:00+08:00
duration: milestone # milestone | continuous
place: SIST 1B-203
link: https://example.com # 可选：报名或赛事官网链接
series: pie-talk # 可选：所属系列专栏（设为 pie-talk 时将聚合至 /pie-talk）
episode: 1 # 可选：系列期数（配合 series 使用）
slides: ./slides.md # 可选：Slidev 源码相对路径或外部 Slides URL（./slides.md 会在主站构建时自动编译为交互网页）
video: https://public.garage.services.geekpie.club/pie-talk/2026-12-01-git/recording.mp4 # 可选：全程录屏直链（Garage 对象存储 MP4 或 WebM）
captions: https://public.garage.services.geekpie.club/pie-talk/2026-12-01-git/subtitles.zh.vtt # 可选：WebVTT 字幕文件链接
summary: 活动简介
guest:
  - GitHubID/主讲人 # 会尝试加载 GitHub 头像
  - /上海科技大学信息学院/主办 # 以 / 开头则仅展示文字不加载头像
tags:
  - GeekPie
  - Workshop
draft: false
---
```
