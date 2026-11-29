---
layout: post
title: "REA 使用说明书：让编码 Agent 逆向分析任意软件（含 Windows 接入）"
subtitle: "一个 MCP 服务 + CLI，把二进制、Electron、.NET、网站交给你的 AI 助手去拆解；Java 后端也能顺手用。"
date: 2026-11-30 06:58:03 +0800
author: ""
header-img: "img/post-bg-ai-news.svg"
tags:
    - AI新资讯
    - MCP服务
news_category: mcp
---

- 来源：GitHub 近期爆火
- 仓库：https://github.com/morluto/rea
- Stars：483288
- 语言：TypeScript
- 创建时间：2026-04-14
- 最近更新：2026-11-29
- 官方简介：Reverse engineer anything with agents, from app behavior down to native binaries.

---

> REA（Reverse Engineer Anything）是一个面向编码 Agent 的逆向工程工具包：通过 MCP 或命令行，让 AI 助手在没有源码的情况下检查原生二进制、JavaScript/Electron 应用、.NET 程序集、网站等目标，并给出带证据的结论。最适合想「看懂别人怎么实现某个功能、再自己复刻」的开发者。

## 它解决什么问题

日常开发里常遇到这种场景：某个 App 的一个交互很顺手，你想知道它内部怎么做的；或者一个没有源码的桌面程序、一段打包过的前端代码，需要弄清楚它的调用链。REA 把这类「读程序本身」的工作交给你的编码 Agent：

- Agent 通过 **MCP** 调用 REA 的检查工具，追踪目标里的相关代码；
- REA 返回代码片段、引用和「尚不确定的部分」，Agent 据此解释行为、写实现、做验证；
- 同样的能力也能在**终端**里以 CLI 形式直接调用。

官方给出的典型用法是：看到一个喜欢的功能，让 Agent 用 REA 调查它，弄清原理后为自己的项目构建一个类似版本。

## 能分析什么

| 目标类型 | 说明 |
| --- | --- |
| 原生二进制 | 深度分析依赖 Hopper、Ghidra、IDA 或 Kuna 之一 |
| JavaScript / Electron 应用 | 静态分析无需原生分析引擎，可分析解包后的应用目录或 ASAR |
| .NET 程序集 | 静态检查，无需原生分析引擎 |
| 网站 | 可检查 |
| Android 应用、固件、录制的运行时与网络活动 | 官方列为覆盖范围 |

原生反编译需要按目标格式和宿主操作系统选择合适的 provider，具体支持矩阵以官方 supported-targets 文档为准。

<!-- asset:blog-2 start -->
![REA 覆盖的目标类型](/img/ai-news/morluto-rea/blog-2.png)

*图：REA 覆盖的目标类型*
<!-- asset:blog-2 end -->


## 工作原理

REA 本身不「替你逆向」，而是给 Agent 提供工具和证据链：

1. 你向 Agent 提出一个具体问题（例如「这个应用导出 CSV 时发生了什么」）；
2. Agent 通过 MCP 让 REA 检查本地目标、追踪代码；
3. REA 返回代码、引用与未知项；
4. Agent 用这些材料解释、实现并测试。

原生分析返回的是**伪代码与汇编**；JavaScript/Electron 分析返回**模块及其关系**。分析在本地进行，目标不会被上传；但 Agent 的模型提供方有自己的数据政策，这一点需要自行评估。

<!-- asset:blog-1 start -->
![REA 与 Agent 的证据链](/img/ai-news/morluto-rea/blog-1.png)

*图：REA 与 Agent 的证据链*
<!-- asset:blog-1 end -->


## 环境与前置依赖

- **Node.js 与 npm**：必需。第三方评测页面给出的版本要求是 Node 22.19 或更高（22.x 系列）、Node 24.11 或更高（24.x 系列），或 Node 26+；官方安装文档为最终依据。
- **操作系统**：macOS、Windows、Linux 均受支持。
- **原生分析引擎（可选）**：Hopper、Ghidra、IDA、Kuna。安装流程可在你批准后安装 Hopper；Ghidra、IDA、Kuna 使用你已有的安装。纯 JavaScript / .NET 静态分析不需要这些引擎。
- **Agent 客户端**：任何支持本地 MCP 服务器的 Agent。安装流程会配置官方支持的 Agent 列表，其他客户端可手动注册 MCP。

> 官方特别提示：请只从 morluto/rea 仓库、rea.tools 官网或 rea-agents npm 包获取 REA。相似仓库名或复制的说明文档不能证明下载来源是官方的。

## 安装与配置（Windows PowerShell）

### 1. 安装并注册 MCP

在**计划分析的目标项目之外**的可信目录中执行（官方明确建议不要在待分析项目目录内运行）：

```powershell
npx rea-agents setup
```

随后按提示选择你的 Agent，审阅并批准安装计划，然后**重启 Agent**。安装过程会备份已有配置，并写入 REA 的 MCP 连接与调查技能说明。

### 2. 安装全局 CLI（可选，便于日常在终端直接调用）

```powershell
npm install --global rea-agents
rea --help
```

### 3. 更新

全局安装（npm 或 Bun）用：

```powershell
rea update
```

通过 `npx` 使用的，重新执行 `npx rea-agents@latest setup`，审阅变更后重启 Agent。

### 4. 与 Trae Work / Java 项目的集成现状

