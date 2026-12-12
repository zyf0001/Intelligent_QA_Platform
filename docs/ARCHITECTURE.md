# 架构说明

本文说明后端分层、各模块职责、数据模型，以及检索管线与 Agent 状态图的关键设计取舍。接口清单见 [`API.md`](API.md)，部署步骤见 [`DEPLOYMENT.md`](DEPLOYMENT.md)。

---

## 1. 总体结构

```mermaid
flowchart TB
    subgraph FE["前端 vue/"]
        FE1[用户端 front/<br/>问答 · 个人中心]
        FE2[管理端 manager/<br/>23 个管理页面]
    end

    subgraph BE["后端 fastapi-app/"]
        direction TB
        API["api/ 路由层<br/>20 个模块 · 自动注册"]
        SVC["service/ 业务层<br/>20 个模块"]
        AIMOD["ai/ 能力层<br/>解析·切分·检索·重排·改写·Agent·评测"]
        MODELS["models/ Tortoise 模型<br/>25 张表"]
        COMMON["common/<br/>auth · result · exception · times"]
    end

    MYSQL[(MySQL 8<br/>ai_rag)]
    PG[(PostgreSQL<br/>ai_rag_vector)]
    DASHSCOPE[[百炼<br/>OpenAI 兼容 + DashScope 原生]]

    FE1 -- HTTP/SSE --> API
    FE2 -- HTTP/SSE --> API
    API --> COMMON
    API --> SVC
    SVC --> AIMOD
    SVC --> MODELS
    MODELS --> MYSQL
    AIMOD --> MYSQL
    AIMOD --> PG
    AIMOD --> DASHSCOPE
```

分层职责：

| 层 | 目录 | 职责 | 约束 |
| --- | --- | --- | --- |
| 路由层 | `api/` | 参数校验（Pydantic）、鉴权依赖、把 service 结果包成 `Result` | 不写业务逻辑，不直接访问 ORM 或 `ai/` |
| 业务层 | `service/` | 业务规则、事务、编排 `ai/` 能力、落库 | 模型调用一律走 `ai/model_factory` |
| 能力层 | `ai/` | 解析、切分、向量、检索、重排、改写、Agent 图、评测 | 不依赖 `api/`；除 `graph.py`/`tools.py` 外不碰 HTTP |
| 模型层 | `models/` | 表结构与枚举字段定义 | 字段取值中文枚举（"是/否"、"正常/停用"） |
| 公共层 | `common/` | JWT 鉴权、统一返回体、全局异常、时间与耗时 | 被所有层引用，自身不引用业务模块 |

**路由自动注册**：`api/__init__.py` 用 `pkgutil.iter_modules` 扫描包内所有模块，凡导出名为 `router` 的对象就 `include_router`。新增业务域只需在 `api/` 下加文件，`main.py` 一处都不用改。

---

## 2. 一次问答的完整时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 浏览器
    participant A as api/qa_app
    participant C as service/chat_service
    participant R as service/retrieval_service
    participant M as ai/model_factory
    participant DB as MySQL
    participant PG as PostgreSQL
    participant L as 百炼

    U->>A: POST /qaApp/session {app_id}
    A->>C: open_session()
    C->>DB: 写入 chat_session
    A-->>U: {session_id}

    U->>A: POST /qaApp/ask {session_id, question}（SSE）
    A->>C: assert_session_access()
    C->>DB: 写 user 消息、建空的 assistant 消息
    C->>R: retrieve(kb_ids, question, strategy, history)
    R->>L: 查询改写（可选）
    R->>L: 问题向量化
    R->>PG: 余弦检索（带元数据过滤）
    R->>DB: 读候选片段 → BM25 打分
    R->>R: RRF 融合 → 重排 → 父块回填 → 阈值过滤
    R-->>C: results + stages + score_scale
    C-->>U: event: reference（引用来源）
    C->>L: 流式生成答案（Prompt 来自 prompt_template 表）
    C-->>U: event: delta（逐字）
    C->>DB: 更新 message（答案、改写后查询、策略快照、耗时）
    C-->>U: event: done（message_id、耗时）
