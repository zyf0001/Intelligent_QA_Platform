# 接口文档

后端 FastAPI 应用默认监听 `http://localhost:9090`，启动后可在 <http://localhost:9090/docs> 查看自动生成的 Swagger 文档并直接调试。

---

## 通用约定

### 返回体

除流式问答（SSE）外，所有接口统一返回：

```json
{ "code": "200", "msg": "请求成功", "data": null }
```

| 字段 | 说明 |
| --- | --- |
| `code` | 字符串业务状态码：`200` 成功、`500` 业务失败、`401` 登录失效、`403` 无权限 |
| `msg` | 提示文案，失败时前端直接弹出给用户 |
| `data` | 业务数据，成功时可能是对象、数组或字符串 |

分页接口的 `data` 形如 `{ "total": 42, "list": [...] }`，入参为 `page_num`（从 1 开始）、`page_size`。

### 鉴权

| 权限标记 | 含义 |
| --- | --- |
| 公开 | 无需登录 |
| 登录 | 请求头带有效 `token` 即可（`ADMIN` / `USER` 均可） |
| 管理员 | 请求头 `token` 对应用户角色必须是 `ADMIN` |

登录接口返回 JWT，前端把它放进**请求头 `token`**（不是 `Authorization: Bearer`）。Token 有效期 24 小时，密钥与算法见 `settings.py` 的 `JWT_SECRET` / `JWT_ALGORITHM` / `JWT_EXPIRE_HOURS`。

```bash
curl -X POST http://localhost:9090/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'

curl http://localhost:9090/knowledgeBase/selectPage \
  -H "token: <上一步返回的 token>"
```

### 路由与模块对应

每个 `api/*.py` 文件对应一个业务域，路由前缀写在该文件的 `APIRouter(prefix=...)` 上；`api/__init__.py` 会扫描并自动注册所有 `router`。

---

## 账号与用户

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/login` | 公开 | 登录，返回 JWT 和用户信息 |
| POST | `/register` | 公开 | 注册新用户（默认 `USER` 角色） |
| PUT | `/updatePassword` | 登录 | 修改当前登录用户的密码 |
| GET | `/currentUser` | 登录 | 取当前登录用户信息 |
| POST | `/user/add` | 管理员 | 新增用户 |
| PUT | `/user/update` | 登录 | 修改用户资料（管理员可改任意用户，普通用户改自己） |
| DELETE | `/user/delete/{user_id}` | 管理员 | 删除用户 |
| DELETE | `/user/deleteBatch` | 管理员 | 批量删除用户 |
| GET | `/user/selectById/{user_id}` | 登录 | 用户详情 |
| GET | `/user/selectAll` | 登录 | 全部用户（下拉选项用） |
| GET | `/user/selectPage` | 管理员 | 用户分页列表 |

## 文件

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/files/upload` | 公开 | 上传文件（`multipart/form-data`，字段名 `file`），返回可下载 URL |
| GET | `/files/download/{filename}` | 公开 | 下载/预览已上传文件；用户头像也走这里 |

## 知识库

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/knowledgeBase/add` | 管理员 | 新建知识库，绑定切分策略 |
| PUT | `/knowledgeBase/update` | 管理员 | 修改知识库 |
| DELETE | `/knowledgeBase/delete/{kb_id}` | 管理员 | 删除知识库（连同文档、片段、向量） |
| DELETE | `/knowledgeBase/deleteBatch` | 管理员 | 批量删除 |
| GET | `/knowledgeBase/selectById/{kb_id}` | 登录 | 知识库详情 |
| GET | `/knowledgeBase/selectAll` | 登录 | 按状态筛选的知识库列表 |
| GET | `/knowledgeBase/selectPage` | 管理员 | 知识库分页列表 |

## 文档与解析

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/knowledgeDocument/add` | 管理员 | 登记文档（上传后的元信息落库） |
| PUT | `/knowledgeDocument/update` | 管理员 | 修改文档（名称、所属知识库等） |
| DELETE | `/knowledgeDocument/delete/{doc_id}` | 管理员 | 删除文档（含片段与向量） |
| DELETE | `/knowledgeDocument/deleteBatch` | 管理员 | 批量删除 |
| GET | `/knowledgeDocument/selectById/{doc_id}` | 登录 | 文档详情 |
| GET | `/knowledgeDocument/selectPage` | 管理员 | 文档分页列表 |
| POST | `/knowledgeDocument/parse/{doc_id}` | 管理员 | 解析文档为纯文本（PDF 逐页、扫描件 OCR），解析结果落库 |
| GET | `/knowledgeDocument/parsedText/{doc_id}` | 管理员 | 查看解析出的全文 |
| GET | `/knowledgeDocument/tasks/{doc_id}` | 管理员 | 该文档的处理任务列表（解析/切分/向量化状态与耗时） |

