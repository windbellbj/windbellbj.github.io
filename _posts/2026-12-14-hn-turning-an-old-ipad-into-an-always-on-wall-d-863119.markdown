---
layout: post
title: "旧 iPad 变常亮仪表盘：Glance 开源 PWA 与 Solari 原生版"
subtitle: "把 iOS 12 老 iPad 挂墙当天气、日历、照片、行情看板；与 AI 辅助开发无关，Java 程序员可跳过"
date: 2026-12-14 14:54:26 +0800
author: ""
header-img: "img/post-bg-ai-news.svg"
tags:
    - AI新资讯
    - 其他
news_category: other
---

- 来源：Hacker News Show HN
- 项目链接：https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html
- HN 讨论：https://news.ycombinator.com/item?id=50863119（112 points）

---

> **一句话定位**：把闲置的老 iPad（含卡在 iOS 12 的 iPad mini 2）变成 24 小时常亮的墙面仪表盘——开源 Web 版 **Glance** 免装 App、免越狱、免 API Key，另有开箱即用的原生 iPadOS 15+ 应用 **Solari: Always-On Display**。

## 先说结论：和你的日常开发关系不大

这是一篇**硬件再利用 + 前端兼容性**方向的个人项目，不是 AI 编程助手、Skill、MCP、Agent Harness 或 IDE 插件。作为 Java 后端、Windows 上用 Trae Work 的读者，**可以直接跳过**；唯一值得顺带看一眼的，是它「为 2013 年 A7 芯片 + 1 GB RAM + Safari 12 做极限瘦身」的工程取舍，对写前端或做低配设备适配的人有参考价值。

## 它是什么

作者 Johnny Huang 有一台 2013 年的 iPad mini 2，系统停在 iOS 12.5.7，App Store 几乎装不了现代应用，但 Retina 屏和插电续航都还好。于是他做了两套东西：

| 版本 | 形态 | 适配对象 | 关键特点 |
|---|---|---|---|
| **Glance**（开源） | PWA 网页应用 | iOS 12–14 老 iPad，也支持新 iPad / 桌面浏览器 | 免 App Store、免越狱、免 API Key、免订阅；Safari 里「添加到主屏幕」即全屏 |
| **Solari: Always-On Display**（原生） | iPadOS 15+ 原生 App | 想要零配置的用户 | 原生 Apple WeatherKit、照片、日历、世界地图、带 AI TL;DR 的新闻、iCloud 设置同步 |

使用方式很朴素：插上电源、挂到墙上或支架上、打开页面常亮。

## 为什么老 iPad 需要「另一种网页」

作者试过直接开现成仪表盘网站，在 iOS 12 上会坏，原因很具体：

- **Safari 12 的 JS 引擎**不认识大量新语法，对 `<script type="module">` 的加载方式也不友好；
- **CSS 引擎老旧**，比如 flexbox 的 `gap` 在 Safari 12 上不生效；
- **硬件吃紧**：A7 芯片 + 1 GB RAM，重框架、频繁重渲染、不停动画会让机器发热，或让 Safari 直接重载标签页。

Glance 的对策（均为原文所述）：

- 前端用轻量 **Preact**，编译成经典 **ES5** 包，约 **127 KB**（gzip），不踩 module script 的坑；
- **Safari 12 安全的 CSS**；
- 一键 **Static 模式**，让 A7 全天保持凉快；
- **离线缓存**；
- **凌晨 3:30 静默刷新**，可无人值守连跑数月。

<!-- asset:blog-1 start -->
![老设备适配的三个痛点与对策](/img/ai-news/hn-turning-an-old-ipad-into-an-always-on-wall-d-863119/blog-1.png)

*图：老设备适配的三个痛点与对策*
<!-- asset:blog-1 end -->


## 仪表盘上有什么

六张全屏幻灯片自动轮播，也可上下滑动、点右侧导轨跳转（跳转后暂停轮播一分钟）。

