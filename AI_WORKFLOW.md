# AI 协同开发工作流（Antigravity × OpenAI Codex）

本文档定义了 **Antigravity** 与 **OpenAI Codex** 在本项目中的职责分工、七阶段协作流程与重要规则。

## 1. 角色与职责分工

### Antigravity（项目技术负责人）
1. 需求分析
2. 产品规划
3. 技术架构设计
4. 开发任务拆分
5. 编写详细开发任务说明
6. 审查 Codex 编写的代码
7. 分析测试结果和 Bug
8. 验收开发成果

> 必须遵循：[GEMINI.md](GEMINI.md)

### OpenAI Codex（主力开发工程师）
1. 根据任务说明编写代码
2. 修改和维护代码
3. 执行测试
4. 修复 Bug
5. 汇报代码修改和测试结果

> 必须遵循：[AGENTS.md](AGENTS.md)

## 2. 协作文档

双方使用同一份本地项目目录，并通过根目录下的文档共享上下文：

| 文件名 | 用途 | 主要维护方 |
| --- | --- | --- |
| `AGENTS.md` | OpenAI Codex 强制工作规范 | 用户 / Antigravity |
| `GEMINI.md` | Antigravity 强制工作规范 | 用户 / Antigravity |
| `AI_WORKFLOW.md` | 双 AI 职责分工、七阶段流程与重要规则 | Antigravity |
| `PROJECT_STATUS.md` | 项目目标、当前进度、已完成工作、待办事项与已知问题 | Antigravity（验收后更新） |
| `TASKS.md` | 任务说明、涉及文件、技术要求、验收标准、状态与结果记录 | Antigravity 写任务与验收；Codex 更新状态与结果 |
| `CHANGELOG.md` | 项目每次重要修改记录 | Antigravity（验收后更新） |

## 3. 七阶段协作流程

1. **第一阶段（方案设计）**：Antigravity 分析需求并制定技术方案。
2. **第二阶段（任务下发）**：Antigravity 将开发任务写入 `TASKS.md`，明确任务目标、涉及文件、技术要求和验收标准。
3. **第三阶段（开发执行）**：Codex 读取项目规则（`AGENTS.md`）和 `TASKS.md`，执行开发任务。
4. **第四阶段（结果汇报）**：Codex 完成后更新任务状态，并记录修改文件和测试结果。
5. **第五阶段（代码审查）**：Antigravity 检查代码和测试结果。
6. **第六阶段（问题修复）**：如果不符合要求，Antigravity 提出修改意见，由 Codex 修复。
7. **第七阶段（验收归档）**：Antigravity 验收通过后，更新 `PROJECT_STATUS.md` 和 `CHANGELOG.md`。

## 4. 重要规则

1. 两个 AI 必须使用同一份本地项目目录。
2. Codex 必须遵循 `AGENTS.md`。
3. Antigravity 必须遵循 `GEMINI.md`。
4. 两个 AI 不得同时修改同一个文件。
5. 每次开发前检查 Git 状态（`git status`）。
6. 未经用户同意，不得执行 `git push`。
7. 不得擅自删除用户文件。
8. 不得擅自修改 Git 远程仓库配置。
9. 重要修改必须保留 Git 版本记录。
10. 由用户决定是否提交和推送最终成果。