- **Trae Work**：官方未提供与 Trae Work 的专门集成方式。可行路径是把它当作**本地 MCP 服务器**接入：若 Trae Work 支持本地 MCP 客户端配置，可按官方「手动 MCP 注册」文档填写；官方安装流程内置的受支持 Agent 列表不包含 Trae Work。
- **Java / Spring**：官方未提供 Java SDK 或 Spring 集成方式。REA 是 TypeScript 实现的 MCP 服务与 CLI，不产出 Java 依赖；在 Java 项目里使用时，它是你**开发过程中的调查工具**，而不是运行期依赖。

> 换句话说：REA 帮你在写 Spring 代码之前搞清楚「别人是怎么实现的」，但它本身不进入你的 Maven/Gradle 依赖树。

## 快速上手

### 方式一：让 Agent 通过 MCP 调查

重启 Agent 后，直接提出一个**聚焦单一行为**的问题，例如官方示例：

```text
Understand how search works in the Notes app, show me the evidence, and build a similar feature for my project.
```

把 Notes 换成你的目标应用和你关心的功能。第三方评测页面建议：一次只问一个动作，并要求区分静态发现与已验证的运行时行为，列出未知项。

### 方式二：终端里直接分析 JavaScript/Electron 应用

```powershell
npx -y rea-agents@latest analyze-javascript-application D:/apps/example --json
```

参数说明：路径为目标应用解包目录或 ASAR 的绝对路径（Windows 下用 `D:/apps/example` 这类写法）；`--json` 输出结构化结果，包含模块、导入关系、Electron 边界及其证据。

原生二进制分析需先配置 provider，命令与快照、导入导出、退出状态等细节见官方 CLI 与 Evidence 文档。

## 如何确认安装成功

1. `rea --help` 能正常输出帮助信息（全局安装场景）；
2. 重启 Agent 后，在会话中能看到 REA 提供的工具；
3. 用一个具体问题触发一次调查，检查返回结果是否包含代码、引用与未知项；
4. 官方提供「按任务检查就绪状态」的诊断流程，可单独诊断某个 Agent 或某个分析引擎。

> 若遇到问题，官方建议先更新：全局安装用 `rea update`，`npx` 方式重新执行 setup 并重启 Agent，再复现同一任务；仍失败则提交 issue，附上 REA 版本、目标类型、复现步骤与错误输出。

## 局限与风险

| 维度 | 情况 |
| --- | --- |
| 许可证 | MIT |
| 成熟度 | 项目创建于 2026-04-14，最近更新 2026-11-29，迭代活跃；原生深度分析强依赖第三方引擎 |
| 能力边界 | 原生分析返回伪代码与汇编，不是可直接编译的源码；结论附带证据与局限说明，仍需人工判断 |
| 安全与隐私 | 分析在本地进行，目标不上传；但工具结果会交给 Agent，模型提供方的数据政策独立于 REA |
| 来源风险 | 官方强调只从指定渠道获取，警惕同名仓库与复制的说明文档 |
| 平台细节 | macOS 上 Hopper 首次运行可能弹出 demo/授权对话框，需在同一用户会话内完成，否则无人值守任务会受阻 |

## 社区评价（来自 Hacker News 讨论）

该帖获得 101 points、39 条评论。高赞评论对命名提出质疑，认为「Reverse Engineer Anything」这个说法过于夸张，并向任何人发起挑战：用这个框架去逆向 iPhone 与 Siri、Shortcuts 或 App Intents 通信的内部 API。后续回复认为这类工作难在专注与专业能力，并讨论苹果在 AI 上的策略。整体看，社区对「一个工具包能否覆盖任意目标」持保留态度，试用时建议以具体、可验证的小目标切入。

## 官方文档索引

- 安装与配置：Agent 注册、provider 配置、更新与卸载
- 就绪与排障：诊断单个 Agent 或分析引擎
- CLI 与 Evidence：命令、provider 选择、快照、导入导出、退出状态
- MCP 契约与 Agent 提示词：工具结果、会话与引导

```text
背景：我在 Windows 上用 Trae Work 开发 Java/Spring 后端，想试用 REA（morluto/rea）这个逆向工程 MCP 工具，用来调查某个 Electron 桌面应用「导出 CSV」这一功能是怎么实现的，并据此在自己的 Spring 项目里做一个类似功能。

目标：完成 REA 的安装、接入与一次最小调查，产出可复用的实现思路。

具体要求：
1. 指导我在目标项目之外的可信目录中执行 npx rea-agents setup，说明如何审阅安装计划、如何重启 Agent，以及如何确认 REA 的工具已出现在会话中。
2. 说明 Trae Work 若支持本地 MCP 客户端配置，应如何按官方手动 MCP 注册文档接入；若官方未提供与 Trae Work 的集成方式，请直接告诉我，不要编造配置路径或命令。
3. 给出在 PowerShell 中安装全局 CLI 并验证的命令，以及用 analyze-javascript-application 分析本地 Electron 应用目录或 ASAR 的完整命令（含 --json 参数）。
4. 帮我设计一次聚焦单一行为的调查提问：要求 Agent 引用入口点、IPC 通道与写文件代码，区分静态发现与已验证的运行时行为，并列出未知项和下一步验证建议。
5. 基于调查结论，给出在 Spring 项目中实现类似导出功能的思路草稿（仅作为设计参考，不引入任何 REA 的 Java 依赖，因为官方未提供 Java SDK 或 Spring 集成方式）。
6. 全程不要编造版本号、命令或路径；遇到官方未公开说明的地方，明确标注「官方未公开说明」。
```

---

> 本文由 AI 综合官方仓库、项目官网与第三方公开资料撰写，已要求其仅依据公开资料成文；关键命令请以官方文档为准。
