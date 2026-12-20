---
layout: post
title: "DeepSeek Harness 插件集：看板、交接与 YAML 工作流"
subtitle: "给并行跑多个编码 Agent 的人：看板、会话工作区、Git 审阅、会话交接与 YAML 工作流，MIT 开源。"
date: 2026-12-21 04:24:18 +0800
author: ""
header-img: "img/post-bg-ai-news.svg"
tags:
    - AI新资讯
    - Agent Harness
news_category: harness
---

- 来源：Hacker News Show HN
- 项目链接：https://lukstei.com/dsh-plugins/
- HN 讨论：https://news.ycombinator.com/item?id=50943885（84 points）

---

# DeepSeek Harness 插件集：看板、交接与 YAML 工作流

> 一套面向 DeepSeek Harness 的插件，让多个编码 Agent 并行跑起来时，任务、会话、审阅和例行流程都有地方管。

## 它是什么

`@lukstei/dsh-plugins` 是 **DeepSeek Harness（DSH）** 的插件集合，定位是「并行运行多个编码 Agent」。项目页列出的能力包括：

- **看板（Kanban board）**：侧边栏只列出正在运行和等你处理的会话，而不是全部会话；看板用来规划任务。
- **会话工作区（Session workspace）**：单个会话以左对齐、限宽的工作区呈现，文件、审阅和相关会话堆叠在上方或旁边。
- **Git 审阅**：不离开会话就能审阅一个提交，并把行引用回传给 Agent。
- **标签页图标与通知**：从固定标签页读取 Agent 状态，Agent 停止或提问时收到提醒。
- **会话交接（Session handoff）**：用一份简报把长会话续到新会话里。
- **Sidecar 卡片**：一眼看到每个会话的目标、当前请求和问题。
- **YAML 工作流**：从 YAML 文件重跑多步骤例行流程。
- **定时脚本**：在后台轮询某些东西，不消耗 token。
- **草稿文件夹与日志器**：笔记和日志的小工具。

项目以 **MIT 许可**发布。

<!-- asset:blog-1 start -->
![插件集核心能力](/img/ai-news/hn-my-deepseek-harness-plugins-kanban-handoff-s-943885/blog-1.png)

*图：插件集核心能力*
<!-- asset:blog-1 end -->


## 为什么值得试

它解决的是「并行 Agent 一多就失控」的问题：会话列表膨胀、不知道哪个在等你、长会话上下文越滚越大、例行步骤每次都要重讲一遍。看板负责规划，侧边栏负责过滤噪音，交接负责续命，YAML 工作流负责把重复动作固化下来。

**对 Java 后端程序员的判断**：这套东西本身不绑定语言，但它是 **DeepSeek Harness 的插件**，不是 Trae Work 的插件。你在 Windows 上用 Trae Work 写 Spring 项目，**不能直接装进 Trae Work**；要试，得先跑起 DSH 这个运行壳。如果你日常只用 Trae Work，可以跳过；如果你愿意在 DSH 里并行跑几个 Agent，它的看板、交接和 YAML 工作流思路值得借鉴。

## 社区怎么评价

HN 讨论（84 points）里，评论者普遍在分享自己的同类实现，而不是在挑刺：

- 有人提到自己做了非常相似的东西（`pi-tools`），工作流用 TS 写，没有正式看板，只用文件夹和文件；还从 dirac 借鉴了基于哈希的行编辑、更稳的文件读取、跨多个 Agent Harness 的记忆搜索。
- 有人指出这类工具的共同方向，并提到自己把 Agent 工作流做进了 Logseq/Obsidian 类工具里。
- 一条被反复认同的观点：**「这是为某一个人的流程定制的」**——「对我有效」和「对你有效」之间有鸿沟，谁能填上这个鸿沟谁就赢了。
- 有人用 Forgejo 做 DSH 工作流里的看板部分，并考虑给 DSH 加一个 git 服务器。
- 有人列出自己离不开的三个自定义插件：提问/完成时的系统提示音、`cmd + -` 调字号、把输出末尾的文件变更列表折叠起来省空间。

整体氛围是「方向对、同类多、通用化仍是难题」，没有看到对功能正确性的质疑。

## 怎么开始试用

项目页提供了 **Install**、**Cheat sheet**、**FAQ** 三个入口，以及 GitHub 链接。具体安装命令、手势快捷键和常见问题，**官方未公开说明**（需到项目页与 GitHub 查看）。

大致路径：

1. 打开项目页 `https://lukstei.com/dsh-plugins/`，进入 **Install** 查看安装方式。
2. 确认你已有一个可用的 DeepSeek Harness 环境——插件是挂在 DSH 上的。
3. 装完后先试 **看板** 和 **Sidecar 卡片**，感受并行会话的管理方式。
4. 再试 **会话交接** 和 **YAML 工作流**，把重复步骤固化成文件。
5. 遇到问题看 **FAQ**，或到 GitHub 提 issue。

<!-- asset:blog-2 start -->
![试用路径](/img/ai-news/hn-my-deepseek-harness-plugins-kanban-handoff-s-943885/blog-2.png)

*图：试用路径*
<!-- asset:blog-2 end -->


## 给 Trae Work 用户的落地建议

- **直接安装**：不行，它不是 Trae Work 插件。
- **可借鉴**：看板式任务规划、会话交接简报、YAML 固化例行流程——这三件事在 Trae Work 里可以用提示词和文件手动模拟。
- **想真试**：需要单独搭 DSH 环境，属于额外成本，先评估是否值得。

```text
背景：我在 Windows 上用 Trae Work 做 Java/Spring 后端开发，看到 @lukstei/dsh-plugins（DeepSeek Harness 插件集，含看板、会话工作区、Git 审阅、会话交接、Sidecar 卡片、YAML 工作流、定时脚本，MIT 许可）。
目标：判断它是否值得我单独搭一个 DeepSeek Harness 环境来试用，并把其中可迁移的思路用到 Trae Work 工作流里。
要求：
1. 先说明 DSH 插件与 Trae Work 的兼容性边界，不要假设能直接安装。
2. 列出「看板 / 会话交接 / YAML 工作流」三项能力，各给一个在 Trae Work 里用提示词或文件手动模拟的最小方案。
3. 给出一个在 Windows 上评估是否值得搭 DSH 的检查清单（不超过 6 条）。
4. 所有不确定的信息标注「需查证」，不要编造安装命令或版本号。
```

---

> 本文由 AI 综合Show HN 原帖与社区讨论撰写，已要求其仅依据公开资料成文；关键命令请以官方文档为准。
