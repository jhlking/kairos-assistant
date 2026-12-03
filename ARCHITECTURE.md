# 助手架构

本文只描述**实现方式**。产品规则（草稿不是日程、不猜、不编依据、冲突由用户选等）见 [`README.md`](README.md)，每条设计的出处见 [`REFERENCES.md`](REFERENCES.md)。

---

## 1. 分层与依赖方向

助手嵌在主项目的后端分层里，不破坏原有依赖方向：

```
services/api/src/kairos/
├── domain/         纯规则，无 I/O
│   ├── draft.py       草稿字段、状态、摘要、冲突复核令牌
│   ├── conversation.py 对话、消息、回合（含 pending 状态）
│   ├── events.py / recurrence.py / conflicts.py / tasks.py / batch.py
├── application/    用例与端口
│   ├── ports.py        Clock / UnitOfWork / AssistantModel 等协议
│   └── assistant/      ★ 助手全部逻辑在这里
│       ├── conversation.py  回合编排（本文 §3）
│       ├── tools.py         工具白名单 + 否决 + 依据核对（§5）
│       ├── prompts.py       系统提示与时间上下文（§4）
│       ├── model.py         模型协议：只解码，不行动（§2）
│       ├── changes.py       改/删/请假草稿校验
│       ├── drafts.py        草稿确认与提交（§7）
│       ├── apply.py         确认后写入
│       ├── context.py       上下文窗口裁剪
│       ├── streaming.py     SSE 流式（§8）
│       ├── decisions.py     口头确认/放弃
│       ├── queries.py       只读查询
│       ├── time_check.py    JioNLP 时间交叉核对
│       ├── image_input.py   图片校验（主 application 层）
│       └── batch_tools.py / batch_commit.py / task_*  图片批量与柔性任务
├── adapters/       实现端口
│   ├── ai/mimo.py       MiMo 模型适配器（OpenAI 兼容协议）
│   ├── sqlite/          仓储、迁移、UnitOfWork
│   └── speech/edgespeak.py / weather/open_meteo.py
└── api/            薄路由 + Pydantic DTO
    ├── routes/assistant.py
    └── assistant_dto.py
```

依赖方向固定为 `api → application → domain`，`adapters → application.ports`。`scripts/check.py architecture` 是门禁：

- `domain` 不导入 `application` / `adapters` / `api` / `fastapi` / `sqlite3`
- `application` 不导入 `adapters` / `api` / `fastapi`
- 路由不直接导入 `adapters`
- 单个源文件不超过 400 行

**这一条对助手很关键**：模型适配器在 `adapters/ai/mimo.py`，它**没有仓储、没有工作单元、没有时钟**，结构上无法写任何东西。助手能不能写库，完全由 application 层决定。

---

## 2. 模型协议：只解码，不行动

```python
class AssistantModel(Protocol):
    def complete(self, messages, tools) -> ModelTurn: ...

@runtime_checkable
class StreamableModel(AssistantModel, Protocol):
    def stream_complete(self, messages, tools, on_delta) -> ModelTurn: ...
```

`ModelTurn` 只包含文本和**提议的**工具调用。`ToolCall.arguments` 在这里只做 JSON 解析，不做任何校验；无法解析的参数记进 `malformed`，交给调用方拒绝。适配器把 provider 的错误清洗成不含密钥、不含原始响应体的 `ModelError`。

模型返回什么、模型想做什么，和**系统允许发生什么**是两件事——这是整套架构的地基。

---

## 3. 一次回合的编排（核心）

`AssistantService.send()` → `_run_turn()` 是全部顺序规则所在，模块注释写得很直白：

> 模型调用发生在**两个事务之间**；读从不执行任何东西；预留但未完成的回合保持 pending，同一个 `client_message_id` 会续跑它而不是开第二个。

### 3.1 预留回合（事务 ①）

```python
request_hash = sha256("\x1f".join([content, timezone, expected_revision, image_sha256?]))
```

`_reserve()` 在写事务里：

1. 按 `(owner, conversation, client_message_id)` 找已有回合
   - `request_hash` 不同 → 409（同一个 ID 用在别的内容上）
   - `status=completed` → 直接返回存档的响应（**重放**，不重跑模型）
   - `status=pending` → 返回该回合，续跑（用户消息已经存好了）
