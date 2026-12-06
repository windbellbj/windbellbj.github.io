---
layout: post
title: "Symphony：像管工单一样管沙箱编码 Agent"
subtitle: "写工单、按开始、走开；Agent 在 bubblewrap 沙箱里跑，回复以评论回到工单，手机也能答"
date: 2026-12-07 07:03:08 +0800
author: ""
header-img: "img/post-bg-ai-news.svg"
tags:
    - AI新资讯
    - Agent Harness
news_category: harness
---

- 来源：Hacker News Show HN
- 项目链接：https://symphony.stavros.io
- HN 讨论：https://news.ycombinator.com/item?id=50699367（44 points）

---

# Symphony：像管工单一样管沙箱编码 Agent

> 一句话定位：一个跑在本机的 Python 守护进程，把「写工单 → 沙箱里跑编码 Agent → 回来答问题」变成异步流程，适合想让多个 Agent 并行干活、只在需要时被打断的开发者。

## 它是什么

Symphony 的核心思路是**把编码 Agent 的每一轮工作当成一张工单（ticket）**：你写工单、点 Start、然后走开。Symphony 会克隆仓库，在 **bubblewrap 沙箱**里运行你已登录的编码 Agent（OpenCode、OMP、pi 或 Claude Code），并把回复作为评论发回工单。

作者在 HN 自帖里说明了动机：想让 Agent 异步工作，只在它们需要东西时才打断自己，从而同时推进多件事而不用一直盯着。名字和思路取自 OpenAI 的 Symphony 项目。

关键事实：

- **无数据库、无云服务**：一个小型 Python 守护进程，一张工单就是一个 JSON 文件，放在你指定的目录里；没有账号，也没有托管服务。
- **沙箱边界**：每轮在 bubblewrap 中运行，只能写自己的 checkout 和工具缓存；机器其余部分只读，SSH 密钥、常见云凭证目录、其他工单都不可见。
- **并行工单**：多轮可同时运行，各自克隆仓库，默认各在自己的分支上。
- **模型可选**：每个工单/每轮都有模型选择器，可随对话推进换更强或更弱的模型；给模型起短名即可。
- **问题变卡片**：Agent 的提问以带选项的卡片呈现，点选或自己写答案；你的回复会带着完整上下文恢复同一个 Agent 会话。
- **实时步骤**：一轮运行中，工单页显示 Agent 说了什么、调用了哪些工具。
- **图片进工单**：工单和回复都能附图，Agent 也能在回复里放图并内联显示。
- **Chrome 扩展**：Symphony Capture 可截取页面、区域或单个元素，写评论后带截图发成工单。
- **为手机设计**：小屏适配、可安装为应用、开启通知后工单需要你时会推送；草稿和半截回复存在服务端，可换设备续写。
- **语音模式**：把手机变成一个大按钮，按 Needs Input 顺序朗读回复（先读工单标题），再听你的回答并显示文本，点 Send 才发送；说「skip」可留到以后。语音与朗读可选，需要 API key。
- **可接现有追踪器**：不用自带 UI 也行——给 Linear issue 打标签，或在 GitHub Projects 条目上设字段并移到 In Progress，对话就发生在 issue 评论里；一个守护进程只用一个追踪器。

<!-- asset:blog-1 start -->
![Symphony 核心特性](/img/ai-news/hn-symphony-sandboxed-coding-agents-you-manage-699367/blog-1.png)

*图：Symphony 核心特性*
<!-- asset:blog-1 end -->


## 为什么值得试

它解决的是**「Agent 在终端里跑，人得守着」**这个摩擦点：把监督变成收件箱式的异步应答。对同时开多个任务、又不想一直盯屏的人，价值主要在三点：

1. **打断只在需要时发生**——问题以卡片形式出现，答完即恢复原会话上下文。
2. **并行不互相污染**——每轮独立克隆与分支，沙箱把密钥和其他工单隔开。
3. **桌面开始、手机收尾**——草稿服务端保存，推送通知 + 语音模式让离开工位也能推进。

## 社区怎么评价

HN 讨论（44 points）里反馈偏正面，主要声音：

