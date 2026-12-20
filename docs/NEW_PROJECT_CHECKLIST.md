# 新项目初始化指南（NEW_PROJECT_CHECKLIST）

当需要基于本工作系统模板启动一个**新的具体软件项目**时，请按以下清单顺序执行。

> **重要提醒**：本模板本身不预设技术栈；请在完成需求分析与技术选型后，再针对新项目配置依赖、工具链和 `.gitignore`。

## 阶段一：准备工作（用户）

- [ ] **独立建立新项目目录**：复制本模板内容到新项目目录（**不要**直接在模板仓库中混入具体业务代码，也不要复制旧项目的 `.git` 历史）。
- [ ] **确认唯一工作目录**：确保 Antigravity 与 OpenAI Codex 均指向新项目的**同一份本地目录**。
- [ ] **初始化新仓库**：在新项目目录执行 `git init`（如尚未初始化），按需由用户配置新项目的远程仓库 `origin`。
- [ ] **确认模板文件齐全**：
  - `README.md`
  - `.gitignore`
  - `AGENTS.md`
  - `GEMINI.md`
  - `AI_WORKFLOW.md`
  - `PROJECT_STATUS.md`
  - `TASKS.md`
  - `CHANGELOG.md`
  - `docs/` 下四份模板与指南文档

## 阶段二：需求分析与边界定义（用户 + Antigravity）

- [ ] 复制 `docs/PROJECT_TEMPLATE.md` 中的需求模板，创建 `docs/REQUIREMENTS.md`。
- [ ] 明确项目类型（Windows 软件 / Web 应用 / Android 应用 / AI Agent / 自动化工具 / 其他）。
- [ ] 明确首期 MVP 功能范围与“明确不做”的边界。
- [ ] 记录非功能性需求、约束条件与所有 **`待决策`** 事项。
- [ ] 更新新项目的 `PROJECT_STATUS.md`，写入该项目的真实业务目标。

## 阶段三：技术选型与决策（Antigravity 建议，用户确认）

- [ ] 按 `docs/TECH_STACK_SELECTION.md` 的 6 步流程评估候选方案。
- [ ] 用户确认最终技术栈（语言/运行时、框架、存储、测试、构建/打包方式）。
- [ ] 将选型结论记录到 `docs/ADR-001-tech-stack.md`。
- [ ] 更新 `PROJECT_STATUS.md` 中的技术栈与环境说明。

## 阶段四：基础工程配置（待选型定稿后执行）

- [ ] 由 Antigravity 在 `TASKS.md` 中编写“项目脚手架与 `.gitignore` 初始化”任务说明。
- [ ] 明确列出需要创建的目录、配置文件、`.gitignore` 规则以及是否需要安装依赖。
- [ ] 经用户确认依赖清单后，由 Codex 执行创建与基础环境验证。
- [ ] 确认 `.gitignore` 覆盖该技术栈的构建产物、依赖目录、本地缓存与敏感文件（如 `.env`、密钥），**不误忽略**源码与协作文档。
- [ ] 确认无任何密钥或本地临时文件被纳入 Git 跟踪。

## 阶段五：任务拆分与基线提交（Antigravity + 用户）

- [ ] Antigravity 将首期 MVP 拆分为独立、可验证的开发任务，写入 `TASKS.md`。
- [ ] 每个任务明确：ID、优先级、状态、目标、涉及文件、技术要求、验收标准。
- [ ] 检查 `git status`，确保没有多余文件或意外改动。
- [ ] 由**用户决定**是否进行新项目的首次 `git commit`（基线版本）和后续 `git push`。

## 阶段六：进入双 AI 协作开发循环

- [ ] 严格按 `AI_WORKFLOW.md` 七阶段流程与 `docs/AI_COLLABORATION_GUIDE.md` 交接标准循环推进：
  - Antigravity 规划/写任务 → Codex 开发/测试/汇报 → Antigravity 审查/打回或验收 → 更新 `PROJECT_STATUS.md` 与 `CHANGELOG.md`。
- [ ] 每次开发前都先运行 `git status`。
- [ ] 始终保持“同一时间同一文件只有一个 AI 修改”。
