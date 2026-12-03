# 出处记录（References）

本文件记录 Kairos Assistant 的每一处「借来的智慧」与可核验依据。分两类：

- **机制依据**（§1–§5）：设计原则来自哪篇论文、哪本书、哪个工程实践
- **实现出处**（§6–§7）：某段代码、某个数字在原项目里的确切位置，以及依赖库的许可证

改动助手规则时，先在这里登记依据，再动手。原项目的同源记录见 `KairosTide-NotimerDay-main/docs/engineering/PROVENANCE.md`。

---

## 1. 交互范式：人在环上，而非自主代理

| 设计 | 依据 | 与本项目的对应 |
| --- | --- | --- |
| 不确定时提问而非猜测；让用户保持控制；明确系统能力边界 | **Amershi et al.**, "Guidelines for Human-AI Interaction", *CHI 2019*, Paper 460. <https://dl.acm.org/doi/10.1145/3290605.3300233> | G1（说清能做什么）→ `prompts.py` 规则 9；G2（何时对错）→ 工具结果回传拒绝原因；G4/G10（不确定时问、不猜）→ `parse_fields` 留空 + 一次只问一个；G9（帮用户纠正）→ 冲突复核层；G12（记得用户）→ 上下文保留；G16/G18（范围可控）→ `scope=occurrence` 默认 |
| 在「猜错代价」与「让用户动手代价」之间权衡；能等待就不抢着行动 | **Eric Horvitz**, "Principles of Mixed-Initiative User Interfaces", *CHI 1999*, pp. 159–166. <https://dl.acm.org/doi/10.1145/302979.303030> | 草稿确认制、否决优先、冲突不代选；原论文的核心结论「when the cost of a poor guess is high, the system should wait / ask」直接对应「不猜 + 只出草稿」 |
| 技术应在人的注意中心与边缘之间移动，不常驻 | **Mark Weiser & John Brown**, "The Coming Age of Calm Technology", 1996. <https://xeroxparc.github.io/calmtech/> | `HouseEntry.vue` 的农舍透明命中区：助手默认藏在场景边缘，被唤起才进入注意中心 |
| 模型应是「对话伙伴」而非系统控制器 | **Amershi et al.**, CHI 2019 同上 + KairosTide 产品决策 | `model.py` 模块注释：适配器无仓储/无 UoW/无时钟；`prompts.py` 模块注释第 4–5 行 |

---

## 2. 归因与抗幻觉：依据必须逐字可核

| 设计 | 依据 | 与本项目的对应 |
| --- | --- | --- |
| 长答案要拆成可独立验证的原子主张，并给出支持每段主张的引文 | **Gao et al.**, "Enabling Large Language Models to Generate Text with Citations", *EMNLP 2023*（ALCE 评测框架）. arXiv: <https://arxiv.org/abs/2305.14627> · 代码: <https://github.com/princeton-nlp/ALCE> | `basis_phrases` 每段独立核对；`basis_phrase` 展示在草稿卡上，用户可直接看到「依据是你的哪句话」 |
| 生成过程中自我判断何时需要检索、何时证据支持不足，证据不足时 abstain | **Asai et al.**, "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection", ICLR 2024. <https://arxiv.org/abs/2310.11511> | `tools.py::basis_problem` / `time_basis_problem` 是**规则化的 abstain**：依据对不上就拒绝生成草稿，而不是生成后让用户自己去伪 |
| 模型只是「解码意图」，所有行动由外部决定 | **KairosTide 原创架构决策**（见 `application/assistant/model.py` 模块注释） | 模型适配器只有 `complete()` / `stream_complete()`；工具调用是「提议」，白名单闸门才是「许可」 |

> 说明：Self-RAG 与 ALCE 原本是训练/评测方法，本项目**没有**训练专门的反思模型，而是把「依据不足则弃答」这一条用确定性规则实现在服务端。借的是思想，不是权重或代码。

---

## 3. 工具调用与执行编排