2. `conversation.revision != expected_revision` → 409（对话进度变了，先刷新）
3. 已有一个 pending 回合 → 409（用同一个 ID 重试）
4. 否则：写用户消息 → 预留回合 → bump revision → commit

### 3.2 构造上下文

按顺序拼装：

1. `SYSTEM_PROMPT`（规则 1–11，见 `prompts.py`）
2. `turn_context(turn.created_at, timezone)` — **锚定在用户说话的时刻**，所以续跑时「明天」还是同一个日期
3. `upcoming_summary` — 接下来两周的日程摘要
4. `draft_status_note` — 卡片上的确认结果**绕过对话记录**直接注入（见 §3.5）
5. `build_context(history)` — 从新到旧裁剪，最多 24 条 / 32,000 字，裁到用户消息处对齐，且**永远保留最新那条用户消息**

图片只在这一回合附到最后一条用户消息上（`ModelMessage.image_url`），不存库、不进 `__repr__`、不进日志。

### 3.3 模型循环

```
for _round in range(MAX_MODEL_ROUNDS):        # 3
    model_turn = model.complete(...) 或 stream_complete(...)
    if not model_turn.tool_calls: break
    for call in model_turn.tool_calls:
        if used >= MAX_TURN_TOOL_CALLS: 拒绝        # 4
        elif draft exists and call is WRITE: 拒绝   # 一轮只出一份草稿
        elif draft exists and call is DECIDE: 拒绝  # 本轮草稿必须点卡片
        outcome = _execute(...)
        context.append(ModelMessage("tool", outcome_json, tool_call_id=...))
```

**拒绝也作为工具输出回传给模型**——模型能看到「为什么不行」，按原因改正后可以重试（`prompts.py`：同样的调用被拒绝两次就别再试，直接告诉用户卡在哪）。

### 3.4 `_execute()`：闸门顺序

这是所有安全规则真正落地的地方，顺序不能换：

```
IMPORT_FROM_IMAGE ? → 图片导入路径
DECIDE_TOOLS ?      → 口头确认/放弃（§7.2）
不在白名单 ?        → rejected
参数解析失败 ?      → rejected
WRITE_TOOLS:
    basis_fragments(args)          → 有依据片段吗
    fragments_problem(..., user_texts) → 每段都在原话里吗（图片回合跳过，改用图片为依据）
    time_basis_problem(fields, fragments) → 有时刻就必须摘到说出时刻那句
    veto_reason(turn.content)      → 否定/假设/引用台词？
    → 建草稿 / 改动草稿 / 任务草稿
READ_TOOLS:
    basis_phrase + basis_problem   → 查询也要核对依据
    → 查日程 / 查任务 / 查天气
```

两个细节：

- **图片回合**的依据来自图片而非用户文字，片段会自动加前缀 `来自图片：`
- 事件按 `occurrence → (event, slot)` 记本轮查到的对象，任务按 `task_id → version` 记，两套键分开，防止混淆

### 3.5 完成回合（事务 ②）

写助手消息（带 `action_results` 和 `draft_id`）→ bump revision → `turns.complete()` 存档整个 `TurnResult`。

卡片确认走的是另一条路：`draft_status_note()` 从草稿表读出确认结果，作为 system 消息注入**下一轮**对话。所以用户点卡片和用嘴说「确认保存」最终落到同一个 `DraftService.commit()`。

---

## 4. 提示词与时间锚定

`SYSTEM_PROMPT` 集中在 `prompts.py`，11 条规则覆盖：草稿不是日程、不猜、不编依据、冲突不由你决定、只读查询、天气带来源、改动范围、柔性任务、能力边界、不负责分类、图片导入。

排版要求很具体：回答三四句、每句都能直接念出口、不用标题/表格/代码块/井号星号——因为回答会被朗读出来。

`turn_context()` 解决模型自己算不对的两件事：

- 把设备时区里的「现在」和最近 14 天的日期→星期对照表**预计算**给模型（「今天/明天/后天 + 月日 + 周几」），读表比让模型推导可靠
- 用 `lunar-python` 给出当天农历、干支、时辰、节气名

