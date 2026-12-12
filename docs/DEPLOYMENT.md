# 部署与配置

本文覆盖从零到跑起来的全部步骤：环境准备、数据库导入、配置修改、开发/生产启动、首次初始化与排错。功能说明见 [README](../README.md)，架构见 [`ARCHITECTURE.md`](ARCHITECTURE.md)。

---

## 1. 环境要求

| 依赖 | 建议版本 | 用途 | 校验命令 |
| --- | --- | --- | --- |
| Python | 3.12 | 后端运行时 | `python --version` |
| Node.js | 18 或 20 LTS | 前端构建 | `node -v` |
| MySQL | 8.x | 业务数据（25 张表） | `mysql --version` |
| PostgreSQL | 14+ | 向量存储 | `psql --version` |
| pgvector | 0.5+ | 向量类型与 ivfflat 索引 | `psql -c "SELECT * FROM pg_available_extensions WHERE name='vector';"` |
| 百炼 API Key | — | 对话 / 向量 / 重排模型 | — |

内存建议 8 GB 起：RapidOCR（CPU）与 BM25 建索引都比较吃内存。

---

## 2. 数据库准备

### 2.1 MySQL（业务库）

```bash
mysql -u root -p -e "CREATE DATABASE ai_rag DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u root -p ai_rag < ai_rag.sql
```

`ai_rag.sql` 内容：25 张表的建表语句 + 示例数据（3 个知识库、11 篇示例文档、已切好的片段、3 套检索策略、3 个问答应用、11 个 Prompt 模板、3 个演示账号、工具注册项等）。

确认导入成功：

```bash
mysql -u root -p ai_rag -e "SELECT COUNT(*) FROM knowledge_base; SELECT COUNT(*) FROM knowledge_chunk;"
```

字符集必须是 `utf8mb4`，否则中文与 emoji 会报 `Incorrect string value`。

### 2.2 PostgreSQL + pgvector（向量库）

先安装 pgvector 扩展：

