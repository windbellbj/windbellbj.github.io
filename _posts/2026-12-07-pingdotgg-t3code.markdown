---
layout: post
title: "T3 Code 使用说明：把 Claude Code、Codex 装进一个控制台"
subtitle: "一个跑在本机的编码 Agent 控制中枢，桌面、网页、手机共享同一批线程，还能一键提交 PR"
date: 2026-12-07 07:03:08 +0800
author: ""
header-img: "img/post-bg-ai-news.svg"
tags:
    - AI新资讯
    - Agent Harness
news_category: harness
---

- 来源：GitHub 近期爆火
- 仓库：https://github.com/pingdotgg/t3code
- Stars：91118
- 语言：TypeScript
- 创建时间：2026-02-08
- 最近更新：2026-12-06
- 官方简介：The best way to control Claude Code, Codex and more from any computer or phone

---

# T3 Code 使用说明

> T3 Code 是一个开源的编码 Agent 控制中枢（control plane）：它在你自己的机器上运行 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx 以及任意 ACP Agent，并用桌面端、网页端和手机端统一驱动它们。最适合已经在用多个编码 Agent、又想在多台机器和手机上随时接管任务的人。

## 它到底解决什么问题

传统做法里，每个编码 Agent 各占一个终端，会话散落在不同窗口，换台机器就得重新接上。T3 Code 的思路是：**Agent 仍然跑在你本机，T3 Code 只做统一界面和调度**。

- **不转售 Token**：它驱动的是你已经登录的 Agent，订阅仍归你自己。
- **多 Agent 同台**：可以在一个线程中途切换模型，也可以让 Claude 把任务交给 Codex。
- **一个服务端，多端同源**：桌面、网页、iOS、Android 看到的是同一批线程。
- **远程就绪**：Agent 可以跑在任意机器上，通过局域网、Tailscale 或 T3 Connect 连接。
- **Git 内建**：每个线程可独占一个 worktree，看完 diff 后一键提交、推送、开 PR。
- **性能被当作功能**：官方明确表示会测量性能，并把掉帧视为 bug。

## 核心概念

| 概念 | 含义 |
| --- | --- |
| 线程（thread） | 一次与某个 Agent 的对话/任务单元，可在中途切换模型 |
| 服务端（server） | 由 `t3` 命令启动，所有客户端共享同一份线程状态 |
| worktree | 每个线程可拥有独立的 git 工作树，便于隔离改动 |
| ACP Agent | 遵循 ACP 协议的 Agent，官方称任意 ACP Agent 都可接入 |
| Provider | 具体被驱动的 Agent，如 Claude Code、Codex 等 |

<!-- asset:blog-1 start -->
![T3 Code 核心概念关系](/img/ai-news/pingdotgg-t3code/blog-1.png)

*图：T3 Code 核心概念关系*
<!-- asset:blog-1 end -->


## 适用场景

- 你同时订阅了 Claude Code 和 Codex，想在同一个界面里来回切换。
- 你在 Windows 台式机上写代码，出门想用手机审批下一步操作。
- 你有多个开发机，希望统一管理各机器上的 Agent 会话。
- 你希望每个任务在独立 worktree 里跑，改动可审阅后再提交。

## 环境与前置依赖

1. **一个已安装并登录的 Agent**。官方示例：安装 Claude Code 后运行 `claude auth login`；或安装 Codex CLI 后运行 `codex login`。
2. **操作系统**：桌面端支持 macOS、Windows、Linux；命令行安装脚本同时提供 shell 与 PowerShell 版本。
3. **Node.js 环境**（仅在使用免安装方式时需要）：官方提供 `npx t3@latest` 的一次性试用路径。
4. **手机端**：从 App Store 或 Google Play 安装后，按远程访问文档连接到你自己的电脑。

> 官方未公开说明对 Node.js 版本、内存、磁盘等具体规格的最低要求，安装前建议先确认本机 Agent 能独立跑通。

## 安装与配置（Windows）

### 方式一：桌面应用（推荐给 Trae Work 用户）

1. 打开 PowerShell，执行包管理器安装：

```powershell
winget install T3Tools.T3Code
```

2. 或使用 Scoop：`scoop install extras/t3code`。
3. 也可以直接从 https://t3.codes/download 下载 Windows 安装包。

### 方式二：命令行 `t3`

1. 在 PowerShell 中执行安装脚本：

```powershell
irm https://t3.codes/install.ps1 | iex
```

2. 安装完成后运行 `t3`，它会启动服务端并打开网页应用。
3. 不想安装时，可用 `npx t3@latest` 临时试用一次。

### 配置：登录一个 Agent

T3 Code 本身不提供模型，必须先有一个已登录的 Agent。以 Claude Code 为例，先运行 `claude auth login`；以 Codex 为例，先运行 `codex login`。各 Agent 的具体步骤见官方的 Provider setup 文档。

### 与 Trae Work / Java / Spring 的关系

