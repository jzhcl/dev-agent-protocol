# 03 —— 里程碑协议

## 一、命名

- 文件路径：`data/milestones/Mx.y-<slug>.md`
- 编号：`M<阶段>.<序号>`，如 `M1.1`、`M2.3`
- slug：小写短横线，如 `skeleton`、`backend-base`

## 二、里程碑文件模板

```markdown
# Mx.y <标题>

> **阶段**：阶段 N —— <阶段名>
> **目标**：<一句话>
> **预估周期**：<小时/天>
> **依赖里程碑**：<Mx.y> 或 无
> **状态**：🚧 进行中 ｜ ✅ 已完成 (YYYY-MM-DD) ｜ 📝 回退 (YYYY-MM-DD)

## DoD（Definition of Done）
1. <可验证条件 1>
2. <可验证条件 2>

## Checklist
### A. <分组 1>
- [ ] <具体任务>

### B. <分组 2>
- [ ] <具体任务>

## 关键决策（如有）
- <YYYY-MM-DD>：<决策> / <原因>

## 关联会话日志
- <YYYY-MM-DD-HHMM-Mx.y>.md

## 📝 技术约束变更处理（若触发 05 协议 二）
```

## 三、Checklist 维护规则

1. 任务可在单次会话内或跨会话完成；**未完成不得打勾**
2. 打勾时行尾附提交哈希：`- [x] 配置 ESLint (abc1234)`
3. 单任务跨多次提交：`(abc1234…def5678)`
4. 打错了按 [`05-revision-protocol.md`](05-revision-protocol.md) 三 回退
5. 可拆分新子项，但原条目不删除（删除线 + 说明）

## 四、里程碑完成切换

当前里程碑 checklist 全勾后：

1. 文件顶部改 `状态：✅ 已完成 (YYYY-MM-DD)`
2. `data/PROGRESS.md` 的「已完成里程碑」追加一行
3. 从 `data/PROMPT.md` 路线图取出下一个里程碑，在 `data/milestones/` 新建文件
4. 更新 PROGRESS 的「当前里程碑」指向新文件，重置进度为 0%
5. 按 [`01-session-protocol.md`](01-session-protocol.md) 结束四步提交

## 五、跨阶段切换

进入阶段 2/3 前必须：

1. 核对 `data/PROMPT.md` 路线图中该阶段的**触发条件**已达成
2. 未达成**不得**主动创建阶段 2/3 里程碑
3. 若用户授权提前进入，在日志「关键决策」记录

## 六、关联提交

- 每个可独立验证的单元一个 commit
- 多个任务合并为一次提交时，行尾用同一个哈希，会话日志统一记录

## 七、已完成里程碑不得原地修改

已标 `✅ 已完成` 的文件不允许原地修改。需纠错按 [`05-revision-protocol.md`](05-revision-protocol.md) 处理。
