# PaiAgent - AI Agent 工作流可视化编排平台

## 项目概述

PaiAgent 是一个 AI Agent 工作流可视化编排与执行平台，允许用户通过拖拽节点、连线构建有向无环图（DAG）工作流，将大语言模型（LLM）、语音合成（TTS）等 AI 能力串联成端到端的智能处理流水线。

核心理念：**低代码、可视化、模块化** -- 用户无需编写代码，即可通过图形界面编排复杂的 AI Agent 工作流。

---

## 技术架构

### 整体架构

```
┌─────────────────────────────────────────────────┐
│                   Frontend                       │
│        Vue 3 + TypeScript + Vite + Vue Flow      │
│   Pinia 状态管理 / Ant Design Vue UI 组件库        │
├─────────────────────────────────────────────────┤
│              HTTP REST / WebSocket                │
├─────────────────────────────────────────────────┤
│                    Backend                        │
│           Python FastAPI (异步架构)                │
│   SQLAlchemy ORM / Alembic 迁移 / JWT 认证        │
├──────────────┬──────────────┬────────────────────┤
│   MySQL      │    Redis     │   文件存储 (Local)   │
│  数据持久化   │  缓存/会话   │   音频文件等         │
└──────────────┴──────────────┴────────────────────┘
```

### 前端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue 3 | ^3.5.25 | 响应式 UI 框架 |
| TypeScript | ~5.9.3 | 类型安全 |
| Vite | ^5.4.21 | 构建工具 |
| Vue Flow | ^1.48.2 | 节点画布编辑器 |
| Pinia | ^3.0.4 | 状态管理 |
| Ant Design Vue | ^4.2.6 | UI 组件库 |
| Axios | ^1.13.6 | HTTP 客户端 |
| Vue Router | ^4.6.4 | 路由管理 |
| Sass | ^1.98.0 | 样式预处理 |

### 后端技术栈

| 技术 | 版本要求 | 用途 |
|------|----------|------|
| FastAPI | >=0.110.0 | 异步 Web 框架 |
| Uvicorn | >=0.27.0 | ASGI 服务器 |
| SQLAlchemy | >=2.0 | 异步 ORM |
| aiomysql | >=0.2.0 | MySQL 异步驱动 |
| Alembic | >=1.13.0 | 数据库迁移 |
| Redis | >=5.0 | 缓存/会话管理 |
| python-jose | >=3.3.0 | JWT 令牌 |
| Passlib | >=1.7.4 | 密码哈希 |
| httpx | >=0.27.0 | 异步 HTTP 客户端 |
| Pydantic | >=2.0 | 数据校验与序列化 |

---

## 项目目录结构

