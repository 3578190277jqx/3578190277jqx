<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="QiXuan Ji — Backend & AI Application Developer" src="./assets/header-light.svg" width="100%" />
</picture>

<br />

专注于 **后端业务系统** 与 **AI Agent 工程化落地**，具备 Java / Spring Boot 全栈业务系统以及 Python / FastAPI 检索与工具调用系统的独立设计与实现经验。关注数据一致性、可控的工作流边界与可验证的工程质量。

---

### Featured Projects · 核心工程项目

#### 1. [enterprise-knowledge-agent](https://github.com/3578190277jqx/enterprise-knowledge-agent) — 企业知识与办事 Agent

面向企业内部制度问答与事务办理场景的 Python / FastAPI Agent 系统，覆盖制度检索、假期余额查询、请假草稿生成与人工确认全流程。

- **轻量检索与引用溯源**：采用中文双字分词结合 BM25 实现制度段落检索与来源标注，无重型向量数据库依赖。
- **可控工具调用与事务幂等**：服务端校验工具白名单与参数合法性；引入独立人工确认步骤，在 SQLite 事务内幂等落库，避免重复确认导致的重复扣减。
- **可观测与可测试**：内置 Web 演示界面、运行轨迹记录、评测脚本（`evals`）及完善的自动化单元测试（`unittest`）。

`Python` · `FastAPI` · `BM25` · `SQLite` · `JavaScript` · `Automated Testing`

<br />

#### 2. [lab-reservation-repair-system](https://github.com/3578190277jqx/lab-reservation-repair-system) — 实验室设备预约与故障报修系统

涵盖学生、实验室管理员与超级管理员三端角色的全栈业务平台，包含 Web 管理端、微信原生小程序与统一后端服务，围绕设备台账、预约排期、审核签到与故障工单提供闭环管理。

- **并发预约与规则治理**：结合时间重叠 SQL 检测与 Redisson 分布式锁防范并发冲突，支持审核超时释放、爽约统计与黑名单控制。
- **工单事务与权限隔离**：故障受理通过数据库事务与 Outbox 机制记录受影响预约及通知，严格限制跨用户与跨实验室的数据访问边界。
- **完整部署链路**：提供 Flyway 数据库迁移、Nginx 反向代理、备份恢复脚本与 Docker Compose 配置（含 2C2G 轻量部署参数）。

`Java 8` · `Spring Boot` · `MyBatis-Plus` · `Sa-Token` · `MySQL 8` · `Redis / Redisson` · `Vue 3` · `Vite` · `Element Plus` · `微信小程序` · `Docker`

---

### Tech Stack · 技术栈

| Domain | Technologies |
| :--- | :--- |
| **Backend · 后端** | `Java` `Spring Boot` `MyBatis-Plus` `Sa-Token` `Python` `FastAPI` |
| **Data & Middleware · 数据与中间件** | `MySQL` `Redis` `Redisson` `SQLite` `Flyway` `Druid` |
| **Frontend & Mini-Program · 前端与小程序** | `Vue 3` `Element Plus` `Vite` `Pinia` `JavaScript` `HTML / CSS` `微信原生小程序` |
| **AI & Retrieval · AI 与检索** | `Agent Workflow` `LLM Tool Calling` `BM25` `Human-in-the-Loop` `Eval & Quality` |
| **Engineering · 工程化与部署** | `Docker` `Docker Compose` `Nginx` `Git` `Unit Testing` |

---

### Selected Experiments · 创意与交互作品

除核心业务与 AI 工程项目外，也通过轻量网页游戏探索交互设计与浏览器渲染：

| Project | Summary | Stack |
| :--- | :--- | :--- |
| [**wish-coin-machine-demo**](https://github.com/3578190277jqx/wish-coin-machine-demo) | 许愿投币机：基于词库与随机种子动态组合关卡的浏览器平台跳跃小游戏 · [在线试玩](https://3578190277jqx.github.io/wish-coin-machine-demo/) | `HTML5` `JavaScript` |
| [**voxel-nightwatch-demo**](https://github.com/3578190277jqx/voxel-nightwatch-demo) | 方块守夜人：融合昼夜循环、水晶采集与炮塔升级的灯塔生存防御网页游戏 | `WebGPU` `WebGL2` |

---

### Links · 联系与主页

- **GitHub**: [github.com/3578190277jqx](https://github.com/3578190277jqx)
- **Location**: China
<!-- 如需公开邮箱或个人博客，可取消下方注释并填写：
- **Email**: your-email@example.com
-->
