# Aether 总体架构设计

> 状态：草案 v0.1 · 2026-12
>
> 配套文档：[通信协议与同步](./protocol.md) · [Agent 接入](./agents.md) · [界面设计规范](./design-system.md)

---

## 1. 目标与范围

### 1.1 需求 → 设计对应

| 需求 | 设计要点 |
| --- | --- |
| 聊天工具，支持自部署 | 服务端为**单个二进制文件**（内嵌 Web 客户端与数据库迁移），默认 SQLite + 本地磁盘，一条 `docker run` 即可运行；规模变大后可切换到 PostgreSQL + S3 + NATS |
| 建群 | 会话分为单聊和群聊，群成员有角色（群主 / 管理员 / 成员）；支持邀请链接、回复、话题（Thread）、表情回应、@提及 |
| 接入聊天机器人（agy / Codex / Gemini 等） | Agent 是一等成员（bot 用户）。Agent 网关负责触发与权限，独立的 **Agent Runner** 通过 **ACP（Agent Client Protocol）** 驱动各家 CLI Agent，支持流式输出、工具调用卡片和人工审批 |
| 界面简洁优美，参考 iOS 设计规范 | 自建设计系统：iOS 的颜色、字体层级、材质、圆角与弹簧动画，按桌面端尺寸重新校准；窗口控件仍遵循各平台习惯 |
| 兼容 Windows / Linux / macOS | **Tauri 2** 桌面壳 + Web UI；同一套 UI 也由服务器直接提供网页版；以后可借 Tauri 2 Mobile 扩展到移动端 |

### 1.2 v1 不做（架构上预留）

