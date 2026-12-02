# Agent 接入设计

> 返回 [总体架构](./ARCHITECTURE.md)

目标：让 agy（Antigravity CLI）、Codex、Gemini CLI、Claude Code 等编码 Agent，以及普通大模型机器人，**像群成员一样**参与聊天：被 @ 时开始工作，过程在聊天里实时可见，危险操作由人审批，结果保存在消息里。

---

## 1. 核心概念

| 概念 | 说明 |
| --- | --- |
| **Agent** | 一种特殊用户（`users.kind = agent`），有头像和名字，可以被拉进群。每个 Agent 有一个**所有者**和一种**适配器类型** |
| **Adapter（适配器）** | 把某种外部 Agent 接入 Aether 的方式：`acp` / `cli` / `llm_api` / `webhook` |
| **Runner** | 实际运行 CLI Agent 的进程（`aether-runner`），主动连接服务器。可以部署在服务器旁边、专用机器上，或者内嵌在桌面客户端里 |
| **Binding（绑定）** | 某个 Agent 在某个会话里的配置：触发方式、上下文策略、审批策略、工作目录 |
| **Run（运行）** | Agent 的一次执行，对应聊天里的一条 `agent_run` 消息，有完整的状态机和事件记录 |
| **Approval（审批）** | Agent 请求执行危险操作时，在聊天里生成的交互卡片 |

---

## 2. 四种接入方式

| 方式 | 适用 | 运行在哪里 | 流式输出 | 工具调用可见 | 交互式审批 | 续接会话 |
| --- | --- | --- | :-: | :-: | :-: | :-: |
| **ACP** | agy、Gemini CLI、Codex、Claude Code，以及 ACP 生态中其他 Agent | Runner | ✅ | ✅ | ✅ | ✅（取决于 Agent 是否支持） |
| **CLI 无头模式** | 只支持 `-p` 或 `exec --json` 的 CLI，或者 ACP 有问题时的兜底 | Runner | ✅ | ✅（解析 JSONL 日志） | ❌（只能预先授权或在只读沙箱里跑） | 部分支持 |
| **LLM API** | 直接调用大模型 API 的对话机器人 | 服务器内部 | ✅ | ✅（仅限 Aether MCP 工具） | ✅ | ✅（由 Aether 保存历史） |
| **Bot API / Webhook** | 第三方服务、自己写的机器人 | 任何地方 | ✅（通过 run 接口） | 可选 | 可选 | 由机器人自己管理 |

### 为什么以 ACP 为主

