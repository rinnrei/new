# 变更日志（CHANGELOG）

本文档记录项目每次重要修改。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [Unreleased]

### Added
- 新增通用型 `.gitignore`（覆盖 OS 临时文件、IDE 缓存与常见凭据/本地环境文件，不绑定特定技术栈；保留团队共享编辑器设置与 `.env` 示例文件）。
- 新增根目录 `README.md` 作为模板总览入口页与快速开始指南。
- 新增通用双 AI 开发工作系统模板文档（不预设固定技术栈）：
  - `docs/PROJECT_TEMPLATE.md`：通用项目开发规范与新项目需求分析模板。
  - `docs/TECH_STACK_SELECTION.md`：按项目需求决策的技术选型流程与 ADR 模板。
  - `docs/AI_COLLABORATION_GUIDE.md`：标准任务交接流程、代码审查清单、测试要求与验收标准。
  - `docs/NEW_PROJECT_CHECKLIST.md`：新项目初始化指南与检查清单。
- 新增 `AGENTS.md`：定义 OpenAI Codex 的强制工作规范、开发前检查、汇报要求与安全规则。
- 新增 `GEMINI.md`：定义 Antigravity 的强制工作规范、审查验收流程与安全规则。
- （前期初始化）创建 `AI_WORKFLOW.md`、`PROJECT_STATUS.md`、`TASKS.md`、`CHANGELOG.md` 四个协作基础文档。

### Changed
- 完成双 AI 模板代码审查与修复，验收通过 `T-006` 和 `T-008`；修正 `PROJECT_STATUS.md`、`TASKS.md`（含 `T-005` 保持未完成、`D-004` 保持待用户授权、`T-008` 负责人归属修正、任务模板补全 `前置依赖` 与 `实现摘要`）、`docs/TECH_STACK_SELECTION.md`（ADR 模板章节引用修正为第 5 节）、`docs/NEW_PROJECT_CHECKLIST.md`（补列 `README.md` 与 `.gitignore`）及本文件重复 `### Added` 标题与 `.gitignore` 描述。
- 正式明确项目方向为“通用的 AI 双智能体软件开发工作系统 / 可复用模板”（不预设固定技术栈），更新 `PROJECT_STATUS.md` 和 `TASKS.md`。
- 重新评估 `T-004`（改为固化模板定位，标记已验收）与 `T-006`（不预设语言专属配置与 `.gitignore`，通用 `.gitignore` 列为待决策事项）。
- 将协作开发模式正式调整为 **Antigravity（项目技术负责人）+ OpenAI Codex（主力开发工程师）**：
  - 更新 `AI_WORKFLOW.md`：写入双方职责分工、七阶段协作流程与十条重要规则。
  - 更新 `PROJECT_STATUS.md`：同步当前协作模式、已完成工作与待办事项。
  - 更新 `TASKS.md`：同步任务状态、负责方及面向双 AI 交接的任务说明模板（含执行汇报与审查验收区）。
