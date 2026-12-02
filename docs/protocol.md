# 通信协议与同步

> 返回 [总体架构](./ARCHITECTURE.md)

Aether 客户端和服务器之间有两条通道：

- **HTTPS REST**（`/v1/...`）：登录、资源的增删改查、文件上传、历史分页。接口文档由 OpenAPI 自动生成。
- **WebSocket**（`/v1/ws`）：实时事件、低延迟请求（发消息、标记已读、输入中）。

所有类型在 `crates/aether-proto` 里定义一次，自动生成 TypeScript 类型。

---

## 1. 标识与序号

| 名称 | 类型 | 作用域 | 用途 |
| --- | --- | --- | --- |
| `id` | ULID | 全局 | 所有实体的主键，大致按时间排序 |
| `client_msg_id` | ULID | 发送者 | 客户端生成，用于发送**幂等**和乐观更新的对应 |
| `seq` | i64 | 每个会话 | 会话内消息顺序，**连续不留空洞**，用来发现和补齐缺失区间 |
| `ver` | i64 | 整个服务器 | 全局单调版本号，凡是需要同步给客户端的变化都会带上它，作为**增量同步的游标** |

### 版本号的分配

```sql
-- 与业务写入在同一个事务里执行
UPDATE counters SET v = v + 1 WHERE name = 'ver' RETURNING v;
```

这一行计数器的行锁会一直持有到事务提交，所以**版本号的顺序就是提交可见的顺序**。客户端用 `ver > cursor` 拉取时，不会漏掉一个“晚提交的小版本号”。（PostgreSQL 的 `SEQUENCE` 没有这个保证，所以不用它。）代价是所有写入会被串行化，但自部署规模下（约千级 TPS）完全够用。

---

## 2. WebSocket 连接

### 2.1 生命周期

```mermaid
sequenceDiagram
  participant C as 客户端
  participant S as 服务器
  C->>S: GET /v1/ws (Upgrade)
  C->>S: {"t":"auth","token":"<access_token>","device_id":"…"}
  S-->>C: {"t":"hello","server_version":"1.4.0","min_client_version":"1.2.0","capabilities":[…],"heartbeat_ms":25000}
  C->>S: {"t":"req","id":1,"op":"sync","d":{"since_ver":10233}}
  S-->>C: {"t":"res","id":1,"ok":true,"d":{…变更…,"ver":10301}}
  loop 在线期间
    S-->>C: {"t":"evt","ver":10302,"type":"message.new","d":{…}}
    C->>S: {"t":"ping"} / S-->>C: {"t":"pong"}
  end
```

- Token 放在**第一帧**里发送，而不是写在 URL 上，避免被访问日志记录。
- Access Token 快过期时，客户端用 REST 刷新，再发一个新的 `auth` 帧续期，连接不用断开。
- 断线后按指数退避重连（0.5 s → 30 s，带随机抖动），重连成功后自动执行 `sync`。

### 2.2 帧格式

| `t` | 方向 | 说明 |
| --- | --- | --- |
| `auth` | C→S | 鉴权，必须是第一帧 |
| `hello` | S→C | 服务器信息与能力 |
| `req` / `res` | C→S / S→C | 请求与响应，用 `id` 对应；`res.ok=false` 时带 `err: {code, message, retry_after?}` |
| `evt` | S→C | **持久事件**，带 `ver`，客户端收到后推进同步游标 |
| `eph` | 双向 | **临时事件**（输入中、在线状态、`run.delta`），不带 `ver`，丢了也没关系 |
| `ping` / `pong` | 双向 | 心跳 |

### 2.3 主要操作（`req.op`）

| op | 说明 |
| --- | --- |
| `sync` | 增量同步（见 §3） |
| `message.send` | 发送消息（幂等） |
| `message.edit` / `message.delete` | 编辑 / 撤回 |
| `reaction.toggle` | 添加或取消表情回应 |
| `read.mark` | 标记已读到某个 `seq` |
| `typing` | 发一个临时事件：正在输入 |
| `run.respond` | 回复 Agent 的审批请求或补充输入（见 [agents.md](./agents.md)） |
| `run.cancel` | 停止 Agent 运行 |

### 2.4 持久事件类型（`evt.type`）

`message.new` · `message.updated`（编辑、撤回、Agent 运行结束后的定稿）· `reaction.updated` · `conversation.updated` · `member.joined` / `member.left` / `member.updated` · `read.updated`（同一用户其他设备的已读位置）· `run.status`（Agent 运行状态变化）

### 2.5 临时事件类型（`eph.type`）

`typing` · `presence` · `run.delta`（Agent 流式文本片段）· `run.tool`（工具调用进度）

---

## 3. 增量同步

同步分两层，避免大群里“每条消息给每个成员写一行”造成的写放大：

1. **会话层**（便宜，靠 `ver` 游标）：哪些会话发生了变化，最新 `seq` 是多少，未读数和最后一条消息预览是什么，我的成员状态（加入、退出、角色、免打扰、已读位置）有没有变。
2. **消息层**（按需拉取，靠 `seq` 区间）：客户端自己判断本地缺了哪些 `seq`，再去拉。

### 3.1 `sync` 请求与响应

```jsonc
// req
{ "op": "sync", "d": { "since_ver": 10233 } }

// res
{
  "ver": 10301,                       // 新游标
  "conversations": [                  // updated_ver > since_ver 并且我是成员
    { "id": "01J…", "type": "group", "title": "后端组", "last_seq": 8812,
      "unread": 3, "mentions": 1, "last_message": { /* 预览 */ }, "my_member": { /* 角色、已读、免打扰 */ } }
  ],
  "removed_conversations": ["01H…"],  // 我被移出或会话被删除
  "has_more": false                   // 变更太多时分页返回
}
```

