# 任务清单（TASKS）

> 状态说明：`[ ] 待开发` ｜ `[~] 开发中/待修复` ｜ `[r] 待审查` ｜ `[x] 已验收` ｜ `[!] 阻塞`
> 优先级说明：`P0`（最高/阻塞）、`P1`（高）、`P2`（中）、`P3`（低）

## 当前任务

| ID | 优先级 | 状态 | 负责方 | 任务概述 | 涉及文件 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| T-001 | P0 | `[x]` | Antigravity | 检查项目文件结构与 Git 状态，确认无现有业务源码冲突 | （只读检查） | 已确认目录内容、分支状态及 `origin` 配置，且未改动任何源码 |
| T-002 | P0 | `[x]` | Antigravity | 建立初始协作文档（`AI_WORKFLOW.md`、`PROJECT_STATUS.md`、`TASKS.md`、`CHANGELOG.md`） | 四个根文档 | 四个文件均位于项目根目录，内容完整 |
| T-003 | P0 | `[x]` | Antigravity | 切换为 Antigravity + OpenAI Codex 双 AI 协作模式并新增 `AGENTS.md` / `GEMINI.md` | `AGENTS.md`, `GEMINI.md`, `AI_WORKFLOW.md`, `PROJECT_STATUS.md`, `TASKS.md`, `CHANGELOG.md` | 双方职责、七阶段流程与十条重要规则已完整写入，未改动业务源码，未执行 commit/push |
| T-004 | P1 | `[x]` | 用户 / Antigravity | （已重新评估）确定项目方向为通用 AI 双智能体软件开发工作系统模板，不预设固定技术栈 | `PROJECT_STATUS.md`, `TASKS.md` | 已明确模板定位、适用范围（Windows/Web/Android/AI Agent/自动化工具）及“不预设固定技术栈”原则 |
| T-005 | P1 | `[ ]` | 用户 | 审阅验收后的 12 个模板文件，决定是否执行首次 Git 基线提交与推送 | Git 仓库 | 实际执行首次 `git commit`（及按需 `git push`）前保持未完成；未经用户明确授权不得 commit 或 push |
| T-006 | P2 | `[x]` | Codex（Antigravity 验收） | （已重新评估）创建通用型 `.gitignore` 与模板入口 `README.md`，检查文档与首次提交候选内容；技术栈专属配置仍留待新项目初始化阶段执行 | `.gitignore`, `README.md`, `TASKS.md` | 通用规则覆盖临时文件与常见凭据，共享配置与环境示例可跟踪，审查问题已修复并验收通过 |
| T-007 | P0 | `[x]` | Antigravity | 建立通用开发规范、需求分析模板、技术选型流程、交接/审查/验收标准与新项目初始化指南 | `docs/PROJECT_TEMPLATE.md`, `docs/TECH_STACK_SELECTION.md`, `docs/AI_COLLABORATION_GUIDE.md`, `docs/NEW_PROJECT_CHECKLIST.md` | 四个文档已创建、不预设固定技术栈、不确定项标注“待决策”，未改动业务源码或安装依赖 |
| T-008 | P2 | `[x]` | Codex（随 T-006 一并完成，Antigravity 验收） | 新增根目录 `README.md` 作为模板总览入口页 | `README.md` | 包含模板定位、文档导航、快速开始步骤与基本协作约束，已审查验收通过 |

## 任务重新评估记录

- **T-004 重新评估**：原任务假设本项目会确定单一业务目标与固定技术栈；现已确认本项目本身是通用可复用的 AI 双智能体协作开发模板，不绑定特定产品或技术栈，因此改为“固化模板定位与无固定技术栈原则”，已验收通过。
- **T-006 重新评估**：原任务计划“根据技术栈补充基础配置与 `.gitignore`”；由于模板不预设固定技术栈，若提前写入某语言/框架配置会误导新项目。调整为：
  1. 本模板仓库仅保留**是否添加通用型 `.gitignore`（操作系统临时文件、IDE 缓存、`.env`/密钥等）**作为当时的待决策事项；用户随后确认创建，已由 Codex 在 `T-006` 中完成并通过审查验收。
  2. 具体技术栈相关的工程配置与专属 `.gitignore`，统一推迟至每个新项目完成技术选型（`docs/TECH_STACK_SELECTION.md`）后，按 `docs/NEW_PROJECT_CHECKLIST.md` 阶段四创建。

## T-006 执行汇报（Codex 填写，保留自暂存区）

- 修改文件：新增根目录 `.gitignore`、`README.md`，更新本任务记录。
- 实现：保留共享 IDE 配置和环境示例，README 提供初始化与交接步骤。
- 校验：`git check-ignore --no-index` 验证 12 个应忽略和 18 个应保留路径。检查 11 份 Markdown 的本地链接，均有目标。工作树文件名及常见凭据特征扫描未发现可疑项。
- 审查提示：技术选型指南中 ADR 模板的章节引用应由第 4 节改为第 5 节。任务模板缺少前置依赖、实现摘要栏。请在验收归档时同步项目状态中的 D-001、D-002、D-004 和初始化清单。仅准备首次提交，提交与推送由用户另行决定。

## T-006 / T-008 审查与验收（Antigravity 填写）

- **审查意见**：
  1. `.gitignore` 与 `README.md` 质量良好、符合不预设固定技术栈原则，未误忽略共享配置、源码或文档。
  2. `AGENTS.md`、`GEMINI.md`、`AI_WORKFLOW.md`、`docs/PROJECT_TEMPLATE.md`、`docs/AI_COLLABORATION_GUIDE.md` 职责清晰、相互一致。
  3. 已修复并核验全部问题：`PROJECT_STATUS.md` 纠正尚未发生的提交/推送表述并更新 `D-001`/`D-002`/`D-004`；`TASKS.md` 将 `T-005` 保持 `[ ]`、修正 `T-008` 负责人并补全模板字段；`docs/TECH_STACK_SELECTION.md` 修正 ADR 模板章节引用（第 4 节 → 第 5 节）；`docs/NEW_PROJECT_CHECKLIST.md` 补列 `README.md` 与 `.gitignore`；`CHANGELOG.md` 合并重复 `### Added` 标题并修正 `.gitignore` 描述（移除“通用日志”）。
- **验收结论**：通过（`T-006`、`T-008` 标记为 `[x] 已验收`；`T-005` 保持 `[ ]` 等待用户授权首次提交/推送）。

## 开发任务说明模板（Antigravity 填写）

```markdown
### T-XXX：任务标题
- **优先级**：P0 / P1 / P2 / P3
- **状态**：`[ ] 待开发`
- **负责方**：OpenAI Codex
- **任务目标**：说明本次要解决的问题与预期效果。
- **涉及文件**：
  - `path/to/file1`
  - `path/to/file2`
- **技术要求**：
  - 架构约束、接口规范、边界条件、禁止改动范围等。
- **前置依赖**：
  - 无 / 关联任务 ID / 待用户决策项。
- **验收标准**：
  - [ ] 可客观验证的标准 1
  - [ ] 可客观验证的标准 2

#### 执行汇报（Codex 填写）
- **修改文件**：
- **实现摘要**：
- **测试命令与结果**：
- **遗留问题 / 说明**：

#### 审查与验收（Antigravity 填写）
- **审查意见**：
- **验收结论**：通过 / 退回修改
```
