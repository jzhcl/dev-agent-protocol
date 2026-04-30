# AGENTS.md —— AI 协作协议入口

> 所有 AI 编码助手在本项目工作时，必须遵守 [`protocol/`](protocol/) 下的协议。本文件为入口与速览。

## 一、核心机制

| 机制 | 约束 |
|---|---|
| 单一事实源 | [`data/PROGRESS.md`](data/PROGRESS.md) 是进度状态的唯一权威 |
| 不可变历史 | 会话日志、已归档里程碑不得原地修改，纠错只能追加 |
| 用户确认 | 完成工作后必须先询问用户接受度，接受后才能总结提交 |
| 四步交接 | 会话结束必须：勾 checklist → 建日志 → 更新 PROGRESS → 提交 `docs/agents/data/` |
| 交叉验证 | 开工前核对上一位 AI 的日志与代码，不符即回退 |
| 洞察沉淀 | 重要经验写入 [`data/insights/`](data/insights/)，置信度 🟢 方可列入 PROGRESS |

## 二、工作流

### 场景 A：新项目启动（`data/PROMPT.md` 尚未产出）
1. 读 [`protocol/00-design-doc-guide.md`](protocol/00-design-doc-guide.md)
2. 按其流程与用户共创 `data/PROMPT.md`
3. 按 [`protocol/03-milestone-protocol.md`](protocol/03-milestone-protocol.md) 建首个里程碑
4. 按 [`protocol/01-session-protocol.md`](protocol/01-session-protocol.md) 初始化 `data/PROGRESS.md`
5. 询问用户是否接受产出
6. 用户接受后按结束四步收尾

### 场景 B：接手已有项目
1. 按顺序读：[`data/PROMPT.md`](data/PROMPT.md) → [`data/PROGRESS.md`](data/PROGRESS.md) → 当前里程碑文件 → 最新 1~2 份会话日志
2. 按 [`protocol/02-cross-validation.md`](protocol/02-cross-validation.md) 做交叉验证，不符先处理
3. 执行任务，遵循 [`protocol/01-session-protocol.md`](protocol/01-session-protocol.md) 工作期间约束
4. 询问用户是否接受产出
5. 用户接受后按结束四步收尾

### 场景 C：纠错
读 [`protocol/05-revision-protocol.md`](protocol/05-revision-protocol.md)，按速查表找条款执行。

### 场景 D：用户手动修改伴随
用户声明要手动改项目时，按 [`protocol/07-user-edit-companion.md`](protocol/07-user-edit-companion.md) 执行 baseline → 多轮小提交 → squash + 同步文档。

### 场景 E：沉淀经验洞察
发现重复问题、最佳实践、用户偏好时，按 [`protocol/08-insights-protocol.md`](protocol/08-insights-protocol.md) 写入 `data/insights/`，重要洞察追加至 PROGRESS。

## 三、协议索引

| 序号 | 文件 | 何时读 |
|---|---|---|
| 00 | [`protocol/00-design-doc-guide.md`](protocol/00-design-doc-guide.md) | 新项目启动时 |
| 01 | [`protocol/01-session-protocol.md`](protocol/01-session-protocol.md) | 每次会话开始 |
| 02 | [`protocol/02-cross-validation.md`](protocol/02-cross-validation.md) | 每次会话开工前 |
| 03 | [`protocol/03-milestone-protocol.md`](protocol/03-milestone-protocol.md) | 里程碑切换 |
| 04 | [`protocol/04-session-log-protocol.md`](protocol/04-session-log-protocol.md) | 会话结束 |
| 05 | [`protocol/05-revision-protocol.md`](protocol/05-revision-protocol.md) | 纠错时 |
| 06 | [`protocol/06-prohibitions.md`](protocol/06-prohibitions.md) | 常读 |
| 07 | [`protocol/07-user-edit-companion.md`](protocol/07-user-edit-companion.md) | 用户声明手改时 |
| 08 | [`protocol/08-insights-protocol.md`](protocol/08-insights-protocol.md) | 发现重要经验时 |

## 四、冲突仲裁

1. 用户当前会话的明确指令（记录在会话日志决策栏）
2. [`data/PROMPT.md`](data/PROMPT.md) 技术约束
3. 本目录 `protocol/` 协议
4. [`data/insights/`](data/insights/) 🟢 级洞察
5. 项目根目录 `AGENTS.md`（若存在，通常仅为指针）

其他冲突一律先问用户。