### 3.2 客户端补齐消息

```
对每个发生变化的会话：
  local_max = 本地已有的最大 seq
  如果 server.last_seq > local_max：
    如果这个会话正在打开或被置顶 → 立即拉取 (local_max, last_seq]
    否则 → 只更新预览和未读数，等用户打开时再拉
```

```
GET /v1/conversations/{id}/messages?after_seq=8790&limit=100
GET /v1/conversations/{id}/messages?before_seq=8000&limit=50     # 向上翻历史
GET /v1/conversations/{id}/messages?changed_since_ver=10233       # 本地已缓存区间内被编辑或撤回的消息
```

### 3.3 游标太旧

如果 `since_ver` 早于服务器保留的变更窗口（默认 30 天），或者客户端是第一次登录，服务器返回 `resync_required`。客户端随后重新拉取会话列表（分页），每个会话只拉最新一页消息，旧的本地缓存标记为“待校验”。

### 3.4 在线时的实时推送

在线时，服务器直接推送 `evt`（带完整消息体），客户端：

1. 如果 `evt.seq == local_max + 1`，直接写入本地库；
2. 如果出现空洞，先缓存这个事件，再用 `after_seq` 补齐；
3. 推进游标 `cursor = max(cursor, evt.ver)`。

---

## 4. 发送消息与发件箱

```
状态：pending → sending → sent(seq) ／ failed(可重试)
```

- 发送时立即写入本地发件箱并显示（灰色时间戳或转圈图标）。
- 重发时使用**同一个 `client_msg_id`**，服务器检查 `(sender_id, client_msg_id)` 唯一约束：已经存在就直接返回原来的 `seq`，**不会重复**。
- 收到 `res` 后，把乐观显示的那条消息替换成正式消息（这时有了 `seq`），从发件箱删除。
- 发件箱按会话**串行**发送，保证同一个人发的消息顺序不乱。
- 带附件的消息：先上传附件（可断点续传），拿到 `attachment_id` 后再进入 `sending` 状态。

---

## 5. 消息内容格式

```jsonc
// kind = "text"
{ "text": "晚上一起吃饭？", "mentions": [{ "user_id": "01J…", "range": [0, 3] }] }

// kind = "rich"（Markdown，Agent 输出和长文本用）
{ "markdown": "## 结论\n- 已修复 …", "mentions": [] }

// kind = "media" / "file"
{ "attachments": [{ "id": "01J…", "name": "log.txt", "mime": "text/plain", "size": 2048 }], "caption": "…" }

// kind = "agent_run"（由 Agent 网关创建，运行中通过事件逐步填充）
{ "run_id": "01J…", "status": "running", "markdown": "…最终输出…", "summary": { "tools": 7, "duration_ms": 48000, "usage": { … } } }

// kind = "card"（交互卡片，比如审批）
{ "card": "approval", "run_id": "01J…", "request_id": "…", "title": "允许执行命令？", "detail": "npm test", "options": [ … ], "allowed_responders": ["01J…"] }
```

公共字段：`reply_to`（引用回复）、`thread_root`（话题）、`edited_at`、`deleted_at`。

---

## 6. 主要 REST 接口

```
POST   /v1/auth/register              # 注册（可带邀请码）
POST   /v1/auth/login                 # → access_token, refresh_token, device_id
POST   /v1/auth/refresh               # 轮换 refresh_token
POST   /v1/auth/logout                # 吊销当前设备
GET    /v1/me / PATCH /v1/me
GET    /v1/devices / DELETE /v1/devices/{id}

GET    /v1/conversations              # 分页
POST   /v1/conversations              # 创建单聊或群聊
GET    /v1/conversations/{id}  / PATCH / DELETE
POST   /v1/conversations/{id}/members         # 拉人
DELETE /v1/conversations/{id}/members/{uid}   # 踢人或退群
PATCH  /v1/conversations/{id}/members/{uid}   # 改角色、禁言
POST   /v1/conversations/{id}/invites         # 生成邀请链接
POST   /v1/invites/{code}/accept
GET    /v1/conversations/{id}/messages        # after_seq / before_seq / changed_since_ver

POST   /v1/files                      # 申请上传 → upload_url / tus 端点
GET    /v1/files/{id}                 # 鉴权后 302 跳到签名地址
GET    /v1/search?q=&conv_id=&from=&before=

GET    /v1/agents / POST /v1/agents   # 创建 Agent（见 agents.md）
POST   /v1/conversations/{id}/agents  # 把 Agent 绑定到会话
GET    /v1/runs/{id}                  # 运行详情和事件
GET    /v1/runners / POST /v1/runners # 注册 Runner → runner token

/v1/admin/...                         # 管理后台
/v1/bot/...                           # Bot API（用 bot token 鉴权）
```

---

## 7. 错误码与限流

| code | 说明 | 客户端处理 |
| --- | --- | --- |
| `unauthorized` | Token 无效或过期 | 刷新后重试；刷新也失败就退回登录页 |
| `forbidden` | 没有权限 | 提示用户 |
| `not_found` | 资源不存在 | — |
| `rate_limited` | 请求太频繁 | 按 `retry_after` 等待后重试 |
| `conflict` | 幂等冲突，或版本冲突（编辑时） | 以服务器返回的数据为准 |
| `resync_required` | 同步游标太旧 | 执行全量重同步 |
| `client_outdated` | 客户端版本太低 | 引导升级 |

---

## 8. 版本演进

- URL 带大版本号（`/v1`）。同一个大版本内**只做增量修改**：新增字段、新增 `kind` 或事件类型都可以，客户端必须忽略不认识的字段。
- 新功能用 `capabilities` 功能开关下发，客户端检测到才启用。
- 破坏性变更走 `/v2`，服务器在一段时间内同时支持两个版本。
