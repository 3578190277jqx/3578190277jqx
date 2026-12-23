<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="QiXuan Ji — Backend & AI Application Developer" src="./assets/header-light.svg" width="100%" />
</picture>

<br />

专注于 **AI 应用工程化落地** 与 **后端业务系统开发**，具备 Python / FastAPI / LangGraph 智能体编排与 Java / Spring Boot 全栈业务系统的独立设计与实现经验。关注数据一致性、确定性校验与模型边界、持久化人工审批流（HITL）及可量化的工程评测（Eval）。

---

### Featured Projects · 核心工程项目

#### 1. [docflow-agent](https://github.com/3578190277jqx/docflow-agent) — 多模态单据解析与自动化审批工作流引擎

面向 **跨境电商供应链单据**（商业发票/装箱单）与 **制造业来料质检（IQC）** 双场景的 AI 应用工程系统，将非结构化 PDF/图像转化为带坐标溯源、确定性规则核验与 MCP 幂等回写的自动化审批流。

- **三层解析与视觉坐标溯源**：`PyMuPDF` 版面解析 → `RapidOCR (ONNX)` 本地离线扫描件识别 → 按需路由 `Ollama / OpenAI 兼容 VLM`；提取归一化 BBox 并通过 React + SVG 实现字段/异常/多行明细与原图双向高亮联动，相比全页 VLM 节省 **99.5% Token**。
- **LangGraph 编排与确定性 HITL**：基于 `LangGraph StateGraph` 串联接入/解析/MCP 查单/校验/决策 5 节点并记录 Span 耗时瀑布图；支持多行 SKU 算术与多测点公差矩阵核验、规则策略热配置与重跑（`revalidate`）、ERP/MES 主数据台账动态维护、BYOK VLM 连通性探测、`N`/`P` 快捷异常定位，以及 SQLite WAL 乐观锁审批。
- **标准 MCP Server、RAG 导出与量化 Eval**：基于 MCP v2 SDK 封装 ERP/MES 查单与幂等回写工具；支持结构化 JSON/CSV（UTF-8 BOM）与 **RAG-ready Markdown + `__provenance__` 坐标锚点**导出/一键复制、模拟飞书/钉钉/Slack 告警与运营看板、可配置 CORS 与上传路径防护；内置 14 份单据 Benchmark（Field Exact Match **99.32%**、Anomaly Recall **100%**、FPR **0.0%**）与 **25 项自动化测试**。

`Python` · `FastAPI` · `LangGraph` · `PyMuPDF` · `RapidOCR` · `VLM Tiered Routing` · `MCP Server` · `React` · `TypeScript` · `SQLite` · `Evals`

<br />

#### 2. [crossborder-copilot](https://github.com/3578190277jqx/crossborder-copilot) — 跨境电商 AI Agent 智能运营平台

面向跨境电商场景的 Modular Monolith AI 运营与工作流自动化平台，覆盖**商品智能上架与多语言合规**、**租户隔离 RAG 智能客服**与**确定性财务核算经营日报**三条完整业务闭环。

- **多步工作流与统一模型网关**：基于 FastAPI + LangGraph 编排业务流程，自研可插拔 Skills Registry 与 Unified LLM Gateway，支持本地 Ollama 与云端模型切换、超时/传输隔离与调用日志追踪。
- **混合检索与确定性边界**：基于 PostgreSQL + pgvector 构建知识库检索，结合确定性订单查询、财务毛利核算与平台发布状态严格校验（区分拒绝与未确认），避免模型幻觉直接污染业务状态。
- **全栈可运行交付**：配套 React + TypeScript + ECharts 企业级工作台（13 个运营视图）、Alembic 迁移、Docker Compose 生产式栈以及 160+ 自动化测试与 RAG 评测脚本。

`Python` · `FastAPI` · `LangGraph` · `PostgreSQL / pgvector` · `Redis` · `React` · `TypeScript` · `Docker`

<br />

#### 3. [order-exception-agent](https://github.com/3578190277jqx/order-exception-agent) — 跨境订单异常审批工作台

围绕“重复 Webhook 投递、并发乱序与跨进程持久化审批”设计的离线可复现状态机原型，严格隔离确定性业务判定与 LLM 建议。

- **幂等去重与乐观锁版本控制**：以 `(shop, order_id)` 为业务主键、按 `delivery_id` 持久去重；SQLite `BEGIN IMMEDIATE` 保证投递登记、工单状态与审计历史原子落库，过期页面审批会被版本校验拒绝。
- **可控模型建议边界**：可选 Ollama 仅通过 JSON Schema 与服务端白名单输出内部核查动作，模型无权直接批准、退款或回写外部店铺；完整单测覆盖并发重投、乱序事件、审计失败回滚与跨进程恢复。

