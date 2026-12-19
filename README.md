# Design Intelligence

一个独立、跨项目复用的 UI/UX Agent Skill：将设计原则转化为可执行的设计判断、优化流程和验证方法。

不依赖 LLM Wiki、特定框架或外部账号。尊重各项目的产品定位和设计语言，而不是套用统一视觉模板。

## 能做什么

- 审查界面：指出问题、证据、用户影响、改进方案与验证方式。
- 优化现有 UI/UX：在授权范围内修改，并尽可能用真实界面验证。
- 设计新页面与交互流程：从用户任务、内容、状态和约束出发。
- 建立项目设计规范：复用现有设计语言，明确组件、变量和状态。
- 打磨细节：改善视觉层级、信息密度、反馈、可访问性与一致性。

## 安装

将此仓库完整克隆到 Agent 的 Skill 目录下，保留目录名称 `design-intelligence` 和文件相对路径。

例如，在使用 `.agents/skills/` 的项目根目录：

```bash
mkdir -p .agents/skills
git clone https://github.com/missikuo/design-intelligence.git .agents/skills/design-intelligence
```

全局安装位置及显式调用语法请以所用 Agent 的文档为准。支持读取 Markdown Skill 的其他工具也可以直接读取 `SKILL.md`。

## 使用示例

```text
使用 design-intelligence 优化当前项目的 UI/UX。
先理解用户任务和现有设计风格，定位最重要的问题，
完成授权修改后，报告实际验证证据与未验证项。
```

```text
使用 design-intelligence 审查这个页面，不修改代码。
按优先级给出具体问题、观察证据、用户影响、改法和验证方式。
```

## 目录

- [SKILL.md](SKILL.md)：核心执行流程与资料路由。
- [references/principles-index.md](references/principles-index.md)：52 条设计原则的索引及来源。
- [references/](references/)：四组原则操作卡、质量检查及来源说明。
- [references/vercel-web-interface-guidelines.md](references/vercel-web-interface-guidelines.md)：Vercel Web Interface Guidelines 代码审查清单快照（MIT）。
- [assets/](assets/)：设计简报、设计规范和审查模板，以及图标。
- [agents/openai.yaml](agents/openai.yaml)：Agent 界面元数据。

## 原则与来源

设计原则是具有适用条件的启发式知识，而非强制布局规则。根据问题选择最相关的资料，不需要每次读取全部 52 条原则。无法运行或观察真实界面时，必须明确验证边界，不以虚构截图、性能数字或任意美感评分代替证据。

参考小红书产品设计中心（RPDC）的 [52 Design Principles](https://rpdc.xiaohongshu.com/52-design-principles)。本仓库收录面向 Agent 的应用性改编，而非原文全文转载。另外收录 Vercel Labs（MIT License）的 [Web Interface Guidelines](https://vercel.com/design/guidelines) 快照（见 [references/vercel-web-interface-guidelines.md](references/vercel-web-interface-guidelines.md)），用于 Web 前端代码审查；配套 Skill 见 [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines)。具体来源和边界见 [references/sources.md](references/sources.md)。