[Agent Client Protocol](https://agentclientprotocol.com) 是一个开放协议（基于 stdio 的 JSON-RPC），本来是给“编辑器 ↔ 编码 Agent”用的。它已经抽象好了 Aether 需要的全部交互：会话、流式消息、工具调用、执行计划、权限请求、取消。在 Aether 里，**聊天就是“编辑器”**。只写一个 ACP 客户端，就能接入 ACP 生态里的所有 Agent：

| Agent | ACP 接入方式（以各自最新文档为准） |
| --- | --- |
| agy（Antigravity CLI） | 原生支持：`agy acp`（v1.5.0 以上，2026-11）；首次使用要先运行 `agy acp --login` 或交互式登录一次 |
| Gemini CLI | 原生支持 ACP 模式（启动参数随版本变化，例如早期版本是 `--experimental-acp`） |
| Codex | 通过 Zed 维护的 `codex-acp` 适配器 |
| Claude Code | 通过 Zed 维护的 `@zed-industries/claude-code-acp` 适配器（基于 Claude Agent SDK） |

> **设计原则：Agent 的启动命令全部写在配置里，代码里不写死。** 这些 CLI 的参数和包名变化很快，Aether 只依赖 ACP 协议本身。

---

## 3. 整体结构

```mermaid
flowchart LR
  subgraph Server["aether-server"]
    TR["触发器<br/>@提及 / 斜杠命令 / 自动回复"]
    CTX["上下文组装"]
    SCH["调度器<br/>选择 Runner · 排队 · 并发控制"]
    RS["运行状态机"]
    APR["审批服务"]
    MCPS["Aether MCP 服务"]
    LLM["LLM API 适配器"]
    TR --> CTX --> SCH --> RS
    RS <--> APR
  end

  subgraph Runner["aether-runner"]
    RC["服务器连接<br/>WSS · 断线续传"]
    WS["工作目录管理<br/>git worktree / 沙箱"]
    ACPA["ACP 适配器"]
    CLIA["CLI 无头适配器"]
    RC --> ACPA & CLIA
    ACPA & CLIA --> WS
  end

  SCH <-->|run.start / run.event / run.respond| RC
  ACPA -->|stdio JSON-RPC| P1["agy acp"] & P2["codex-acp"] & P3["gemini"] & P4["claude-code-acp"]
  P1 & P2 & P3 & P4 -.->|HTTP MCP + 本次运行的 Token| MCPS
  RS --> LLM
```

### 3.1 Runner 和服务器之间的协议

Runner 通过 WSS 连接 `/v1/runner/ws`，用 Runner Token 鉴权，**只往外连**（放在 NAT 或防火墙后面也能用）。

| 方向 | 消息 | 说明 |
| --- | --- | --- |
| R→S | `register` | 上报名称、标签（如 `gpu`、`repo:aether`）、可用的 Agent 列表和各自能力 |
| R→S | `heartbeat` | 每 15 秒一次，带当前负载 |
| S→R | `run.start` | `{run_id, agent_id, agent_config, binding, prompt, context, mcp:{url, token}, resume:{acp_session_id?}}` |
| R→S | `run.event` | `{run_id, idx, type, payload}`，`idx` 单调递增，服务器收到后确认 |
| S→R | `run.respond` | 审批结果或用户补充的输入 |
| S→R | `run.cancel` | 用户点了停止 |
| R→S | `run.complete` / `run.fail` | 最终输出、用量、`stop_reason` 或错误 |

**断线续传**：Runner 在本地缓冲还没被确认的 `run.event`。重连后服务器告诉它最后确认的 `idx`，Runner 从那里补发。Agent 进程不受网络抖动影响。

### 3.2 Runner 的三种部署方式

| 方式 | 场景 | 谁的凭据 | 审批人默认是 |
| --- | --- | --- | --- |
| 服务器旁边（compose 里的 `runner` 服务） | 团队共享 Agent，比如“团队的 Codex” | 管理员配置（建议用 API Key 计费） | 绑定里配置的审批人 |
| 专用机器 | 需要 GPU、特定仓库或内网资源 | 机器管理员 | 同上 |
| **内嵌在桌面客户端里** | **个人 Agent**：用我电脑上的仓库和我自己的订阅，带进群里帮忙 | 我自己 | **只有我** |

---

## 4. 一次完整运行

场景：群里有人发“@codex 帮忙看下 CI 为什么挂了，修一下”。

```mermaid
sequenceDiagram
  autonumber
  actor U as 小王
  participant S as aether-server
  participant R as Runner
  participant A as codex-acp
  actor O as Agent 所有者
  U->>S: message.send "@codex 修一下 CI"
  S->>S: 触发检查：codex 绑定在这个群？小王有权触发？
  S->>S: 创建 run（queued），插入 agent_run 占位消息（占一个 seq）
  S-->>U: message.new（卡片显示“排队中…”）
  S->>R: run.start（上下文 + MCP Token + 工作目录）
  R->>A: initialize → session/new {cwd, mcpServers:[aether]}（或 session/load）
  R->>A: session/prompt [整理好的上下文 + 本次请求]
  loop 流式输出
    A-->>R: session/update agent_message_chunk / tool_call / plan
    R-->>S: run.event
    S-->>U: eph run.delta / run.tool（所有在线成员都能实时看到）
  end
  A->>R: session/request_permission「执行 git push？」
  R->>S: run.event permission_request
  S-->>O: 插入审批卡片 [允许一次][总是允许][拒绝]
  O->>S: run.respond 允许一次
  S->>R: run.respond
  R->>A: 返回审批结果
  A-->>R: prompt 结束（stopReason: end_turn）
  R->>S: run.complete {最终文本, 用量}
  S-->>U: message.updated（定稿：最终 Markdown + 摘要）
```

### 4.1 运行状态机

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> dispatched: 分配到 Runner
  queued --> failed: 没有可用的 Runner（超时）
  dispatched --> running: Agent 开始执行
  running --> awaiting_approval: 请求权限
  awaiting_approval --> running: 允许 / 拒绝
  awaiting_approval --> cancelled: 审批超时（默认 30 分钟）
  running --> completed: end_turn
  running --> failed: 出错或 Runner 断开超过时限
  queued --> cancelled: 用户停止
  running --> cancelled: 用户停止 → session/cancel
  completed --> [*]
  failed --> [*]
  cancelled --> [*]
```

---

## 5. ACP 与 Aether 的对应关系

| ACP | Aether 里的表现 |
| --- | --- |
| `initialize`（交换能力） | Runner 启动时探测一次，结果通过 `register` 上报：是否支持 `loadSession`、图片、音频等 |
| `session/new {cwd, mcpServers}` | 每个 **(Agent, 会话, 话题)** 对应一个 ACP 会话；`cwd` 是这个绑定的工作目录；`mcpServers` 里注入 Aether MCP |
| `session/load` | Runner 重启后续接原来的对话（如果 Agent 支持）；`acp_session_id` 保存在 `agent_runs` 表里 |
| `session/prompt` | 本次触发：整理好的上下文 + 当前请求，附件作为 resource link 传入 |
| `session/update: agent_message_chunk` | `run.delta`：聊天里打字机效果 |
| `session/update: agent_thought_chunk` | 折叠起来的“思考过程”（默认收起） |
| `session/update: tool_call` / `tool_call_update` | **工具调用行**：图标按类型区分（读 / 编辑 / 执行 / 搜索 / 抓取），显示状态，点开看详情；编辑类显示 diff |
| `session/update: plan` | 卡片顶部的**执行计划清单**，实时打勾 |
| `session/request_permission` | **审批卡片**，选项直接用 ACP 给的（允许一次 / 总是允许 / 拒绝……） |
| `session/cancel` | 卡片上的“停止”按钮 |
| `fs/read_text_file` / `fs/write_text_file` | 由 Runner 在工作目录**范围内**处理（越界一律拒绝） |
| `terminal/*` | 由 Runner 在沙箱里执行；输出写进工具调用详情 |
| `stopReason` | 定稿消息里显示：完成 / 被拒绝 / 达到上限 / 已取消 |

---

## 6. 上下文策略

聊天记录可能很长，而且混着不同人的话题，所以由绑定配置 `context_policy` 决定喂给 Agent 什么内容：

```toml
[context_policy]
mode = "thread"          # thread：只用当前话题 | since_last_reply：从 Agent 上次回复之后开始 | last_n：最近 N 条
last_n = 30
max_tokens = 12000       # 超出部分从旧到新截断，保留第一条（任务描述）
include_attachments = "referenced"   # none | referenced：只包含被引用的 | all
```

发给 Agent 的格式（让 Agent 分清是谁说的话）：

```
[Aether 群聊「后端组」· 话题：CI 失败]
[2026-12-02 10:31] 小李: 今天 main 上的 CI 一直红
[2026-12-02 10:33] 小王: @codex 帮忙看下 CI 为什么挂了，修一下
（更早的记录可以用 aether.get_history 工具查询）
```

**Aether MCP 工具**（Agent 按需调用；Token 只能访问当前会话，运行结束立即失效）：

| 工具 | 说明 |
| --- | --- |
| `aether.get_history(before_seq, limit)` | 往上翻聊天记录 |
| `aether.search(query)` | 在当前会话内搜索 |
| `aether.get_attachment(id)` | 下载附件到工作目录 |
| `aether.upload_file(path)` | 把产物（报告、截图、补丁）发到群里 |
| `aether.list_members()` | 群成员列表（方便 @人） |

---

## 7. 工作目录与沙箱

```toml
# 绑定配置里的 workspace
[workspace]
kind     = "git"                                # git | dir | ephemeral
repo     = "git@github.com:team/backend.git"    # Runner 所在机器要能访问
strategy = "worktree_per_thread"                # 每个话题一个 git worktree，避免并发运行互相干扰
cleanup  = "7d"                                 # 闲置 7 天后清理
```

目录结构：`~/.aether-runner/workspaces/{agent}/{conversation}/{thread}/`

沙箱分层（从外到内）：

1. **进程隔离**：共享 Runner 推荐跑在容器里（Docker / Podman，非 root，限制 CPU 和内存，网络按需开放）；在 Linux 上也可以用 bubblewrap。
2. **Agent 自带的权限机制**：Codex 的沙箱模式、Claude Code 和 Gemini CLI 的权限模式。由 Runner 设成“需要审批”，让权限请求通过 ACP 冒泡到聊天里。
3. **Runner 自己的检查**：文件读写不能超出工作目录；`terminal/*` 命令先过一遍黑名单和白名单。

---

## 8. 权限与策略

```toml
[approval_policy]
who_can_trigger = "members"            # members | admins | allowlist
who_can_approve = "owner"              # owner：Agent 所有者 | admins | trigger_sender：发起人 | allowlist
auto_approve    = ["read", "search"]   # 按 ACP tool kind 自动放行
approval_timeout = "30m"

[limits]
max_concurrent_runs = 1                # 同一个 (Agent, 话题) 同时只跑一个，其余排队
max_run_duration    = "30m"
max_runs_per_hour   = 20
```

**防止 Agent 互相触发形成死循环**：

- Agent 发出的消息默认**不会触发**其他 Agent；
- 只有被明确 @ 才会触发，并且 run 里会记录调用链深度 `hop`，超过 3 层直接拒绝；
- 每个会话限制 Agent 运行的频率。

---

## 9. 凭据

| 类型 | 存放位置 |
| --- | --- |
| CLI Agent 的登录（`agy`、`codex login`、`gemini`、`claude` 等） | **只在 Runner 所在机器**，用各家 CLI 自己的方式登录，服务器完全不接触 |
| Runner Token | 服务器只存哈希；Runner 端放在配置文件或环境变量里 |
| LLM API Key（服务器内适配器用） | 服务器 `secrets` 表，AES-GCM 加密，主密钥来自环境变量或 KMS；UI 上只显示末 4 位 |

> ⚠️ **服务条款提醒**：把个人订阅的 CLI Agent 共享给群里其他人用，可能违反厂商条款。所以默认值是“个人 Agent，只有所有者能触发”；共享给团队用时建议改用 API Key 计费，由管理员明确开启。

---

## 10. Runner 配置示例

```toml
# ~/.config/aether-runner/runner.toml
server = "https://chat.example.com"
token  = "${AETHER_RUNNER_TOKEN}"
name   = "build-box-01"
labels = ["linux", "docker", "repo:backend"]
max_concurrent_runs = 4

[sandbox]
kind  = "docker"                  # none | docker | bwrap
image = "ghcr.io/<you>/aether-sandbox:latest"

[[agents]]
id      = "agy"
name    = "Antigravity"
adapter = "acp"
command = ["agy", "acp"]

[[agents]]
id      = "codex"
name    = "Codex"
adapter = "acp"
command = ["npx", "-y", "@zed-industries/codex-acp"]

[[agents]]
id      = "gemini"
name    = "Gemini"
adapter = "acp"
command = ["gemini", "--experimental-acp"]   # 按所装版本的文档调整

[[agents]]
id      = "claude"
name    = "Claude Code"
adapter = "acp"
command = ["npx", "-y", "@zed-industries/claude-code-acp"]

# 兜底：没有 ACP 时用无头模式
[[agents]]
id      = "codex-exec"
adapter = "cli"
command = ["codex", "exec", "--json", "{prompt}"]
parser  = "codex-jsonl"          # 内置解析器：codex-jsonl | gemini-stream-json | claude-stream-json | agy-print
pty     = false                  # 有些 CLI 在 stdout 不是终端时不输出内容，这时改成 true，由 Runner 分配伪终端
```

### CLI 无头模式参考（兜底用）

| Agent | 命令 | 输出 |
| --- | --- | --- |
| agy | `agy -p "<prompt>"` | 文本；有用户反馈非 TTY 环境下没有输出，需要伪终端 |
| Codex | `codex exec --json "<prompt>"` | JSONL：`thread.started`、`turn.*`、`item.*`、`error` |
| Gemini CLI | `gemini -p "<prompt>" --output-format stream-json` | JSONL：`init`、`message`、`tool_use`、`tool_result`、`error`、`result` |
| Claude Code | `claude -p "<prompt>" --output-format stream-json` | JSONL 流 |

> 各家的事件格式会随版本变化。解析器放在 Runner 里，作为插件独立维护，并用录制的样本做回归测试。

---

## 11. LLM API 适配器（服务器内部）

不需要代码仓库的“聊天型”机器人，比如翻译、总结、问答，直接在服务器里调用模型 API，不需要 Runner：

```jsonc
// POST /v1/agents
{
  "name": "翻译官",
  "adapter": "llm_api",
  "config": {
    "provider": "openai_compatible",   // openai_compatible | anthropic | gemini
    "base_url": "https://api.example.com/v1",
    "model": "<model-id>",
    "secret_id": "01J…",              // 引用加密保存的 API Key
    "system_prompt": "你是群里的翻译助手……",
    "tools": ["aether.get_history", "aether.search"],
    "temperature": 0.3
  }
}
```

- 流式输出（SSE）转成同样的 `run.delta`，所以 UI 和 ACP Agent 完全一致；
- 工具调用只开放 Aether MCP 工具（可以扩展到管理员配置的外部 MCP 服务）；
- 对话历史由 Aether 按上下文策略组装，不依赖模型服务商保存状态。

---

## 12. Bot API（第三方机器人）

类似 Telegram Bot API：

- 创建 bot 后拿到 `bot_token`；
- **接收事件**：WebSocket（`/v1/bot/ws`）或外发 Webhook（请求带 HMAC-SHA256 签名、时间戳，防重放）；
- **发送消息**：`POST /v1/bot/conversations/{id}/messages`；
- **流式输出**：`POST /v1/bot/runs` 创建运行 → `POST /v1/bot/runs/{id}/events` 推送片段或工具调用 → `POST /v1/bot/runs/{id}/complete`；
- **斜杠命令**：`PUT /v1/bot/commands` 注册，输入框里会出现命令补全；
- 提供 TypeScript 和 Rust SDK（`packages/bot-sdk`、`crates/aether-bot-sdk`）。

---

## 13. UI 表现（详见 [design-system.md](./design-system.md#6-agent-相关组件)）

- Agent 的回复**不用气泡**，而是占满宽度的卡片：头像、名字、`Agent` 标签、执行计划、工具调用行、正文（Markdown）、底部信息（耗时、用量、停止或重试按钮）。
- 运行中：正文末尾显示闪烁光标，工具调用行实时更新状态；
- 审批卡片：醒目的橙色描边，按钮直接用 ACP 给的选项；不是审批人的成员只能看到“等待 @所有者 审批”；
- 群设置 → Agent：列出已绑定的 Agent，可以配置触发方式、审批人、工作目录，查看运行历史。
