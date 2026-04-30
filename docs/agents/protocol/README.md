# protocol/ —— AI 协作协议

**权威性**：本目录与项目根 `AGENTS.md` 同效，冲突以本目录为准。

## 文件索引

| 序号 | 文件 | 何时读 |
|---|---|---|
| 00 | [00-design-doc-guide.md](00-design-doc-guide.md) | 新项目启动 |
| 01 | [01-session-protocol.md](01-session-protocol.md) | 每次会话开始 |
| 02 | [02-cross-validation.md](02-cross-validation.md) | 每次会话开工前 |
| 03 | [03-milestone-protocol.md](03-milestone-protocol.md) | 里程碑切换 |
| 04 | [04-session-log-protocol.md](04-session-log-protocol.md) | 会话结束 |
| 05 | [05-revision-protocol.md](05-revision-protocol.md) | 纠错时 |
| 06 | [06-prohibitions.md](06-prohibitions.md) | 常读 |
| 07 | [07-user-edit-companion.md](07-user-edit-companion.md) | 用户声明手改时 |

## 核心原则

1. **单一事实源**：`data/PROGRESS.md` 是进度状态的唯一权威
2. **不可变历史只追加**：会话日志、已归档里程碑不得原地修改
3. **勾选必须对齐代码**：checklist 打勾 = 代码已生效 + 附 commit 哈希
4. **跨会话四步交接**：勾 checklist → 建日志 → 更新 PROGRESS → 提交 `docs/agents/data/`
