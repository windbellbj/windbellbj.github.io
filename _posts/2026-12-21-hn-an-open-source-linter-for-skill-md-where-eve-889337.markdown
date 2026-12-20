---
layout: post
title: "Skill Validator：给 SKILL.md 做带官方依据的 Lint"
subtitle: "61 条规则逐条引用规范与厂商文档，一条命令检查 Claude Code、Codex、Cursor 的 Agent Skill 文件夹。"
date: 2026-12-21 04:24:18 +0800
author: ""
header-img: "img/post-bg-ai-news.svg"
tags:
    - AI新资讯
    - AI技能
news_category: skill
---

- 来源：Hacker News Show HN
- 项目链接：https://github.com/skillland-io/skill-validator
- HN 讨论：https://news.ycombinator.com/item?id=50889337（34 points）

---

> 一个 MIT 许可的 SKILL.md 检查器：每条规则都逐字引用它依据的官方文档，适合在 Claude Code、Codex、Cursor 等工具里写 Agent Skill 的开发者。

## 它是什么

**Skill Validator**（`@skillland/validator`）是一个命令行 linter，用来检查 Agent Skill 文件夹里的 `SKILL.md`。作者在自帖里说得很直接：Agent Skill 的格式很松，**没有任何东西在检查它们**。

它覆盖 Claude Code、Codex、Grok Build（原 Cursor）以及任何遵循 Agent Skills 规范的工具，共 **61 条规则**。和一般 linter 不同的是：**每条规则都逐字引用它依赖的那句官方指导**——包括 Agent Skills 规范、Anthropic 与 Claude Code 文档（含 Anthropic 的企业级 skill 审查指南）、OpenAI 与 Grok Build 文档、Anthropic 和 OpenAI 随 skill 创建工具附带的校验脚本、NVIDIA 的 skill 文档与 SkillEvaluator 参考，以及 OWASP Agentic Skills Top 10。

当规则需要一个文档里没写死的数字（比如长度阈值）时，规则会明确标注这是作者自己的判断（原文称 "ourCall"）。

## 为什么值得试

作者拿它跑了 **4000+ 个热门 skill**，结果很能说明问题：

- **1000+ 个 skill 从没说明「什么时候该用它」**
- **100+ 个 skill 把下载内容直接管道进 shell**

这两类问题恰好是 Agent Skill 最容易踩的坑：前者让模型不知道该不该调用，后者是实打实的安全隐患。

对 Java 后端程序员来说，这件事的价值在于：**如果你在 Trae Work 里维护自己的 Skill 包（比如把团队的 Spring 规范、代码审查清单、接口约定写成 SKILL.md），这个工具能在你提交前把格式、触发条件、安全写法这些问题挑出来**，而不是等模型调用失败才发现。

需要说明的是：它检查的是 **Skill 文件本身的质量**，不参与 Java 代码生成、编译或调试，和 AI 辅助软件开发是间接相关——属于「给 AI 助手写说明书」这一环的工具。如果你目前不写 Skill，可以跳过。

<!-- asset:blog-1 start -->
![4000+ 热门 skill 的检查结果](/img/ai-news/hn-an-open-source-linter-for-skill-md-where-eve-889337/blog-1.png)

*图：4000+ 热门 skill 的检查结果*
<!-- asset:blog-1 end -->


## 怎么开始试用

**1. 检查单个 skill 文件夹**

`npx -p @skillland/validator skillland check ./my-skill`

路径可以是 skill 文件夹、单个 `SKILL.md` 文件，也可以是装着多个 skill 的目录。文件夹会被整体读取，所以涉及附带文件的规则（断链、嵌套引用、脚本）也会跑。主文件名写成 `skill.md` 或 `Skill.md` 会被判为 `skill-file-name` 不通过；同一次运行里检查的 skill 会按名字比对，重名会触发 `duplicate-name`。

**2. 一次检查本机已安装的全部 skill**