```
paiagenone/
├── frontend/                     # 前端项目
│   ├── src/
│   │   ├── api/                  # API 请求层 (Axios 封装)
│   │   │   ├── request.ts        # Axios 实例与拦截器
│   │   │   └── workflow.ts       # 工作流 CRUD API
│   │   ├── components/           # 组件
│   │   │   ├── DebugDrawer/      # 调试抽屉面板
│   │   │   ├── FlowCanvas/       # Vue Flow 画布
│   │   │   ├── NodeConfig/       # 节点配置面板
│   │   │   ├── NodeLibrary/      # 节点库侧边栏
│   │   │   └── Toolbar/          # 工具栏
│   │   ├── constants/            # 常量定义
│   │   │   └── node-types.ts     # 节点类型注册表
│   │   ├── router/               # Vue Router 路由
│   │   ├── stores/               # Pinia 状态管理
│   │   │   ├── workflow.ts       # 工作流核心状态
│   │   │   ├── debug.ts          # 调试会话状态
│   │   │   ├── node-registry.ts  # 节点注册表状态
│   │   │   └── ui.ts             # UI 面板状态
│   │   ├── styles/               # 全局样式
│   │   ├── types/                # TypeScript 类型定义
│   │   │   └── workflow.ts       # 工作流相关类型
│   │   ├── utils/                # 工具函数
│   │   │   └── variable-parser.ts # 模板变量解析
│   │   ├── views/                # 页面视图
│   │   ├── App.vue               # 根组件
│   │   └── main.ts               # 入口文件
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── backend/                      # 后端项目
│   ├── app/
│   │   ├── api/
│   │   │   ├── deps.py           # 依赖注入 (数据库会话)
│   │   │   └── v1/
│   │   │       ├── auth.py       # 认证 API (登录/注册/当前用户)
│   │   │       ├── workflows.py  # 工作流 CRUD API
│   │   │       ├── executions.py # 执行记录 API
│   │   │       ├── ws.py         # WebSocket 实时执行
│   │   │       └── router.py     # 路由汇总
│   │   ├── core/
│   │   │   ├── security.py       # JWT/密码工具
│   │   │   └── exceptions.py     # 自定义异常
│   │   ├── engine/               # 工作流执行引擎
│   │   │   ├── graph.py          # DAG 图解析与拓扑排序
│   │   │   ├── context.py        # 执行上下文与变量解析
│   │   │   ├── executor.py       # 工作流执行器
│   │   │   └── nodes/            # 节点处理器
│   │   │       ├── base.py       # 基类与注册装饰器
│   │   │       ├── input_node.py
│   │   │       ├── llm_node.py
│   │   │       ├── tts_node.py
│   │   │       └── output_node.py
│   │   ├── models/               # SQLAlchemy ORM 模型
│   │   │   ├── user.py           # 用户模型
│   │   │   ├── workflow.py       # 工作流 + 版本模型
│   │   │   └── execution.py      # 执行记录模型
│   │   ├── providers/            # AI 服务提供者
│   │   │   ├── llm/              # LLM 提供者
│   │   │   │   ├── base.py       # LLM 抽象基类
│   │   │   │   ├── deepseek.py   # DeepSeek (Mock)
│   │   │   │   ├── qwen.py       # 通义千问 (Mock)
│   │   │   │   ├── zhipu.py      # 智谱 (Mock)
│   │   │   │   ├── aiping.py     # AIPing (Mock)
│   │   │   │   └── factory.py    # LLM 工厂
│   │   │   └── tts/              # TTS 提供者
│   │   │       ├── base.py       # TTS 抽象基类
│   │   │       ├── cosyvoice.py  # CosyVoice (Mock)
│   │   │       └── factory.py    # TTS 工厂
│   │   ├── schemas/              # Pydantic 请求/响应模型
│   │   ├── utils/                # 工具函数
│   │   │   ├── template.py       # 模板变量解析引擎
│   │   │   └── storage.py        # 文件存储工具
│   │   ├── config.py             # 配置管理 (环境变量)
│   │   └── main.py               # FastAPI 应用入口
│   ├── alembic/                  # 数据库迁移
│   ├── storage/                  # 本地文件存储
│   ├── tests/                    # 测试
│   └── requirements.txt          # Python 依赖
│
├── SUMMARY.md                    # 项目总结文档 (本文件)
└── USER_GUIDE.md                 # 用户使用手册
```

---

## 核心功能模块

### 1. 可视化画布编辑器

基于 Vue Flow 实现的节点画布，支持：

- **拖拽添加节点**：从左侧节点库拖拽节点到画布
- **连线建立关系**：在节点端口之间拖拽创建有向边
- **节点配置**：点击节点在右侧面板编辑参数
- **画布操作**：缩放、平移、小地图导航

### 2. 节点类型系统

平台支持 7 种节点类型，分为 3 大类：

| 类别 | 节点类型 | 说明 |
|------|----------|------|
| **I/O** | Input | 接收用户输入文本 |
| **I/O** | Output | 聚合最终输出结果 |
| **LLM** | DeepSeek | DeepSeek 大语言模型 |
| **LLM** | 通义千问 (Tongyi) | 阿里云通义千问模型 |
| **LLM** | 智谱 (Zhipu) | 智谱清言 GLM 模型 |
| **LLM** | AIPing | AIPing 大语言模型 |
| **Tool** | TTS (CosyVoice) | 语音合成节点 |