```

Agentic 模式下中间那段换成 `agent_service.run()` 跑 LangGraph 状态图：正文无法逐字输出，改为每跑完一个节点发一条 `progress` 事件，最终一次性发送 `agent`（执行概况）与 `delta`（完整答案）。

---

## 3. `ai/` 模块职责

| 模块 | 职责 | 关键点 |
| --- | --- | --- |
| `loader.py` | md/txt/pdf/docx/xlsx 解析，PDF 逐页提取并打 `【第 N 页】` 标记，表格统一转 Markdown，扫描页走 RapidOCR | 解析结果存入 `knowledge_document.parsed_text`，可回看；`has_table` / `has_ocr` 标记回填到文档表 |
| `splitter.py` | 递归分块、父子分块 | 分隔符从库里读，`\n` 等转义还原；父块不重叠、子块可重叠 |
| `vector_store.py` | pgvector 读写 | 直接用 psycopg 写 SQL，不用 `langchain-postgres` 的封装（因为需要自定义元数据列）；查询向量必须包 `Vector()` 才有类型上下文 |
| `retriever.py` | BM25 打分 + RRF 融合 | 中文先 jieba 分词；字母数字连写词额外拆一份；RRF 只用名次 |
| `query_rewriter.py` | 多查询扩展、指代消解、HyDE | 全部由 `prompt_template` 驱动，模板缺失/停用直接报错 |
| `reranker.py` | DashScope text-rerank | 把片段包装成 LangChain `Document` 以复用压缩器接口 |
| `graph.py` | Agentic RAG 状态图 | 四道硬上限，不暴露到配置 |
| `tools.py` | Agent 工具注册、执行、日志 | 表里启用的工具 ∩ 代码里有实现的工具 = 可用工具 |
| `evaluator.py` | 评测四指标 | LLM-as-judge，判断类 Prompt 一次判多条 |
| `model_factory.py` | 唯一模型构造入口 | 从 `ai_model_config` 读配置；错误信息翻译成人话 |
| `prompt_loader.py` | 从 `prompt_template` 取模板并渲染 | 校验存在 / 启用 / 非空 / 变量齐全 |

`graph.py` 与 `tools.py` 是仅有的两个会碰数据库/业务层的 `ai` 模块：状态图通过注入的 `on_step` 回调落库，图本身可以直接脱离数据库测试。

---

## 4. 数据模型（25 张表）

按业务域分组：

| 域 | 表 | 说明 |
| --- | --- | --- |
| 用户 | `user` | 账号、角色（ADMIN/USER）、状态 |
| 知识库 | `knowledge_base` | 一级分类，绑定切分策略，冗余文档数/片段数 |
| | `knowledge_document` | 文档元信息、解析文本、解析/向量状态 |
| | `knowledge_chunk` | 片段（普通块/父块/子块），`parent_id` 支撑父块回填，`title_path` 记录来源标题链 |
| | `chunk_strategy` | 切分策略（递归/父子，分隔符、大小、重叠） |
| | `document_process_task` | 解析/切分/向量化的分步任务与耗时 |
| 检索 | `retrieval_strategy` | 向量/BM25 开关与 top_k、`rrf_k`、重排、查询改写类型、父块回填、两种阈值、元数据过滤 |
| | `retrieval_debug_record` | 召回调试台的对比记录 |
| 问答 | `qa_app` | 应用：知识库集合 + 检索策略 + Prompt + 模型 + 是否 Agent + 兜底话术 |
| | `qa_app_kb` | 应用与知识库多对多 |
| | `chat_session` / `chat_message` | 会话与消息 |
| | `message_reference` | 引用来源**内容快照**（片段被改被删后仍可追溯） |
| | `message_feedback` | 点赞/点踩与原因 |
| Agent | `agent_run` / `agent_step` | 每次状态图运行及每个节点的入参、出参、耗时 |
| | `function_tool` | 工具清单：编码、描述、入参 schema、启用开关 |
| | `tool_call_log` | 每次工具调用日志（成功/失败、耗时、错误信息） |
| 评测 | `eval_dataset` / `eval_case` | 评测集与用例（问题、标准答案、参照片段 ID、来源） |
| | `eval_task` / `eval_case_result` | 批量评测任务与单用例四指标明细 |
| | `eval_report` | 报告汇总，供多份报告对比 |
| 平台 | `ai_model_config` | 三类模型的接入配置与启用开关 |
| | `prompt_template` | 所有提示词，含变量清单与启用开关 |

枚举字段统一用中文取值（`是`/`否`、`正常`/`停用`、`成功`/`失败`），与页面展示一致，避免"页面显示中文、库里存 0/1"的映射层。

向量表独立在 PostgreSQL：

```sql
knowledge_chunk_vector(
  chunk_id, kb_id, document_id, parent_chunk_id,
  chunk_type, title_path, content, embedding vector(1024),
  create_time, update_time
)
```

`chunk_id` 唯一索引，重复向量化按 `chunk_id` 覆盖，可幂等重跑；`kb_id` / `document_id` / `chunk_type` 建普通索引，元数据过滤和向量比对在同一条 SQL 里完成。

---

## 5. 检索管线细节

```mermaid
flowchart LR
    Q[用户问题] --> QR{查询改写?}
    QR -- 开 --> RW["多查询扩展<br/>指代消解<br/>HyDE"]
    QR -- 关 --> V
    RW --> V[向量检索<br/>余弦相似度]
    RW --> B[BM25 检索<br/>jieba 分词]
    V --> F{几份榜单?}
    B --> F
    F -- 1 份 --> R[单路结果]
    F -- 多份 --> RRF["RRF 融合<br/>1/(60+名次)"]
    R --> RE{重排?}
    RRF --> RE
    RE -- 开 --> RR[重排打分]
    RE -- 关 --> P{父块回填?}
    RR --> P
    P -- 开 --> PB[子块→父块合并]
    P -- 关 --> T
    PB --> T{阈值过滤}
    T --> OUT[结果 + stages + score_scale]