## 片段与切分

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/knowledgeChunk/split/{doc_id}` | 管理员 | 按知识库绑定的切分策略切分文档，重建片段 |
| PUT | `/knowledgeChunk/update` | 管理员 | 人工修正片段内容 |
| DELETE | `/knowledgeChunk/delete/{chunk_id}` | 管理员 | 删除单个片段（同时删向量） |
| DELETE | `/knowledgeChunk/deleteBatch` | 管理员 | 批量删除片段 |
| GET | `/knowledgeChunk/selectById/{chunk_id}` | 登录 | 片段详情 |
| GET | `/knowledgeChunk/selectPage` | 管理员 | 片段分页列表，可按文档/类型筛选 |
| POST | `/chunkStrategy/add` | 管理员 | 新增切分策略（递归 / 父子，分隔符、大小、重叠） |
| PUT | `/chunkStrategy/update` | 管理员 | 修改切分策略 |
| DELETE | `/chunkStrategy/delete/{strategy_id}` | 管理员 | 删除切分策略 |
| GET | `/chunkStrategy/selectAll` | 登录 | 切分策略下拉列表 |
| GET | `/chunkStrategy/selectPage` | 管理员 | 切分策略分页列表 |

## 向量化

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/vectorize/document/{doc_id}` | 管理员 | 把一篇文档的片段写入向量库（按 `chunk_id` 覆盖，可重复执行） |
| DELETE | `/vectorize/document/{doc_id}` | 管理员 | 删除一篇文档的全部向量 |
| DELETE | `/vectorize/knowledgeBase/{kb_id}` | 管理员 | 删除整个知识库的向量（换向量模型后重建用） |
| GET | `/vectorize/status/{kb_id}` | 管理员 | 某知识库已入库片段数与状态 |
| GET | `/vectorize/health` | 管理员 | 向量库连通性自检 |

## 检索

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/retrieval/search` | 管理员 | 按策略执行一次检索，返回结果、各阶段耗时与分数量纲 |
| GET | `/retrieval/strategies` | 管理员 | 检索策略下拉列表 |
| GET | `/retrieval/knowledgeBases` | 管理员 | 带片段数的知识库下拉列表 |

## 检索策略与召回调试

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/retrievalStrategy/add` | 管理员 | 新增检索策略 |
| PUT | `/retrievalStrategy/update` | 管理员 | 修改检索策略 |
| DELETE | `/retrievalStrategy/delete/{strategy_id}` | 管理员 | 删除检索策略 |
| GET | `/retrievalStrategy/selectPage` | 管理员 | 策略分页列表，附带预测的分数量纲 `score_scale` |
| POST | `/retrievalStrategy/scoreScale` | 管理员 | 按开关组合预测该策略最终分数的量纲，供页面提示该填哪个阈值 |
| POST | `/retrievalStrategy/compare` | 管理员 | 同一问题跑多套策略并排对比，结果写入调试记录 |
| GET | `/retrievalStrategy/records` | 管理员 | 召回调试记录列表 |
| GET | `/retrievalStrategy/records/{record_id}` | 管理员 | 一条调试记录详情（各策略召回明细） |
| GET | `/retrievalStrategy/chunkTypes/{kb_id}` | 管理员 | 知识库的片段类型统计，用于元数据过滤选项 |

