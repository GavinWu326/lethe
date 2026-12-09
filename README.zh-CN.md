<h1 align="center">Dream-as-a-Service</h1>

<p align="center">
  <strong>面向 AI 智能体的长期记忆生命周期服务。</strong><br>
  白天，智能体自由采集原始观察信号；夜晚，显式的 Dream 整理阶段将其沉淀为可召回的持久记忆。
</p>

<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/backend-FastAPI-0f766e?style=flat-square" alt="FastAPI" />
  <img src="https://img.shields.io/badge/frontend-React_%2B_Vite-0f172a?style=flat-square" alt="React + Vite" />
  <img src="https://img.shields.io/badge/storage-SQLite-2563eb?style=flat-square" alt="SQLite" />
  <img src="https://img.shields.io/badge/deploy-Docker_Compose-2496ed?style=flat-square" alt="Docker Compose" />
</p>

<p align="center">
  <img src="docs/images/frontend-hero.png" alt="Dream-as-a-Service — 神经元星图记忆观测站" width="920" />
</p>

## 它是什么

大多数智能体记忆系统最终都死于同一种问题：记得太多、没有边界，把早已过期的碎片当成事实反复召回。

Dream-as-a-Service 是一个可自托管的全栈参考实现，把智能体记忆建模成一套**有治理机制的生命周期系统**，而不是聊天归档库或被动向量桶：

| | 能力 | 设计出发点 |
|---|---|---|
| **观察信号接入** | 通过 `Observation` 接收来自对话、工具调用、事件和业务流的原始信号。 | 采集应当廉价，让智能体无负担记录过程信号，而不直接污染长期上下文。 |
| **Dream 整理引擎** | 通过显式 `DreamRun` 按作用域与类型聚类待处理信号，执行新建、强化、保鲜度刷新与沉睡归档。 | Dream 是治理层而非存储层，每一次记忆变更都会沉淀为可审计的 `DreamMutation`。 |
| **策展式召回与星图界面** | 通过 `/api/retrieve-context` 提供按作用域排序的召回接口，并将观察、记忆与整理记录渲染为神经元星座图。 | 未来会话继承的是经过整理的 `user`、`feedback`、`project`、`reference` 上下文，而不是原始日志堆。 |

## 工作机制

```text
智能体会话 / 工具调用
  --> POST /api/observations      （低成本采集原始观察信号）
    --> POST /api/dream-runs      （聚类、强化、刷新保鲜度、归档过期记忆）
      --> 持久记忆图谱              （user · feedback · project · reference + 变更审计）
        --> POST /api/retrieve-context  （为后续会话提供结构化上下文召回）
```

核心实体：

- **`Observation`** — 智能体运行或业务流中产生的原始信号。
- **`Memory`** — 跨会话保留的持久上下文，按 `scope_type`、`scope_id` 和四种记忆类型（`user`、`feedback`、`project`、`reference`）组织。
- **`DreamRun`** — 一次针对未处理观察信号的反思式整理过程。
- **`DreamMutation`** — 每次整理对记忆所做创建、强化或归档变更的审计记录。

首次启动时会自动加载内置演示数据（用户偏好、项目约束、团队参考和待吸收信号），开箱即可查看星图、手动触发 Dream 并测试召回。

## 快速运行

### Docker Compose 一键启动

```bash
git clone https://github.com/GavinWu326/dream-as-a-service.git
cd dream-as-a-service
docker compose up --build
```

- 前端界面：`http://localhost:3001`（Nginx 自动反代 `/api` 到后端）
- 后端与 API 文档：`http://localhost:8000/docs`

### 本地开发

**后端**（Python 3.10+）：

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**前端**（Node.js 18+）：

```bash
cd frontend
npm install
npm run dev
```

前端默认运行在 `http://localhost:5173`，如需指定自定义后端地址：

```bash
VITE_API_BASE_URL=http://localhost:8000/api npm run dev
```

**测试：**

```bash
cd backend
pytest
```

覆盖启动自动建库与种子数据加载、按作用域召回、手动触发 Dream 整理、星图数据组装以及新观察写入。

## API 一览

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/health` | 健康检查 |
| `GET` | `/api/overview` | 观察、记忆与 Dream 运行概览统计 |
| `GET` / `POST` | `/api/observations` | 查询或写入原始观察信号 |
| `GET` | `/api/memories` | 查询持久记忆（支持 `scope_type`、`scope_id`、`status` 过滤） |
| `GET` | `/api/memories/{id}` | 查看单条持久记忆详情 |
| `POST` | `/api/retrieve-context` | 面向下游智能体的上下文召回接口 |
| `GET` / `POST` | `/api/dream-runs` | 查看整理历史或手动触发一次 Dream |
| `GET` | `/api/dream-runs/{id}` | 查看单次 Dream 及其全部变更记录 |
| `GET` | `/api/constellation` | 获取神经元星图可视化数据 |

## 当前状态与边界

本项目处于 **pre-1.0 参考实现阶段**，已跑通端到端确定性整理引擎、SQLite 持久化、API 测试和 Docker Compose 交付。

以下能力尚未内置：

- 多租户鉴权与权限控制
- 定时后台 Dream Worker（当前通过 `POST /api/dream-runs` 手动触发）
- 向量语义重排与基于 LLM 的记忆合成摘要
- Dream 变更的人工审批流

## 目录结构

```text
backend/
  app/
    main.py                # FastAPI 入口、路由与启动种子数据初始化
    models.py              # SQLAlchemy 模型（Observation / Memory / DreamRun / DreamMutation）
    schemas.py             # Pydantic 请求与响应契约
    services/
      dream_engine.py      # 聚类、记忆整理、保鲜度衰减、召回与星图构建
      seed_data.py         # 启动默认演示数据
  tests/                   # pytest API 测试
frontend/
  src/
    components/            # HeroDreamscape、NeuralConstellation
    lib/                   # 类型化 API 客户端与领域类型
docs/images/               # 界面截图
docker-compose.yml         # 全栈本地编排（后端 + Nginx 前端）
```

技术栈：Python、FastAPI、SQLAlchemy、SQLite、Pytest、React、TypeScript、Vite、Docker。

---

<p align="center">
  <sub>一个好的记忆系统不只问“能存下什么”，更要问“什么值得穿过黑夜被真正留下”。</sub>
</p>