```

**分数量纲是显式信息**。`retrieve()` 返回的 `score_scale` 说明当前结果的分数是哪一种量纲，阶段表 `stages` 记录每一段召回了多少条、耗时多少、阈值为什么生效或为什么跳过。这套机制解决的是"页面上分数列到底在比什么"这个很容易出错的地方。

**阈值按量纲选择**：

| 量纲 | 阈值字段 | 是否可用 |
| --- | --- | --- |
| 余弦相似度 | `vector_score_threshold` | ✅ |
| 重排相关分 | `rerank_score_threshold` | ✅ |
| BM25 分数 | — | ❌ 无上界，不同问题不可比 |
| RRF 名次分 | — | ❌ 只表示名次先后 |

策略保存前，页面通过 `POST /retrievalStrategy/scoreScale` 拿到"按当前开关组合预测会走到哪一档量纲"，预测规则只写在 `predict_score_scale()` 一处，前端不重复实现。

**为什么融合用 RRF 而不是加权求和**：余弦相似度 0~1、BM25 无上界，加权求和是在加两个不可比的数；RRF 只看名次，天然屏蔽量纲差异，并且多查询扩展产生的多份榜单也能用同一套逻辑融合。

**为什么向量库不用 MySQL**：MySQL 没有原生向量类型和近似最近邻索引。业务数据留在 MySQL、向量单独进 pgvector，换向量模型重建向量库时业务数据完全不受影响。

---

## 6. Agentic RAG 状态图

```mermaid
stateDiagram-v2
    [*] --> rewrite
    rewrite --> retrieve
    retrieve --> grade
    grade --> generate: 相关
    grade --> rewrite: 不相关 且 未超重试上限
    grade --> fallback: 超过 3 次改写
    generate --> check
    check --> [*]: 有支撑
    check --> generate: 无支撑 且 未超 2 次重新生成
    check --> fallback: 超过 2 次重新生成
    fallback --> [*]