## 问答应用

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/qaApp/add` | 管理员 | 新建问答应用（知识库 + 策略 + Prompt + 模型 + 是否 Agent） |
| PUT | `/qaApp/update` | 管理员 | 修改问答应用 |
| DELETE | `/qaApp/delete/{app_id}` | 管理员 | 删除应用 |
| GET | `/qaApp/selectById/{app_id}` | 登录 | 应用详情（含挂载的知识库 ID 列表） |
| GET | `/qaApp/selectEnabled` | 登录 | 已启用的应用列表（用户端首页用） |
| GET | `/qaApp/selectPage` | 管理员 | 应用分页列表 |
| GET | `/qaApp/sessions` | 管理员 | 全平台会话列表 |
| GET | `/qaApp/mySessions` | 登录 | 当前登录用户自己的会话列表 |
| GET | `/qaApp/messages/{session_id}` | 登录 | 会话的完整消息，含每条回答的引用来源 |
| DELETE | `/qaApp/session/{session_id}` | 登录 | 删除会话（连带消息、引用、反馈） |

## 问答（流式）

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/qaApp/session` | 登录 | 新建会话，请求体 `{ "app_id": 182 }`，返回 `session_id` |
| POST | `/qaApp/ask` | 登录 | 流式问答，请求体 `{ "session_id": 1, "question": "..." }`，返回 SSE 流 |

`POST /qaApp/ask` 的 SSE 事件：

| 事件 | 时机 | 数据 |
| --- | --- | --- |
| `reference` | 正文开始前 | `{ references: [{ rank_no, chunk_id, document_id, score, content }] }` |
| `progress` | 每个状态图节点跑完（仅 Agentic 模式） | `{ node, name, index, detail }` |
| `agent` | Agentic 模式执行完 | `{ run_id, total_step, retrieve_count, retry_count, finish_reason }` |
| `delta` | 正文增量 | `{ text }` |
| `done` | 结束 | `{ message_id, user_message_id, cost_millis }` |
| `error` | 失败 | `{ message }` |

直线模式下 `delta` 逐字推送；Agentic 模式下正文无法逐字确定，会在跑完后一次性推送一个 `delta`。

## 反馈

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/feedback/submit` | 登录 | 点赞/点踩一条回答，可附原因 |
| POST | `/feedback/byMessages` | 登录 | 按消息 ID 批量查反馈状态 |
| GET | `/feedback/selectPage` | 管理员 | 反馈分页列表 |
| GET | `/feedback/summary` | 管理员 | 反馈统计（赞/踩数量、点踩原因分布） |
| GET | `/feedback/sessions` | 管理员 | 带反馈的会话列表 |

## Agent 与工具

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/agent/run` | 管理员 | 直接跑一次 Agentic 状态图，返回答案、执行步数与结束原因 |
| GET | `/agent/runs` | 管理员 | Agent 运行记录分页列表 |
| GET | `/agent/steps/{run_id}` | 管理员 | 一次运行的节点明细（入参、出参、耗时），用于时间线展示 |
| POST | `/functionTool/add` | 管理员 | 注册工具（`tool_code` 必须与 `ai/tools.py` 中的实现函数同名） |
| PUT | `/functionTool/update` | 管理员 | 修改工具描述与入参 schema |
| PUT | `/functionTool/toggle/{tool_id}` | 管理员 | 启用/停用工具（停用后模型下一次执行就用不了） |
| DELETE | `/functionTool/delete/{tool_id}` | 管理员 | 删除工具 |
| GET | `/functionTool/selectPage` | 管理员 | 工具分页列表 |
| GET | `/functionTool/definitions` | 管理员 | 当前可用工具的模型定义（表里启用 ∩ 代码有实现） |
| GET | `/functionTool/logs` | 管理员 | 工具调用日志分页列表 |
| GET | `/functionTool/logSummary` | 管理员 | 各工具调用次数、成功率的汇总 |

