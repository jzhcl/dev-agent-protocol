# Dev Agent Protocol —— AI 开发助手协作协议

> 一套完整的 AI 编码助手协作规范，确保多会话、跨 AI 的项目开发一致性与可追溯性。

## 快速开始

### 使用方式

将 `docs/agents/` 目录复制到你的项目根目录：

```bash
# 复制协议目录到项目
cp -r docs/agents/ /path/to/your-project/

# 或 Windows PowerShell
Copy-Item -Recurse docs/agents/ -Destination /path/to/your-project/
```

复制后目录结构：

```
your-project/
├── docs/agents/          # AI 协作协议（复制进来）
│   ├── README.md         # 人类维护者文档
│   ├── AGENTS.md         # AI 协议入口（AI 会读取）
│   ├── protocol/         # 协议正文
│   └── data/             # AI 过程数据
├── src/                  # 你的项目代码
└── ...
```

> **💡 使用建议**：复制目录后，建议在每次与 AI 会话开始时，主动将 `AGENTS.md` 文件内容提供给 AI 助手，确保 AI 了解并遵循项目的协作协议规范。这能帮助 AI 快速进入工作状态，保持一致的开发标准。

### 核心特性

| 特性 | 说明 |
|---|---|
| 📋 **会话管理** | 标准化的会话开始/结束流程，确保上下文连续性 |
| ✅ **交叉验证** | 每次开工前验证历史，防止 AI 幻觉导致的不一致 |
| 🔒 **不可变历史** | 会话日志和里程碑只能追加，纠错通过修订协议 |
| 👤 **用户确认** | AI 完成工作后必须询问用户接受度，避免产出偏差 |
| 📊 **进度追踪** | PROGRESS.md 作为单一事实源，实时反映项目状态 |
| 💡 **经验沉淀** | 洞察机制记录最佳实践、陷阱和用户偏好 |

## 协议概览

| 协议 | 用途 | 何时使用 |
|---|---|---|
| [00](docs/agents/protocol/00-design-doc-guide.md) | 设计文档生成 | 新项目启动 |
| [01](docs/agents/protocol/01-session-protocol.md) | 会话流程 | 每次会话 |
| [02](docs/agents/protocol/02-cross-validation.md) | 交叉验证 | 开工前 |
| [03](docs/agents/protocol/03-milestone-protocol.md) | 里程碑管理 | 里程碑切换 |
| [04](docs/agents/protocol/04-session-log-protocol.md) | 会话日志 | 会话结束 |
| [05](docs/agents/protocol/05-revision-protocol.md) | 修订与纠错 | 纠错时 |
| [06](docs/agents/protocol/06-prohibitions.md) | 禁止项 | 常读 |
| [07](docs/agents/protocol/07-user-edit-companion.md) | 用户手动修改伴随 | 用户声明手改时 |
| [08](docs/agents/protocol/08-insights-protocol.md) | 项目洞察沉淀 | 发现重要经验时 |

## 工作流程

```
项目启动 → 共创 PROMPT.md → 建立里程碑 → 初始化 PROGRESS.md
    ↓
会话开始 → 读取上下文 → 交叉验证 → 执行任务
    ↓
完成工作 → 用户确认 → [修改循环] → 用户接受
    ↓
会话结束 → 勾 checklist → 建日志 → 更新 PROGRESS → 提交
```

## 详细文档

完整协议文档和详细说明见：[docs/agents/README.md](docs/agents/README.md)

## 许可

本协议套件可自由复制和使用于任何项目。