每个节点通过 `NODE_REGISTRY` 注册，定义了：
- 节点颜色标识
- 默认配置参数
- 输入/输出端口类型

### 3. 工作流执行引擎

后端核心引擎负责工作流的解析与执行：

```
用户输入 → 图解析 (Kahn拓扑排序) → 按序执行节点 → 实时推送进度 → 返回结果
```

**关键组件**：

- **graph.py (图解析器)**：使用 Kahn 算法对 DAG 进行拓扑排序，检测环形依赖，构建邻接表
- **context.py (执行上下文)**：管理节点输出存储、模板变量 `{{node_id.field}}` 解析
- **executor.py (执行器)**：按拓扑序逐节点执行，收集上游输入，调用对应 Handler，通过回调函数推送进度事件
- **nodes/ (节点处理器)**：基于 `@register_node_handler` 装饰器注册的处理器工厂，每种节点类型对应一个 Handler

### 4. Provider 抽象层

使用工厂模式抽象 AI 服务提供者，支持运行时切换：

- **LLM Provider Factory**：统一 `generate()` / `stream()` 接口，注册 DeepSeek、通义千问、智谱、AIPing 四个提供者
- **TTS Provider Factory**：统一 `synthesize()` 接口，注册 CosyVoice 提供者

当前所有 Provider 均为 Mock 实现，返回模拟数据，便于前端开发和引擎测试。接入真实 API 只需实现对应 Provider 的 `generate()` / `synthesize()` 方法。

### 5. 实时通信 (WebSocket)

调试执行通过 WebSocket 连接实现实时进度推送：

**消息协议**：

| 事件类型 | 方向 | 说明 |
|----------|------|------|
| `start_debug` | Client → Server | 发起调试执行请求 |
| `node_start` | Server → Client | 节点开始执行 |
| `node_complete` | Server → Client | 节点执行完成 (含输出、耗时) |
| `node_error` | Server → Client | 节点执行失败 |
| `execution_complete` | Server → Client | 整个工作流执行完成 |

### 6. 模板变量系统

支持在节点配置中使用 `{{node_id.field}}` 语法引用上游节点输出：

- 前端 `variable-parser.ts` 提供变量解析与提示
- 后端 `template.py` 使用正则 `\{\{([^}]+)\}\}` 在执行时替换变量值
- 执行上下文 `ExecutionContext.resolve()` 统一处理变量解析

---

## API 接口

所有 REST API 路径前缀为 `/api/v1`。

### 认证模块

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/auth/login` | 用户登录，返回 JWT Token |
| POST | `/api/v1/auth/register` | 用户注册 |
| GET | `/api/v1/auth/me` | 获取当前用户信息 |

### 工作流模块

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/workflows` | 创建工作流 |
| GET | `/api/v1/workflows` | 获取工作流列表 |
| GET | `/api/v1/workflows/{id}` | 获取单个工作流详情 |
| PUT | `/api/v1/workflows/{id}` | 更新工作流 (含版本管理) |
| DELETE | `/api/v1/workflows/{id}` | 删除工作流 |

