# docs/agents —— AI 协作协议套件

> 本目录规定 AI 编码助手在本项目中的工作方式。面向 AI 的入口见 [AGENTS.md](AGENTS.md)。

## 目录结构

```
docs/agents/
├── README.md        # 本文件：给人类维护者
├── AGENTS.md        # 给 AI：协议入口
├── protocol/        # 协议正文
│   ├── README.md
│   ├── 00-design-doc-guide.md     # 与用户共创设计文档
│   ├── 01-session-protocol.md     # 会话流程
│   ├── 02-cross-validation.md     # 交叉验证
│   ├── 03-milestone-protocol.md   # 里程碑
│   ├── 04-session-log-protocol.md # 会话日志
│   ├── 05-revision-protocol.md    # 修订与纠错
│   ├── 06-prohibitions.md         # 禁止项
│   ├── 07-user-edit-companion.md  # 用户手动修改伴随
│   └── 08-insights-protocol.md    # 项目洞察沉淀
└── data/            # AI 过程数据（与项目文档隔离）
    ├── PROMPT.md           # 项目设计文档（硬约束源）
    ├── PROGRESS.md         # 进度快照（单一事实源）
    ├── milestones/         # 里程碑 checklist
    ├── sessions/           # 会话日志（仅追加）
    └── insights/           # 项目洞察（经验沉淀）
```

## 查阅指引

| 你是 | 看 |
|---|---|
| 想了解当前进度 | [`data/PROGRESS.md`](data/PROGRESS.md) |
| 想知道技术约束 | [`data/PROMPT.md`](data/PROMPT.md) |
| 想追溯某次 AI 改动 | [`data/sessions/`](data/sessions/) |
| 想了解 AI 工作规则 | [`AGENTS.md`](AGENTS.md) + [`protocol/`](protocol/) |
| 想了解项目经验教训 | [`data/insights/`](data/insights/) |
| 想修改协议 | [`protocol/`](protocol/) + [`protocol/05-revision-protocol.md`](protocol/05-revision-protocol.md) |

## 协议与数据的边界

- **`protocol/`**：规则，规定"怎么做"；变更需走 PR，前缀 `docs(protocol):`
- **`data/`**：状态，记录"做了什么"；变更频繁但必须可追溯