- 有人表示自己上周在做同样的事（取名 harmony），并称赞视觉更整洁；作者回应说主要工作量在 UX，例如朗读时只读摘要、聚焦 Agent 的提问，因为在外时不想把时间花在函数名上。
- 有同事两人正在为工作做同样的东西，表示会认真研究。
- 有人问能否在工单内委派给不同模型，作者确认每个工单/每轮都有模型选择器。
- 作者邀请大家提 issue。

暂未见公开资料提到 Windows 支持情况、Java/Spring 专项适配或与 Trae Work 的集成。

## 站在 Java 后端 + Windows + Trae Work 的视角

需要如实说明：**Symphony 与 AI 辅助软件开发有关，但对「Windows 上日常用 Trae Work 写 Java/Spring」的读者，直接收益有限，可跳过或只作了解。** 原因基于公开信息：

- 安装方式为 `uvx symphony-agent`，依赖 **git、一个已登录的编码 Agent、以及 bubblewrap 沙箱**；bubblewrap 是 Linux 侧沙箱工具，官方未公开说明 Windows 上的替代方案。
- 它支持的 Agent 是 OpenCode、OMP、pi、Claude Code，**未提及 Trae Work**；也没有公开的 MCP/Skill 接入说明。
- 它是**独立守护进程 + 自带 Web UI**，不是 IDE 插件，工作流是「工单」而非在编辑器内补全或对话。

若你在 Linux/macOS 上愿意用 Claude Code 等 Agent 跑批量任务，它的「工单化 + 沙箱 + 手机应答」思路值得借鉴；在 Windows + Trae Work 场景下，暂时没有可直接落地的安装路径。

## 怎么开始试用

1. 准备环境：安装 `git`，并确保 OpenCode、OMP、pi 或 Claude Code 中至少一个**已登录**；沙箱需要 bubblewrap。
2. 运行 `uvx symphony-agent`；首次运行会打印访问地址和密码。
3. 打开页面，选项目、写工单描述（工单文本即提示词），点 Start。
4. 在工单页看实时步骤；Agent 提问时以卡片作答，回复会恢复同一会话。
5. 可选：装 Symphony Capture Chrome 扩展从网页发带截图的工单；开启通知与语音模式在手机上处理 Needs Input。
6. 可选：若已用 Linear 或 GitHub Projects，按文档配置标签/字段，让对话发生在 issue 评论里。

软件以 AGPL-3.0-only 发布，项目页与 GitHub、文档均有入口。

```text
背景：我在 Windows 上用 Trae Work 写 Java/Spring 后端，看到 Symphony（把编码 Agent 当工单、在 bubblewrap 沙箱里跑、回复以评论回到工单、支持手机应答）这个项目，想判断它是否值得引入我的日常开发。

目标：给我一份可执行的评估结论，而不是泛泛介绍。

要求：
1. 先确认 Symphony 是否支持 Windows，以及它支持的 Agent（OpenCode/OMP/pi/Claude Code）中是否有能在 Windows 上跑通的；若官方未公开说明，明确标注「官方未公开说明」，不要猜测。
2. 判断它能否与 Trae Work 协作（例如通过 MCP、Skill、CLI 或工单 API），没有公开资料就直说没有。
3. 给出一个最小验证路径：在 Windows 上（或必要时用 WSL/Linux 机器）从安装到跑通一张工单的编号步骤，标出每步的依赖与可能卡点。
4. 对比「Symphony 工单式异步」与「Trae Work 内直接对话」在 Java/Spring 多任务并行场景下的取舍，列 3 条以内。
5. 最后给结论：值得试 / 暂缓 / 跳过，并说明触发条件。
```

---

> 本文由 AI 综合Show HN 原帖与社区讨论撰写，已要求其仅依据公开资料成文；关键命令请以官方文档为准。

<!-- asset:code-1 start -->
```powershell
uvx symphony-agent
```
<!-- asset:code-1 end -->


<!-- asset:blog-2 start -->
![试用流程](/img/ai-news/hn-symphony-sandboxed-coding-agents-you-manage-699367/blog-2.png)

*图：试用流程*
<!-- asset:blog-2 end -->