**官方未提供与 Trae Work / Java 的集成方式。** T3 Code 是一个独立的桌面应用与本地服务端，官方文档中没有把它作为 MCP 服务接入、放入技能目录、或以 SDK/HTTP 形式嵌入 Java/Spring 工程的说明。

对 Java 程序员的实际用法是：**把 T3 Code 当作 Trae Work 之外的并行工作台**——在 Trae Work 里继续写 Spring 代码，在 T3 Code 里开线程让 Claude Code / Codex 处理同一仓库的任务，利用 worktree 隔离改动，再回到 Trae Work 审阅合并。两者共用同一个 git 仓库即可，不需要额外配置。

## 快速上手

1. 确认本机已有一个 Agent 登录成功（例如 `claude auth login` 或 `codex login`）。
2. 启动 T3 Code：桌面端直接打开应用；命令行方式运行 `t3`。
3. 在界面中新建一个线程，选择要驱动的 Agent。
4. 让线程在独立 worktree 中工作，完成后查看 diff。
5. 使用内建 Git 操作提交、推送并创建 PR。
6. 如需手机接管，安装 iOS/Android 应用后按远程访问文档连接。

## 如何确认安装成功

- 命令行方式：运行 `t3` 后应能启动服务端并自动打开网页应用，网页中能看到线程列表。
- 桌面方式：应用能正常打开，并能识别出本机已登录的 Agent。
- 若界面里看不到任何可用 Agent，回到上一步检查 `claude auth login` / `codex login` 是否成功。

## 局限与风险

| 项目 | 说明 |
| --- | --- |
| 许可证 | 源代码为 MIT；但 MIT **仅覆盖代码**，不授予 T3 Code 名称、字标、Logo、应用图标等商标与品牌权利。二次分发必须换品牌并明确声明非官方 |
| 成熟度 | 仓库创建于 2026-02-08，最近更新 2026-12-06；第三方页面显示最近一次发布为 2026-10-02，属于快速迭代期项目 |
| 依赖前提 | 必须自备并登录至少一个 Agent，T3 Code 不提供模型与 Token |
| 隐私争议 | Hacker News 讨论中有人实测 v0.1.11 首次启动约 10 秒后，将哈希后的 OpenAI 与 Claude 账户 ID 发送到 ingest.t3.codes，且未加盐；讨论中提到官方已修复，改为使用随机安装 ID、不再读取其他应用的登录数据。另有讨论质疑其遥测描述与实际行为不一致 |
| 费用 | 官方称不转售 Token，费用取决于你已有的 Agent 订阅；官方未公开说明 T3 Code 自身是否收费 |

> 隐私相关的两种说法并列：一方实测认为存在账户 ID 上报；讨论中亦提到官方已修复为随机安装 ID。使用前建议自行评估，或在隔离环境中先做一次网络观察。

<!-- asset:blog-2 start -->
![使用前需注意的四点](/img/ai-news/pingdotgg-t3code/blog-2.png)

*图：使用前需注意的四点*
<!-- asset:blog-2 end -->


## 社区评价（来自 Hacker News 讨论）

- 有用户实测后认为「它只是在统计唯一的 LLMaaS 账户」，并质疑为何要用 OpenAI 与 Anthropic 的登录信息生成标识符。
- 讨论中提到官方已意识到该问题并修复，后续改用随机安装 ID。
- 官网展示的用户评价包括："It is the most sane version of an agent orchestrator that I've used"、"I think I've finally found the one AI harness to steal me away from the terminal"、"...it's great especially if you have many subs and many machines to manage."。

## 一句话结论

如果你已经在用 Claude Code / Codex，并且经常在多台机器或手机上切换，T3 Code 值得装一次试试；如果你期待它直接嵌进 Trae Work 或 Spring 工程，目前官方没有这条路径。

```text
背景：我是一名 Java/Spring 后端程序员，日常在 Windows 上用 Trae Work 开发，已在本机登录 Claude Code 与 Codex CLI。现在想试用 T3 Code 作为并行的编码 Agent 控制台。

目标：在不影响 Trae Work 现有工作流的前提下，把 T3 Code 跑起来，并用它处理一个 Spring 项目里的真实任务。

具体要求：
1. 先确认 claude auth login 与 codex login 均已成功，再执行 winget install T3Tools.T3Code 安装桌面端（或 irm https://t3.codes/install.ps1 | iex 安装 t3 命令行）。
2. 启动 T3 Code，新建一个线程，指向我本地的 Spring Boot 仓库，让 Agent 在独立 worktree 中完成一个小需求（例如新增一个 REST 接口并补测试）。
3. 完成后展示 diff，说明哪些改动可以合并、哪些需要我回到 Trae Work 手工调整。
4. 明确告知 T3 Code 与 Trae Work 之间没有官方集成方式，两者只通过同一个 git 仓库协作，不要编造 MCP 或 SDK 配置。
5. 如果涉及遥测或账户标识上报，先说明风险，再询问我是否继续。
```

---

> 本文由 AI 综合官方仓库、项目官网与第三方公开资料撰写，已要求其仅依据公开资料成文；关键命令请以官方文档为准。
