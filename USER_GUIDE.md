# PaiAgent 用户使用手册

## 快速开始

### 三步启动项目

1. **启动后端服务**
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

2. **启动前端服务**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. **访问系统**
   - 浏览器打开：http://localhost:5173
   - API 文档：http://localhost:8000/docs

---

## 目录

1. [环境要求](#环境要求)
2. [安装部署](#安装部署)
3. [启动服务](#启动服务)
4. [使用指南](#使用指南)
5. [节点说明](#节点说明)
6. [模板变量](#模板变量)
7. [调试执行](#调试执行)
8. [API 参考](#api-参考)
9. [配置说明](#配置说明)
10. [常见问题](#常见问题)

---

## 环境要求

### 后端

- Python >= 3.10
- MySQL >= 8.0
- Redis >= 6.0

### 前端

- Node.js >= 20.11.0
- npm >= 10.x

---

## 安装部署

### 1. 克隆项目

```bash
git clone <repository-url>
cd paiagenone
```

### 2. 后端安装

```bash
cd backend

# 创建 Python 虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt
```

### 3. 前端安装

```bash
cd frontend

# 安装 npm 依赖
npm install
```

### 4. 数据库配置

在 MySQL 中创建数据库：

```sql
CREATE DATABASE paiagent CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. 环境变量配置

在 `backend/` 目录下创建 `.env` 文件（参考 `.env.example`）：

```env
# 应用配置
APP_NAME=PaiAgent
DEBUG=true
SECRET_KEY=your-secret-key

# MySQL 配置
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your-password
MYSQL_DATABASE=paiagent

# Redis 配置
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0
REDIS_PASSWORD=

# JWT 配置
JWT_SECRET_KEY=your-jwt-secret
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=1440

# LLM API Keys (接入真实服务时填写)
DEEPSEEK_API_KEY=
QWEN_API_KEY=
ZHIPU_API_KEY=
AIPING_API_KEY=

# TTS 配置
COSYVOICE_API_KEY=
COSYVOICE_BASE_URL=

# 存储配置
STORAGE_PATH=./storage
AUDIO_BASE_URL=/storage/audio
```

### 6. 数据库迁移

```bash
cd backend
alembic upgrade head
```

---

## 启动服务

### 启动后端

```bash
cd backend
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

后端启动后：
- REST API 地址：`http://localhost:8000/api/v1`
- WebSocket 地址：`ws://localhost:8000/api/v1/ws/executions`
- API 文档（Swagger）：`http://localhost:8000/docs`

### 启动前端

```bash
cd frontend
npm run dev
```

前端启动后：
- 访问地址：`http://localhost:5173`

### 生产构建

```bash
cd frontend
npm run build
```

构建产物在 `frontend/dist/` 目录中。

---

## 使用指南

### 整体界面布局

```
┌──────────┬───────────────────────────┬──────────┐
│          │                           │          │
│  节点库   │        画布区域            │  配置面板 │
│  (左侧)  │    (中间，拖拽编排区)       │  (右侧)  │
│          │                           │          │
│          │                           │          │
│          │                           │          │
├──────────┴───────────────────────────┴──────────┤
│                   工具栏 / 调试面板                │
└─────────────────────────────────────────────────┘
```

### 第一步：添加节点

1. 在左侧 **节点库** 中找到需要的节点类型
2. 将节点拖拽到中间画布区域
3. 节点会在画布上显示，带有输入/输出端口

### 第二步：连接节点

1. 将鼠标移到源节点的 **输出端口**（节点右侧的小圆点）
2. 按住鼠标左键，拖拽到目标节点的 **输入端口**（节点左侧的小圆点）
3. 松开鼠标，一条连线建立完成

典型的工作流连接顺序：

```
Input → LLM → TTS → Output
```

### 第三步：配置节点

1. 单击画布上的任意节点
2. 右侧 **配置面板** 会显示该节点的可配置参数
3. 根据节点类型填写参数（模型选择、Prompt 模板、语音设置等）
4. 配置会自动保存

### 第四步：调试执行

1. 点击工具栏中的 **调试** 按钮，打开调试抽屉
2. 在输入框中输入测试文本
3. 点击 **执行** 按钮
4. 观察执行时间线，每个节点会依次显示执行状态：
   - 蓝色 - 正在执行
   - 绿色 - 执行成功
   - 红色 - 执行失败
5. 如果工作流包含 TTS 节点，执行完成后可播放生成的音频

---

## 节点说明

### Input 节点（输入）

**用途**：接收用户输入文本，作为工作流的起始节点。

- **输出端口**：text（文本类型）
- **输出字段**：`text` - 用户输入的原始文本

### LLM 节点

平台支持 4 种 LLM 节点，使用方式相同，区别在于调用的模型不同。

**通用配置项**：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| 模型名称 | 指定使用的具体模型 | 各提供者默认模型 |
| System Prompt | 系统提示词，定义 AI 角色 | 空 |
| Prompt 模板 | 用户提示词模板，支持变量引用 | `{{input.text}}` |
| Temperature | 生成温度（0-2），越高越随机 | 0.7 |
| Max Tokens | 最大生成 Token 数 | 2048 |

**LLM 节点类型**：

| 节点 | 提供者 | 默认模型 |
|------|--------|----------|
| DeepSeek | DeepSeek | deepseek-chat |
| 通义千问 | 阿里云 | qwen-turbo |
| 智谱 | 智谱 AI | glm-4 |
| AIPing | AIPing | aiping-default |

- **输入端口**：text（文本类型）
- **输出端口**：text（文本类型）
- **输出字段**：`text` - LLM 生成的文本回复

### TTS 节点（语音合成）

**用途**：将文本转换为语音音频。

**配置项**：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| Provider | TTS 服务提供者 | cosyvoice |
| Voice ID | 语音角色 | default |
| Speed | 语速（0.5-2.0） | 1.0 |
| Input Ref | 输入文本引用 | 自动从上游获取 |

- **输入端口**：text（文本类型）
- **输出端口**：audio（音频类型）
- **输出字段**：`audio_url` - 生成的音频文件 URL

### Output 节点（输出）

**用途**：汇聚工作流的最终输出结果。

**配置项**：

| 参数 | 说明 |
|------|------|
| 输出引用 | 可配置引用多个上游节点的输出 |
| 响应内容模板 | 使用模板变量组合最终响应 |

- **输入端口**：any（任意类型）
- **输出**：汇聚的最终结果数据

---

## 模板变量

### 语法

在节点配置中，可以使用 `{{node_id.field}}` 语法引用上游节点的输出。

### 示例

假设画布中有以下节点：
- 节点 ID `input_1`（Input 节点）
- 节点 ID `llm_1`（DeepSeek 节点）

在 LLM 节点的 Prompt 模板中，可以写：

```
请根据以下内容生成摘要：{{input_1.text}}
```

在 Output 节点的响应内容模板中，可以写：

```
原始输入：{{input_1.text}}
AI 回复：{{llm_1.text}}
```

### 变量解析规则

- `{{node_id.field}}`：引用指定节点的指定输出字段
- 变量在执行时实时解析，替换为实际值
- 如果引用的节点尚未执行或字段不存在，变量保持原样不替换

---

## 调试执行

### 调试流程

1. **打开调试面板**：点击界面上的调试按钮
2. **输入测试数据**：在文本框中输入要测试的内容
3. **发起执行**：点击执行按钮，前端通过 WebSocket 连接后端
4. **实时观察**：执行时间线实时更新每个节点的状态
5. **查看结果**：执行完成后查看输出结果和音频

### 执行事件时间线

调试面板展示的事件类型：

| 事件 | 说明 |
|------|------|
| `node_start` | 显示节点名称，状态变为"执行中" |
| `node_complete` | 显示节点输出摘要和执行耗时 (ms) |
| `node_error` | 显示错误信息，标记为红色 |
| `execution_complete` | 所有节点执行完毕，显示最终结果 |

### 音频播放

如果工作流包含 TTS 节点，执行完成后调试面板会显示音频播放器，可以直接播放合成的语音。

---

## API 参考

### 认证

#### 用户注册

```
POST /api/v1/auth/register
Content-Type: application/json

{
  "username": "your_username",
  "password": "your_password"
}
```

#### 用户登录

```
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "your_username",
  "password": "your_password"
}

响应:
{
  "access_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### 获取当前用户

```
GET /api/v1/auth/me
Authorization: Bearer <token>
```

### 工作流管理

#### 创建工作流

```
POST /api/v1/workflows
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "我的工作流",
  "description": "一个简单的对话工作流",
  "nodes": [
    {
      "id": "input_1",
      "type": "input",
      "position": {"x": 100, "y": 200},
      "data": {
        "label": "用户输入",
        "nodeType": "input",
        "category": "io",
        "inputs": [],
        "outputs": [{"id": "text", "label": "文本", "type": "text", "required": true}],
        "config": {}
      }
    }
  ],
  "edges": []
}
```

#### 获取工作流列表

```
GET /api/v1/workflows
Authorization: Bearer <token>
```

#### 获取工作流详情

```
GET /api/v1/workflows/{workflow_id}
Authorization: Bearer <token>
```

#### 更新工作流

```
PUT /api/v1/workflows/{workflow_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "更新后的名称",
  "nodes": [...],
  "edges": [...]
}
```

#### 删除工作流

```
DELETE /api/v1/workflows/{workflow_id}
Authorization: Bearer <token>
```

### WebSocket 调试

#### 连接

```
ws://localhost:8000/api/v1/ws/executions
```

#### 发送调试请求

```json
{
  "type": "start_debug",
  "workflow": {
    "nodes": [...],
    "edges": [...]
  },
  "input": "你好，请帮我写一首诗"
}
```

#### 接收执行事件

```json
// 节点开始
{"type": "node_start", "node_id": "input_1", "node_type": "input"}

// 节点完成
{"type": "node_complete", "node_id": "llm_1", "node_type": "deepseek", "output": {"text": "..."}, "duration_ms": 150}

// 节点错误
{"type": "node_error", "node_id": "llm_1", "error": "API 调用失败", "duration_ms": 50}

// 执行完成
{"type": "execution_complete", "output_data": {"text": "...", "audio_url": "/storage/audio/xxx.wav"}}
```

---

## 配置说明

### 环境变量一览

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `APP_NAME` | 否 | PaiAgent | 应用名称 |
| `DEBUG` | 否 | true | 调试模式 |
| `SECRET_KEY` | 是 | - | 应用密钥 |
| `MYSQL_HOST` | 是 | localhost | MySQL 地址 |
| `MYSQL_PORT` | 否 | 3306 | MySQL 端口 |
| `MYSQL_USER` | 是 | root | MySQL 用户 |
| `MYSQL_PASSWORD` | 是 | - | MySQL 密码 |
| `MYSQL_DATABASE` | 是 | paiagent | MySQL 数据库名 |
| `REDIS_HOST` | 否 | localhost | Redis 地址 |
| `REDIS_PORT` | 否 | 6379 | Redis 端口 |
| `REDIS_DB` | 否 | 0 | Redis DB 编号 |
| `REDIS_PASSWORD` | 否 | - | Redis 密码 |
| `JWT_SECRET_KEY` | 是 | - | JWT 签名密钥 |
| `JWT_ALGORITHM` | 否 | HS256 | JWT 算法 |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | 否 | 1440 | Token 有效期 (分钟) |
| `DEEPSEEK_API_KEY` | 否 | - | DeepSeek API Key |
| `QWEN_API_KEY` | 否 | - | 通义千问 API Key |
| `ZHIPU_API_KEY` | 否 | - | 智谱 API Key |
| `AIPING_API_KEY` | 否 | - | AIPing API Key |
| `COSYVOICE_API_KEY` | 否 | - | CosyVoice API Key |
| `COSYVOICE_BASE_URL` | 否 | - | CosyVoice 服务地址 |
| `STORAGE_PATH` | 否 | ./storage | 文件存储路径 |
| `AUDIO_BASE_URL` | 否 | /storage/audio | 音频文件访问路径前缀 |

### 存储目录

```
backend/storage/
└── audio/          # TTS 生成的音频文件
```

后端启动时会自动创建 `storage/audio/` 目录。音频文件通过 FastAPI 静态文件服务提供访问。

---

## 常见问题

### Q: 所有 LLM/TTS 返回的都是模拟数据？

A: 当前所有 Provider 均为 Mock 实现。接入真实服务需要：

1. 在 `.env` 文件中配置对应的 API Key
2. 在 `backend/app/providers/llm/` 或 `backend/app/providers/tts/` 下修改对应 Provider 的实现，将 Mock 逻辑替换为真实 HTTP API 调用

### Q: 如何新增一种节点类型？

需要修改以下文件：

1. **前端**：
   - `frontend/src/types/workflow.ts` - 在 `NodeType` 枚举中添加新类型
   - `frontend/src/constants/node-types.ts` - 在 `NODE_REGISTRY` 中注册新节点配置
   - `frontend/src/components/NodeConfig/configs/` - 创建新节点的配置组件

2. **后端**：
   - `backend/app/engine/nodes/` - 创建新的 Node Handler，使用 `@register_node_handler` 装饰器注册
   - 如需新的 Provider，在 `backend/app/providers/` 下添加

### Q: 工作流执行报"环形依赖"错误？

工作流必须是有向无环图 (DAG)。请检查节点之间的连线是否形成了环路，例如 A → B → C → A 的情况。删除造成环路的连线即可。

### Q: 前端构建失败，提示 Node.js 版本不兼容？

项目使用 Vite 5.x，要求 Node.js >= 20.11.0。请检查 Node.js 版本：

```bash
node -v
```

如版本低于要求，请升级 Node.js。

### Q: 如何在生产环境部署？

1. 前端：执行 `npm run build`，将 `dist/` 目录部署到 Nginx 等静态文件服务器
2. 后端：使用 `uvicorn app.main:app --host 0.0.0.0 --port 8000` 启动，建议配合 Gunicorn 使用
3. 配置 Nginx 反向代理，将 `/api` 请求转发到后端服务
4. 设置 `DEBUG=false`，配置正式的 `SECRET_KEY` 和 `JWT_SECRET_KEY`