1. **天气与世界时钟**：大字号时钟 + 当前天气、可滚动的 24 小时预报、5 日展望、空气质量（US AQI）、UV 指数、日出日落；底部是收藏城市的实时时钟与天气，点城市卡片整屏（含天空配色）切换。背景天空随黎明/白天/日落/夜晚变色，夜间显示真实月相。天气主要来自 **Open Meteo**（个人使用免费、无需 API Key）。
2. **股票自选**：20 张卡片的清单（指数、个股、加密、黄金、原油等，符号自行配置），可点开的主图表覆盖 1D 到 ALL；可拖动查看历史价格，卡片可在 $ / % / 市值间切换，开盘时轮询加快、收盘后放慢。数据来自 **Yahoo Finance**（个人使用）。
3. **日历**：月历网格 + 当日议程并排，读取私有 `.ics` 链接（Apple iCloud、Google Calendar、Outlook 等，任何 secret `.ics` 或 `webcal://` 地址）；含美国联邦假日、中国农历（1900–2100）、进行中事件的「NOW」指示、下一趟行程的倒计时胶囊。
4. **实时世界地图与汇率**：以你家城市为中心的昼夜地图，显示到其他城市的航线弧，并由这些城市自动推导实时汇率；可开关的实时图层包括日月（点击查看日下点/月下点坐标、赤纬、日出日落、月相、月龄、潮汐类型）、极光椭圆（NOAA Kp 指数带，地磁暴时变宽变深）、ISS（实时轨道与可见范围）、地震与热带气旋（USGS 近期 M4.5+ 地震、NHC + GDACS 活跃飓风/台风，均可点开详情）。
5. **头条（RSS + 二维码）**：最多四个 RSS/Atom 源，分栏渲染；点标题弹出摘要和可手机扫描的二维码；若填入免费 **Gemini API Key**，弹窗内还能生成 2–3 句 AI TL;DR。
6. **相框**：关联一个或多个共享 Google Photos 相簿，自动按横竖构图分组展示。

<!-- asset:blog-2 start -->
![六张轮播幻灯片](/img/ai-news/hn-turning-an-old-ipad-into-an-always-on-wall-d-863119/blog-2.png)

*图：六张轮播幻灯片*
<!-- asset:blog-2 end -->


## 怎么开始试用

原文给了两条路径，都不需要写代码：

- **方案 A（最省事）**：免费托管到 **Vercel**，全程无需终端。
- **方案 B**：在 Mac、Linux 机器或树莓派上本地自托管。

之后按需填入个人日历、照片、新闻源；最后在老 iPad 的 Safari 里打开页面，点「添加到主屏幕」，挂墙常亮即可。若不想折腾 Vercel、fork 和配置文件，可直接用原生版 **Solari**（iPadOS 15+），零托管、零 API Key。

## 社区怎么评价

Hacker News 讨论帖 112 points，但给出的评论快照里**没有实质性的产品评价**：有用户分享自己用 TRMNL 电子墨水屏、reTerminal E1003 电子纸做类似看板的经验（认为 iPad 的显示精度和触控带来更多可能，电子纸则胜在续航数周）；其余大段内容围绕原生版作者的个人争议展开，属于与产品功能无关的立场讨论，其中有人提到「也看到一些 QA 方面的抱怨，但无法核实」。**关于 Glance 本身的稳定性、长期运行表现，暂无公开资料可引用。**

## 对你的价值判断

- 作为 **Java / Spring 开发者**：项目主体是 Preact 前端 + 静态托管，没有后端服务可复用，对 Trae Work 工作流没有直接增益。
- 作为 **Windows + Trae Work 用户**：方案 A 的 Vercel 托管在浏览器里完成，与 IDE 无关；若你想本地跑方案 B，也只是静态文件托管，不需要 AI 助手介入。
- 唯一可迁移的经验：**为受限运行时（老引擎、低内存）做降级与瘦身**——ES5 产物、避免 module script、避开新 CSS 特性、控制重渲染与动画。这套思路在给低配环境或老旧浏览器写前端时同样成立。

```text
背景：我在 Hacker News 上看到一个叫 Glance 的开源项目（作者 Johnny Huang），把卡在 iOS 12 的老 iPad（iPad mini 2，A7 芯片、1 GB RAM）做成 24 小时常亮的墙面仪表盘，用 Preact 编译成约 127 KB 的 ES5 包、Safari 12 安全 CSS、Static 模式、离线缓存和凌晨 3:30 静默刷新来适配老设备；另有原生 iPadOS 15+ 版本 Solari。我是 Java 后端程序员，日常在 Windows 上用 Trae Work 写 Java/Spring，这个项目本身和 AI 辅助开发无关。

目标：帮我判断这个项目对我有没有可借鉴价值，而不是让我去搭一个看板。

要求：
1. 用不超过 200 字总结 Glance 为「老浏览器 + 低内存设备」做的具体技术取舍，并指出哪些做法在 Web 前端通用、哪些只针对 Safari 12。
2. 结合我的技术栈（Java/Spring、Windows、Trae Work），列出 2–3 个我可能真实遇到的类似场景（例如内网低配终端、老旧浏览器兼容的运营页、嵌入式屏显页面），并说明可以从这个项目抄哪几条经验。
3. 明确告诉我：如果我只是想提升日常 Java 开发效率，这个项目是否值得投入时间，给出「值得/不值得」的结论和一句理由。
4. 不要编造原文没有的信息；原文未提及的（如长期运行稳定性、QA 情况）请标注「暂无公开资料」。
5. 输出用中文，结构化分点，控制在 500 字以内。
```

---

> 本文由 AI 综合Show HN 原帖与社区讨论撰写，已要求其仅依据公开资料成文；关键命令请以官方文档为准。
