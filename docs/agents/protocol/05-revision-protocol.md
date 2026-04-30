# 05 —— 修订与纠错协议

**核心原则**：不可变历史只追加纠正说明，可变状态直接改并在 PROGRESS 留痕。

## 一、速查表

| 想改的东西 | 操作 | 依据条款 |
|---|---|---|
| `data/PROMPT.md` 技术约束 | 直接改 + PROGRESS「🔧 技术决策」追加条目 | 二 |
| `data/PROGRESS.md` 字段 | 直接改，git log 自动留痕 | —— |
| 勾错的 checklist | `[x]`→`[ ]` + 删除线 + 原因 | 三 |
| 历史 session 日志 | ❌ 不动，在最新 session「勘误」小节补正 | 四 |
| 用户事后改了文档（未开会话） | 下次会话主动询问并补入 PROGRESS | 五 |
| 功能已实现后回退 | 删代码 + 里程碑标「📝 回退」+ 新 session 记录 | 六 |
| 已归档里程碑 / 历史日志 | ❌ 不得原地修改 | 七 |
| 无法归类 | 停下问用户 | 八 |

## 二、技术约束变更（`data/PROMPT.md`）

1. 直接改 `data/PROMPT.md`
2. 在 `data/PROGRESS.md` 的「🔧 技术决策」小节追加：
   ```markdown
   - **YYYY-MM-DD**：<变更描述>
     - 原因：<一句话>
     - 影响范围：<受影响目录/文件>
     - 已回改：<清单> 或 待回改：<清单>
   ```
3. 若影响已完成代码，在当前里程碑文件末尾追加「📝 技术约束变更处理」列出待回改项

## 三、Checklist 勾错回退

```markdown
- [x] 配置 ESLint flat config (abc1234)
- [ ] ~~配置 Prettier~~ → **YYYY-MM-DD 回退**：<原因>，详见 session <日志名>
```

**必须保留删除线，不得直接删除行**。

## 四、Session 日志勘误

历史 session 不动。在最新 session 日志追加：

```markdown
## 勘误
上一份会话日志 `<文件名>` 中声称"<原原语>"，实际<事实>。本次会话修复/补齐。
```

## 五、用户直接修改了文档（事后补救）

> 若用户**主动开会话邀请 AI 伴随手改**，走 [`07-user-edit-companion.md`](07-user-edit-companion.md)；本节仅用于**事后发现**非 AI 提交变更的补救。

下次会话开始时：

1. `git log docs/agents/data/` 查最近提交
2. 发现非 AI 提交的变更未在 PROGRESS 留痕 → 主动向用户确认变更意图
3. 获得确认后按本协议 二 追加「🔧 技术决策」条目

## 六、功能回退（已实现后决定不要）

1. 删除对应代码，commit `refactor(Mx.y): revert <feature>`
2. 里程碑文件中该任务行改为：
   ```markdown
   - [x] ~~实现 X 功能~~ 📝 **YYYY-MM-DD 回退**：<原因> (revert: <hash>)
   ```
3. 新 session 日志「本次改动」中明确记录回退

## 七、不可变边界

以下文件**不得原地修改**，仅能按本协议追加说明：

- 已归档里程碑文件（`状态：✅ 已完成`）
- 历史 session 日志
- 已推送到远程的 commit history

违反即为严重事故，按 [`06-prohibitions.md`](06-prohibitions.md) 自救。

## 八、无法归类的纠错

停下问用户，不得自行决定。
