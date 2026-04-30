# 01 —— 会话协议

## 一、会话开始：阅读顺序

按顺序读（用户明确"忽略历史进度"时可跳过 2~4）：

1. [`data/PROMPT.md`](../data/PROMPT.md) —— 技术与工程硬约束
2. [`data/PROGRESS.md`](../data/PROGRESS.md) —— 当前里程碑、下一步任务
3. 当前里程碑文件（由 PROGRESS 指向）
4. `data/sessions/` 下最新 1~2 份会话日志

读完后在动手前按 [`02-cross-validation.md`](02-cross-validation.md) 做交叉验证。

## 二、`data/PROGRESS.md` 必备字段

```markdown
# PROGRESS —— 进度快照

## 项目状态
- **项目**：<项目名>
- **当前阶段**：阶段 N —— <阶段名>
- **当前里程碑**：[Mx.y <标题>](milestones/Mx.y-xxx.md)
- **进度**：N%  <!-- 当前里程碑 checklist 勾选比例 -->

## 已完成里程碑
| 里程碑 | 完成日期 | 会话日志 |
|---|---|---|

## 下一步任务
1. <具体动作>

## 阻塞 / 待决策 TODO

## 最近一次会话
| 字段 | 值 |
|---|---|
| 时间 | YYYY-MM-DD HH:MM-HH:MM |
| AI | <模型名> |
| 会话日志 | <链接> |
| 摘要 | <一句话> |

## 🔧 技术决策
（由 05-revision-protocol 二 触发写入）

## 📚 重要洞察
| 洞察编号 | 分类 | 标题 | 置信度 |
|---|---|---|---|
| [INS-001](insights/INS-001-xxx.md) | BP | 某最佳实践 | 🟢 |
```

## 三、工作期间约束

1. 严格遵守 `data/PROMPT.md` 的"AI 执行约束"章，不替换技术栈、不引入未列依赖、不过度设计
2. 每完成一个可验证单元（能独立运行/通过测试）立即提交
3. Commit message：`<type>(<milestone>): <subject>`，type ∈ `feat`/`fix`/`refactor`/`docs`/`test`/`chore`/`perf`（`wip` 仅作为 [07 协议](07-user-edit-companion.md) 用户手改伴随的中间快照 type，收束时必须 squash 清除）
4. 决策点不得臆测，列 2~3 候选 + 利弊由用户拍板
5. 注释只写 WHY 不写 WHAT；复杂业务用中文
6. 遵守 [`06-prohibitions.md`](06-prohibitions.md)

## 四、用户确认（强制）

AI 完成代码/文档修改后、执行会话结束四步前，**必须**暂停并询问用户：

### 确认流程

1. **展示产出**：向用户简述本次完成的工作内容（改了什么、解决了什么问题）
2. **询问接受度**：明确询问"是否接受本次产出？"
3. **根据用户响应处理**：

   #### 场景 A：用户接受
   - 用户明确表示接受或无修改意见
   - 继续执行下方「五、会话结束四步」

   #### 场景 B：用户提出修改意见
   - 按用户意见进行修改
   - 修改完成后**重新回到本步骤**，再次询问用户是否接受
   - 循环直至用户接受或决定自行修改

   #### 场景 C：用户要手动修改
   - 告知用户"请在修改完成后告知我"
   - 等待用户完成修改并确认
   - 用户确认后再执行下方「五、会话结束四步」
   - 若用户修改涉及技术约束或里程碑状态，按 [05 协议](05-revision-protocol.md) 或 [07 协议](07-user-edit-companion.md) 处理

### 约束

- ❌ 不得跳过确认环节直接执行结束四步
- ❌ 不得在用户未明确接受前提交或总结
- ✅ 确认对话应记录在会话日志的「关键决策」小节

## 五、会话结束四步（强制）

### 步骤 1：勾 checklist
当前里程碑文件已完成项 `- [ ]` → `- [x]`，行尾附提交哈希 `(abc1234)`。未完成不得打勾。

### 步骤 2：新建会话日志
`data/sessions/YYYY-MM-DD-HHMM-<Mx.y>.md`，模板见 [`04-session-log-protocol.md`](04-session-log-protocol.md)。

### 步骤 3：更新 `data/PROGRESS.md`
- 当前里程碑与进度百分比
- 最近一次会话栏
- 下一步任务（重写为 1~3 条可立即执行的动作）
- 阻塞/TODO（如有新增）

### 步骤 4：提交
```
git add docs/agents/data/
git commit -m "docs(progress): <Mx.y> <一句话摘要>"
```

## 六、里程碑完成

当前里程碑 checklist 全勾后，按 [`03-milestone-protocol.md`](03-milestone-protocol.md) 切换。