- 服务器之间的联邦（Federation）：客户端可以**同时登录多个服务器**，作为替代
- 端到端加密：先做传输加密 + 存储加密，E2EE 放到 M5，见 [§7.3](#73-端到端加密e2ee的取舍)
- 语音 / 视频：预留接入自托管的 LiveKit
- 移动端：协议和 UI 布局按移动端可复用来设计

### 1.3 质量目标

| 指标 | 目标（Lite 模式，单台 2C4G） |
| --- | --- |
| 消息端到端延迟 | p99 < 200 ms（同一服务器） |
| 同时在线连接 | ≥ 5,000 WebSocket |
| 服务端空闲内存 | < 80 MB |
| 桌面安装包体积 | < 20 MB |
| 客户端冷启动到可交互 | < 1.5 s（本地缓存先出画面） |
| 断线恢复 | 不丢消息、不重复（幂等 + 增量同步） |

---

## 2. 总体架构

```mermaid
flowchart TB
  C["<b>客户端</b><br/>桌面端（Tauri 2 · Windows / macOS / Linux）<br/>网页端（由服务器直接提供）"]

  subgraph Server["aether-server（单进程 · 模块化单体）"]
    GW["API 网关<br/>HTTPS REST + WebSocket"]
    CORE["<b>聊天核心</b><br/>认证 / 设备 · 会话 / 成员<br/>消息 / 同步 / 分发 · 文件 · 搜索"]
    AG["<b>Agent 网关</b><br/>触发 · 上下文 · 调度 · 审批"]
    ADP["LLM API 适配器<br/>Bot API / Webhook"]
    MCP["Aether MCP"]
    GW --> CORE
    GW --> AG
    AG --> ADP
    AG <--> CORE
  end

  INFRA[("<b>基础设施（可替换）</b><br/>SQLite / PostgreSQL · 本地磁盘 / S3<br/>Tantivy 索引 · 进程内广播 / NATS")]

  subgraph Runners["Agent Runner（服务器旁 / 专用机器 / 内嵌在桌面端）"]
    R["aether-runner"] -->|"ACP · stdio"| AGENTS["agy · codex · gemini · claude …"]
  end

  C <-->|"HTTPS / WSS"| GW
  CORE --> INFRA
  R <-->|"WSS 主动外连"| AG
  AGENTS -.->|"MCP（按单次运行授权）"| MCP
  ADP <--> EXT["大模型 API / 第三方机器人"]
```

**核心思路：**

1. **模块化单体**。自部署用户最在意运维简单，所以服务端只有一个进程。内部按领域分模块，基础设施都隔在 trait 后面（存储 / 文件 / 消息总线 / 搜索），以后要拆分或横向扩展时不用改业务代码。
2. **Agent 与服务器分开运行**。CLI Agent 要用到代码仓库、本地凭据和沙箱，不应该跑在聊天服务器进程里。Runner 像 GitHub Actions Runner 那样**主动外连**服务器，所以可以放在服务器旁边、一台专用机器上，或者直接内嵌在用户的桌面客户端里（“带上我自己的 Agent”）。
3. **一套 UI 用于所有平台**。桌面端（Tauri）和网页端共用同一份 React 代码，平台差异收在一个很薄的桥接层里。
4. **协议类型只定义一次**。协议用 Rust 定义，自动生成 TypeScript 类型，服务端、Runner、客户端始终保持一致。

---

## 3. 技术选型

| 层 | 选型 | 理由 | 考虑过的备选 |
| --- | --- | --- | --- |
| 服务端语言 | **Rust**（tokio + axum） | 编译成单个二进制，内存占用低，适合自部署；能和 Tauri、Runner 共用协议 crate | Go：开发更快，但没法和 Tauri 共享类型 |
| 数据库 | **SQLite（WAL）** 默认，**PostgreSQL** 可选；用 `sqlx` | SQLite 零运维、备份就是一个文件；PG 用于多节点和大规模 | MySQL：社区自部署偏好 PG |
| 文件存储 | 本地目录 / S3 兼容（MinIO、R2、OSS）；用 `object_store` | 同一套接口切换后端 | — |
| 搜索 | **Tantivy + jieba 中文分词**（嵌入式） | SQLite FTS5 和 PG 全文检索对中文分词支持差 | Meilisearch：要多跑一个服务 |
| 消息总线 | 单节点用进程内 `tokio::broadcast`，多节点用 **NATS** | Lite 模式不增加依赖 | Redis Pub/Sub：也可以接入 |
| 桌面端 | **Tauri 2** | 三个平台体积小（约 10 MB），可以用 Rust 调原生能力；UI 能直接当网页版用 | Electron：体积和内存是数倍；Flutter：自带 Cupertino 组件，但桌面端的富文本、Markdown、文本选择和 IME 偏弱，而且 Flutter Web 是用 canvas 渲染的，不适合做网页版 |
| UI | **React 19 + TypeScript + Vite** | 生态成熟：虚拟列表、Markdown、代码高亮、Mermaid 都有现成方案 | SolidJS：性能更好，但生态较小 |
| 样式 / 组件 | CSS 变量设计 Token + **Tailwind CSS v4** + **Radix UI**（无样式、无障碍的基础组件） | 外观完全自定（iOS 风格），交互的可访问性由 Radix 保证 | — |
| 动画 | Motion（弹簧动画） | 接近 iOS 的弹簧曲线 | CSS transition |
| 富文本渲染 | remark / rehype + **Shiki** + KaTeX + Mermaid，**严格清洗**（rehype-sanitize） | Agent 输出以 Markdown 和代码为主 | — |
| 客户端本地库 | 桌面：SQLite（rusqlite，通过 Tauri command 调用）；网页：SQLite-WASM + OPFS | 两端同一份表结构和 SQL | IndexedDB：查询能力弱 |
| 通信协议 | HTTPS REST（OpenAPI，由 `utoipa` 生成）+ WebSocket（JSON 信封） | 好调试，生态通用；以后可以换成 MessagePack | gRPC：浏览器不方便用 |
| 类型共享 | Rust → TS（`specta` / `ts-rs`） | 只有一份类型定义 | — |
| Agent 协议 | **ACP**（stdio 上的 JSON-RPC）+ **MCP**（Agent 回调 Aether） | 一个适配器就覆盖 agy、Gemini CLI、Codex、Claude Code 等 | 给每家 CLI 单独写解析器（作为兜底方案保留） |
| 认证 | Argon2id 密码 + 短期 JWT + 按设备发放的 Refresh Token；可选 OIDC（企业 SSO） | 自部署常见需求 | — |

> **为什么不直接基于 Matrix？** Matrix 已经有自部署、群组、机器人和 E2EE，但协议很重；而 Aether 的核心场景是 Agent 的**流式输出、工具调用卡片、审批交互**，在 Matrix 上都要靠大量自定义事件来实现，体验也受限。所以选择自研轻量协议，以后可以单独做一个 Matrix 桥接。

---

## 4. 服务端设计

### 4.1 模块划分

```
aether-server
├── api/          # axum 路由：REST + WebSocket 握手、限流、鉴权中间件
├── auth/         # 注册（邀请码）、登录、设备会话、OIDC
├── conv/         # 会话、成员、角色、邀请
├── msg/          # 消息写入、编辑 / 撤回、回应、已读；全局版本号分配
├── sync/         # 增量同步、历史分页
├── realtime/     # 连接注册表、在线状态、输入中、广播到连接
├── file/         # 上传（可断点续传）、缩略图、签名下载 URL
├── search/       # Tantivy 索引、权限过滤
├── agent/        # Agent 注册、绑定、触发、运行状态机、Runner 连接、LLM API 适配器、Bot API
├── mcp/          # 给 Agent 用的 MCP 服务（按单次运行授权）
├── admin/        # 用户管理、服务器设置、审计日志
└── infra/        # trait：Store / BlobStore / Bus / SearchIndex 及各自实现
```

基础设施抽象：

```rust
trait Store      { /* 事务、仓储方法；SqliteStore / PgStore */ }
trait BlobStore  { async fn put(..); async fn get(..); async fn presign(..); }
trait Bus        { async fn publish(topic, ev); fn subscribe(topic) -> Stream; }
trait SearchIndex{ async fn index(msg); async fn query(q, allowed_convs); }
```

### 4.2 两种部署形态

| | **Lite**（默认） | **Standard** |
| --- | --- | --- |
| 适用规模 | 约 1–500 人 | 500 人以上，或需要高可用 |
| 进程 | 1 个 `aether-server` | N 个 `aether-server` + 负载均衡 |
| 数据库 | SQLite（WAL） | PostgreSQL |
| 文件 | 本地目录 | S3 / MinIO |
| 总线 | 进程内 | NATS |
| 搜索 | 本地 Tantivy | 单独一个索引节点（Tantivy），或换 Meilisearch |

Lite 可以通过 `aether-server migrate --to postgres` 迁移到 Standard。

### 4.3 数据模型

```mermaid
erDiagram
  users ||--o{ devices : has
  users ||--o{ members : joins
  conversations ||--o{ members : has
  conversations ||--o{ messages : contains
  messages ||--o{ reactions : has
  messages }o--o{ attachments : references
  users ||--o| agents : "is (kind=agent)"
  agents ||--o{ agent_bindings : "bound to"
  conversations ||--o{ agent_bindings : has
  agents ||--o{ agent_runs : executes
  agent_runs ||--o{ agent_run_events : emits
  runners ||--o{ agent_runs : hosts

  users {
    ulid id PK
    text username UK
    text display_name
    text avatar_key
    enum kind "human | agent | bot"
    enum role "admin | user"
    ts created_at
  }
  devices {
    ulid id PK
    ulid user_id FK
    text name
    text platform
    bytes refresh_hash
    ts last_seen
  }
  conversations {
    ulid id PK
    enum type "dm | group"
    text title
    text avatar_key
    json settings
    i64 last_seq
    i64 updated_ver
  }
  members {
    ulid conv_id PK
    ulid user_id PK
    enum role "owner | admin | member"
    i64 last_read_seq
    enum notify "all | mentions | none"
    i64 updated_ver
  }
  messages {
    ulid id PK
    ulid conv_id FK
    i64 seq
    ulid sender_id
    text client_msg_id
    enum kind
    json content
    ulid reply_to
    ulid thread_root
    ulid run_id
    i64 updated_ver
    ts edited_at
    ts deleted_at
  }
  reactions {
    ulid message_id PK
    ulid user_id PK
    text emoji PK
  }
  attachments {
    ulid id PK
    ulid uploader
    text blob_key
    text mime
    i64 size
    bytes sha256
    json meta
  }
  agents {
    ulid user_id PK
    ulid owner_id
    enum adapter "acp | cli | llm_api | webhook"
    json config
    json runner_selector
    enum visibility "private | server"
  }
  agent_bindings {
    ulid conv_id PK
    ulid agent_id PK
    enum trigger "mention | always | command"
    json context_policy
    json approval_policy
    json workspace
  }
  agent_runs {
    ulid id PK
    ulid agent_id
    ulid conv_id
    ulid trigger_msg
    ulid reply_msg
    enum status
    text acp_session_id
    ulid runner_id
    json usage
    ts started_at
    ts ended_at
  }
  agent_run_events {
    ulid run_id PK
    i32 idx PK
    text type
    json payload
  }
  runners {
    ulid id PK
    ulid owner_id
    text name
    bytes token_hash
    json labels
    json capabilities
    ts last_heartbeat
  }
```

要点：

- **ID 一律用 ULID**：按时间排序，客户端可以离线生成（`client_msg_id`），方便去重。
- **`messages.seq`**：每个会话内单调递增、不留空洞，决定消息顺序，也用来补齐缺失区间。唯一约束 `(conv_id, seq)` 和 `(sender_id, client_msg_id)`，后者用于发送幂等。
- **`updated_ver`**：服务器范围的全局单调版本号。任何“需要同步给客户端的变化”都会盖上一个版本号，增量同步就靠它，详见 [protocol.md](./protocol.md#3-增量同步)。
- **消息 `kind`**：`text` / `rich`（Markdown）/ `media` / `file` / `system` / `agent_run`（内容由运行事件填充）/ `card`（交互卡片，例如审批）。客户端遇到不认识的 `kind`，显示“请升级客户端查看此消息”。
- **软删除**：撤回只清空内容并设置 `deleted_at`，保证 seq 连续。
- 另外还有：`invites`（邀请码 / 链接）、`audit_log`（管理操作和 Agent 审批记录）、`secrets`（服务端保存的 LLM API Key，加密存储）。

### 4.4 发送消息的流程

```mermaid
sequenceDiagram
  autonumber
  participant C as 客户端
  participant S as aether-server
  participant DB as 数据库
  participant B as 总线
  participant O as 其他成员连接
  C->>C: 生成 client_msg_id，写入本地发件箱，立即显示（发送中）
  C->>S: ws req message.send {conv_id, client_msg_id, content}
  S->>S: 鉴权：是成员？被禁言？限流
  S->>DB: BEGIN；按 (sender, client_msg_id) 去重
  S->>DB: ver = next_ver()；seq = ++conv.last_seq；INSERT message
  S->>DB: COMMIT
  S-->>C: ws res {id, seq, ver}（发送成功）
  S->>B: publish conv:{id} message.new
  B->>O: 推送给在线成员的所有设备
  S->>S: 异步：建索引、通知、Agent 触发检查
```

### 4.5 实时分发

- 每个节点维护**连接注册表** `user_id → [connection]`。
- 消息写入后发布到 `conv.{id}` 主题，订阅它的节点再按成员列表推送到本节点上的连接。大群会做批量合并，避免逐条推送带来的消息风暴。
- **临时事件**（输入中、在线状态、Agent 流式片段 `run.delta`）只走总线，不写库，也不分配版本号。
- 慢消费者：每个连接的发送队列有上限，溢出就断开，客户端重连后用增量同步补齐。

### 4.6 文件

1. `POST /v1/files` 申请上传（附带 sha256，用于秒传去重）→ 返回上传地址（本地后端用 tus 断点续传协议，S3 后端用预签名的分片上传）。
2. 上传完成后，服务端异步生成缩略图 / 视频封面（`image` crate；视频用可选的 ffmpeg）。
3. 消息 `content` 里只引用 `attachment_id`；下载时由服务端检查权限，再签发短期 URL。
4. 设置项：单文件大小上限、每个用户的配额、保留天数。

### 4.7 搜索

- 新消息异步写入 Tantivy。字段：`conv_id`、`sender_id`、`text`（jieba 分词）、`ts`、`kind`。
- 查询时一定带上 `conv_id IN (该用户当前加入的会话)` 过滤，**权限判断在查询阶段完成**，不在结果出来后再过滤。
- 撤回或编辑消息时同步更新索引。

### 4.8 通知

- 桌面端在线时，由客户端根据规则（@我、关键词、免打扰设置）调用系统通知，**不需要推送网关**。
- 未读数：`conv.last_seq - member.last_read_seq`（不计自己发的消息，由服务端算好返回）。
- 以后做移动端时，再提供一个可选的“推送中继”（类似 Matrix Sygnal），由自部署服务器把通知转发到 APNs / FCM；也支持 UnifiedPush。

---

## 5. 客户端设计

### 5.1 分层

```mermaid
flowchart TB
  UI["UI 层 · React 组件<br/>packages/ui 设计系统"]
  VM["状态 / 视图模型<br/>Zustand（界面状态）+ 本地库实时查询"]
  CORE["client-core（TypeScript）<br/>连接管理 · 同步引擎 · 发件箱 · 缓存 · 多服务器账户"]
  BR["平台桥接接口 Platform"]
  TAURI["Tauri（Rust）<br/>SQLite · 系统钥匙串 · 通知 · 托盘 · 自动更新 · 深链接 · 内嵌 Runner"]
  WEB["Web 实现<br/>SQLite-WASM/OPFS · Notification API · Service Worker"]
  UI --> VM --> CORE --> BR
  BR --> TAURI
  BR --> WEB
```

- **本地库是界面的唯一数据源**：同步引擎把服务器数据写进本地 SQLite，UI 订阅本地查询结果。离线时照常浏览历史，可以发消息（进入发件箱），启动时先渲染本地数据，再后台补齐。
- **多服务器账户**：左侧是服务器切换栏（类似 Discord），每个服务器账户有独立的本地数据库文件和连接，互不影响。
- **凭据存储**：Refresh Token 存在系统钥匙串里（macOS Keychain、Windows 凭据管理器、Linux Secret Service，用 `keyring` crate 访问），不写进本地数据库。
- **消息列表**：虚拟列表（TanStack Virtual），双向加载，滚动位置锚定（加载历史时画面不跳），流式输出时自动吸附到底部。

### 5.2 平台适配

| | Windows | macOS | Linux |
| --- | --- | --- | --- |
| WebView | WebView2（Chromium） | WKWebView | WebKitGTK |
| 窗口 | 自绘标题栏，右侧放最小化 / 最大化 / 关闭；需要处理 Snap Layouts | 透明标题栏，红黄绿按钮嵌在侧栏里 | 客户端自绘窗口装饰；尊重 GNOME / KDE 的按钮布局设置 |
| 材质 | Win11 Mica / Acrylic；Win10 退回纯色 | NSVisualEffectView 毛玻璃效果 | 纯色（合成器支持时可用半透明） |
| 字体 | Inter + 微软雅黑 UI | 系统字体（SF Pro）+ 苹方 | Inter + Noto Sans CJK SC |
| 快捷键 | Ctrl | ⌘ | Ctrl |
| 菜单 | 窗口内菜单 | 系统顶部菜单栏 | 窗口内菜单 |
| 安装包 | MSI / NSIS，签名 | DMG，签名 + 公证 | AppImage / deb / rpm / Flatpak |
| 自动更新 | `tauri-plugin-updater`（签名校验，更新源可自己托管） | 同左 | 同左（Flatpak 走商店） |
| 角标 | 任务栏叠加图标 | Dock 角标 | 托盘图标 + libunity（如可用） |

**WebKitGTK 风险**：它的性能和新 CSS 特性普遍落后于另外两个平台。所以：设计系统只用三个引擎都支持的 CSS；CI 里在三个平台上跑 Playwright 截图回归；长列表一律虚拟化。

### 5.3 客户端与服务器的版本协商

服务器在握手时下发 `server_version`、`min_client_version` 和 `capabilities`（功能开关）。客户端按功能开关显示或隐藏对应功能；版本低于最低要求时提示升级。因为自部署服务器可能长期不升级，**客户端必须向后兼容至少 2 个服务端大版本**。

---

## 6. Agent 体系（概要）

详细设计见 **[agents.md](./agents.md)**。

| 接入方式 | 适用对象 | 运行在哪里 | 能力 |
| --- | --- | --- | --- |
| **ACP 适配器**（主力） | agy（`agy acp`）、Gemini CLI、Codex（`codex-acp`）、Claude Code（`claude-code-acp`），以及 ACP 生态里的其他 Agent | Runner | 流式输出、工具调用、执行计划、**人工审批**、取消、会话续接 |
| **CLI 无头适配器**（兜底） | 只支持 `-p` / `exec --json` 的 CLI | Runner | 流式输出、工具调用日志；没有交互式审批 |
| **LLM API 适配器** | 直接调用 OpenAI / Gemini / Anthropic / 兼容 OpenAI 接口的模型 | 服务器内部 | 纯对话机器人（翻译、总结、问答） |
| **Bot API / Webhook** | 第三方或自写机器人 | 任何地方 | 类似 Telegram Bot API：收发消息、斜杠命令、流式更新 |

关键机制：Agent 作为群成员，被 **@提及** 后触发 → Agent 网关组装上下文、选择 Runner → Runner 通过 ACP 驱动 Agent → 输出实时流回聊天 → 危险操作变成群里的**审批卡片**，由授权的成员点击批准 → 运行结束，结果保存到消息里。Agent 还能通过 Aether MCP **按需**读取更多聊天记录或上传文件，权限限定在本次运行。

---

## 7. 安全

### 7.1 基础

- 强制 TLS（部署模板里用 Caddy 自动申请证书）；HSTS。
- 密码用 Argon2id；登录失败按次数退避；可选 TOTP 两步验证。
- Access Token 有效期 15 分钟；Refresh Token 每次使用都会轮换，一旦发现旧 Token 被重复使用，就吊销该设备的整条 Token 链。
- 注册策略：开放 / 仅限邀请码（默认）/ 仅限 OIDC。
- 全局限流和按用户限流（`tower-governor`）；上传文件校验类型并限制大小。
- 数据库和文件可选静态加密（文件用 AES-GCM 加密，主密钥来自环境变量或 KMS）。

### 7.2 Agent 带来的新风险

| 风险 | 对策 |
| --- | --- |
| **提示注入**：群里任何人（或抓取到的网页内容）都可能诱导 Agent 执行危险操作 | 危险工具调用必须人工审批；审批人由绑定策略决定（默认是 Agent 所有者）；Runner 在沙箱里运行；每个会话一个独立的工作目录 |
| Agent 输出带有恶意 HTML / 链接 | Markdown 严格清洗；Tauri 设置 CSP；链接用外部浏览器打开，并提示真实地址 |
| 越权读取聊天记录 | MCP Token 只在本次运行有效，只能访问当前会话，运行结束立即失效 |
| 凭据泄露 | CLI Agent 的登录凭据**只放在 Runner 所在机器**，不经过服务器；服务器上的 LLM Key 加密存储，日志里脱敏 |
| 多个 Agent 互相触发形成死循环 | Agent 默认不响应其他 Agent 的消息（除非被明确 @）；调用链深度 ≤ 3；每个会话限制并发和频率 |
| 无法追溯 | 所有工具调用和审批决定都写入 `agent_run_events` 和审计日志 |

### 7.3 端到端加密（E2EE）的取舍

E2EE 和“服务器上的 Agent 能读消息”天然冲突。规划如下：

- v1：TLS + 静态加密，管理员在技术上能看到数据（自部署场景下，管理员通常就是你自己或你的团队）。
- M5：对**只有人类成员**的会话提供可选 E2EE（MLS，RFC 9420，用 `openmls`）。Agent 如果要加入 E2EE 会话，必须是**运行在成员自己设备上的内嵌 Runner**，并以独立 MLS 成员的身份持有密钥；这种情况下服务器端的 LLM 适配器不可用。

---

## 8. 部署与运维

### 8.1 Lite：一条命令

```bash
docker run -d --name aether -p 8080:8080 -v aether-data:/data ghcr.io/<you>/aether-server:latest
```

或者直接运行二进制：`aether-server init && aether-server serve`。`init` 会生成配置文件和第一个管理员的邀请码。

### 8.2 Standard：docker compose

```yaml
services:
  caddy:    { image: caddy:2, ports: ["80:80", "443:443"], volumes: ["./Caddyfile:/etc/caddy/Caddyfile", "caddy:/data"] }
  aether:   { image: ghcr.io/<you>/aether-server:latest, env_file: .env, depends_on: [postgres, minio, nats], deploy: { replicas: 2 } }
  postgres: { image: postgres:17, volumes: ["pg:/var/lib/postgresql/data"] }
  minio:    { image: minio/minio, command: server /data, volumes: ["minio:/data"] }
  nats:     { image: nats:2 }
  runner:   { image: ghcr.io/<you>/aether-runner:latest, env_file: runner.env, volumes: ["workspaces:/workspaces"] }  # 可选
volumes: { caddy: {}, pg: {}, minio: {}, workspaces: {} }
```

### 8.3 配置（`aether.toml`，所有项都可以用环境变量 `AETHER__SECTION__KEY` 覆盖）

```toml
[server]
public_url = "https://chat.example.com"
listen     = "0.0.0.0:8080"

[storage]
database = "sqlite:///data/aether.db"      # 或 postgres://...
blobs    = "file:///data/blobs"            # 或 s3://bucket?endpoint=...

[auth]
registration = "invite"                    # open | invite | oidc
# [auth.oidc] issuer = "..." client_id = "..."

[limits]
max_upload_mb = 100
max_group_members = 2000

[agents]
allow_user_agents = true                   # 普通用户能否创建自己的 Agent
allow_external_runners = true
```

### 8.4 运维

- **数据库迁移**：启动时自动执行（`sqlx migrate`），带版本锁；**升级前自动备份**（SQLite 用 online backup API）。
- **备份**：`aether-server backup --out backup.tar.zst`（数据库 + 文件 + 配置）；也可以直接用 `pg_dump` 加 S3 版本控制。
- **可观测性**：`tracing` 结构化日志（JSON），`/metrics` 提供 Prometheus 指标（连接数、消息 QPS、Agent 运行时长和失败率），可选 OpenTelemetry。
- **健康检查**：`/healthz`（进程存活）、`/readyz`（数据库、总线可用）。

---

## 9. 仓库结构（Monorepo）

```
aether/
├── Cargo.toml                 # Rust workspace
├── package.json               # pnpm workspace
├── crates/
│   ├── aether-proto/          # 协议类型（serde），导出 TS 类型
│   ├── aether-server/         # 服务端二进制
│   ├── aether-store/          # 存储层（SQLite / PG，sqlx 迁移脚本）
│   ├── aether-runner/         # Agent Runner 二进制（也作为库被桌面端内嵌）
│   ├── aether-acp/            # ACP 客户端封装（基于官方 Rust SDK）
│   └── aether-bot-sdk/        # Rust Bot SDK
├── apps/
│   ├── desktop/               # Tauri 2 壳（src-tauri/）
│   └── web/                   # React 应用（桌面端和网页端共用）
├── packages/
│   ├── ui/                    # iOS 风格设计系统（Token + 组件）
│   ├── client-core/           # 同步引擎、发件箱、平台桥接接口
│   ├── proto-ts/              # 由 aether-proto 生成的 TS 类型
│   └── bot-sdk/               # TypeScript Bot SDK
├── deploy/                    # Dockerfile、compose、Caddyfile、systemd 配置
└── docs/
```

CI（GitHub Actions）：Rust 测试（SQLite 和 PG 两套矩阵）→ TS 类型检查 / 单元测试 → 在三个平台上构建 Tauri 并跑 Playwright 端到端测试 → 发布签名安装包和多架构 Docker 镜像（amd64 / arm64）。

---

## 10. 路线图

| 里程碑 | 内容 | 验收 |
| --- | --- | --- |
| **M0 骨架** | monorepo、proto、认证、单聊文字、WS 同步、Tauri 壳、设计 Token | 两台桌面端能互发消息，断网重连后不丢消息 |
| **M1 聊天完整度** | 群聊、角色、邀请链接、回复 / 话题、表情回应、文件 / 图片、搜索、通知、三平台安装包 | 内部团队可以日常使用 |
| **M2 机器人 v1** | Agent 网关、LLM API 适配器、Bot API / Webhook、斜杠命令、流式消息 UI | 群里 @一个 GPT / Gemini 机器人，能流式回复 |
| **M3 编码 Agent** | Runner + ACP 适配器（agy / Codex / Gemini CLI / Claude Code）、工具调用卡片、审批、工作目录、桌面内嵌 Runner | 群里 @codex 修复仓库里的一个 bug，全过程可见、可审批 |
| **M4 规模与运维** | PostgreSQL / S3 / NATS、管理后台、备份 / 迁移、自动更新、OIDC | 能多节点部署，完成升级演练 |
| **M5 扩展** | E2EE（MLS）、移动端（Tauri Mobile）、语音视频（LiveKit）、Matrix 桥接 | — |

---

## 11. 待决问题与风险

1. **各家 CLI Agent 的接入方式变化很快**。比如 agy 在 2026 年 11 月才加入原生 ACP，Claude Code 目前仍靠适配器。对策：Agent 的启动命令全部**写在配置里**，Aether 代码只依赖 ACP 协议本身；同时保留 CLI 无头适配器兜底。
2. **服务条款**：把个人订阅的 CLI Agent 共享给整个群使用，可能违反厂商的服务条款，部署者需要自己确认。产品上把“个人 Agent（只有所有者能触发）”设为默认，“共享 Agent”需要管理员明确开启，并建议使用 API Key 计费。
3. **WebKitGTK 的兼容性和性能**需要尽早在 Linux 上验证（M0 就要上 CI）。
4. **全局版本号的写入串行化**会限制写入吞吐上限（自部署规模下够用，大约千级 TPS）；如果以后要支持超大规模，需要改成按会话分片同步。
5. 需要确认：是否需要“频道”（类似 Slack 的公开频道，可以自由加入）？目前模型里用 `group` + 公开设置就能覆盖。