相对日期始终对照用户说话时刻的那张表，续跑时保持一致。

---

## 5. 工具白名单：否决，不触发

```python
READ_TOOLS  = {query_rigid_events, query_weather, query_flexible_tasks}
WRITE_TOOLS = {create_rigid_event_draft, propose_event_change/cancel/excuse,
               create_flexible_task_draft, propose_task_change/cancel}
DECIDE_TOOLS= {confirm_draft, discard_draft}
KNOWN_TOOLS = READ_TOOLS | WRITE_TOOLS | DECIDE_TOOLS
```

### 5.1 否决规则（`tools.py`）

```python
_HYPOTHETICAL = 如果|假如|假设|比如说|举个例子|要是|万一|what if
_DENIAL       = 不要|不用|不需要|别(非「特别/差别/识别/分别/告别/别人」)|先不|暂不|取消|算了|当我没说|not now
_QUOTED       = 「…」『…』"…"'…'《…》   # 引号内先剥掉
```

`veto_reason()` 先剥引号（**引用台词不是用户在请求**），再查否定与假设。正则里对「别」做了上下文排除，避免把「特别」「区别」「别人」当否定。

改动路径用另一套 `changes.py::veto_reason()`：只否决**被否定的动作**（「别取消」「不用请假」）和假设，否则「取消会议」这条正常改动请求会被新建路径的否定规则拦掉。

### 5.2 依据核对（`tools.py`）

```python
def basis_problem(phrase, user_texts):
    needle = normalize(phrase)               # 折平空白
    return None if any(needle in normalize(t) for t in user_texts) \
           else "引用的话没有出现在用户的消息里"

def time_basis_problem(fields, fragments):
    if 草稿无时刻: return None
    if any(says_clock_time(f) for f in fragments): return None
    return "草稿里有时刻，但引用的话里没有用户说出的时刻……"
```

`says_clock_time()` 认 `14:00` / `3pm` / `两点` / `十点半` / `20分钟后` / `早八` 等中文时刻表达。多轮拼草稿时每段各自核对，`BASIS_JOINER = "……"` 拼成卡片上的依据。

查询工具也必须交 `basis_phrase`——**只读不豁免溯源**。

### 5.3 参数缺失不猜

`domain/draft.py::parse_fields()` 宽容解析：无法理解的值记为 problem 并**留空**，让助手问用户，而不是替换成一个看起来合理的默认值。整个文件里没有默认时钟时间。唯一例外 `DEFAULT_EVENT_DURATION = 1 小时`，只在**确认保存时**补，用于让日程/冲突/查询有一个实体区间。

---

## 6. 草稿模型

```python
DraftStatus = "needs_clarification" | "ready" | "committed" | "superseded" | "discarded"
DraftKind   = create | change | cancel | excuse | task_create | task_change | task_cancel | batch
DRAFT_TTL   = 24h
```

**草稿不可变**。编辑意味着新草稿 + 旧行 `superseded`，消除所有就地竞态。只有 `status` 和两个指针会动。

```python
def compute_digest(draft_id, fields, basis_phrase, kind, target, items_raw):
    content = {"draft_id":..., "fields":..., "basis":...}
    if kind != "create": content["kind"]=...; content["target"]=...
    if items_raw: content["items"]=...
    return sha256(json.dumps(content, sort_keys=True, separators=(",", ":")))
```

摘要覆盖用户当时看到的**全部内容**（含 kind 与 target，所以「这一次」和「整个系列」不能在确认时偷换）。确认请求必须带回这个 digest，`_confirmable()` 逐项校验：状态 ready、未过期、未 superseded、digest 相等。

`DraftTarget` 存下用户当时看到的**两个版本号**（`occurrence_version` / `series_version`）；确认时 `apply.py` 重新读库，任一版本变了就拒绝——确认永远不会覆盖用户没看到过的状态。

---

## 7. 确认路径：模型彻底退出

### 7.1 卡片确认

`POST /drafts/{id}/commit` → `DraftService.commit()`：

1. `Idempotency-Key` + payload 摘要 → `once()`，同键同内容重放，同键不同内容 409
2. `_confirmable()` 校验 digest / 状态 / 过期
3. 按 kind 分派：`batch` → `batch_commit`、`task_*` → `apply_task_draft`、其它 → `apply_draft`、create → `candidate_series`
4. 写库 + 审计 + `commit_draft`