`Python` · `SQLite` · `State Machine` · `Idempotency` · `Ollama Structured Outputs` · `Unit Testing`

<br />

#### 4. [enterprise-knowledge-agent](https://github.com/3578190277jqx/enterprise-knowledge-agent) — 企业知识与办事 Agent

面向企业内部制度问答与事务办理场景的 Python / FastAPI Agent 系统，覆盖制度检索、假期余额查询、请假草稿生成与人工确认全流程。

- **轻量检索与引用溯源**：采用中文双字分词结合 BM25 实现制度段落检索与来源标注，无重型向量数据库依赖。
- **可控工具调用与事务幂等**：服务端校验工具白名单与参数合法性；引入独立人工确认步骤，在 SQLite 事务内幂等落库，避免重复确认导致的重复扣减。
- **可观测与可测试**：内置 Web 演示界面、运行轨迹记录、评测脚本（`evals`）及自动化单元测试（`unittest`）。

`Python` · `FastAPI` · `BM25` · `SQLite` · `Human-in-the-Loop` · `Evals`

<br />

#### 5. [inferops](https://github.com/3578190277jqx/inferops) — AI 应用日志与 Runbook 本地排障助手

面向 AI 应用排障场景的本地分析工具，支持导入应用运行日志与运维 Runbook，按 `trace` 聚合检索故障证据并在回答中附带精确来源引用。

`Python` · `Log Analysis` · `Trace Retrieval` · `Runbook Grounding`

<br />

#### 6. [lab-reservation-repair-system](https://github.com/3578190277jqx/lab-reservation-repair-system) — 实验室设备预约与故障报修系统

涵盖学生、实验室管理员与超级管理员三端角色的全栈业务平台，包含 Web 管理端、微信原生小程序与统一后端服务，围绕设备台账、预约排期、审核签到与故障工单提供闭环管理。

- **并发预约与规则治理**：结合时间重叠 SQL 检测与 Redisson 分布式锁防范并发冲突，支持审核超时释放、爽约统计与黑名单控制。
- **工单事务与权限隔离**：故障受理通过数据库事务与 Outbox 机制记录受影响预约及通知，严格限制跨用户与跨实验室的数据访问边界。
- **完整部署链路**：提供 Flyway 数据库迁移、Nginx 反向代理、备份恢复脚本与 Docker Compose 配置（含 2C2G 轻量部署参数）。

`Java 8` · `Spring Boot` · `MyBatis-Plus` · `Sa-Token` · `MySQL 8` · `Redis / Redisson` · `Vue 3` · `微信小程序` · `Docker`

---

### Tech Stack · 技术栈

| Domain | Technologies |
| :--- | :--- |
| **AI & Agent Engineering** | `LangGraph` `LLM Tool Calling` `RAG (pgvector / BM25)` `Human-in-the-Loop` `Structured Outputs` `Evals & Tracing` |
| **Backend · 后端** | `Python` `FastAPI` `SQLAlchemy` `Alembic` `Java` `Spring Boot` `MyBatis-Plus` `Sa-Token` |
| **Data & Middleware · 数据与中间件** | `PostgreSQL` `pgvector` `MySQL` `Redis` `Redisson` `SQLite` `Flyway` |
| **Frontend · 前端与小程序** | `React` `TypeScript` `Vue 3` `Tailwind CSS` `ECharts` `Element Plus` `Vite` `微信原生小程序` |
| **Engineering · 工程化与部署** | `Docker` `Docker Compose` `Nginx` `Git` `GitHub Actions` `Pytest / Unittest` |

---

### Selected Experiments · 创意与交互作品

除核心业务与 AI 工程项目外，也通过轻量网页游戏与硬件看板探索交互设计与渲染：

| Project | Summary | Stack |
| :--- | :--- | :--- |
| [**xuan-passport**](https://github.com/3578190277jqx/xuan-passport) | 基于 ESP32-C3 的只读社交媒体消息徽章桌面看板 | `C` `ESP32-C3` |
| [**wish-coin-machine-demo**](https://github.com/3578190277jqx/wish-coin-machine-demo) | 许愿投币机：基于词库与随机种子动态组合关卡的浏览器平台跳跃小游戏 · [在线试玩](https://3578190277jqx.github.io/wish-coin-machine-demo/) | `HTML5` `JavaScript` |
| [**voxel-nightwatch-demo**](https://github.com/3578190277jqx/voxel-nightwatch-demo) | 方块守夜人：融合昼夜循环、水晶采集与炮塔升级的灯塔生存防御网页游戏 | `WebGPU` `WebGL2` |

---

### Links · 联系与主页

- **GitHub**: [github.com/3578190277jqx](https://github.com/3578190277jqx)
- **Location**: China