| 设计 | 依据 | 与本项目的对应 |
| --- | --- | --- |
| 让语言模型与外部工具交互：模型输出「行动」，环境返回「观察」 | **Yao et al.**, "ReAct: Synergizing Reasoning and Acting in Language Models", ICLR 2023. <https://arxiv.org/abs/2210.03629> | `conversation.py::_run_turn` 的模型循环：tool call → `_execute` → `ModelMessage("tool", ...)` 回灌上下文；拒绝也作为观察回传 |
| 工具调用是「提议」；执行前必须校验参数与权限 | **Anthropic**, "Building Effective Agents"（工程指南）. <https://www.anthropic.com/research/building-effective-agents> | 白名单 + `decode_arguments()` + `_execute()` 的分层闸门；模型无法绕过 |
| 检索到的先查再改，避免对幻觉 ID 动手 | KairosTide 原创规则（M2.5） | `changes.py::propose` 只接受 `queried` 中本轮查到的 `occurrence_id` / `task_id` |

---

## 4. 可靠性工程：幂等、版本、事务

| 设计 | 依据 | 与本项目的对应 |
| --- | --- | --- |
| 每个请求带唯一 ID，重试返回同一结果 | HTTP `Idempotency-Key` 实践（Stripe 等）；项目内实现 `application/idempotency.py::once()` | 回合用 `client_message_id` + `request_hash`；写操作用 `Idempotency-Key`；同键不同内容 409 |
| 乐观并发控制：读时记版本，写时比对，变了就拒绝 | 通用数据库并发控制模式；项目内见 `domain/draft.py::DraftTarget` 双版本号 | `expected_revision`；`occurrence_version` / `series_version`；冲突令牌钉住重叠实例版本 |
| 流式响应前先确定语义状态，错误才能用正常状态码表达 | **W3C/WHATWG**, Server-Sent Events（MDN: "Using server-sent events"）. <https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events> | `streaming.py::open_stream()` 在请求线程先 `_reserve()`；重放返回纯 JSON；`sse_frame()` 按规范组帧 |

---

## 5. 时间与语言

| 设计 | 依据 | 与本项目的对应 |
| --- | --- | --- |
| 中文时间表达式的确定性解析，用于交叉核对模型算出的时间 | **JioNLP**（dongrixinyu/JioNLP, Apache-2.0）. <https://github.com/dongrixinyu/JioNLP> | `time_check.py::parse_user_time` 调 `parse_time`；仅 `definition=accurate` 且区间 ≤2h 时提示；偏差 >30 分钟才警告，只提醒不拒绝 |
| 农历、干支纪年、时辰、节气名 | **lunar-python**（6tail, MIT）. <https://github.com/6tail/lunar-python> | `prompts.py::turn_context()` 给模型当天的农历/时辰/节气；前端另有 lunar-javascript |
| 相对日期换算：预计算日期→星期表让模型读表，而非自己推导 | KairosTide 原创工程决策 | `turn_context()` 生成 14 天对照表；锚定 `turn.created_at` 保证续跑一致 |
| 语音朗读（女声「晓晓」） | **edge-tts**（rany2/edge-tts, GPL-3.0）. <https://github.com/rany2/edge-tts> | `adapters/speech/edgespeak.py`；`POST /assistant/speech` 流式 MP3，首个音频块先取再回响应，坏后端以 503 JSON 暴露 |
| 浏览器原生语音识别/朗读 | **W3C Web Speech API**. <https://www.w3.org/TR/speech-api-1/> / <https://www.w3.org/TR/web-speech-api/> | `apps/web/src/assistant/voice.ts`，服务端优先、浏览器回退 |
| 回答渲染时剥除脚本与链接 | **marked**（MIT, <https://github.com/markedjs/marked>）+ **DOMPurify**（Apache-2.0 / MPL-2.0, <https://github.com/cure53/DOMPurify>） | `apps/web/src/assistant/markdown.ts` |

---

## 6. 文档写法参照（README 结构）

以下项目不是代码依赖，只是**文档组织方式**的参照。README 采用了同类项目常见的「定位 → Why → Core concepts → Quickstart → Architecture → Citation」结构：