### 执行模块

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/executions/debug` | 同步调试执行 |
| WS | `/api/v1/ws/executions` | WebSocket 实时执行 |

---

## 数据模型

### User (用户)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Integer (PK) | 主键 |
| username | String(50) | 用户名 (唯一) |
| hashed_password | String(128) | 哈希密码 |
| is_active | Boolean | 是否启用 |
| created_at | DateTime | 创建时间 |

### Workflow (工作流)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | String(36) UUID | 主键 |
| name | String(100) | 工作流名称 |
| description | Text | 描述 |
| user_id | Integer (FK) | 所属用户 |
| created_at | DateTime | 创建时间 |
| updated_at | DateTime | 更新时间 |

### WorkflowVersion (工作流版本)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | String(36) UUID | 主键 |
| workflow_id | String(36) FK | 所属工作流 |
| version | Integer | 版本号 |
| graph_data | JSON | 节点与边的完整图数据 |
| is_current | Boolean | 是否为当前版本 |
| created_at | DateTime | 创建时间 |

### Execution (执行记录)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | String(36) UUID | 主键 |
| workflow_id | String(36) FK | 所属工作流 |
| version_id | String(36) FK | 执行的版本 |
| status | String | pending/running/success/failed |
| input_data | JSON | 用户输入 |
| output_data | JSON | 执行输出 |
| started_at | DateTime | 开始时间 |
| finished_at | DateTime | 结束时间 |

---

## 状态管理 (Pinia Stores)

| Store | 文件 | 职责 |
|-------|------|------|
| `useWorkflowStore` | stores/workflow.ts | 管理画布节点、边、选中状态；提供 addNode/removeNode/updateNodeConfig/addEdge 等方法 |
| `useDebugStore` | stores/debug.ts | 管理 WebSocket 连接、调试会话、执行事件时间线、音频播放 URL |
| `useNodeRegistryStore` | stores/node-registry.ts | 管理可用节点类型注册表，提供按类别筛选 |
| `useUIStore` | stores/ui.ts | 管理 UI 面板显示状态 (节点库/配置面板/调试抽屉) |

---

## 设计模式与架构决策

1. **工厂模式 (Provider)**：LLM/TTS 通过工厂类实例化，新增提供者只需实现基类并注册
2. **装饰器注册 (Node Handler)**：`@register_node_handler("type")` 自动将处理器注册到全局映射
3. **DAG 拓扑排序**：Kahn 算法确保节点按依赖顺序执行，自动检测环形依赖
4. **版本管理**：每次保存工作流创建新版本，支持版本回溯
5. **Mock-First 策略**：所有外部 AI 服务先用 Mock 实现，保证前端/引擎可独立开发测试
6. **异步全链路**：FastAPI + SQLAlchemy Async + aiomysql 全异步架构，支持高并发

---

## 快速启动

### 1. 环境准备

**系统要求**：
- Python >= 3.10
- Node.js >= 20.11.0
- MySQL >= 8.0
- Redis >= 6.0

### 2. 数据库初始化

```bash
# 登录 MySQL
mysql -u root -p

# 创建数据库
CREATE DATABASE paiagent CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 3. 后端启动

```bash
# 进入后端目录
cd backend

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
# 复制 .env.example 为 .env 并按需修改
cp .env.example .env

# 数据库迁移
alembic upgrade head

# 启动后端服务
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

**后端服务地址**：
- API 文档：http://localhost:8000/docs
- WebSocket：ws://localhost:8000/api/v1/ws/executions

### 4. 前端启动

```bash
# 新终端窗口，进入前端目录
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

**前端访问地址**：http://localhost:5173

### 5. 系统访问

1. 打开浏览器访问：http://localhost:5173
2. 系统会自动连接后端 WebSocket 服务
3. 从左侧节点库拖拽节点到画布开始编排工作流
4. 点击调试按钮进行测试执行

### 6. 生产部署

```bash
# 前端构建
cd frontend
npm run build

# 后端生产启动（推荐使用 Gunicorn）
cd backend
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

## 当前状态

- 前端骨架完整，TypeScript 编译通过，Vite 构建成功
- 后端引擎核心功能完整，拓扑排序、变量解析、节点执行全链路可运行
- 所有 LLM/TTS Provider 为 Mock 实现
- WebSocket 实时调试通信已实现
- E2E 工作流执行测试 (Input → LLM → TTS → Output) 通过

---

## 后续扩展方向

1. **接入真实 LLM API**：为各 Provider 实现真实 HTTP 调用 (DeepSeek API, 通义千问 API 等)
2. **接入真实 TTS API**：实现 CosyVoice 真实语音合成
3. **用户认证完善**：完成 JWT 中间件与权限校验
4. **工作流版本管理 UI**：前端版本切换与对比
5. **更多节点类型**：图像生成、知识库检索、HTTP 请求、条件分支等
6. **执行历史**：记录与回放历史执行结果
7. **协作功能**：多用户工作流共享与权限管理