`npx -p @skillland/validator skillland check --installed`

它会读取 `~/.claude/skills`、`~/.agents/skills`、`~/.codex/skills`、`~/.cursor/skills`、`~/.grok/skills`，以及从当前目录向上到仓库根目录的同名文件夹。符号链接的 skill 文件夹会被跟随且只检查一次；插件自带的 skill 会被跳过，因为 Claude Code 以插件名运行它们。

**3. 常用选项**

| 选项 | 作用 |
| --- | --- |
| `--installed` | 检查所有已安装 skill，而不是指定路径 |
| `--format <f>` | `text`（默认）、`json`，或 `github`：在 PR 的对应行打注释并生成 job summary |
| `--json` | 等同于 `--format json` |
| `--min-score <n>` | 分数低于 n 也判失败 |
| `--min-area-grade <g>` | 某个维度低于 g 也判失败，可重复，如 `B` 或 `security=A` |

退出码：`0` 全部通过；`1` 有 skill 报错或未达到 `--min-score` / `--min-area-grade`；`2` 用法错误。

**4. 浏览器里看**

官网 skillland.io 可以在浏览器里检查 skill、逐条查看规则及其出处，并浏览带评分的公开 skill；每条规则在 `skillland.io/validate/rules` 有独立页面。

<!-- asset:code-1 start -->
```powershell
npx -p @skillland/validator skillland check ./my-skill
npx -p @skillland/validator skillland check --installed
```
<!-- asset:code-1 end -->


<!-- asset:blog-2 start -->
![四种上手方式](/img/ai-news/hn-an-open-source-linter-for-skill-md-where-eve-889337/blog-2.png)

*图：四种上手方式*
<!-- asset:blog-2 end -->


## 社区怎么评价

HN 讨论帖 34 points，但评论区非常冷清，只有几条简短发言，**没有实质性的技术批评或反对意见**：

- 一位评论者说「我承认我有偏见，但觉得这是个很酷的想法」，作者回了一句感谢。
- 另一位分享了自己的工作方式：**先写 skill 文件，再拿它当文档的基础**。
- 还有人提到一个相邻的想法：之前尝试过给 agent 推荐「被批准的工具和流程」。

作者在自帖末尾主动征集反馈：「哪些规则看起来不对？」——但截至讨论时，**暂无公开资料显示有人给出具体规则层面的反驳**。

## 已知信息边界

- 仓库为 MIT 许可，69 stars、5 forks，31 次提交；官网与规则页地址见上文。
- 61 条规则的完整清单、各维度评分算法细节，**官方未公开说明**于本次资料中，需到官网规则页查看。
- 是否支持 Windows 原生环境、Node 版本要求，**暂无公开资料**，建议先在 Trae Work 的终端里跑一次 `--installed` 验证。

```text
背景：我在 Windows 上用 Trae Work 做 Java/Spring 后端开发，正在维护自己的 Agent Skill 包（SKILL.md），想引入 skillland-io/skill-validator 做质量检查。
目标：评估并落地这个 linter 到我的日常流程。
要求：
1. 先确认本机 Node 环境可用，运行 npx -p @skillland/validator skillland check --installed，把输出结果和退出码告诉我。
2. 针对我现有的 skill 文件夹，逐条解释报错规则的含义，并指出哪些规则引用了官方文档、哪些是作者自定义判断。
3. 给出一个最小可用的 SKILL.md 模板，满足「说明何时使用」和「不把下载内容管道进 shell」这两类检查。
4. 建议如何把 skillland check 接入我的提交前检查或 CI（含 --format github 的用法），并说明 Windows 下的注意事项。
5. 如果发现该工具在 Windows 上不可用或规则不合理，直接说明并给出替代方案。
```

---

> 本文由 AI 综合Show HN 原帖与社区讨论撰写，已要求其仅依据公开资料成文；关键命令请以官方文档为准。