```

| 节点 | 动作 | 落库 |
| --- | --- | --- |
| `rewrite` | 首轮做指代消解（多轮场景），重试轮做多查询扩展换一种问法 | `agent_step` |
| `retrieve` | 走 `retrieval_service.retrieve()` 完整链路，一条代码路径不重复实现 | `agent_step` |
| `grade` | 模型判断召回资料能否回答问题 | `agent_step` + 判定结果 |
| `generate` | 按资料生成答案，资料超 6000 字截断 | `agent_step` |
| `check` | 模型判断答案是否完全由资料支撑 | `agent_step` + 判定结果 |
| `fallback` | 明确回答"知识库中未找到相关内容"，清空引用 | `agent_step` |

上限常量写死在 `ai/graph.py`，不放进 `qa_app` 或 `retrieval_strategy`，避免把"最多循环几次"变成一个可以被改坏的值。图不直接读写数据库：节点通过 `state["on_step"]` 注入的回调上报，`service/agent_service.py` 决定怎么落库、怎么向前端发进度，图本身可以被单测直接驱动。

---

## 7. 前端结构

```
src/
├── views/
│   ├── front/            # 用户端：Home.vue（选应用、流式问答、引用展示）、Person.vue
│   ├── manager/          # 管理端：知识库/文档/片段/切分、检索策略/测试/调试台、
│   │                     # 模型配置、Prompt、工具中心、Agent、问答应用/测试、
│   │                     # 对话日志、评测集/评测任务/对比看板、用户、个人资料
│   ├── Login.vue / Register.vue / Front.vue / Manager.vue / 404.vue
├── components/           # MarkdownText.vue（marked + DOMPurify 渲染）、Footer.vue
├── router/index.js       # 路由表 + 登录守卫 + 管理员守卫
├── utils/request.js      # axios 封装：baseURL、token 头、401 拦截、错误提示
└── utils/sse.js          # fetch 流式读取 SSE：reference / progress / agent / delta / done / error
```

- 前端不做业务规则判断（例如阈值该用哪一个、分数量纲是什么），这些由后端接口返回，避免规则在两处实现后各改各的。
- 路由 `meta.requiresAdmin` 控制管理页可见性，`meta.requiresLogin` 控制用户端页面，最终以后端鉴权为准。
- 模型输出用 `marked` 渲染 Markdown，再用 `DOMPurify` 清洗，防止模型输出里的 HTML 直接注入页面。

---

## 8. 其它取舍

| 取舍 | 原因 |
| --- | --- |
| 模型配置存库、不写代码/环境变量 | 换模型、换 Key 不需要改代码和重启；全项目只有 `model_factory` 构造模型对象 |
| 提示词存库 | 调 Prompt 是最频繁的优化动作，必须能在线改；模板停用或缺变量时报错而不是回落到代码里的默认值，避免"以为改了其实没生效" |
| 工具清单存库 + 代码注册双条件 | 只存库会让模型调到不存在的实现；只注册代码则无法在线停用 |
| 每类模型只允许一条启用 | 代码永远只认启用的那条，杜绝"配了多条不知道哪条生效" |
| 引用来源存快照 | 片段会被改被删，但已经给出的答案必须可追溯 |
| 检索策略与应用解耦 | 同一个知识库可以用不同策略服务不同应用，也方便评测时横向对比 |
| 测试直接跑开发库 | 测试依赖真实 MySQL 表结构与示例数据；用 `单元测试专用` 后缀 + 结束清扫夹具控制污染 |
| 分步任务表 | 解析/切分/向量化可能耗时较长或失败，需要独立状态与重试入口 |