**这条路径上没有模型引用**，不重新读用户句子，不重跑工具。

### 7.2 口头确认

`confirm_draft` / `discard_draft` 只认 `drafts.live()` 返回的**当前**草稿，且只对**上一轮**生成的有效（本轮生成的必须点卡片——`conversation.py` 里 `draft is not None and call.name in DECIDE_TOOLS` 被拒）。

口头确认最终调用同一个 `DraftService.commit()`，键是 `voice-{user_message_id}-{call_id}`。冲突时返回 `clarify`，把复核留在卡片上。

### 7.3 冲突复核令牌

```python
acceptance_token(digest, slots, existing_versions) = sha256(...)
```

令牌钉住**候选时段**和**所有重叠实例的当前版本**。用户决策期间只要有一条日程进入同一窗口，令牌就失配，必须重新复核。所以一次接受永远不会被应用到用户没见过的日程状态上。

冲突从不被助手解决：第一次 commit 返回 409 `CONFLICT_REVIEW_REQUIRED` + 重叠对 + 令牌；带令牌再提交才保存，重叠原样留在界面上由冲突卡片让用户选。

---

## 8. 流式

`/messages/stream` 用 SSE（W3C/WHATWG `text/event-stream`）：

1. **在请求线程里先 `_reserve()`**——这样 409/422 仍以正常 HTTP 状态码返回，不会因为流已经开始而无法报错
2. 命中重放 → 返回纯 JSON，和 `/messages` 逐字节一致
3. 否则在 worker 线程跑 `_run_turn(on_event=...)`，文本增量与工具结果进 `queue.Queue`
4. `sse_frame()` 把事件写成 `event: <type>\ndata: <json>\n\n`

流式和非流式**共用同一个 `_run_turn`**，没有第二套实现会漂移。SQLite 写事务始终在持有它的线程上，不跨网络调用持锁。

---

## 9. 多模态与安全

**图片**：`image_input.py` 校验 MIME / base64 / 解码 / 格式 / 像素 / 解压炸弹，重编码剥掉 EXIF（含 GPS），只保留内存中的 `data_url` 与 sha256（用于重放校验）。图片只在这一轮发给模型，不写库不进历史。

**图片导入**：只有用户明确要求导入（或助手问过后说「好的」）才提供 `import_from_image` schema。`plan_import()` 从模型给的多条 items 生成一张 batch 草稿，看不清的时刻留空、标为不可选（`selectable=false`），默认全选可选项，用户取消后再点「保存所选」才写入。

**密钥**：`settings.py` 从环境变量读 `MIMO_API_KEY`，只留在进程内；`assistant_configured` 为假时助手接口 503，其余功能照常。适配器错误消息不含密钥、请求体或原始响应体。

**时间交叉核对**：`time_check.py` 用 JioNLP `parse_time` 独立解析用户原句，与模型给的开始时间相差超过 30 分钟时在草稿提示里加一句警告——**只提醒不拒绝**，因为草稿确认制是最终兜底。

**回答渲染**：前端 `marked` + `DOMPurify`，脚本与链接一律剥除。

---

## 10. 数据模型（助手相关表）

见 `adapters/sqlite/migrations/002_assistant.sql` ~ `005_batch_drafts.sql`：

| 表 | 作用 |
| --- | --- |
| `conversation` | 对话，带 `revision` 乐观锁 |
| `conversation_message` | 消息序列，`action_results` / `draft_id` |
| `conversation_turn` | 回合：`client_message_id` 唯一、`request_hash`、`status`、存档 `response` |
| `draft` | 草稿：`status` / `digest` / `anchor_at` / `expires_at` / `basis_phrase` / `target` / `items_raw` |
| `occurrence_state` | 实例状态与版本（冲突令牌核对用） |
| `flexible_task` | 柔性任务与版本 |
| `idempotency` | `(owner, operation, key) → request_hash + result` |

所有写操作一个 `UnitOfWork`（`BEGIN IMMEDIATE`），仓储按聚合拆分，错误统一 `{"error":{"code","message"}}`。