| 项目 | 参照点 | 链接 |
| --- | --- | --- |
| **LangGraph**（langchain-ai） | "Why use X?" 开头，直接回答「和别家有什么不同」 | <https://github.com/langchain-ai/langgraph> |
| **OpenAI Agents SDK**（openai） | "Core concepts" 小节，先讲概念再看例子 | <https://github.com/openai/openai-agents-python> |
| **OpenHands**（All-Hands-AI） | Quickstart 之后紧跟 Architecture 与 Repository boundaries | <https://github.com/All-Hands-AI/OpenHands> |
| **browser-use** | 一句话定位 + Benchmark + Citation | <https://github.com/browser-use/browser-use> |
| **Model Context Protocol servers** | 能力清单 + Security 独立成节 | <https://github.com/modelcontextprotocol/servers> |
| **MetaGPT** / **AutoGen** | 能力与边界分开写，Citation 明确 | <https://github.com/geekan/MetaGPT> · <https://github.com/microsoft/autogen> |

> 注：以上是写作范式参照，不代表 Kairos Assistant 使用了这些框架。助手的实际实现是 Python 3.12 + FastAPI + Pydantic + SQLite + 一个 OpenAI 兼容的模型端点，不依赖 agent 编排框架。

---

## 7. 实现出处（源码位置）

所有路径相对于 `KairosTide-NotimerDay-main/`。

| 主题 | 文件 |
| --- | --- |
| 产品规则（用户确认过） | `docs/memory/PRODUCT_MEMORY.md` |
| 全局架构、依赖方向、三种时钟 | `ARCHITECTURE.md` |
| 系统提示、时间上下文、答复文案 | `services/api/src/kairos/application/assistant/prompts.py` |
| 工具白名单、否决、依据核对、窗口解析 | `services/api/src/kairos/application/assistant/tools.py` |
| 回合编排、两事务、幂等恢复、闸门顺序 | `services/api/src/kairos/application/assistant/conversation.py` |
| 草稿字段/状态/摘要/冲突令牌 | `services/api/src/kairos/domain/draft.py` |
| 草稿确认与提交（不含模型） | `services/api/src/kairos/application/assistant/drafts.py` |
| 确认后写入与过时拒绝 | `services/api/src/kairos/application/assistant/apply.py` |
| 改动/请假校验、系列范围 | `services/api/src/kairos/application/assistant/changes.py` |
| 模型协议（只解码） | `services/api/src/kairos/application/assistant/model.py` |
| MiMo 适配器 | `services/api/src/kairos/adapters/ai/mimo.py` |
| 上下文窗口裁剪 | `services/api/src/kairos/application/assistant/context.py` |
| SSE 流式 | `services/api/src/kairos/application/assistant/streaming.py` |
| 口头确认/放弃 | `services/api/src/kairos/application/assistant/decisions.py` |
| JioNLP 时间核对 | `services/api/src/kairos/application/assistant/time_check.py` |
| 图片校验与 EXIF 剥离 | `services/api/src/kairos/application/image_input.py` |
| 图片批量导入 | `services/api/src/kairos/application/assistant/batch_tools.py`、`batch_commit.py`、`domain/batch.py` |
| 柔性任务工具与草稿 | `services/api/src/kairos/application/assistant/task_tools.py`、`task_proposals.py`、`task_turn.py` |
| HTTP 路由与 DTO | `services/api/src/kairos/api/routes/assistant.py`、`api/assistant_dto.py` |
| 数据库迁移 | `services/api/src/kairos/adapters/sqlite/migrations/002_assistant.sql` ~ `005_batch_drafts.sql` |
| 配置与密钥 | `services/api/src/kairos/settings.py` |
| 前端助手面板与草稿卡 | `apps/web/src/assistant/AssistantPanel.vue`、`DraftCard.vue`、`HouseEntry.vue` |
| API 契约（生成物） | `contracts/openapi.json`、`contracts/api.d.ts` |

---

## 8. 原创边界

- **原创**：产品定义（弱化钟表的自然场景）、助手的「只出草稿 + 否决优先 + 逐字依据 + 冲突由用户选」机制、工具白名单与闸门顺序、草稿/回合/冲突令牌的状态模型、前端交互与场景渲染、全部软件架构。
- **借鉴**：§1–§5 的学术思想与工程惯例、§5 的开源库、§6 的文档范式。
- **明确不依赖**：LangGraph / AutoGen / MetaGPT / OpenHands / browser-use 等 agent 框架——它们只作为文档写法参照。

外部库许可证：lunar-python（MIT）、JioNLP（Apache-2.0）、edge-tts（GPL-3.0）、marked（MIT）、DOMPurify（Apache-2.0 / MPL-2.0）。
