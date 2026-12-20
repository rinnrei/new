# AI 双智能体开发模板

这套模板用同一份本地目录和一张任务表，让 Antigravity 与 OpenAI Codex 协作开发。它适用于桌面、Web、移动端、AI Agent 和自动化工具项目。每个项目按自己的需求选择技术栈。

## 从哪里开始

| 位置 | 用途 |
| --- | --- |
| [GEMINI.md](GEMINI.md) · [AGENTS.md](AGENTS.md) | Antigravity 与 Codex 各自的工作规则 |
| [AI_WORKFLOW.md](AI_WORKFLOW.md) | 从方案设计到验收归档的七阶段流程 |
| [PROJECT_STATUS.md](PROJECT_STATUS.md) | 当前目标、进度和待决策事项 |
| [TASKS.md](TASKS.md) | 按编号分配任务、记录执行结果与审查意见 |
| [CHANGELOG.md](CHANGELOG.md) | 已验收的重要变更 |
| [.gitignore](.gitignore) | 跨平台临时文件、IDE 缓存和常见凭据的忽略规则 |
| [docs/](docs/) | 需求模板、技术选型指南、新项目清单和交接指南 |

## 初始化新项目

1. 将模板文件（含 `.gitignore`）复制到独立目录，复制时排除旧仓库的 `.git/`。在新目录运行 `git init`，让两个智能体都使用该目录。
2. 在新副本中填写项目自己的状态、任务和变更记录。与 Antigravity 一起用[需求模板](docs/PROJECT_TEMPLATE.md)明确首期目标和边界，形成 `docs/REQUIREMENTS.md`。
3. Antigravity 按[技术选型指南](docs/TECH_STACK_SELECTION.md)比较方案。用户确认后，将结论写入 `docs/ADR-001-tech-stack.md`。
4. Antigravity 将基础配置、技术栈专属忽略规则和首批功能拆成任务。Codex 按任务执行，依赖清单由用户确认。逐项核对[新项目初始化清单](docs/NEW_PROJECT_CHECKLIST.md)。

## 用 TASKS.md 交接

Antigravity 负责需求、架构、任务拆分、审查与最终验收。Codex 负责实现、测试、修复与汇报。双方依次编辑同一个文件。

1. Antigravity 在任务表中分配唯一编号，填写优先级、负责方、目标、涉及文件、技术要求、前置依赖和可验证的验收标准，标记 `[ ]`。
2. 将任务编号交给 Codex。Codex 核对工作目录、Git 状态和最新任务说明，将任务标为 `[~]` 后开始开发。遇到影响执行的未决事项时，标为 `[!]` 并记录原因。
3. Codex 在该任务下填写修改文件、实现摘要、测试命令与结果、遗留问题，标记 `[r]` 后交回 Antigravity。
4. Antigravity 审查实现与测试。需要修复时，写明问题并标为 `[~]`，由 Codex 修复后再次送审。通过后由 Antigravity 标为 `[x]` 并更新项目状态与变更日志。详细标准见[交接与审查指南](docs/AI_COLLABORATION_GUIDE.md)。

## Git 约定

每次开发前运行 `git status`。准备提交时逐项核对文件，只暂存本次范围内的内容，用 `git diff --cached` 审查暂存区。环境样例只含占位值，共享配置需检查内容。首次提交与后续推送分别由用户决定；更改远程配置或删除现有文件须先取得明确授权。
