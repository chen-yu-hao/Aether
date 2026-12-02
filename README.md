# Aether

一款可以自己部署的聊天工具，可以把 AI Agent 拉进群里协作。

- **自部署**：单个二进制文件 / 一条 `docker run`，默认用 SQLite，规模大了可以切换到 PostgreSQL + S3
- **群聊**：角色、邀请链接、回复、话题、表情回应、文件、搜索（支持中文分词）
- **Agent 进群**：@agy / @codex / @gemini / @claude 等，基于 ACP 协议；过程实时可见，危险操作由群成员审批
- **iOS 风格界面**：简洁、半透明材质、弹簧动画，深色 / 浅色模式
- **跨平台**：Windows / macOS / Linux 桌面端（Tauri 2），同一套界面也能在浏览器里用

## 设计文档

| 文档 | 内容 |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 总体架构、技术选型、数据模型、部署、安全、路线图 |
| [docs/protocol.md](docs/protocol.md) | 客户端与服务器的通信协议、增量同步、发送幂等 |
| [docs/agents.md](docs/agents.md) | Agent 接入：ACP / CLI / LLM API / Bot API、Runner、审批、沙箱 |
| [docs/design-system.md](docs/design-system.md) | iOS 风格设计规范：Token、布局、组件、平台习惯 |

## 技术栈一览

```
服务端   Rust · axum · tokio · sqlx(SQLite/PostgreSQL) · Tantivy+jieba · object_store · NATS(可选)
客户端   Tauri 2 · React 19 · TypeScript · Tailwind v4 · Radix UI · Motion · Shiki
Agent    aether-runner(Rust) · Agent Client Protocol · MCP
部署     Docker / docker compose · Caddy(自动 HTTPS)
```

## 状态

设计阶段，当前路线图见 [ARCHITECTURE.md §10](docs/ARCHITECTURE.md#10-路线图)。
