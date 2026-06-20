# learn-almost-everything

一个**跨工具的 AI Agent Skill**，帮助你在使用 AI 的过程中**系统性地学懂任何东西**——一个新概念、一个开源项目、一个或多个代码仓库、一份文档库，乃至 AI 本身还不了解、需要现搜的主题。

它**不是**那种"生成一篇教程就完事"的浅层助手。它的核心是一个会自己转起来的**良性循环**：

> **输入（克制） → 输出 → 反馈 → 沉淀**

以"输出倒逼输入"为主轴：AI 通过**让你产出**来驱动学习，再给出带证据的反馈——而不是单向灌输。融合了苏格拉底提问、费曼学习法、以及 MIT/NotebookLM 那套"先抓骨架、问对问题"的方法论。

## 它解决什么

- **生成派**（只给教程）的问题：生成 ≠ 学会，你拿到一堵内容墙、大概率不会真读。
- **对话派**（纯问答）的问题：聊完就散、没有沉淀、撑不起长周期学习。
- 本 skill 取中间的**循环**，并把学习产物沉淀成一份可回看、可跨会话续上的笔记。

## 核心特性

- **因材施教**：用"锚点探测"推断真实水平（不靠自评，规避达克效应），新手多搭桥、有底子直接逼输出。
- **接地引用回溯**：学代码/文档时先自主探索，反馈指回真实的文件/符号；**没读过的不引用、绝不编**。
- **两类场景统一**：现有材料（接地型）与需现搜（开放型）共用"先建可信料库，再跑循环"，开放型守"绝不编"红线 + 认知诚实标注。
- **持久学习产物** `.learn/<topic>.md`：三合一——可回看的结构化大纲/教程 + 跨会话记忆 + 复习题库（SRS-lite）。
- **毕业总结**：学完产出大纲 + Mermaid 脑图的精炼总结，可选导出自包含 HTML 分享。
- **防 AI 偷懒**：轻量铁律（一次一问、卡 2 轮才给答案、给完转回小输出），并配"破功信号"自检表。

## 目录结构

```
learn-almost-everything/
├── SKILL.md                      # 主文：触发 / Router / 核心循环 / 铁律 / 加载索引
├── templates/
│   └── state.md                  # .learn/<topic>.md 状态文件模板
├── references/                   # 按需加载
│   ├── grounded.md               # 接地：有界探索 / 导读摘要 / 引用红线 / 多仓
│   ├── open-research.md          # 开放：建料 / 认知诚实 / 绝不编 / 降级
│   ├── novice-scaffolding.md     # 新手：范例淡出 / 极端 L0 / 生活锚点 / 动机
│   ├── assessment.md             # 考核 / SRS 复习 / 迁移题 / 毕业报告
│   └── orchestration-rules.md    # 10 条"情况→工具"编排规则 + 反馈环
└── evals.md                      # 回归测试集（forward-test 剧本，非运行时加载）
```

## 安装（跨工具）

本 skill 遵循 [Agent Skills](https://agentskills.io) 开放标准，内容零工具绑定，可用于多种 AI Agent 工具。把 skill 目录放进对应工具的 skills 目录即可（各家不同）：

| 工具 | skills 目录 |
|---|---|
| Cursor | `~/.cursor/skills/` |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| 跨 runtime 别名（Codex/Copilot/Gemini） | `~/.agents/skills/` |
| Qoder IDE / CLI | `~/.qoder/skills/`（或 `qodercli skill link <path>`） |
| QoderWork（桌面办公智能体） | `~/.qoderwork/skills/` |

> 提示：`~/.qoderwork/skills/` 与 Qoder IDE 的 `~/.qoder/skills/` 是**不同产品**的目录。
> 学**代码仓库**这类场景，建议在 Cursor / Qoder IDE / Claude Code / Codex 等编码工具里用，效果最佳。

克隆后软链到各工具（单一副本、改一处各处生效）：

```bash
git clone git@github.com:Yuri0314/learn-almost-everything.git
ln -sfn "$(pwd)/learn-almost-everything" ~/.cursor/skills/learn-almost-everything
# 其余工具目录同理
```

## 怎么用

在支持的工具里，当你表达**系统性学习意图**时它会自动激活，例如：

- "帮我系统学懂这个仓库的 auth 模块是怎么工作的"
- "带我吃透 React 的渲染原理"
- "我想入门 Rust 的所有权"

普通的随口一问（"闭包是啥？"）不会触发它——那种直接当普通问答回答即可。

## 许可

按需添加。