## 模型配置与 Prompt

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/aiModelConfig/add` | 管理员 | 新增模型配置（对话/向量/重排） |
| PUT | `/aiModelConfig/update` | 管理员 | 修改模型配置（`base_url`、模型名、API Key、维度、启用） |
| DELETE | `/aiModelConfig/delete/{config_id}` | 管理员 | 删除模型配置 |
| POST | `/aiModelConfig/test/{config_id}` | 管理员 | 连通性测试：对话发一个最小请求、向量校验输出维度、重排跑一次打分 |
| GET | `/aiModelConfig/selectAll` | 管理员 | 模型配置列表 |
| GET | `/aiModelConfig/selectPage` | 管理员 | 模型配置分页列表 |
| POST | `/promptTemplate/add` | 管理员 | 新增 Prompt 模板（保存时自动抽取变量清单） |
| PUT | `/promptTemplate/update` | 管理员 | 修改 Prompt 模板 |
| DELETE | `/promptTemplate/delete/{template_id}` | 管理员 | 删除模板 |
| POST | `/promptTemplate/preview` | 管理员 | 用示例变量渲染模板，预览最终发给模型的文本 |
| GET | `/promptTemplate/selectAll` | 管理员 | 模板下拉列表 |
| GET | `/promptTemplate/selectPage` | 管理员 | 模板分页列表 |

## 评测

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/evalDataset/add` | 管理员 | 新建评测集 |
| PUT | `/evalDataset/update` | 管理员 | 修改评测集 |
| DELETE | `/evalDataset/delete/{dataset_id}` | 管理员 | 删除评测集（连带用例） |
| GET | `/evalDataset/selectAll` | 管理员 | 评测集下拉列表 |
| GET | `/evalDataset/selectPage` | 管理员 | 评测集分页列表 |
| POST | `/evalDataset/case/add` | 管理员 | 手工新增用例（问题、标准答案、参照片段） |
| PUT | `/evalDataset/case/update` | 管理员 | 修改用例 |
| DELETE | `/evalDataset/case/delete/{case_id}` | 管理员 | 删除用例 |
| GET | `/evalDataset/case/selectPage` | 管理员 | 用例分页列表，可按来源/关键词筛选 |
| GET | `/evalDataset/case/referenceChunks/{case_id}` | 管理员 | 用例参照片段的原文，人工核对标准答案用 |
| POST | `/evalDataset/generate` | 管理员 | 让模型读文档片段自动生成问答对（标注答案来源片段） |
| POST | `/evalDataset/convert` | 管理员 | 把点踩的问题沉淀成用例，标准答案留空由人工补 |
| POST | `/evalTask/start` | 管理员 | 启动批量评测任务（指定评测集、策略、应用） |
| GET | `/evalTask/selectPage` | 管理员 | 评测任务分页列表 |
| DELETE | `/evalTask/delete/{task_id}` | 管理员 | 删除评测任务 |
| GET | `/evalTask/results/{task_id}` | 管理员 | 任务的单用例结果明细（四指标 + 平均分） |
| GET | `/evalReport/selectAll` | 管理员 | 全部评测报告 |
| POST | `/evalReport/compare` | 管理员 | 多份报告并排对比，生成策略对比看板数据 |

---

## 评测指标口径

| 指标 | 口径 | 是否需要调模型 |
| --- | --- | --- |
| Context Recall | 标准答案拆成陈述后，有多少条能在召回资料里找到依据；用例带 `reference_chunk_ids` 时直接比对片段 ID | 有参照片段时不需要 |
| Context Precision | 召回资料里相关条目的位置加权精确率（相关项排第 1 与排第 4 分数不同） | 需要 |
| Faithfulness | 答案拆成陈述后，有多少条能被召回资料支撑 | 需要 |
| Answer Relevancy | 由答案反推问题，与原问题做向量余弦相似度 | 需要（反推用对话模型 + 向量模型） |

四项取算术平均得到 `avg_score`，写入 `eval_case_result`，再由任务汇总进 `eval_report`。
