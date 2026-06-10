# Awesome Claude Skills

## 目录

- [仓库速览](#仓库速览)
- [简介](#简介)
- [Quickstart：将 Claude 连接到 500+ 应用](#quickstart将-claude-连接到-500-应用)
- [什么是 Claude Skills？](#什么是-claude-skills-)
- [Skills](#skills)
  - [Document Processing](#document-processing)
  - [Development & Code Tools](#development--code-tools)
  - [Data & Analysis](#data--analysis)
  - [Business & Marketing](#business--marketing)
  - [Communication & Writing](#communication--writing)
  - [Creative & Media](#creative--media)
  - [Productivity & Organization](#productivity--organization)
  - [Collaboration & Project Management](#collaboration--project-management)
  - [Security & Systems](#security--systems)
  - [Assistive Technology](#assistive-technology)
- [Getting Started](#getting-started)
- [Creating Skills](#creating-skills)
- [Contributing](#contributing)
- [Resources](#resources)
- [Join the Community](#join-the-community)
- [License](#license)

## 什么是 Claude Skills？

Claude Skills 是可复用的指令包，用于教 AI agent 如何处理某一类特定任务。每个 skill 是一个文件夹，其中包含一个 `SKILL.md` 文件，该文件带有 YAML frontmatter（`name`、`description`）和 Markdown 指令，并可按需附带脚本、参考资料与资源文件。Anthropic 于 2025 年 10 月推出该格式，并于 2025 年 12 月将其作为[开放标准](https://github.com/anthropics/skills)发布；目前 Claude Code、Claude.ai、Claude API、OpenAI Codex、Cursor、Gemini CLI、Antigravity 和 Windsurf 均已支持该格式。

Skills 采用渐进式加载（progressive disclosure）。在会话开始时，agent 只能看到每个 skill 的名称和描述——每个 skill 约 100 tokens。只有当 agent 判断某个 skill 与当前任务相关时，才会加载完整的 SKILL.md 正文（通常不超过 5,000 tokens）。`scripts/` 和 `references/` 中的辅助文件则按需加载。正是这种机制，让单个 agent 宿主可以承载数百个 skill 而不会让上下文窗口膨胀。

Skills 既不是 MCP servers，也不是 tools。MCP 定义的是 agent 如何连接外部系统——认证、传输层、tool 发现；tools 是 agent 调用的单个函数；而 skills 定义的是工作流——在 agent 拿到所需的连接与 tools 之后，要做什么、按什么顺序做、遵循哪些护栏。在生产环境中，这三层协同运行：MCP 负责访问，tools 负责执行，skills 负责行为。

## Skills

### Document Processing

- **[docx](https://github.com/anthropics/skills/tree/main/skills/docx)** — 创建、编辑、分析 Word 文档，支持修订追踪、批注、格式化。  _By [@anthropics](https://github.com/anthropics)_
- **[pdf](https://github.com/anthropics/skills/tree/main/skills/pdf)** — 提取 PDF 的文本、表格、元数据，支持合并与批注。  _By [@anthropics](https://github.com/anthropics)_
- **[pptx](https://github.com/anthropics/skills/tree/main/skills/pptx)** — 读取、生成、调整幻灯片、版式与模板。  _By [@anthropics](https://github.com/anthropics)_
- **[xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx)** — 电子表格处理：公式、图表、数据转换。  _By [@anthropics](https://github.com/anthropics)_
- **[Markdown to EPUB Converter](https://github.com/smerchek/claude-epub-skill)** — 将 Markdown 文档与对话摘要转换为专业的 EPUB 电子书。  _By [@smerchek](https://github.com/smerchek)_
- **[Master Claude for Legal](https://github.com/sboghossian/master-claude-for-legal)** — 法律团队技能包：NDA 分流、多方版本对比、引用核验、会议简报、每周五通讯状态汇总。包含 10 份参考文档（特权、验证、长文档、执业领域）与 3 套律所模板，基于 Anthropic 公开的《Claude for Legal Teams》研讨会数据集构建。  _By [@sboghossian](https://github.com/sboghossian)_

### Development & Code Tools

- **[artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder)** — 使用现代前端技术（React、Tailwind CSS、shadcn/ui）构建复杂、多组件的 claude.ai HTML artifacts 套件。  _By [@anthropics](https://github.com/anthropics)_
- **[aws-skills](https://github.com/zxkane/aws-skills)** — 基于 CDK 最佳实践、成本优化 MCP server 的 AWS 开发，以及无服务器/事件驱动架构模式。  _By [@zxkane](https://github.com/zxkane)_
- **[building-blog](https://github.com/BuildShipGrowRepeat/nextjs-sanity-blog-skill)** — 通过 40 题信息收集、单页方案与 20 章节规格说明，为 Next.js + Sanity 站点添加 SEO 优先、i18n 就绪的博客。包含基于 Gemini 3 Pro Image (Nano Banana Pro) 的 AI 头图生成器。  _By [@BuildShipGrowRepeat](https://github.com/BuildShipGrowRepeat)_
- **[Chrome Relay](https://chrome-relay.kushalsm.com/)** — 通过本地 CLI 桥接驱动用户已打开的 Chrome 会话（Cookie、SSO、扩展、本地 localhost）。作为 Playwright 浏览器自动化的真机 Chrome 对应方案；通过 `npx skills add chrome-relay` + [Chrome Web Store 扩展](https://chromewebstore.google.com/detail/chrome-relay/cpdiapbifblhlcpnmlmfpgfjlacebokb) 安装。无需远程中继、Playwright fixture 或 MCP server。
- **[Claude Code Terminal Title](https://github.com/bluzername/claude-code-terminal-title)** — 为每个 Claude Code 终端窗口动态设置描述当前工作的标题，避免迷失每个窗口在做什么。  _By [@bluzername](https://github.com/bluzername)_
- **[D3.js Visualization](https://github.com/chrisvoncsefalvay/claude-d3js-skill)** — 教 Claude 制作 D3 图表和交互式数据可视化。  _By [@chrisvoncsefalvay](https://github.com/chrisvoncsefalvay)_
- **[FFUF Web Fuzzing](https://github.com/jthack/ffuf_claude_skill)** — 集成 ffuf Web 模糊测试工具，使 Claude 可执行模糊测试任务并分析漏洞结果。  _By [@jthack](https://github.com/jthack)_
- **[finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch)** — 通过呈现清晰选项并处理选定工作流，指导完成开发工作。  _By [@obra](https://github.com/obra)_
- **[Full-Page Screenshot](https://github.com/LewisLiu007/full-page-screenshot)** — 通过 Chrome DevTools Protocol 零依赖截取网页整页截图。  _By [@LewisLiu007](https://github.com/LewisLiu007)_
- **[great_cto](https://github.com/avelikiy/great_cto)** — Claude Code 插件：7 个专项子智能体（tech-lead、senior-dev、qa-engineer、security-officer、devops、l3-support、project-auditor）编排完整 SDLC 流水线——架构、TDD、12 角度代码审查、QA、安全审计、部署。自动识别 11 种项目原型，支持 13 种合规框架（GDPR/PCI-DSS/HIPAA/SOC2/ISO 27001），具备从每次事件中学习的自改进知识层。  _By [@avelikiy](https://github.com/avelikiy)_
- **[iOS Simulator](https://github.com/conorluddy/ios-simulator-skill)** — 使 Claude 可与 iOS 模拟器交互，用于 iOS 应用的测试与调试。  _By [@conorluddy](https://github.com/conorluddy)_
- **[jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules)** — 将编码任务委派给 Google Jules AI 智能体，在 GitHub 仓库上异步修复 bug、编写文档、测试与功能实现。  _By [@sanjay3290](https://github.com/sanjay3290)_
- **[lean-ctx](https://github.com/yvgude/lean-ctx)** — 面向 AI 编码智能体的 MCP server 与上下文运行时：会话缓存、AST 感知压缩、90+ shell 模式以减少 token 用量。支持 Claude Code、Cursor、Copilot 等集成。通过 `lean-ctx init --agent claude-code` 安装 Claude Code 技能；文档见 [leanctx.com](https://leanctx.com)。  _By [@yvgude](https://github.com/yvgude)_
- **[move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill)** — 基于官方 Move Book 代码质量检查清单，对 Move 语言包进行 Move 2024 版合规性与最佳实践分析。
- **[OpenWeb](https://github.com/openweb-org/openweb)** — 智能体原生的任意网站访问方式。调用网站所用的同一 API（JSON 入/JSON 出），认证（Cookie、JWT、CSRF、签名）按请求自动解析。内置 90+ 站点。  _By [@openweb-org](https://github.com/openweb-org)_
- **[overkill](https://github.com/santiago-vargas-de-kruijf/claude-overkill)** — 针对当前讨论方案浮现高级、最大化的替代选项——高级数据结构、分布式系统算法、小众框架、设计模式与前沿工具——每项按校准的复杂度量表排名，附学习链接与适用场景。  _By [@santiago-vargas-de-kruijf](https://github.com/santiago-vargas-de-kruijf)_
- **[Playwright Browser Automation](https://github.com/lackeyjb/playwright-skill)** — 模型调用的 Playwright 自动化，用于测试与验证 Web 应用。  _By [@lackeyjb](https://github.com/lackeyjb)_
- **[prompt-engineering](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/customaize-agent/skills/prompt-engineering)** — 教授知名提示工程技术与模式，包括 Anthropic 最佳实践与智能体说服原则。  _By [@NeoLabHQ](https://github.com/NeoLabHQ)_
- **[pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill)** — 使用 PICT（Pairwise Independent Combinatorial Testing，成对独立组合测试）为需求或代码设计全面的测试用例，生成成对覆盖的优化测试套件。  _By [@omkamal](https://github.com/omkamal)_
- **[reddit-fetch](https://github.com/ykdojo/claude-code-tips/tree/main/skills/reddit-fetch)** — 当 WebFetch 被屏蔽或返回 403 错误时，通过 Gemini CLI 抓取 Reddit 内容。  _By [@ykdojo](https://github.com/ykdojo)_
- **[Septim Agents Pack](https://septimlabs.com/tools/agents?utm_source=awesome-claude-skills&utm_medium=awesome-list&utm_campaign=oss-backlink)** — 10 个具名 Claude Code 子智能体（Atlas、Luca、Canon、Ember、Tally、Nova、Ward、Mira、Juno、Pip），覆盖规划、架构、品牌、营销、财务、设计、法律、客户、研究与协调。放入 `.claude/agents/` 即可使用。  _By [@septimlabs-code](https://github.com/septimlabs-code)_
- **[Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers)** — 自动将任何文档站点在数分钟内转换为 Claude AI 技能。  _By [@yusufkaraaslan](https://github.com/yusufkaraaslan)_
- **[software-architecture](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/ddd/skills/software-architecture)** — 实现设计模式，包括 Clean Architecture、SOLID 原则与全面的软件设计最佳实践。  _By [@NeoLabHQ](https://github.com/NeoLabHQ)_
- **[subagent-driven-development](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/sadd/skills/subagent-driven-development)** — 为独立任务派生子智能体，并在迭代之间设置代码审查检查点，实现快速、可控的开发。  _By [@NeoLabHQ](https://github.com/NeoLabHQ)_
- **[test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development)** — 在编写实现代码之前，实现任何功能或 bug 修复时使用。  _By [@obra](https://github.com/obra)_
- **[using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/)** — 通过智能目录选择与安全验证创建隔离的 git worktrees。  _By [@obra](https://github.com/obra)_

### Data & Analysis

- **[CSV Data Summarizer](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill)** — 自动分析 CSV 文件并生成全面洞察与可视化，无需用户提示。  _By [@coffeefuelbump](https://github.com/coffeefuelbump)_
- **[deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research)** — 使用 Gemini Deep Research 智能体执行自主多步研究，覆盖市场分析、竞争格局与文献综述。  _By [@sanjay3290](https://github.com/sanjay3290)_
- **[postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres)** — 对 PostgreSQL 数据库执行安全的只读 SQL 查询，支持多连接与纵深防御安全策略。  _By [@sanjay3290](https://github.com/sanjay3290)_
- **[recursive-research](https://github.com/Anjos2/recursive-research)** — 跨领域（科学、技术、商业、艺术、人文）博士级递归研究，具备来源分级、WDM + Munger 反演用于自主决策，以及磁盘检查点机制以应对上下文压缩。  _By [@Anjos2](https://github.com/Anjos2)_
- **[root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing)** — 当错误深埋于执行过程中，需回溯以找到原始触发点时使用。  _By [@obra](https://github.com/obra)_

### Business & Marketing

- **[Brand Build Skills](https://github.com/rampstackco/claude-skills)** — 59 个技能库，覆盖网站完整生命周期：品牌、设计、内容、SEO、开发、运营、增长与研究。与技术栈无关，内置基于 Ahrefs MCP 的 SEO 审计套件。包含一个用于编写自定义技能的元技能。  _By [@rampstackco](https://github.com/rampstackco)_

### Communication & Writing

- **[article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor)** — 从网页中提取完整文章正文与元数据。
- **[brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming)** — 通过结构化提问与方案探索，将粗略想法转化为完整的设计方案。
- **[family-history-research](https://github.com/emaynard/claude-family-history-research-skill)** — 为家族史与族谱研究项目提供规划协助。
- **[NotebookLM Integration](https://github.com/PleasePrompto/notebooklm-skill)** — 让 Claude Code 直接与 NotebookLM 对话，基于已上传文档给出有据可查的答案。  _By [@PleasePrompto](https://github.com/PleasePrompto)_

### Creative & Media

- **[anydesign](https://github.com/uxKero/anydesign)** — 分析任意图片、URL 或 Figma 文件，生成结构化的 `design.md`，包含完整设计系统、组件清单与重建说明——可移植到 v0、Lovable、Cursor 或任何 AI 构建器。  _By [@uxKero](https://github.com/uxKero)_
- **[imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen)** — 通过 Google Gemini 图像生成 API 生成图像，用于 UI mockup、图标、插画与视觉资产。  _By [@sanjay3290](https://github.com/sanjay3290)_
- **[youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript)** — 抓取 YouTube 视频字幕并生成摘要。
- **[swiftui-design-skill](https://github.com/wholiver/swiftui-design-skill)** — SwiftUI 前端设计技能——反 AI Slop 六条铁律、设计方向顾问、品牌资产协议、五维评审。支持 Claude Code / Cursor / Codex / OpenCode 等全部 AI agent 平台。  _By [@wholiver](https://github.com/wholiver)_
- **[Pixelbin-Media-Generation](https://github.com/anandpareek-hub/pixelbin-claude-skill)** — 通过 85+ API 组合生成与编辑图片及视频，并构建美观的网页页面。

### Productivity & Organization

- **[kaizen](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/kaizen/skills/kaizen)** — 应用持续改进方法论,融合多种分析方法,源自日本 Kaizen 哲学与精益方法学。
- **[n8n-skills](https://github.com/haunchen/n8n-skills)** — 让 AI 助手直接理解与操作 n8n 工作流。
- **[solo-skills](https://github.com/rockscy/solo-skills)** — 7 个面向独立创业者与独立开发者的双语(英文+中文)技能:发布推文、客户邮件、决策框架、复盘总结;每个技能都包含显式的"何时不要使用"说明。
- **[ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next)** — 借助反馈循环,帮助你迭代决定"下一步该建什么/学什么"。
- **[tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry)** — 将相关文档互联并汇总为知识网络。

### Collaboration & Project Management

- **[git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing)** — 自动化 git 操作与仓库交互。
- **[google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills)** — Google Workspace 集成套件:Gmail、日历、Chat、文档、表格、幻灯片、云端硬盘,支持跨平台 OAuth。  _By [@sanjay3290](https://github.com/sanjay3290)_
- **[mercury-mcp](https://www.teamoffsite.ai/proton/docs/skill)** — Mercury (Proton) MCP 工具速查表:在协调的 agent 团队中给队友发消息、管理会话、创建任务、调度自动化。  _By [Mercury](https://mercury.build)_
- **[outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline)** — 在 Outline wiki 实例(云端或自托管)中搜索、读取、创建与管理文档。  _By [@sanjay3290](https://github.com/sanjay3290)_
- **[review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing)** — 评估代码实施计划并与需求规格对齐。
- **[test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing)** — 检测失败测试,并提出补丁或修复方案。

### Security & Systems

- **[computer-forensics](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/computer-forensics-skills/skills/computer-forensics)** — 数字取证分析与调查技术。
- **[file-deletion](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/computer-forensics-skills/skills/file-deletion)** — 安全删除文件与数据清理方法。
- **[metadata-extraction](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/computer-forensics-skills/skills/metadata-extraction)** — 为取证目的提取与分析文件元数据。
- **[threat-hunting-with-sigma-rules](https://github.com/jthack/threat-hunting-with-sigma-rules-skill)** — 使用 Sigma 检测规则进行威胁狩猎与安全事件分析。

