<div align="center">

# Kairos Assistant

**一个只会出草稿、不会替你决定的日程助手。**

你说一句话，它整理成一份可核对的草稿；它不猜时间、不编依据、不替你选冲突，也不会在你点确认之前写进日程。

[![Live Demo](https://img.shields.io/badge/▶_在线体验-Kairos_Assistant-4A6B4A?style=for-the-badge&labelColor=2E3B2E)](https://jhlking.github.io/kairos-assistant/demo/kairos-assistant-demo.html)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![mypy](https://img.shields.io/badge/mypy-strict-2A6DB2)](https://mypy.readthedocs.io/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<img src="demo/assets/01-hero-scene.jpg" alt="Kairos Assistant — 田园四时场景中的助手入口" width="860">

<p align="center"><sub>助手住在场景一角的小屋里——不占屏幕中心，被唤起时才进入注意的边缘。</sub></p>

</div>

---

> **本仓库是什么**：KairosTide「田园四时」项目中助手子系统的设计与架构文档。助手从主项目中抽取成一个可独立理解、可独立复用的模块——本文讲清楚它**为什么这样设计**、**独特在哪**、**技术上怎么实现**。每一条设计决策都可在 [`REFERENCES.md`](REFERENCES.md) 查到出处，实现细节见 [`ARCHITECTURE.md`](ARCHITECTURE.md)。

---

## 目录

| 想了解 | 去看 |
| --- | --- |
| 它和别的助手有什么不同 | [三十秒理解](#三十秒理解它和主流助手的差别) |
| 直接体验交互机制 | [交互演示](#交互演示离线可跑的机制复刻) |
| 它到底能做什么 | [能力边界](#能力边界) |
| 一句话是怎么变成草稿的 | [一次回合](#一次回合) |
| 怎么跑起来 | [快速开始](#快速开始) |
| 事务、幂等、工具闸门怎么实现 | [架构文档](ARCHITECTURE.md) |
| 每条设计的理论/工程出处 | [出处记录](REFERENCES.md) |
| 接下来怎么优化 | [优化路线图](ROADMAP.md) |

---

## 三十秒理解：它和主流助手的差别

大多数智能体框架把「聪明」定义为**执行得更多更快**——自主规划、多步工具链、反思重试（LangGraph / AutoGen / OpenHands 的路线，见 [`REFERENCES.md`](REFERENCES.md) §6）。Kairos Assistant 把「聪明」定义为**在不可逆动作面前保持可验证的克制**：

| | 主流路由式 / 自主式助手 | Kairos Assistant |
| --- | --- | --- |
| 意图处理 | 识别意图 → 匹配动作 → 执行 | 模型自由理解，服务端**只否决不触发** |
| 写操作 | 一条指令直达数据库 | 永远是一份草稿，确认才落库 |
| 缺参数 | 填默认值，先跑起来再说 | 不猜，问一次；答案必须逐字来自你的原话 |
| 冲突处理 | 自动改期或合并 | 只展示重叠，选择权留给冲突卡片 |
| 失败恢复 | 靠模型反思重试 | 靠事务：两事务夹模型调用，幂等续跑 |
| 模型出错 | 直接作用于真实数据 | 闸门硬校验，说错了也挡回来 |

这不是保守，是工程选择：τ-bench（Sierra, arXiv:2406.12045）证实**用户在环的真实助手没有第二次机会**——self-reflection 自主重试并不适用，错了应该由用户纠正，而纠正的代价取决于你让它一次能改多少。草稿制把这个代价压到零。

---

## 为什么是「否决式助手」

大多数日程助手走的是**路由式**：识别意图 → 匹配动作 → 执行。它越快，越可能在你说「别给我加个会」时真给你加上，在你只说了「提醒我开会」时自作主张填个下午两点。

Kairos Assistant 反过来做。模型仍然负责理解你说的话，**但服务端只做一件事：否决**。它不分类、不路由、不替模型决定要做什么——它只拦下那些**不该执行**的调用。

> 否决只能**减少**动作，永远不能**发明**动作。这是它和关键词路由的根本区别。
> 出处：`application/assistant/tools.py` 模块注释；Horvitz, *Principles of Mixed-Initiative User Interfaces*, CHI 1999。

这个方向带来三个可验证的性质：

| 性质 | 表现 |
| --- | --- |
| **不会误触发** | 「不要」「假如」「如果我要」「他说『明天来』」这类句子一律不产生草稿 |
| **不会编造依据** | 草稿里每一段依据都必须在你的原话里**逐字连续出现**，否则调用被拒 |
| **不会填默认值** | 时刻、时长、标题、地点、重复范围没说就是没有，助手改为提问 |

而且这些不是靠 prompt 说说而已——是服务端在工具调用上做的**硬校验**，模型说错了也会被挡回来。

---

## 独特性

参考了 LangGraph、AutoGen、OpenHands、browser-use 等项目的 README 写法（见 [`REFERENCES.md`](REFERENCES.md) §6），把「高级」定义为**可被验证的克制**，而不是功能数量。七条设计原则都有实现位置：

**1. 草稿不是日程**
助手的输出永远是一份待确认草稿。在用户点「确认保存 / 确认修改 / 确认删除 / 确认请假」之前，它不存在、不提醒、不出现在界面上。

**2. 不猜**
缺字段就问，一次只问最关键的一个。唯一例外是结束时间：只说开始时间也照常出草稿，保存时补一段默认提醒时长，不追问「到几点结束」。
→ `domain/draft.py` 中**没有任何默认时刻**；`prompts.py` 规则 2。

**3. 依据逐字核对**
草稿的依据必须是用户原话的连续片段（空白折平后比对）。带时刻的草稿，依据里**必须包含用户说出时刻的那一句**，否则拒绝。查询工具同样要交 `basis_phrase`——只读也不豁免溯源。
→ `tools.py::basis_problem / time_basis_problem`；ALCE（EMNLP 2023）与 Self-RAG 的归因思想。

**4. 否决优先，而非意图路由**
否定、假设、引用台词先被剥掉再判断；服务端只拦不触发。改动场景另有一套否决规则，避免「取消会议」这种正常改动请求被新建路径的否定规则误杀。
→ `tools.py::veto_reason`、`changes.py::veto_reason`。

**5. 冲突由你决定**
时间重叠时，助手只说明**重叠了哪一条**；点确认时先弹复核层，保存后由日程里的冲突卡片让用户选保留哪条。助手不在对话里替你选，也收不到这种选择。
→ `drafts.py::conflicts`、`apply.py::_review_overlaps`、`acceptance_token`。

**6. 只动本轮查到的对象**
改动/删除/请假必须先用查询工具查到那一条，服务端只接受**本轮**查到的 `occurrence_id` / `task_id`。模型记错、猜出、或从引用里捡来的 ID 一律无效。
→ `changes.py::propose`；`conversation.py` 中 `queried` / `queried_tasks` 的作用域限制。

**7. 确认路径不碰模型**
`POST /drafts/{id}/commit` 不调用大模型、不重新读用户句子、不重跑工具。它只比对用户当时看到的摘要（digest），然后写库。模型的任何后续输出都无法影响一次确认。
→ `application/assistant/drafts.py` 模块注释；`domain/draft.py::compute_digest`。

---

## 能力边界

模型只能从一份**白名单**里挑工具，且一轮内最多 3 次模型往返、4 次工具调用、1 份草稿。

| 类别 | 工具 | 说明 |
| --- | --- | --- |
| 只读查询 | `query_rigid_events` | 查固定日程，窗口最多 30 天 |
| 只读查询 | `query_weather` | 查当前天气，回答须带来源与观测时间 |
| 只读查询 | `query_flexible_tasks` | 查柔性任务（没有固定时间、抽空完成的事） |
| 写草稿 | `create_rigid_event_draft` | 新建日程草稿，不直接写库 |
| 写草稿 | `propose_event_change` / `cancel` / `excuse` | 改、删、请假草稿；重复日程默认只动这一次 |
| 写草稿 | `create_flexible_task_draft` / `propose_task_change` / `cancel` | 柔性任务的建、改、取消 |
| 多模态 | `import_from_image` | 从课表/通知图片整理成一张可勾选的批量草稿 |
| 口头决定 | `confirm_draft` / `discard_draft` | 只对**上一轮**生成的草稿有效；本轮刚生成的必须点卡片 |

**它明确不做的事**：不确认提醒、不挑冲突、不改界面、不做长期规划或人生建议、不替用户标记任务完成。I/O 权限上，模型适配器**没有仓储、没有工作单元、没有时钟**，结构上无法写任何东西。

---

## 一次回合

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as API
    participant S as AssistantService
    participant M as 模型适配器
    participant T as 白名单闸门
    participant D as 草稿服务

    U->>A: 发送（client_message_id, content, expected_revision, timezone）
    A->>S: 预留回合（事务 ①）
    Note over S: 校验幂等 + 版本；同一 ID 重放或续跑
    S->>M: 上下文 + 白名单工具（无仓储、无时钟）
    loop 最多 3 轮 / 4 次工具调用
        M-->>S: 文本增量 + 工具调用
        S->>T: 工具名 / 参数 / 依据 / 否决检查
        T-->>S: ok 或 rejected（拒绝也回传给模型）
        S->>D: 仅通过时生成草稿（事务 ②）
    end
    S-->>A: TurnResult（回答 + 工具结果 + 草稿）
    A-->>U: SSE 流式帧或 JSON
    U->>A: 点「确认保存」（Idempotency-Key + digest）
    A->>D: commit（不调用模型）
    D-->>U: 已保存 / 409 冲突复核
```

一次回合横跨**两个事务**，模型调用夹在中间——这样重试才能精确恢复，也不会持有数据库锁去等网络。失败的回合保持 pending，同一个 `client_message_id` 回来时续跑而不是开第二条。

细讲见 [`ARCHITECTURE.md`](ARCHITECTURE.md)。

---

## 交互演示：离线可跑的机制复刻

[`demo/kairos-assistant-demo.html`](demo/kairos-assistant-demo.html) 是一个**单文件、零依赖、离线可开**的交互演示（双击即开，或 `python -m http.server` 后访问）。**也可以直接在浏览器里打开[在线版](https://jhlking.github.io/kairos-assistant/demo/kairos-assistant-demo.html)**——两者是同一个文件。它用 fixture 数据复刻了助手的全部核心机制，前端不含任何技术说明文字：

- 完整新建 → 草稿卡展示**逐字摘自你原话的依据**，冲突只读展示
- 「提醒我开会」→ 缺时刻：只问一句，确认按钮置灰，绝不猜
- 「别给我安排…」→ 否决拦截，且不覆盖已有草稿
- 冲突复核 → 确认后红环提示，按钮变「仍然保存」，选择权仍在你
- 图片导入 → 逐条勾选，看不清的那条显示「不会保存」
- 「以后每周」→ 范围核对：原来每周三 → 改成每周五，整个系列
- 口头确认只对上一条草稿有效；长按场景可看时间气泡

> 演示数据均为夹具，未连接真实模型 / 数据库；确认按钮不产生真实写入。机制与真实实现的对应关系见 [`ARCHITECTURE.md`](ARCHITECTURE.md)。

<table>
<tr>
<td width="50%"><img src="demo/assets/03-draft-basis.jpg" alt="安排草稿：依据逐字摘自原话"><br><sub><b>依据逐字</b> — 草稿卡上的「依据」是用户原话的连续片段，一个字都不是模型编的。</sub></td>
<td width="50%"><img src="demo/assets/04-conflict-review.jpg" alt="冲突复核层：先不存，或仍然保存"><br><sub><b>冲突复核</b> — 点确认时弹出红环复核层：撞上了哪一条摆出来，先不存 / 仍然保存，由你选。</sub></td>
</tr>
<tr>
<td width="50%"><img src="demo/assets/05-ask-missing.jpg" alt="缺参数只问一句"><br><sub><b>不猜</b> — 「提醒我开会」缺开始时间：只问这一句，不填默认时间，不写草稿。</sub></td>
<td width="50%"><img src="demo/assets/06-import-image.jpg" alt="图片导入：逐条勾选"><br><sub><b>图片导入</b> — 课表截图整理成逐条勾选的清单，看不清的那条标注「不会保存」。</sub></td>
</tr>
<tr>
<td width="50%"><img src="demo/assets/07-scope-series.jpg" alt="范围核对：整组改动"><br><sub><b>范围核对</b> — 说了「以后每周」才扩大到整个系列，且保存前先核一遍：原来每周三 → 改成每周五。</sub></td>
<td width="50%"><img src="demo/assets/08-veto.jpg" alt="否定拦截"><br><sub><b>否定优先</b> — 「别给我安排…」不产生草稿，也不覆盖已有草稿；原来的事一个字没动。</sub></td>
</tr>
</table>

---

## 快速开始

```bash
# 环境：Python 3.12 + uv（见主项目 pyproject.toml）
cd services/api
uv sync

# 助手密钥只写在本地 .env，永远不要提交
# MIMO_API_KEY=...        # 不填则助手返回 503，其余功能照常
# MIMO_BASE_URL=https://api.xiaomimimo.com/v1
# MIMO_MODEL=mimo-v2.6-pro

uv run kairos-api              # 127.0.0.1:8000
```

```bash
# 1) 检查模型是否配置
curl -s http://127.0.0.1:8000/assistant/status

# 2) 开一个对话
curl -s -X POST http://127.0.0.1:8000/conversations

# 3) 说一句话（返回草稿，不写库）
curl -s -X POST http://127.0.0.1:8000/conversations/cnv_xxx/messages \
  -H 'Content-Type: application/json' \
  -d '{"client_message_id":"m-1","content":"明天下午三点在图书馆开组会",
       "timezone":"Asia/Shanghai","expected_revision":0}'

# 4) 用户点确认后才写库
curl -s -X POST http://127.0.0.1:8000/drafts/drf_xxx/commit \
  -H 'Content-Type: application/json' -H 'Idempotency-Key: commit-1' \
  -d '{"digest":"<草稿里的 digest>","conflict_acceptance":null}'
```

> 完整的 HTTP 接口、请求/响应模型见 `contracts/openapi.json` 与 `contracts/api.d.ts`（由后端生成，只读产物）。

---

## 约束与边界

| 约束 | 值 | 出处 |
| --- | --- | --- |
| 每轮模型往返 | 3 | `tools.py::MAX_MODEL_ROUNDS` |
| 每轮工具调用 | 4 | `tools.py::MAX_TURN_TOOL_CALLS` |
| 每轮草稿 | 1 | `conversation.py::_run_turn` |
| 上下文窗口 | 24 条 / 32,000 字 | `context.py` |
| 单条消息 | 4,000 字 | `conversation.py` |
| 草稿有效期 | 24 小时 | `domain/draft.py::DRAFT_TTL` |
| 图片 | ≤10 MB / 20M 像素 | `image_input.py` |
| 查询窗口 | ≤30 天 | `tools.py::MAX_LOOKUP_DAYS` |

**安全边界**：`MIMO_API_KEY` 只留在进程内，不发前端、不进日志、不进错误消息；图片重编码时剥掉 EXIF（含 GPS），只在内存中活一次模型请求，不写库、不进历史、刷新不重放；所有写操作带 `Idempotency-Key` 与乐观版本。

**当前状态**：助手机制完整（里程碑 M2–M4 后端），图片导入的前端卡片仍在开发中；中文时间解析用 JioNLP 做交叉核对，只提醒不拒绝——草稿确认制是最终兜底。

---

## 文档

- [`ARCHITECTURE.md`](ARCHITECTURE.md) — 分层、调用链、事务、闸门、草稿状态机、冲突令牌、流式与多模态
- [`REFERENCES.md`](REFERENCES.md) — 论文、开源项目、原项目源码位置，逐条可核验
- [`ROADMAP.md`](ROADMAP.md) — 有依据的优化路线图：第一部分工程底座 7 项（评测闭环、澄清决策、注入防御、结构化输出等），第二部分功能与交互升级 7 项（指代消解、批量草稿、语义召回、内联微调、撤销窗等），每项含源码落点与验收标准

## 借鉴与原创边界

助手的产品定义、对话机制、工具白名单、草稿与冲突模型、前端交互均为 KairosTide 团队原创实现。外部借鉴仅限：`lunar-python`（MIT，农历/节气/时辰）、`JioNLP`（Apache-2.0，中文时间交叉核对）、`edge-tts`（GPL-3.0，语音）、`marked` + `DOMPurify`（回答渲染）、W3C SSE / Web Speech API，以及下列学术思想。逐项见 [`REFERENCES.md`](REFERENCES.md)。

## 站在谁的肩膀上

设计过程中参照了一批高质量智能体项目与文献（star 数经 GitHub API 实时核验，非转引）：

| 参照 | 借鉴的是 | 仓库 / 论文 |
| --- | --- | --- |
| OpenHands ★94.8k | README 的定位陈述与架构分层写法 | `All-Hands-AI/OpenHands` |
| browser-use ★122.7k | 面向使用者的「三步上手」叙事 | `browser-use/browser-use` |
| MCP servers ★92.5k | 工具协议的 schema 与权限分级表达 | `modelcontextprotocol/servers` |
| LangGraph ★45.8k | 状态机文档化方式（本助手有意不引入其编排） | `langchain-ai/langgraph` |
| MetaGPT / AutoGen / CrewAI | 多角色分工的表述参照 | `geekan/MetaGPT` 等 |
| τ-bench ★1.5k | 用户在环评测的设计哲学（pass^k） | `sierra-research/tau-bench`，arXiv:2406.12045 |
| ALCE（EMNLP 2023） | 依据逐字归因的评测思想 | `princeton-nlp/ALCE`，arXiv:2305.14627 |
| Horvitz / Amershi / Weiser & Brown | 混合主动、纠错与平静技术的 HCI 基线 | CHI 1999 / CHI 2019 / 1996 |

完整的论文、许可与原创边界声明见 [`REFERENCES.md`](REFERENCES.md)。