| 平台 | 安装方式 |
| --- | --- |
| Ubuntu/Debian | `sudo apt install postgresql-16-pgvector` |
| macOS | `brew install pgvector` |
| Windows | 参考 [pgvector 安装说明](https://github.com/pgvector/pgvector#installation)（vcpkg / 预编译包），把 `vector.dll` 放进 PostgreSQL 的 `lib` 目录 |
| Docker | 直接用 `pgvector/pgvector:pg16` 镜像 |

然后建库导入：

```bash
psql -U postgres -c "CREATE DATABASE ai_rag_vector;"
psql -U postgres -d ai_rag_vector -f ai_rag_vector.sql
```

`ai_rag_vector.sql` 内容：`CREATE EXTENSION vector` + `knowledge_chunk_vector` 建表 + btree 索引 + `ivfflat` 余弦索引（`lists=100`）+ 示例向量数据。

确认：

```bash
psql -U postgres -d ai_rag_vector -c "SELECT COUNT(*) FROM knowledge_chunk_vector;"
```

> `ivfflat` 索引在数据量很小（几百条）时可能不如顺序扫描快，这是正常现象；数据量上来后才会体现优势。重建索引可调 `lists` 参数。

---

## 3. 后端配置

编辑 `ai_rag/fastapi-app/settings.py`：

```python
TORTOISE_ORM = {
    "connections": {
        "default": {
            "engine": "tortoise.backends.mysql",
            "credentials": {
                "host": "localhost", "port": 3306,
                "database": "ai_rag", "user": "root", "password": "123456",  # ← 改成你的 MySQL 密码
                ...
            },
        },
    },
    ...
}

PGVECTOR = {
    "host": "localhost", "port": 5432,
    "database": "ai_rag_vector", "user": "postgres", "password": "123456",  # ← 改成你的 PG 密码
    "dimension": 1024,   # ← 必须与向量模型输出维度、vector(1024) 列一致
}

JWT_SECRET = "..."       # ← 生产环境换成自己的随机串
JWT_EXPIRE_HOURS = 24
```

注意事项：

- **`use_tz = False` 不要改成 `True`**。开着时 `auto_now_add` 生成 UTC 时间、而 `timezone` 配的是东八区，`create_time` 会早 8 小时。
- `echo: True` 会把每条 SQL 打到控制台，便于调试；生产环境建议改成 `False`，否则日志量很大。
- 模型 API Key 不在这个文件里，在管理端「AI 模型配置」页面写入数据库。

### 安装依赖

```bash
cd ai_rag/fastapi-app
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

依赖版本全部精确锁定。旧版 pip（≤ 23.x）在中文 Windows 上按 GBK 解码 `requirements.txt`，遇到非 ASCII 注释会报 `UnicodeDecodeError`——本文件已保持纯 ASCII 注释，如自己加中文注释请先升级 pip。

---

## 4. 前端配置

`ai_rag/vue/.env.development`：

```ini
VITE_BASE_URL='http://localhost:9090'
```

`ai_rag/vue/.env.production` 当前是占位值，**部署前必须改成真实后端地址**（例如 `https://qa.example.com/api` 或 `http://192.168.1.10:9090`）。

```bash
cd ai_rag/vue
npm install
```

---

## 5. 启动

### 5.1 开发模式

```bash
# 终端 1：后端
cd ai_rag/fastapi-app
python main.py
# http://localhost:9090 ，接口文档 http://localhost:9090/docs

# 终端 2：前端
cd ai_rag/vue
npm run dev
# http://localhost:5173
```

`main.py` 里已经处理了两个 Windows 特有的坑：

1. 启动时把 `jieba.initialize()` 丢进线程池预热，避免第一次 BM25 检索多等一两秒；
2. 用 `loop_factory` 显式指定 `SelectorEventLoop`——Windows 默认的 `ProactorEventLoop` 不被 psycopg 异步模式支持，会直接报 `Psycopg cannot use the 'ProactorEventLoop' to run in async mode`。

如果自己用 `uvicorn` 命令启动，要带上同一个 loop 工厂：

```bash
uvicorn main:app --host 0.0.0.0 --port 9090 --loop main:loop_factory
```

### 5.2 生产模式

后端（示例，多进程 + 关闭 reload）：

```bash
uvicorn main:app --host 0.0.0.0 --port 9090 --workers 4 --loop main:loop_factory
```

前端构建静态文件：

```bash
cd ai_rag/vue
npm run build       # 产物在 dist/
```

然后由 Nginx 托管 `dist/`，并把 API 反向代理到后端：

```nginx
server {
    listen 80;
    server_name qa.example.com;

    root /var/www/intelligent-qa/dist;
    index index.html;

    # History 路由：不存在的路径回落到 index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:9090/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # 流式问答（SSE）必须关掉缓冲，否则前端要等全部生成完才收到 delta
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 600s;
    }
}
```

使用 `/api/` 前缀时，前端 `VITE_BASE_URL` 要相应改成 `https://qa.example.com/api`，并且**构建前修改**（Vite 在构建时把变量写死进产物）。

> SSE 相关三件事：`proxy_buffering off`、`proxy_read_timeout` 调大、不要在前置层做响应压缩/缓存。否则页面会"看起来卡住"，实际是网关在攒数据。

---

## 6. 首次初始化清单

1. 登录管理端（`admin` / `admin`），**立即修改密码**。
2. 打开「AI 模型配置」，为三类模型填入百炼 API Key 并点「测试」：
   - 对话模型：`https://dashscope.aliyuncs.com/compatible-mode/v1` + `qwen-plus`
   - 向量模型：同上 `base_url` + `text-embedding-v4`，维度 `1024`
   - 重排模型：`https://dashscope.aliyuncs.com/api/v1` + `gte-rerank-v2`
3. 三类模型各启用一条（同一类型只允许一条启用）。
4. 用「文档管理」上传文档并依次解析 → 切分 → 向量化；或直接用示例数据（已导入）。
5. 到「检索测试」用示例知识库提一个能命中原文的问题，确认检索链路通。
6. 到「问答测试」选一个问答应用提问，确认流式回答与引用来源正常。
7. 生产环境替换 `JWT_SECRET`，并把示例账号密码改掉。

---

## 7. 数据维护

### 换向量模型 / 改向量维度

1. 停用旧的向量模型配置，启用新的；
2. 若维度变化，需要重建向量表（`vector(N)` 列宽是建表时固定的）；
3. 到「向量化」里按知识库清空向量，再逐篇重新执行向量化；
4. 最后重建 `ivfflat` 索引：`REINDEX INDEX idx_knowledge_chunk_vector_embedding;`

### 备份

```bash
mysqldump -u root -p ai_rag > backup-$(date +%F).sql
pg_dump -U postgres ai_rag_vector > backup-vector-$(date +%F).sql
```

两库要一起备份：向量表里冗余了片段内容与 `chunk_id`，与 MySQL 的 `knowledge_chunk.id` 必须对得上。恢复后如出现"检索到的片段在 MySQL 里找不到"，说明两份备份不是同一时刻的，重新向量化即可修好。

### 上传目录

`ai_rag/fastapi-app/files/` 同时承担上传目录与示例资料，**备份时不要漏掉**（数据库里存的是 URL 而不是文件本身）。

---

## 8. 排错清单

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 启动报 MySQL 连接失败 | 密码/端口不对，或 MySQL 未启动 | 核对 `settings.py`，`mysql -u root -p` 手动连一次 |
| 检索报 `Psycopg cannot use the 'ProactorEventLoop'` | 用了默认事件循环启动 | 用 `python main.py` 或加 `--loop main:loop_factory` |
| 检索报 `operator does not exist: vector <=> double precision[]` | 查询向量没包 `Vector()`（已在代码里处理，若改了 `vector_store.py` 需注意） | 回滚改动 |
| 写向量报维度不符 | `dimension` / `vector(1024)` / 模型输出三者不一致 | 三处对齐后清空向量重建 |
| 回答"知识库中未找到相关内容" | 真的没召回，或被阈值过滤 | 看「检索测试」阶段表：`0 条` 且提示"被阈值过滤"→ 调低阈值；真 0 条 → 检查是否已向量化 |
| 阈值调了没反应 | 当前分数量纲是 BM25 分数或 RRF 名次分 | 打开重排让量纲变成重排相关分，再配 `rerank_score_threshold` |
| `Prompt 模板 xxx 已被停用/内容为空` | 模板没启用或没内容 | 到「Prompt 模板」启用并补内容（不会静默回落默认提示词） |
| 上传后解析失败 | 文件格式/编码不支持，或 PDF 是加密/扫描件 | 看文档处理任务里的错误信息；扫描件会自动走 OCR，速度较慢 |
| 前端 404 / 跨域 | 后端未启动或前端 `VITE_BASE_URL` 指向错误 | 确认 9090 端口、`.env` 地址、`main.py` 的 CORS |
| 生产环境页面"卡住"不流式 | 网关缓冲了 SSE | Nginx 加 `proxy_buffering off`，调大 `proxy_read_timeout` |
| 中文乱码 | 数据库/表字符集不是 `utf8mb4` | 重建库为 `utf8mb4` 后重新导入 |
| 时间少 8 小时 | `use_tz` 被改成 `True` | 改回 `False` |
| `pip install` 报 GBK 解码错误 | 旧版 pip + 中文注释 | 升级 pip，或保持 `requirements.txt` 纯 ASCII |

---

## 9. 依赖版本说明

`requirements.txt` 中所有版本都是精确锁定（`==`），不要改成 `>=` 或 `~=`：

- LangChain / LangGraph 的 API 在小版本间也会变动，`RecursiveCharacterTextSplitter` 的参数、`StateGraph` 的条件边写法都改过；
- `text-embedding-v4` 需要 `check_embedding_ctx_length=False`（代码里已设置），否则百炼的 OpenAI 兼容接口返回 `contents is neither str nor list of str`；
- 重排模型没有 OpenAI 兼容接口，走 DashScope 原生 `text-rerank`，用 `httpx` 直接调用，不依赖 `dashscope` SDK。
