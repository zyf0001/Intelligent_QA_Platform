# 智能问答平台 · Agentic RAG 企业知识库

<p align="left">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.141-009688?logo=fastapi&logoColor=white">
  <img alt="Vue" src="https://img.shields.io/badge/Vue-3.4-42B883?logo=vue.js&logoColor=white">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain%20%2F%20LangGraph-1.x-1C3C3C">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

一个面向企业内部资料的可落地 RAG 问答平台：既能把文档变成可检索的知识库，也能回答"这套检索策略到底好不好"。

后端提供**向量 + BM25 双路召回、RRF 融合、查询改写、重排、父子分块回填**的完整检索管线，并在其上实现**直线 RAG** 与 **Agentic RAG（LangGraph 状态图）** 两种问答链路；配套 **LLM-as-judge 四指标评测闭环**，让每一次参数调整都有分数可对比。前端是 Vue 3 管理端 + 用户端，管理端把知识库、切分、检索、模型、Prompt、Agent 工具、评测、对话日志全部做成可视化配置。

---

## 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [系统架构](#系统架构)
- [目录结构](#目录结构)
- [快速开始](#快速开始)
- [配置说明](#配置说明)
- [首次使用流程](#首次使用流程)
- [核心设计说明](#核心设计说明)
- [接口概览](#接口概览)
- [测试](#测试)
- [常见问题](#常见问题)
- [文档与许可证](#文档与许可证)

---

## 功能特性

### 知识库与文档处理

- **多格式解析**：`md` / `txt` / `pdf` / `docx` / `xlsx`；PDF 逐页解析并保留页码（`【第 N 页】` 标记），扫描页自动走 OCR；Word / Excel / PDF 里的表格统一转成 Markdown 表格再切分，模型读得到行列关系，不会串行。
- **解析 / 切分 / 向量化三步分开**：每篇文档的处理进度独立可见、可重试，任一步失败不影响其它文档。
- **切分策略可配置**：
  - **递归分块**：按分隔符逐级下钻，尽量在段落、句子等自然边界断开；
  - **父子分块**：先切大父块再切小子块，检索用子块比对、命中后用父块回填上下文。
  - 分隔符、`chunk_size`、`chunk_overlap`、父块大小全部存在 `chunk_strategy` 表，改完直接重新切分即可。
- **片段管理**：片段可在线查看、编辑、删除，单库/单篇维度重建向量。

### 检索管线（可逐段开关、逐段观测）

```
查询改写 → 向量检索 ┐
        → BM25 检索 ┴→ RRF 融合 → 重排 → 父块回填 → 阈值过滤
```

- **向量检索**：PostgreSQL + pgvector 余弦距离，元数据（`kb_id` / `document_id` / `chunk_type`）过滤和向量比对写在同一条 SQL 里。
- **BM25 检索**：`rank_bm25` + `jieba` 分词，针对"GTE-3000 手册里写 GTE-3000，用户输入 GTE3000"这类场景，额外把字母数字连写词拆成字母段和数字段一起建索引。
- **RRF 融合**：只看名次不看分数，把余弦相似度（0~1）和 BM25 分数（无上界）这两个不可比的量纲合成一份榜单。
- **重排**：调用百炼 `gte-rerank-v2` 原生接口对粗筛结果精排（走 httpx，不依赖 OpenAI 兼容层）。
- **父块回填**：命中的子块换成父块，同属一个父块的多个子块自动合并，并记录实际命中的子块 ID。
- **阈值过滤**：按当前分数的量纲选择对应阈值（余弦 / 重排），并对齐"本次不适用"的说明，避免结果被阈值砍光却查不到原因。
- **召回调试台**：同一个问题多套策略并排跑，逐段展示命中了什么、耗时多少、分数是什么量纲。

### 问答

- **直线链路**：检索一次 → SSE 流式生成，首字延迟低，适合明确问题。
- **Agentic 链路**：LangGraph 状态图自行决定要不要重检索、要不要重新生成。

```
改写查询 → 检索 → 相关性评分 ─┬─相关──→ 生成 → 幻觉校验 ─┬─有支撑─→ 结束
              ↑              ├─不相关─→ 回到改写        ├─无支撑─→ 回到生成
              └──────────────┘                          └─超上限─→ 兜底
                             └─超上限─→ 兜底
```

- **多轮对话**：会话、消息、引用来源快照全部落库；指代消解（"那它呢"）在检索前把追问补全成完整问题。
- **SSE 事件**：`reference`（引用来源）、`progress`（Agent 节点进度）、`agent`（执行概况）、`delta`（正文增量）、`done`（结束）、`error`（失败）。
- **问答应用**：一个应用 = 一组知识库 + 一套检索策略 + 一种问答模式 + 一个兜底话术，可分别给不同部门/场景使用。
- **点赞点踩反馈**：反馈可一键沉淀为评测用例，直接进入优化清单。

### 效果评测（LLM-as-judge）

- 四个指标：**Context Recall**、**Context Precision**、**Faithfulness**、**Answer Relevancy**，裁判模型 `temperature=0` 保证可复现。
- 评测集三种来源：手工录入、**按文档自动生成问答对**（并标注答案来自哪个片段）、反馈沉淀。
- 批量评测任务 + 单用例明细 + 多份报告并排对比，横向看每一步优化的分数变化。
- 省调用设计：判断类 Prompt 一次判多条；用例带 `reference_chunk_ids` 时 Context Recall 直接比对片段 ID，不调模型。

### 平台治理

- **AI 模型配置**：对话 / 向量 / 重排三类模型在线配置（`base_url`、模型名、API Key、维度），内置连通性测试，改完立即生效无需重启；全项目只有 `model_factory` 一个地方构造模型对象。
- **Prompt 模板管理**：所有提示词存在 `prompt_template` 表，支持预览、变量校验（缺变量直接报错，不会把 `{context}` 原样发给模型），代码里不写死任何提示词。
- **工具中心**：Agent 能用哪些工具由 `function_tool` 表决定，停用开关是真开关；每次工具调用成功失败都记日志，可统计成功率。
- **对话日志与反馈**：会话、消息、引用、耗时、错误信息、点赞点踩集中查看。
- **权限**：JWT（`token` 请求头）+ `ADMIN` / `USER` 两种角色，后端接口级鉴权，前端路由守卫，普通用户只能访问自己的会话。

---

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端框架 | Python 3.12、FastAPI 0.141、Uvicorn、Pydantic v2、SSE-Starlette |
| ORM / 数据库 | Tortoise ORM 1.1、MySQL 8（业务数据，25 张表）、PostgreSQL 14+ & pgvector（向量） |
| AI 编排 | LangChain 1.4、LangGraph 1.2（Agent 状态图）、langchain-openai（OpenAI 兼容调用） |
| 模型服务 | 阿里云百炼：`qwen-plus`（对话）、`text-embedding-v4`（1024 维向量）、`gte-rerank-v2`（重排） |
| 检索 | 余弦相似度检索、rank-bm25 + jieba（中文 BM25）、RRF 融合、DashScope 重排 |
| 文档解析 | PyMuPDF、pdfplumber、python-docx、openpyxl、RapidOCR（CPU 推理） |
| 前端 | Vue 3.4、Vite 5、Vue Router 4、Element Plus 2.8、ECharts 5、Axios、marked + DOMPurify、wangEditor |
| 鉴权 | PyJWT（HS256） |
| 测试 | pytest、pytest-asyncio、FastAPI TestClient |

> 依赖版本全部在 `ai_rag/fastapi-app/requirements.txt` 里精确锁定。LangChain 生态迭代很快，不要随手升级。

---

## 系统架构

```mermaid
flowchart LR
    subgraph 前端
        FE[Vue 3<br/>用户端 + 管理端]
    end

    subgraph 后端["FastAPI 后端 :9090"]
        API[api/ 路由层<br/>自动注册]
        SVC[service/ 业务层]
        AI[ai/ RAG 核心<br/>解析·切分·检索·重排·改写·Agent·评测]
    end

    subgraph 数据层
        MYSQL[(MySQL<br/>业务数据 25 张表)]
        PG[(PostgreSQL + pgvector<br/>knowledge_chunk_vector)]
    end

    LLM[[百炼大模型<br/>对话 · 向量 · 重排]]

    FE -- HTTP / SSE --> API
    API --> SVC
    SVC --> AI
    SVC --> MYSQL
    AI -- 向量比对 --> PG
    AI -- 读写片段 --> MYSQL
    AI -- OpenAI 兼容 / DashScope --> LLM
```

两个库的分工是刻意的：**MySQL 存全部结构化业务数据**（用户、知识库、文档、片段、会话、评测…），**PostgreSQL 只存片段向量和检索用的元数据**，两边通过 `knowledge_chunk.id` / `chunk_id` 关联。这样向量检索和业务查询互不牵扯，换向量模型时重建向量库也不影响业务数据。

更细的模块职责、数据模型与设计取舍见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

---

## 目录结构

```
Intelligent_QA_Platform/
├── ai_rag/
│   ├── fastapi-app/                 # 后端
│   │   ├── ai/                      # RAG 核心能力
│   │   │   ├── loader.py            # 多格式文档解析（含 OCR）
│   │   │   ├── splitter.py          # 递归分块 / 父子分块
│   │   │   ├── vector_store.py      # pgvector 读写与元数据过滤检索
│   │   │   ├── retriever.py         # BM25 检索 + RRF 融合
│   │   │   ├── query_rewriter.py    # 多查询扩展 / 指代消解 / HyDE
│   │   │   ├── reranker.py          # DashScope 重排
│   │   │   ├── graph.py             # LangGraph Agentic RAG 状态图
│   │   │   ├── tools.py             # Agent 工具注册与执行日志
│   │   │   ├── evaluator.py         # LLM-as-judge 四指标
│   │   │   ├── model_factory.py     # 唯一的模型构造入口
│   │   │   └── prompt_loader.py     # 数据库驱动的 Prompt 加载
│   │   ├── api/                     # 路由层，按业务域拆文件、自动注册
│   │   ├── service/                 # 业务实现
│   │   ├── models/                  # Tortoise 数据模型
│   │   ├── common/                  # 鉴权、统一返回、异常、时间工具
│   │   ├── tests/                   # pytest 用例
│   │   ├── files/                   # 上传目录 + 自带示例文档
│   │   ├── main.py                  # 应用入口（CORS / 路由 / 生命周期）
│   │   ├── settings.py              # 数据库与 JWT 配置
│   │   └── requirements.txt
│   └── vue/                         # 前端
│       ├── src/views/front/         # 用户端（问答首页、个人中心）
│       ├── src/views/manager/       # 管理端页面
│       ├── src/components/          # 公共组件（Markdown 渲染、页脚）
│       ├── src/router/              # 路由与登录/管理员守卫
│       ├── src/utils/               # axios 封装、SSE 解析
│       └── vite.config.js
├── ai_rag.sql                       # MySQL 建表 + 示例数据（含 3 个示例知识库）
├── ai_rag_vector.sql                # pgvector 建表 + 索引 + 示例向量
└── docs/                            # 架构、接口、部署文档
```

`files/` 里带了 11 份示例资料（产品手册、员工手册、售后政策、考勤办法、故障代码表等，覆盖 md / txt / pdf / docx / xlsx），以及已经切好并向量化的示例数据，导入 SQL 后可以直接跑通"提问 → 检索 → 回答"全流程。

---

## 快速开始

### 环境要求

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Python | 3.12 | 后端运行时 |
| Node.js | 18+ | 前端构建 |
| MySQL | 8.x | 字符集 `utf8mb4` |
| PostgreSQL | 14+ | 需安装 [pgvector](https://github.com/pgvector/pgvector) 扩展 |
| 百炼 API Key | — | 在[阿里云百炼](https://bailian.console.aliyun.com/)控制台获取 |

### 1. 克隆仓库

```bash
git clone https://github.com/zyf0001/Intelligent_QA_Platform.git
cd Intelligent_QA_Platform
```

### 2. 准备 MySQL（业务库）

```bash
mysql -u root -p -e "CREATE DATABASE ai_rag DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u root -p ai_rag < ai_rag.sql
```

导入后包含 25 张表、3 个示例知识库（产品技术 / 公司制度 / 售后服务）、3 个示例问答应用、3 套检索策略、11 个 Prompt 模板和 3 个演示账号。

### 3. 准备 PostgreSQL + pgvector（向量库）

```bash
# 先确认扩展可用：psql -c "SELECT * FROM pg_available_extensions WHERE name='vector';"
psql -U postgres -c "CREATE DATABASE ai_rag_vector;"
psql -U postgres -d ai_rag_vector -f ai_rag_vector.sql
```

脚本自带 `CREATE EXTENSION vector`、`knowledge_chunk_vector` 建表、`ivfflat` 余弦索引和示例向量数据。

> Linux/macOS 下用 `sudo apt install postgresql-16-pgvector` 或 `brew install pgvector` 安装扩展；Windows 可用 [pgvector 官方安装说明](https://github.com/pgvector/pgvector#installation) 编译或用预编译包。

### 4. 启动后端

```bash
cd ai_rag/fastapi-app
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

启动后：

- 服务地址：<http://localhost:9090>
- 接口文档（Swagger）：<http://localhost:9090/docs>

### 5. 启动前端

```bash
cd ai_rag/vue
npm install
npm run dev
```

打开 <http://localhost:5173>，开发环境已通过 `.env.development` 的 `VITE_BASE_URL=http://localhost:9090` 指向后端。

### 6. 登录

示例数据自带三个账号（密码为明文，示例项目未做哈希，**上线前务必修改**）：

| 账号 | 密码 | 角色 | 说明 |
| --- | --- | --- | --- |
| `admin` | `admin` | ADMIN | 管理端全部功能 |
| `zhangsan` | `123456` | USER | 用户端问答 |
| `lisi` | `123456` | USER | 用户端问答 |

---

## 配置说明

后端配置集中在 `ai_rag/fastapi-app/settings.py`：

| 配置项 | 位置 | 默认值 | 说明 |
| --- | --- | --- | --- |
| 业务库连接 | `TORTOISE_ORM.connections.default.credentials` | `localhost:3306 / ai_rag / root / 123456` | 按本机 MySQL 修改 |
| 向量库连接 | `PGVECTOR` | `localhost:5432 / ai_rag_vector / postgres / 123456` | 按本机 PostgreSQL 修改 |
| 向量维度 | `PGVECTOR.dimension` | `1024` | **必须**与 `vector(1024)` 列和向量模型输出维度一致 |
| JWT 密钥 | `JWT_SECRET` | 仓库内置值 | 生产环境请替换为自己的随机串 |
| Token 有效期 | `JWT_EXPIRE_HOURS` | `24` | 小时 |

**模型密钥不写在这里**。三类模型的 `base_url`、模型名称、API Key、向量维度都存于 `ai_model_config` 表，登录管理端在「AI 模型配置」里填写即可，改完立即生效，不用重启也不用改代码。

前端配置：

| 文件 | 变量 | 说明 |
| --- | --- | --- |
| `.env.development` | `VITE_BASE_URL` | 开发环境后端地址，默认 `http://localhost:9090` |
| `.env.production` | `VITE_BASE_URL` | 生产环境后端地址，**需按实际部署地址修改**（当前值为占位） |

---

## 首次使用流程

导入 SQL 后数据已就绪，只想跑通问答的话可直接跳到第 6 步；想从零体验完整链路，按下面顺序走：

1. **配置模型**（管理端 → AI 模型配置）
   为「对话模型 / 向量模型 / 重排模型」分别填写百炼的 API Key，点「测试」确认连通，再启用。向量模型维度必须是 `1024`。
2. **建知识库**（管理端 → 知识库管理）
   新建知识库并指定一套切分策略。
3. **上传文档**（管理端 → 文档管理）
   上传 `md/txt/pdf/docx/xlsx`，依次执行「解析 → 切分 → 向量化」，每步进度独立可见。
4. **核对片段**（管理端 → 片段管理）
   检查切分结果，必要时人工修正片段内容再重建向量。
5. **调检索策略**（管理端 → 检索策略 / 检索测试 / 召回调试台）
   先用「基线-纯向量检索」，再切到「进阶-混合检索」对比；打开重排后最终分数的量纲会变成重排相关分，对应阈值要重新配。
6. **建问答应用**（管理端 → 问答应用）
   选知识库 + 检索策略 + 问答模式（是否启用 Agent）+ 兜底话术。
7. **提问**（问答测试 / 用户端首页）
   看流式回答与引用来源，点踩后到对话日志里回看问题。
8. **量化效果**（管理端 → 评测集 / 批量评测 / 策略对比看板）
   用文档自动生成评测用例，批量跑四指标，多份报告并排对比每次优化的收益。

---

## 核心设计说明

### 分数量纲必须跟着结果走

检索管线里 `score` 这个字段会被反复覆盖，每覆盖一次量纲就换一次：

| 阶段 | 量纲 | 取值范围 | 能否和固定阈值比大小 |
| --- | --- | --- | --- |
| 向量检索 | 余弦相似度 | 0~1（相关约 0.46~0.77，无关 0.14~0.23） | 可以 |
| BM25 检索 | BM25 分数 | 无上界，不同问题之间不可比 | 不可以 |
| RRF 融合 | 名次分 `1/(60+名次)` | 约 0.016~0.033 | 不可以 |
| 重排 | 重排相关分 | 0~1（强相关约 0.14~0.20） | 可以 |

所以结果里额外带一个 `score_scale` 字段说明"这个分数现在是什么"，阈值过滤按量纲取对应阈值；量纲不支持阈值时，阶段表里会明确写出"本次不适用"及原因，而不是静默跳过。

### RRF 融合而不是加权求和

余弦相似度是 0~1，BM25 分数没有上界，直接加权求和等于把两个不可比的数相加。RRF 只用名次：`总分 = Σ 1/(k + 名次)`，`k` 默认 60。被多路同时召回的结果自然占优，也让"多查询扩展 → 多份榜单"能统一融合。

### 父子分块

子块小，语义集中，向量检索更准；父块大，上下文完整，模型答得更全。切分时记录 `parent_id`，检索只搜普通块和子块，命中后回填父块并把同父块的多条结果合并，避免同一段内容重复塞进 Prompt。

### Agent 的失控边界

状态图里四道上限写死在代码里（`ai/graph.py`），不放进配置，避免被改成危险值：

- `MAX_GRAPH_STEPS = 10`：最多走 10 个节点；
- `MAX_RETRIEVE_RETRY = 3`：召回不相关最多改写重检索 3 次；
- `MAX_REGENERATE = 2`：答案无支撑最多重新生成 2 次；
- `MAX_CONTEXT_CHARS = 6000`：拼进 Prompt 的资料上限，防止上下文被撑爆。

超限一律走兜底话术并清空引用来源，回答"知识库中未找到相关内容"，绝不硬编。

### 兜底与引用

检索不到结果时不调用模型编造答案，直接用应用配置的兜底话术；引用来源存的是**内容快照**（`message_reference`），片段以后被改被删，用户当时看到的答案依据依然可追溯。

更多设计说明见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

---

## 接口概览

- 统一返回体：`{ "code": "200", "msg": "请求成功", "data": ... }`，`code` 为字符串：`200` 成功、`500` 业务失败、`401` 未登录、`403` 无权限。
- 鉴权：登录后把 `token` 放在**请求头** `token` 中；`ADMIN` 角色才能访问管理端接口。
- 分页参数：`page_num` / `page_size`，返回 `{ "total": n, "list": [...] }`。
- 流式问答：`POST /qaApp/ask` 返回 SSE 流，事件类型 `reference` / `progress` / `agent` / `delta` / `done` / `error`。
- 路由自动注册：`api/__init__.py` 会扫描 `api` 包下所有模块并注册其中名为 `router` 的对象，新增业务域只需加文件。

全部接口（115 个，按模块分组）见 [`docs/API.md`](docs/API.md)，也可直接打开 <http://localhost:9090/docs> 交互调试。

---

## 测试

```bash
cd ai_rag/fastapi-app
pytest                 # 需要 MySQL 已启动并导入 ai_rag.sql
pytest tests/test_retrieval.py -v
```

- `pytest.ini` 里已配置 `asyncio_mode = auto`，异步用例不需要逐个加装饰器。
- 用例覆盖切分、文档解析、检索策略、RRF 融合、父块回填、查询改写、重排、Agent 图、模型配置、Prompt、工具、评测、反馈等模块。
- 测试直接跑在开发库上，凡是会落库的数据都带 `单元测试专用` 后缀，由 `conftest.py` 里的夹具在结束时统一回收。
- 涉及大模型调用的用例需要先配好可用的 API Key。

---

## 常见问题

**Q：Windows 上启动后检索报 `Psycopg cannot use the 'ProactorEventLoop' to run in async mode`？**
A：Windows 默认事件循环是 Proactor，psycopg 异步模式不支持。`main.py` 里的 `loop_factory` 已显式换成 `SelectorEventLoop`，用 `python main.py` 启动即可；如果自己用 `uvicorn main:app` 启动，需要额外加 `--loop main:loop_factory`。

**Q：向量写库报维度不匹配？**
A：三处必须一致：`ai_model_config.dimension`、`settings.PGVECTOR["dimension"]`、`knowledge_chunk_vector.embedding` 的 `vector(1024)`。换向量模型后要清空向量库重建。

**Q：检索策略里填了阈值但结果没有变化？**
A：先看结果里的 `score_scale`。BM25 分数和 RRF 名次分没有绝对含义，不能和固定门槛比大小，此时阈值不会生效（阶段表里会写明原因）。要让阈值生效，打开重排，让最终分数变成重排相关分，并配 `rerank_score_threshold`。

**Q：阈值一开结果全没了？**
A：余弦相似度和重排相关分不是一个数量级（后者强相关也只有 0.14~0.20），别拿余弦的 0.3 去卡重排分。阶段表里会明确写出"最高分 x 仍低于门槛 y"。

**Q：`pip install` 报 `UnicodeDecodeError: 'gbk' codec`？**
A：旧版 pip（≤ 23.x）在中文 Windows 上按 GBK 解码 `requirements.txt`。把 `requirements.txt` 保持纯 ASCII 注释即可（本仓库已是），或升级 pip。

**Q：前端起来但接口全部跨域/404？**
A：确认后端在 9090 启动、`.env.development` 的 `VITE_BASE_URL` 指向正确地址；后端已开启全量 CORS。

**Q：改了 Prompt 模板但回答没变？**
A：模板必须启用且内容非空，否则会直接报错提醒（不会静默回落到代码里的默认 Prompt）。

---

## 文档与许可证

| 文档 | 内容 |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 模块职责、数据模型、检索管线、Agent 状态图、设计取舍 |
| [`docs/API.md`](docs/API.md) | 全部接口清单、鉴权方式、SSE 事件、返回体约定 |
| [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) | 环境准备、数据库导入、配置项、启动方式、排错清单 |

本项目基于 [MIT License](LICENSE) 开源。

模型服务使用阿里云百炼（对话 `qwen-plus`、向量 `text-embedding-v4`、重排 `gte-rerank-v2`）；如需换用其它 OpenAI 兼容服务，只需在「AI 模型配置」里改 `base_url` 与模型名，重排模型需兼容 DashScope 的 text-rerank 接口。
