> 一个写了 15 年 Java 的后端架构师，聊聊我怎么用 AI 工具干活的。
>
> 每个工具我都真的用过，每个坑我都真的踩过。不是科普，是实战记录。
>
> [![Powered by OrcaRouter](https://img.shields.io/badge/Powered_by-OrcaRouter-2563eb)](https://www.orcarouter.ai/ref/ref_825d8fa7b6be0d049af3)

---

- [我用 AI 做了什么](#我用-ai-做了什么)
- [产品线与工程样本](#产品线与工程样本)
  - [家伴助手（my-agent）：家庭 AI 助手](#家伴助手my-agent家庭-ai-助手)
  - [llmgw4j：Java 大模型 API 网关（已开源）](#llmgw4jjava-大模型-api-网关已开源)
  - [edu-all：教育微服务上的 AI 扩展床](#edu-all教育微服务上的-ai-扩展床)
  - [拾味食簿（family-menu-miniapp）：工程规范样本（非 AI 产品）](#拾味食簿family-menu-miniapp工程规范样本非-ai-产品)
  - [document-rag：AI 投标应答文档解析系统](#document-ragai-投标应答文档解析系统)
  - [rag-kb：企业知识库 RAG](#rag-kb企业知识库-rag)
  - [face-detection：本地人脸相册](#face-detection本地人脸相册)
  - [stack-kit：全栈工程基线 Skill](#stack-kit全栈工程基线-skill)
  - [本仓库：工具链方法论沉淀](#本仓库工具链方法论沉淀)
- [概览：AI IDE、Vibe Coding 与 Agent](#概览ai-idevibe-coding-与-agent)
  - [AI IDE：代码编辑器的第三次进化](#ai-ide代码编辑器的第三次进化)
  - [Vibe Coding：一种新的编程方式](#vibe-coding一种新的编程方式)
  - [Agent：大模型的"手和脚"](#agent大模型的手和脚)
  - [三者的关系](#三者的关系)
- [AI IDE / 编码 Agent 对比](#ai-ide--编码-agent-对比)
  - [编码面：IDE 与 CLI Agent](#编码面ide-与-cli-agent)
  - [协作面：多 Agent 平台](#协作面多-agent-平台)
  - [常用 Skills](#常用-skills)
  - [选型建议](#选型建议)
  - [我的日常组合](#我的日常组合)
- [Vibe Coding 体验](#vibe-coding-体验)
  - [起源](#起源)
  - [我的演进](#我的演进)
  - [适用场景决策树](#适用场景决策树)
  - [Prompt 技巧](#prompt-技巧)
  - [风险](#风险)
- [Hermes Agent 深度解析](#hermes-agent-深度解析)
  - [为什么选 Hermes Agent](#为什么选-hermes-agent)
  - [核心原理](#核心原理)
  - [插件与工具生态](#插件与工具生态)
  - [我的实战案例](#我的实战案例)
    - [案例 1：内容生产管线](#案例-1内容生产管线)
    - [案例 2：个人知识库（Wiki）](#案例-2个人知识库wiki)
  - [使用心得](#使用心得)
  - [周边工具链](#周边工具链)
    - [Skills Manager（技能管理）](#skills-manager技能管理)
    - [CC Switch（模型切换）](#cc-switch模型切换)
    - [cc-connect（远程桥接）](#cc-connect远程桥接)
    - [其他周边工具](#其他周边工具)
  - [推荐](#推荐)

---

# 我用 AI 做了什么

过去一年，我把 AI 从「偶尔玩玩」变成「每天必用」：一边用 Agent 搭带生产约束的系统，一边用 Agent 把日常内容与知识沉淀跑成流水线。

下列产品仓目前多为**私有 / 暂未开源**；本页只复述可公开说的架构与方法论，不提供源码入口。2026-12 增补的 4 个工程样本同样按各仓现有文档复述，未确认项一律标注「待补充」。

| 项目 | 可见性 | 技术 | 说明 |
| ------ | ------ | ------ | ------ |
| **my-agent / 家伴助手 Kinloop** | 私有 · 暂未开源 | Java 25 · Spring Boot 4.2.0 · AgentScope 2.1.0-BETA1 · Restate 2.11.0 | 家庭 AI 助手：单 Planner 直连家庭工具 + 人类确认制；PostgreSQL 权威 + Qdrant 检索 + Mem0 可选增强召回；Web/PWA；单实例，生产验收进行中 |
| **llmgw4j** | **公开 · Apache-2.0** | Java 25 · Spring Boot 4.1.2 · GraalVM 25 | 大模型 API 网关（**v0.5.1**）：WebFlux / 虚拟线程双数据面 + 一套治理层；八协议字节透传；SQLite V17 控制面 + 租户计费 + 幂等键 + 审批 + MCP 网关 |
| **edu-all** | 私有 · 未开源实验床 | Java 25 · Spring Boot 4.1.0-RC1 · Spring Cloud 2025.1.1 | 在线教育微服务全栈；`edu-llm` 扩展挂 AgentScope + MCP client/server（**本次未复核，状态待补充**） |
| **拾味食簿（family-menu-miniapp）** | 私有 · 暂未开源 | 微信云开发 · **v2.7.3** | 家庭协作食簿；无交易语义的个人主体合规版；v2.8 小爱语音代码与测试就绪但平台暂停开放、默认关闭；业务侧不做 LLM，用 AGENTS/CONTEXT/Issues 让 Agent 可维护 |
| **document-rag** | 待补充 | Java 21 · Spring Boot 4.2.0 · Vue 3 · SQLite | AI 投标应答文档解析（v0.2.0）：俄语招标 PDF/Word → 要求抽取 / 原文高亮 / 中俄对照；仍为 POC |
| **rag-kb** | 待补充 | Python · FastAPI/Celery · pgvector · RabbitMQ · MinIO | 企业知识库 RAG：多租户 RLS、Outbox 可靠处理、引用可追溯、原子版本切换、证据阈值拒答；14 项验收对照表 |
| **face-detection** | 待补充（README 带 GitHub 徽章） | Java 25 · Spring Boot 4.2 · Spring AI 2.1 · OpenCV 4.9 · Vue 3 | 本地人脸相册（v1.0.0）：YuNet/SFace ONNX 纯 CPU、128 维特征直落 MySQL、三档结论 + 人工复核 + qwen-vl 中文摘要 |
| **stack-kit** | 待补充（README 提供 skills add 安装入口） | SKILL.md + references + assets | 面向全栈项目的 Codex Skill：创建 / 只读检查 / 修复三种模式，六态结论 + 证据级别 + 公开产物隐私约束 |
| **热点内容生产** | 工作流 | Hermes Agent + Cron | 每日热点采集 → 提炼 → 去 AI 味 → 多平台分发 → Wiki / IM 归档；逐日记录「10 渠道稿全生成校验通过」 |
| **个人知识库** | 本地 Wiki（不在本仓） | Hermes Agent + LLMWiki | 实体 / 概念 / 对比三类页面，wikilinks 交叉引用，热点自动沉淀；**549 页（截至 2026-12-06）** |
| **macOS / 浏览器自动化** | 本地脚本 | Playwright · AppleScript · CLI | 搜索记录、Chrome 控制、备忘录 / 消息等本地自动化 |

本仓库（[my-ai-stack](https://github.com/leohou0430/my-ai-stack)）本身是**公开的工具链与方法论笔记**，不聚合上述产品源码；产品仓各自独立演进。可见性以各仓 README 自述为准：明确 Apache-2.0 开源的是 [llmgw4j](https://github.com/leohou0430/llmgw4j)，face-detection / stack-kit 带公开徽章或安装入口但未逐一确认，标注为待补充。

---

# 产品线与工程样本

下面几条是我最近真正花时间打磨的产品或工程样本，也是「AI 辅助写代码」之外，更接近「用 AI 把架构约束落地」的部分。

## 家伴助手（my-agent）：家庭 AI 助手

产品名现为 **家伴助手 Kinloop**，仓库与技术标识继续沿用 `my-agent`。这是当前最接近「完整 Agent 产品」的项目：不是 Demo Chat，而是带家庭边界、**人类确认制**、治理配额和可观测性的单实例服务。

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 家庭记事、分工与跟进；**模型只能提业务草稿，权限、删除与最终确认由人类在专门界面完成** |
| 技术架构 | Java 25 · Spring Boot **4.2.0** · AgentScope 2.1.0-BETA1 · Restate 2.11.0 · Maven reactor **7 模块**；单实例 + Web/PWA；PostgreSQL 权威（会话 / 草稿 / 额度 / 通知 outbox）；Qdrant 知识检索 + Mem0 **可选**增强召回；Authing JWT + 服务端家庭成员校验 |
| 核心功能 | 今日聚合、待办确认、日历 / 重复安排、学校通知整理（文字 + 截图 → 补问 → 原子确认）、账本 / 预算 / 周期账单、共享购物与手工订单售后、儿童资料（仅监护人）、家庭记忆、30 天回收站、站内通知（微信可选）、晚间简报（失败回退模板）、AG-UI SSE + A2UI 待办卡片（有限协议子集） |
| 解决难点 | 草稿 → 确认 → 接受 → 完成（提议人可 ≠ 确认人）；幂等收据与「结果未知不重复创建」；授权过滤先于分页；JWT 派生主体 + 家庭隔离；请求 / 并发 / 写入 / token 预算治理；Restate 可靠调度 |
| 创新点 | **A2UI 组件白名单 + 后端确定性 presenter**，模型不开放任意界面代码工具；草稿与来源会话 / 运行同事务保存、断流卡片可恢复；模型输出不能直接变成越权业务命令 |
| 可量化成果（工程指标） | clean test **849 项**零失败；隔离 PostgreSQL 验收 **98 项**（92 成功 / 2 失败 / 2 错误 / 2 条件跳过）；7 模块；A2UI 限额 64KiB / 256 操作 / 128 节点 / 深度 16 |
| 当前状态 | 单实例部署；**2026-12-07 两次发布未过启动健康检查、已回滚旧 JAR；全量业务门禁 14 项待验收**；旧家庭试用 2026-11-16 结束，102 条已结算记录但未建立可审计成功率 |
| 待补充 | 真实用户量 / 留存、生产验收通过率、性能与成本数据 |

```mermaid
graph TB
    Web["Web / PWA"] --> Auth["Authing JWT<br/>家庭成员校验"]
    Auth --> REST["REST /api/agent/chat"]
    Auth --> AGUI["AG-UI /agui/run<br/>SSE + A2UI 卡片"]
    REST --> Planner["Planner<br/>唯一 HarnessAgent 入口"]
    AGUI --> Planner
    Planner --> Tools["家庭授权查询 · 业务草稿<br/>学校通知 · 知识 · 摘要 · 受限记忆"]
    Tools --> Draft["待确认草稿<br/>模型不可直接写入"]
    Draft --> Human["人类 HTTP 确认<br/>加锁 + 幂等收据"]
    Human --> DB["PostgreSQL<br/>业务 · 会话 · 额度 · outbox"]
    Planner -.-> Qdrant["Qdrant 知识检索<br/>Mem0 可选增强召回"]
    DB --> Restate["Restate 可靠调度<br/>提醒 · 重复安排 · 晚间简报"]
    Restate --> DB
    DB --> Outbox["通知 outbox<br/>站内 · 微信可选"]
    style Planner fill:#1f6feb,stroke:#58a6ff,color:#fff
    style Human fill:#da3633,stroke:#f85149,color:#fff
    style DB fill:#9e6a03,stroke:#e3b341,color:#fff
    style Draft fill:#8957e5,stroke:#bc8cff,color:#fff
```

> 全景图见 `kinloop-architecture-light.png`（源文件为同目录 `.html`，可改后重新渲染）；2026-12 已按当前「单 Planner + 人类确认制」拓扑重绘。**历史拓扑（7 SubAgent / 多协议 / 桌面端）不再代表现状。**

**可公开复述的架构摘要：**

- 栈：Java 25、Spring Boot **4.2.0**、AgentScope **2.1.0-BETA1**、Restate **2.11.0**；Maven reactor **7 模块**（common / platform / agent-runtime / household / starter / integration-tests / eval）；Web 客户端 `clients/core` + `clients/web`
- 拓扑：**Planner 是唯一对话入口，直接调用家庭工具**；架构文档明确「没有专业 Agent 委派、spec 自动加载或 MCP 服务」。企业销售 / 客服 Agent、媒体生成、ragent 镜像、钉钉知识接入、CLI / Desktop 与 Agent Protocol **已退出产品**
- 协议：REST `/api/agent/chat`、AG-UI 标准 SSE `/agui/run`；对话内 **A2UI** 是有限协议子集（白名单组件 + 固定目录标识，非官方通用 renderer）。不再提供 Agent Protocol / ACP-stdio
- 人类确认：模型生成的安排只进入私有业务草稿；确认按「家庭 → 草稿 → 资源」加锁，执行与幂等收据同事务提交；结果未知时客户端保留原提案身份，不盲目重复创建
- 知识与记忆：Qdrant 知识检索（结果是资料不是指令）；Mem0 仅**可选**增强召回；PostgreSQL 中的会话状态是权威，外部增强记忆不替代它
- 家庭域：任务确认状态机、日历与重复安排（本地日历锚点物化）、账本（整数最小货币单位、纠错为撤销关联重记）、周期账单（不自动形成消费）、手工订单售后、育儿媒体（仅监护人）、30 天回收站、家庭记忆与可见范围导出
- 身份与治理：Authing JWT → 服务端派生受信主体（请求体身份不能替换）；家庭与儿童权限独立校验；请求 / 并发 / 家庭写入 / 模型 token 预算全部服务端治理
- 数据面：PostgreSQL 权威；Qdrant / Mem0 不承载家庭业务数据；单实例；附件与媒体需与数据库配对备份
- 部署与验收：单实例部署；**2026-12-07 两次发布未通过启动健康检查并回滚，全量业务门禁 14 项待验收**；本地测试不替代真实 Authing / Restate / 合成家庭验收
- 质量门禁：`./scripts/verify-public-release.sh` 公开提交预检；黑盒 eval 独立进程经 HTTP 验证模型行为；生产验收矩阵逐项记录构建 revision 与证据
- **待补充**：真实用户量 / 留存、生产验收通过率、性能与成本数据

对我来说，这个项目验证的不是「Agent 能不能聊天」，而是：**模型只提草稿、人类握最终确认权时，家庭边界、业务状态机、增强记忆与治理配额能不能同时站住。**

## llmgw4j：Java 大模型 API 网关（已开源）

[llmgw4j](https://github.com/leohou0430/llmgw4j) 是这批项目里**明确 Apache-2.0 开源**的一个（当前 **v0.5.1**，2026-12-03 发布）。一句话：**给 Java 团队看的模型网关**——不引入 Python/Go 组件，不改现有微服务治理习惯。

它是**可复现的参考实现与测量台**，不是 Kong / Higress / Envoy 的即插即用替代品。核心特色是「**一套治理层 + 两套可切换数据面 + 八协议字节透传 + 单进程 SQLite 控制面 + 可复现对照压测**」：

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 给 Java 团队看的模型数据面网关：字节保真透传 + LLM 语义治理；可复现参考实现与测量台，非即插即用替代品 |
| 技术架构 | JDK 25 · Spring Boot 4.1.2 · GraalVM 25；一套治理层 + WebFlux（Netty）/ 虚拟线程（Tomcat 11）双数据面 + 共用 `JdkHttpUpstream`；单进程 **SQLite 权威控制面（V17）**；Redis 仅可选治理后端 |
| 核心功能 | 八协议字节透传 + 受控跨协议转换（ADR-0008）；租户预付费计费与严格预算档位（ADR-0007/0009）；客户幂等键；审批工作流（ADR-0011）；MCP 网关（ADR-0010）；key 轮换 / HS256 JWT；语义缓存、Guardrail SPI、`/control/` 闭环、审计导出只读 token；重试 / 三段超时 / 加权 LB + 熔断；Micrometer / OTel |
| 解决难点 | 字节保真透传与语义治理分离；金额可证明上界（无输出上界即拒绝）；未知结果跨重启待对账、不静默记零；幂等键在认证后金额预留前判读；MCP 默认拒绝工具授权 + 执行前按参数摘要重校验 |
| 创新点 | 双数据面共用同一治理层与上游客户端 = **单变量对照实验**；原生 `@ExtensionPoint` 扩展机制（借鉴 Dubbo 命名但不依赖）；严格预算档位可证明最大计费消耗 |
| 可量化成果（工程指标） | **v0.5.1** · SQLite V17；`mvn clean verify` **1450 项**测试；v0.5.1 验收记录「默认及 4 种 profile 各 **1511 项**全绿、双引擎 JVM 各 14 组 native 契约」；8 协议 / 2 数据面 / 14 能力域；539 个 Java 源文件中 444 个格式化（两个测试数字口径不同，不混用） |
| 待补充 | 性能提升百分比（CHANGELOG **明令禁止宣称**）、真实生产流量 / 成本、业务用户数 |

```mermaid
graph TB
    Req["POST /v1/chat / responses / messages<br/>images / videos / embeddings / rerank / audio"] --> App["llmgw-app<br/>组合根"]
    App --> E1["WebFlux 数据面<br/>Netty · sendAsync"]
    App --> E2["虚拟线程数据面<br/>Tomcat 11 · 阻塞读"]
    E1 --> Gov["llmgw-governance<br/>鉴权 · 配额 · 计费 · 缓存 · 审计"]
    E2 --> Gov
    Gov --> Up["JdkHttpUpstream<br/>两引擎共用同一客户端"]
    App --> Ctl["llmgw-control + persistence<br/>账号/RBAC · SQLite 权威实例"]
    Ctl --> Store[("SQLite<br/>密钥 · token 账本<br/>路由 · 项目资源")]
    style App fill:#1f6feb,stroke:#58a6ff,color:#fff
    style Gov fill:#8957e5,stroke:#bc8cff,color:#fff
    style Ctl fill:#9e6a03,stroke:#e3b341,color:#fff
    style Up fill:#238636,stroke:#7ee787,color:#fff
```

- **协议面**：chat / responses / messages / images / videos / embeddings / rerank / audio-speech 八协议默认字节透传；协议是**路由维度而非转换维度**，但可显式启用 chat/responses/messages → DeepSeek Chat 的受控转换（ADR-0008）
- **双数据面**：WebFlux（Netty，反应式）与虚拟线程（Tomcat 11）共用同一治理层和上游客户端，唯一变量是并发模型——本质是**单变量对照实验**，不是功能叠加
- **治理与计费**：API key 运行时管理（SHA-256 哈希存储 + 轮换）、HS256 JWT 入口认证、租户预付费计费（统一充值/余额/透支、客户售价独立于上游成本、按调用冻结售价版本）、项目/key 两级持久 token 配额（原子在途预留 + 权威用量结算）、**严格预算档位**（ADR-0009，可证明最大计费消耗、无输出上界的调用拒绝）、**审批工作流**（挂起-重新准入，ADR-0011）、**客户幂等键**（`Idempotency-Key` 防重）、语义缓存、Guardrail SPI、重试退避 / 三段超时 / 加权 LB + 熔断
- **供应商与可观测**：`UpstreamAuthenticator` SPI（OpenAI 兼容 Bearer / Anthropic 原生 / Gemini 方言随路由选择，Gemini 为双向 HTTP 接入）；per-model 限流、跨 attempt 截止预算（`total-deadline-ms` / `X-LLMGW-Deadline`）、归因关联头（`X-LLMGW-Session-Id` / `X-LLMGW-Turn-Id`）；语义缓存用进程内余弦相似度检索（实测同义改写命中）、Micrometer / Prometheus 指标与 TTFT、`gen_ai.*` span 桥；Redis 故障默认 fail-closed（治理不可用返回 503 + `Retry-After`）
- **MCP 网关**（ADR-0010）：`/mcp/{server}` 四步准入、默认拒绝工具授权、工具过滤与调用再鉴权、Modern→Legacy 单向桥接；首版不做订阅/Tasks 扩展与服务端主动流式
- **控制面**：`/control/` 基于账号、会话、CSRF 和角色范围的 management 闭环；单进程 Java + SQLite 作为**权威实例**（密钥、累计 token 账本、项目资源、已发布路由统一持久化），Redis 只是可选治理后端，不支持多网关副本共享该数据库
- **扩展机制**：项目内原生 `@ExtensionPoint` / `META-INF/llmgw/extensions` / `Extensions`（参考 Dubbo 命名与惰性机制，但不依赖 Dubbo）；各能力域统一「聚合 parent + 一个 api + 每实现一个 child」，Maven Enforcer 强制单向无环。基础模块源码与传递依赖禁止 Spring/Reactor
- **Native**：GraalVM 25，两个引擎按 profile 各编一个二进制；官方 SDK 兼容、DeepSeek 真实调用、Linux amd64 双引擎 native 均有独立验收报告

**仍不做**（交给前置代理或上层平台）：WebSocket/gRPC 入口、HTTP/2 上游、Prompt 模板管理、SSE 流内容改写、A2A Agent 协议、内置 PII 改写、多副本共享 SQLite / 分布式配置发布、财务级硬预算内建。

在这之前我推荐的多模型网关是 OrcaRouter（见文末），llmgw4j 是**从"用网关"到"自己写网关"**的一步：把「字节保真透传」和「LLM 语义治理」这两件事在 Java 里做到可测、可对照。**v0.5.1** 在 v0.5.0 的计费 / 治理之上，补了上游截止时间与双引擎调用生命周期统一、SQLite V15–V17 账本与归档摘要、审批执行防重，以及 MCP 网关在 WebFlux 下的参数绑定修复。边界也更清楚：是单机可证明的参考实现，不是分布式网关集群；历史性能数字只证明对应冻结产物，新修复不自动继承旧成绩。生产边界与已知差距写在其 README 风险清单和发布说明里，不藏着。

## edu-all：教育微服务上的 AI 扩展床

edu-all 是一套完整的在线教育 Spring Cloud 微服务（网关、认证授权、用户、课程、订单、支付、评论、消息、前后端 BFF 等），长期用来跟前沿 Java / Cloud 栈。源码在 Gitee，**未开源**。（本节沿用上次记录；edu-all 不在本次 `gitwork` 复核范围内，版本与状态**待补充**。）

按当前 `README_CN.md` / `pom.xml` 实测的底座版本：

| 层 | 版本 |
| --- | --- |
| JDK / Spring / Spring Boot | 25 / 7.0.7 / **4.1.0-RC1** |
| Spring Cloud / Alibaba | 2025.1.1 / 2025.1.0.0 |
| Spring AI / Spring AI Alibaba | 2.0.0-M5 / 1.1.2.2 |
| MCP SDK BOM | 0.17.0 |
| 基础设施 | MySQL 9.7 · Redis 8.4 · MongoDB 8.2.3 · Nacos 3.2.1 · RocketMQ 5.3.4 · Seata 2.6 · OTel 0.144 · Prometheus 3.9 · OpenSearch 3.4 |

近期和 AI 相关的进展集中在 `edu-extensions/edu-llm`（尚未成为核心交易主路径）：

- `edu-ai-boot`：AgentScope harness 接入
- `edu-mcp-client` / `edu-mcp-server`：把 MCP 当作服务间工具边界来试
- 依赖面同时覆盖 Spring AI、LangChain4j 等，方便横向对比，而不是押单一框架
- 扩展层还有 `edu-agents` / `edu-djl-boot` / `edu-flow-boot` 等实验模块；课程服务做过 GraalVM Native Image

策略很明确：**先把微服务底座顶到较新的版本，再在扩展层挂 Agent / MCP，避免把实验能力焊死进核心交易路径。**

> 注：`README_CN.md` 里含有本地开发用的中间件账号密码示例，那类配置属于本地实验环境，与本文无关，也请勿照抄到任何公开环境。

## 拾味食簿（family-menu-miniapp）：工程规范样本（非 AI 产品）

现名 **拾味食簿**（仓库标识仍是 `family-menu-miniapp`），是微信云开发家庭协作食簿小程序。源码目前**暂未开源**。业务本身几乎不用 LLM——它出现在这份笔记里，是因为我把它当成「**非 AI 产品，如何用 Agent 友好工程规范维护**」的样本。

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 家庭协作食簿：厨房菜单本、想吃清单、家庭食簿、膳食日历、冰箱库存、买菜清单、可解释决策器、家庭动态、下厨统计、数据导出、内置菜谱发现；**个人主体合规版（v2.5.1 起）刻意去掉价格 / 金额 / 订单等交易语义** |
| 技术架构 | 微信云开发 + TDesign + mobx-miniprogram；**12 页面**（4 Tab + `recipe/` 2 + `family/` 6）；3 云函数统一 `{ action, data }` + zod 校验；`speaker-proxy/` 零依赖 SCF Web 函数（独立部署单元） |
| 核心功能 | 想吃清单 → 安排 → 做 → 记录的状态流、膳食日历、冰箱库存 / 临期、买菜清单、决策器推荐理由与负反馈（换个 / 就它了）、家庭动态横幅、「这个家一起做了 N 顿饭」、数据一键导出、发现页内置菜谱 |
| 解决难点 | 个人主体合规约束；架构审计静态扫描（裸调 `wx.cloud.callFunction` / `globalData` 直读 / action 校验清单 / `draftOrder` 散写与依赖声明）；node:test + miniprogram-simulate + jsdom 覆盖云函数纯逻辑 / 自定义组件 / 页面 JS / handler 编排 / 语音域 / 代理管线；组件级封面头像降级 |
| 创新点 | 用 `CONTEXT.md`（术语）/ `AGENTS.md`（实现事实）/ ADR / GitHub Issues 标签（`needs-triage` / `ready-for-agent` / `ready-for-human`）把角色边界写进仓库，让 Agent 可维护**非 AI 产品** |
| 可量化成果（工程指标） | **v2.7.3（含默认关闭的 v2.8 语音基础设施）**、12 页面、3 云函数、8 类测试覆盖 |
| 当前状态 | ⛔ 小爱开放平台已暂停开发者注册（无恢复时间表），`speakerEnabled` 默认 false —— **语音代码与测试已就绪，功能未开放** |
| 待补充 | 真机验收、用户 / 家庭数、小爱语音上线时间 |

> 版本口径更正：项目 `AGENTS.md` 自述为 v2.7.3，v2.8 语音只是默认关闭的基础设施；本文此前把「v2.8 语音接入」写成已上线亮点，与项目现状不符。

- 根目录 `CONTEXT.md` 管领域术语，`AGENTS.md` 管实现事实；另有 `CLOUD_SETUP.md` / `DEPLOY.md` / `docs/release/upload-checklist.md`
- ADR + GitHub Issues 驱动需求；标签区分 `needs-triage` / `ready-for-agent` / `ready-for-human` 等角色
- 云函数契约统一 `{ action, data }`（`manageFamily` / `manageMenu` / `sendNotify`）；封面 / 头像用组件级降级，而不是堆默认图
- 自动化测试覆盖云函数纯逻辑与自定义组件；`docs/prd/` 沉淀产品路线图与 PRD

结论：Agent 编码协作的上限，往往不取决于模型，而取决于**领域边界和文档是否写清楚**。

## document-rag：AI 投标应答文档解析系统

一个 v0.2.0 的 POC：把俄语招标文件里的要求整理成「有来源、可追溯、经业务确认」的清单。

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 俄语招标 PDF / Word → 抽取商务 / 技术 / 资质要求 → 原文高亮定位 → 中俄对照；产出的是**要求清单**而非应答文件 |
| 技术架构 | **v0.2.0（2026-12-04）** · Java 21 + Spring Boot 4.2.0 + Maven + Spring JDBC + Vue 3 + SQLite；PDFBox（保留页码）+ Apache POI（DOCX 段落 / 表格单元格）；MockProvider / DeepSeekProvider 双模；Python 实现归档 `legacy/python` |
| 核心功能 | 上传解析、LLM 抽取要求、原文高亮定位、中俄对照、评估入口（输出条目数 / 原文定位数 / 译文非空数） |
| 解决难点 | Python → Java 迁移兼容既有 `/api` 协议与 SQLite 表结构（首开旧库先建在线快照备份）；前 80 字符去重改全文去重；任何抽取分块失败即标记 failed 避免误报完成；原子领取 + 事务发布结果 |
| 创新点 | `CONTEXT.md` 把「要求 / 来源证据 / 抽取批次 / 清单版本 / 外发授权」分开定义，明确「**抽取批次 ≠ 审核结论**」；真实文件外发模型前需文件级授权（边界已立，未实现） |
| 可量化成果（工程指标） | v0.2.0、2 个**虚构**样例（代码生成的招标材料）、评估输出 3 类计数 |
| 待补充 | 真实标书召回率（README 原话「这些统计**不等于**真实标书召回率」）、OCR / 账号权限 / 人工审核 / 清单版本 / 文件外发授权（均标注未实现） |

> 定位是 POC，不是生产审核系统：项目文档明确「真实模型会外发文件文本，应先确认文件授权；首批审核工作流与文件级授权机制尚未实现」，且示例标书为虚构材料。

## rag-kb：企业知识库 RAG

一套把「多租户隔离、引用可追溯、版本一致」写进验收标准的企业知识库 RAG。

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 多租户、可追溯、版本一致的企业知识库检索问答；`LLM_PROVIDER=fake` 可离线跑通全链路 |
| 技术架构 | Python（FastAPI + Celery + Beat）+ PostgreSQL **pgvector** + RabbitMQ + MinIO + Vue 3 前端；Docker Compose 一键起 |
| 核心功能 | 预签名上传 → Outbox → 分块 / 向量 → 原子版本切换 → 带 `[S#]` 引用的问答 → SSE → 审计 |
| 解决难点 | 业务事务内写 Outbox、Beat 每 2s 投递保不丢；阶段心跳 + 前端 3s 轮询（**5s 内可见**）；幂等 `unique(version_id, seq)` + 内容哈希 clone 避免重复计算；**全部分块写完单事务切换 `active_version_id`**；RLS + 显式 tenant 过滤（Worker 用 BYPASSRLS 但仍显式过滤）；证据阈值拒答 `abstained` |
| 创新点 | 引用不跨权限（成员身份 + 文档未删 + 版本仍 active 三重校验）；删除一致性（软删 + 清空 `active_version_id` 同事务）；`Last-Event-ID` 断线续传 |
| 可量化成果（工程指标） | **14 项验收标准 ↔ 实现位置逐条对照表**；Outbox 2s / 前端 3s / 5s 可见 / SSE DB 轮询 150ms / 向量 1536 维 |
| 待补充 | 真实语料规模、召回率 / 延迟基准、生产部署实例 |

> 边界写得很清楚：首期权限粒度为**知识库级**，中文全文检索用 CJK 二元组 + `simple` 配置，OCR 未安装时明确返回 `ocr_unavailable`，SSE 用 DB 轮询而非 Redis Pub/Sub。

## face-detection：本地人脸相册

把公众号文章里的单点人脸 demo，补成一个能本地跑的完整产品（v1.0.0）。

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 本地可运行的「照片自动认人 + 中文描述」系统：账号体系、照片库、人脸库、人工复核、相册 / 时间线、AI 摘要、参数设置、后台作业 |
| 技术架构 | **v1.0.0（2026-12-04）** · Java 25 + Spring Boot 4.2.0 + Spring AI 2.1.0（DashScope 兼容）+ OpenCV 4.9（YuNet / SFace ONNX，37MB 本地加载，**纯 CPU**）+ Vue 3 + TS + Element Plus + MySQL 8 / Flyway；**10 张表** |
| 核心功能 | 照片批量上传（SHA-256 去重）/ 缩略图 / 按月时间线；三档结论 AUTO / PENDING / UNKNOWN；人物库 + 多张参考照 + 合并 + 注册后自动重判历史待确认人脸；人工复核（确认 / 指认 / 排除，结论默认锁定）；qwen-vl 中文摘要 + 结论变化自动 `STALE`；相册、统一搜索、参数即时生效、重建索引 |
| 解决难点 | 三遍检测（长边压 1920 → 原图全分辨率 → LAB / CLAHE 兜底）且 **增强图只用来找框、特征永远从原图裁**，避免注册 / 识别分布不一致；手写 EXIF 方向解析 + 「解码器已自行旋转」二次判断；余弦现算归一化并 clamp 到 [-1,1]（历史缓存写法曾让相似度跑到 1.2 导致阈值失效）；IoU 0.45 去重 |
| 创新点 | 128 维 float32 = `VARBINARY(512)` 直落 MySQL，**不依赖向量数据库**，内存暴力余弦；摘要失效机制（人脸结论变化 → `STALE` → 设置页可见待更新数）；未配 Key 时 Mock 兜底不阻塞功能 |
| 可量化成果（工程指标） | 自动识别阈值 **0.405**（且领先第二名 ≥0.05）/ 待确认 **0.27** / 最小人脸 40px / 长边 1920 / IoU 0.45；8 个前端页面、10 张表、4 项引擎冒烟 + 1 项 Testcontainers 全链路；面向 2 万张量级 |
| 待补充 | 真实 qwen-vl 线上联调（CHANGELOG 明确未做）、真实照片集识别准确率、更大规模向量索引 |

> 已知边界：未配 `DASHSCOPE_API_KEY` 时摘要是本地模板（页面标注 `mock-vlm`）；HEIC 依赖 macOS `sips`；比对为内存暴力余弦。

## stack-kit：全栈工程基线 Skill

把「怎样才算交付完成」写成编码 Agent 能执行的检查规则，而不是又一篇 AGENTS.md。

| 维度 | 现状（依据项目文档，2026-12） |
| --- | --- |
| 业务目标 | 面向全栈项目的 Codex Skill：创建工程基线、只读检查现有项目、或按检查结果修复缺口；回答「还缺什么、会影响什么、怎样才算完成」 |
| 技术架构 | `SKILL.md` + 9 类 `references/` 规则 + `assets/`（Java + Vue 可运行样板）+ `scripts/` 打包；`npx skills add leohou0430/stack-kit` 安装；不依赖私有仓库、本机路径或特定工具服务 |
| 核心功能 | **创建 / 只读检查 / 按检查结果修复**三种模式；按能力追加检查项（Web/API、登录、上传、持久化、检索 / 模型 / 调度、发布）；默认基线 Java + Vue（Spring Boot + Maven + Vite + Checkstyle + PostgreSQL/Flyway + 静态产物打进 JAR） |
| 解决难点 | 用「通过 / 失败 / 缺失 / 部分 / 未验证 / 不适用」**六态** + 证据级别（静态 / 隔离运行 / 目标环境运行）界定结论，不用「文档声称已配置」冒充通过；P0 / P1 / P2 按影响排序；高风险约束落实成门禁或行为测试，而非只写在文档里 |
| 创新点 | **公开产物隐私约束写进技能本身**：不得包含可关联来源项目的名称、仓库地址、目录、标识、域名、问题编号、私有验证结果或凭据；只读模式默认不改目标项目 |
| 可量化成果（工程指标） | 3 种模式 / 6 种结论状态 / 3 级优先级 / 9 类规则文件 + 2 个可运行样板 |
| 待补充 | 被安装 / 使用次数、在真实项目上的审计结果（不写来源项目信息） |

> 它是一组指令与模板，由代理读取后用所在环境的工具执行，**不是安装即自动扫描的后台服务**。

## 本仓库：工具链方法论沉淀

`my-ai-stack` 不放产品代码，只记录我怎么选 IDE、怎么划 Vibe Coding 边界、怎么把 Hermes / Skills / MCP / 远程桥接拼成日常工作流。下面两大部分（IDE / 多 Agent 协作 / Skills，以及 Hermes）仍然是这份笔记的主体。

---

# 概览：AI IDE、Vibe Coding 与 Agent

## AI IDE：代码编辑器的第三次进化

2021 年 Copilot 问世，2023 年 Cursor 出来，代码编辑器开始不一样了。以前是纯文本工具，现在能理解你的项目、帮你写代码、甚至帮你重构。这是大模型能力最早落地的场景。

```mermaid
graph LR
    A["文本编辑器<br>Vim · Emacs"] --> B["IDE<br>IntelliJ · Eclipse"] --> C["AI 原生 IDE<br>Cursor · Copilot"]
    style C fill:#9e6a03,stroke:#e3b341,color:#fff
    style B fill:#1f6feb,stroke:#58a6ff,color:#fff
```

| 工具 | 形态 | 我的用法 |
| ----- | ------ | ---------- |
| **Cursor** | AI 原生 IDE | 跨仓原型、Agent 改仓 |
| **Codex** | OpenAI 编码 Agent（CLI / IDE / Cloud） | 长任务、沙箱结对 |
| **Qoder** | Agentic Coding 平台（IDE + Quest） | Spec / 异步委派 |
| **ZCode** | Z.ai ADE，深度适配 GLM | 长上下文 GLM 编码 |
| **OpenCode** | 开源终端 / 桌面 Agent | BYOK、PR Review |
| **CC GUI** | Claude Code / Codex 等 CLI 的图形壳 | 不想泡终端时管多会话 |
| **JetBrains AI** | IntelliJ 生态 | Java 调试与重构 |

## Vibe Coding：一种新的编程方式

2025 年 Karpathy 发了条推文，说有一种新的编程方式叫 vibe coding，"忘掉代码本身，拥抱感觉"。说白了就是用自然语言告诉 AI 你想要什么，它来写代码。这其实是 AI IDE 的下一步：不只是辅助你写代码，而是让写代码这件事本身变得可选。

```mermaid
graph LR
    A["1950s 汇编"] --> B["1970s C"] --> C["1990s Java"] --> D["2010s 低代码"] --> E["2023 Copilot"] --> F["2025 Vibe Coding"]
    style F fill:#9e6a03,stroke:#e3b341,color:#fff
    style E fill:#238636,stroke:#7ee787,color:#fff
```

听起来挺好，但我自己的感受是：写个脚本、做个原型，确实快。但放到带生产约束的后端上，我还是不放心。我的做法是用它加速，但最终靠自己的经验把关——尤其是身份隔离、配额、双写一致性和协议边界这类地方。

## Agent：大模型的"手和脚"

Vibe Coding 是让 AI 帮你写代码，Agent 是让 AI 帮你干活。2025 年开始，Agent 从编程场景扩展到通用任务：规划任务、调用工具、操作浏览器、管理文件，自己把一整套流程跑完。

```mermaid
graph TB
    subgraph Agent["AI Agent"]
        LLM["大脑 LLM"]
        MEM["记忆系统"]
        PLAN["规划引擎"]
        LLM <--> MEM
        LLM <--> PLAN
    end
    subgraph Tools["工具集"]
        T1["文件"] --- T2["终端"] --- T3["浏览器"] --- T4["API"]
    end
    subgraph Exec["执行"]
        E1["本地终端"] --- E2["云端沙箱"] --- E3["浏览器"]
    end
    LLM --> Tools --> Exec -->|"观察结果"| LLM
    style Agent fill:#161b22,stroke:#30363d
    style Tools fill:#161b22,stroke:#30363d
    style Exec fill:#161b22,stroke:#30363d
```

这里面有几个绕不开的概念。ReAct 模式是所有 Agent 的基础，就是"想一想、做一做、看看结果、再想一想"这个循环。MCP 协议解决了工具连接的标准化问题，类似于 USB 之于硬件。上下文工程决定了 Agent 能看到什么信息，这一条往往比选哪个模型更影响效果。

## 三者的关系

```mermaid
graph TB
    LLM["大模型<br>基础能力"] -->|"能力支撑"| Agent["Agent<br>应用执行"]
    Agent -->|"应用落地"| VC["Vibe Coding<br>开发方式"]
    VC -->|"工具载体"| IDE["AI IDE<br>工具平台"]
    style LLM fill:#1f6feb,stroke:#58a6ff,color:#fff
    style Agent fill:#238636,stroke:#7ee787,color:#fff
    style VC fill:#9e6a03,stroke:#e3b341,color:#fff
    style IDE fill:#8957e5,stroke:#bc8cff,color:#fff
```

打个比方：大模型是引擎，Agent 是汽车，Vibe Coding 是驾驶方式，AI IDE 是驾驶舱。

---

# AI IDE / 编码 Agent 对比

编码工具已经不只是「一个编辑器 + 补全」。我自己把它拆成三层：**谁写代码**（IDE / CLI Agent）、**谁编排多人多 Agent**（协作平台）、**怎么把流程沉淀成可复用技能**（Skills）。

## 编码面：IDE 与 CLI Agent

| 工具 | 基础 | 核心优势 | 主要缺点 | 价格 / 许可 |
| ----- | ------ | ---------- | ---------- | ------ |
| **Cursor** | VS Code Fork | Agent 模式强，多根工作区协作顺 | 信用额度制，费用敏感 | $20-200/月 |
| **Codex** | OpenAI 编码 Agent | CLI / IDE 插件 / Cloud 一体；长任务与沙箱 | 生态绑 OpenAI / ChatGPT 套餐 | 套餐或 API |
| **Qoder** | Agentic Coding 平台 | IDE 结对 + Quest 异步委派；偏 Spec 全流程 | 商业闭源，生态较新 | 免费档 + 付费 |
| **ZCode** | Z.ai ADE | 以 Agent 对话为中心；深度适配 GLM 长上下文 | 模型侧偏 GLM / Z.ai 生态 | 桌面免费，模型按套餐/Key |
| **OpenCode** | 开源终端 / 桌面 Agent | 多 Provider、BYOK、轻量灵活 | 单产品深度不如 Cursor | 开源（可选付费通道） |
| **CC GUI** | CLI Agent 图形壳 | 给 Claude Code / Codex 等加桌面会话管理 | 名称撞车多，属社区壳非官方 | 开源社区项目 |
| **VS Code + Copilot** | VS Code 原生 | 生态最大，价格稳 | Agent 深度通常弱于专用 Agent IDE | $0-39/月 |
| **JetBrains AI** | IntelliJ 平台 | Java 重构 / Debug 仍是主场 | AI 能力相对后发 | 捆绑订阅 |

要点：

- **Codex** 这里指 OpenAI 现行编码 Agent（`openai/codex` CLI 等），不是 2021 年那个旧补全模型。
- **CC GUI** 是「给终端 Agent 套壳」，不是又一个模型；我用它管多引擎会话，真正干活的还是底下的 Claude Code / Codex。
- **ZCode** 和 Cursor 路线不同：编辑器不是主角，Agent 任务流才是。

## 协作面：多 Agent 平台

单 Agent 写代码够用一阵子；真正费神的是「多人 + 多 Agent + 多任务」怎么派活、怎么隔离、怎么验收。下面几款是我跟过的协作层（注意：**Orca ADE ≠ OrcaRouter**）。

| 平台 | 一句话定位 | 典型打法 | 备注 |
| ------ | ---------- | ---------- | ------ |
| **Multica** | 开源人机共仓：把 Coding Agent 当工作区队友 | Issue 指派给 Agent；Squad 队长路由；本机 daemon 跑 Claude Code / Codex / Cursor 等 | 可自托管；偏「工单委派」 |
| **Orca（ADE）** | 并行 Agent 开发环境：多 CLI + git worktree 隔离 | 同一提示扇出多个 Agent，比 diff 选赢家；本机编排，不拦流量 | MIT 开源桌面 ADE（onorca.dev）；**不是**模型网关 |
| **Loop** | 平凯星辰的人机协作空间：Agent 当「同事」 | 频道 / 话题 / `@` 显式唤醒；Soul / Agent / Instance 角色可带走 | 偏「同事共处」；与 Multica 常被对比 |
| **HiFox** | 多人多 Agent 看板指挥层 | 任务派给 Agent，worktree 并行；接 Claude Code / Codex / OpenCode / Hermes 等 CLI | 产品层免费，Token 走你已有 Agent；勿与 hifox.ai 内容站混淆 |

怎么选（我自己的粗分）：

- 要**开源自托管 + Issue 生命周期**：先看 Multica。
- 要**本机并行多 CLI、比方案**：先看 Orca ADE。
- 要**频道式长期共处、角色资产可迁移**：先看 Loop。
- 要**看板指派 + 团队上下文收件箱**：先看 HiFox。

它们大多**不替代** Cursor / Codex，而是站在执行层上面做派工与编排。

## 常用 Skills

Skills 是把「已经跑通的流程」写成 `SKILL.md`，下次直接加载。我高频用的几套：

| Skill / 套件 | 一句话 | 我怎么用 |
| ------ | ------ | ------ |
| **Superpowers** | 可组合交付工作流（头脑风暴 → 计划 → TDD → 调试 → 评审） | 复杂功能开工前先走流程技能，少跳步 |
| **grill-me / grilling** | 逼问式对齐：逐枝追问计划与设计，直到共同理解 | 架构决策、大重构前先 grill，逼自己把边界说清 |
| **OpenSpec** | 轻量 Spec-Driven Development：先对齐规格再写码 | `propose → apply → archive`；适合需求易漂的改动 |

另外还有项目内自建技能（重启调试器、浏览器验收、领域词表同步等）：原则是——**解决过一次的流程，就不要第二次全靠聊天临场发挥**。

## 选型建议

```mermaid
graph TB
    Start{"你卡在哪一层?"}
    Start -->|"写改代码"| Code{"偏好?"}
    Code -->|"IDE Agent"| Cursor["Cursor / Qoder / ZCode"]
    Code -->|"CLI / 沙箱"| CLI["Codex / OpenCode / Claude Code"]
    Code -->|"Java 重构"| JB["JetBrains + Agent"]
    Start -->|"多人多 Agent 派活"| Collab{"风格?"}
    Collab -->|"工单委派"| M["Multica"]
    Collab -->|"并行 worktree"| O["Orca ADE"]
    Collab -->|"频道同事"| L["Loop"]
    Collab -->|"看板指挥"| H["HiFox"]
    Start -->|"流程易漂"| Skill["Superpowers / grill-me / OpenSpec"]
    style Cursor fill:#8957e5,stroke:#bc8cff,color:#fff
    style CLI fill:#238636,stroke:#7ee787,color:#fff
    style JB fill:#da3633,stroke:#f85149,color:#fff
    style M fill:#1f6feb,stroke:#58a6ff,color:#fff
    style O fill:#1f6feb,stroke:#58a6ff,color:#fff
    style L fill:#9e6a03,stroke:#e3b341,color:#fff
    style H fill:#9e6a03,stroke:#e3b341,color:#fff
    style Skill fill:#21262d,stroke:#30363d,color:#fff
```

## 我的日常组合

| 场景 | 工具 | 原因 |
| ------ | ------ | ------ |
| Java Agent / 微服务主工程 | IntelliJ Debug + Cursor / Codex / Qoder / OpenCode | 调试仍靠 JetBrains；大块实现交给编码 Agent |
| GLM 长任务 / ADE 体验 | ZCode | Agent 中心布局 + GLM 长上下文 |
| CLI 会话不想泡终端 | CC GUI | 给 Claude Code / Codex 套图形壳 |
| 跨仓原型与文档 | Cursor | Agent 模式、多根工作区最顺 |
| 并行比方案 / worktree | Orca ADE | 多 CLI 同仓扇出，比 diff |
| 人机看板派活 | Multica / Loop / HiFox | 按「工单 / 同事 / 指挥台」选壳 |
| 需求对齐与规格 | grill-me · OpenSpec · Superpowers | 先对齐再动手，少返工 |
| 终端自动化 / 内容生产 | Hermes Agent | 多平台网关 + Skills + Cron |
| 手机远程指挥本机 Agent | cc-connect | 把本地编码 Agent 接到 IM |
| 多模型路由 | OrcaRouter | 网关层选模；**勿与 Orca ADE 混淆** |
| 自研模型网关 / 双引擎对照 | llmgw4j | 自己写的 Java 网关，测字节透传与治理开销；已开源 |

---

# Vibe Coding 体验

> 从手写每一行到"说人话写代码"，一个 15 年老兵的真实感受

## 起源

2025 年 Karpathy：

> *"There's a new kind of coding I call 'vibe coding', where you fully give in to the vibes, embrace exponentials, and forget that the code even exists."*

## 我的演进

```mermaid
graph LR
    A["2023 Copilot<br>Tab 补全"] --> B["2024 Chat 模式<br>复制粘贴"] --> C["2025 Agent 模式<br>你说目标它执行"]
    style C fill:#9e6a03,stroke:#e3b341,color:#fff
```

从 Copilot 的 Tab 补全（说实话对我这种老手帮助有限），到 Chat 模式（每次都要复制粘贴，上下文断裂），再到 Agent 模式（你说目标它自己去改文件、跑测试）。每一步都是质的飞跃。

## 适用场景决策树

```mermaid
graph TB
    Start{"适合 Vibe Coding?"}
    Start -->|"一次性脚本"| Y1["用完即弃"]
    Start -->|"个人原型"| Y2["速度优先"]
    Start -->|"样板代码"| Y3["高度模式化"]
    Start -->|"团队协作"| M["需要规范"]
    Start -->|"生产后端"| N1["需要深入理解"]
    Start -->|"核心基础设施"| N2["bug 可能崩溃"]
    style Y1 fill:#238636,stroke:#7ee787,color:#fff
    style Y2 fill:#238636,stroke:#7ee787,color:#fff
    style Y3 fill:#238636,stroke:#7ee787,color:#fff
    style M fill:#9e6a03,stroke:#e3b341,color:#fff
    style N1 fill:#da3633,stroke:#f85149,color:#fff
    style N2 fill:#da3633,stroke:#f85149,color:#fff
```

对我自己：样板、测试脚手架、文档同步可以大胆 Vibe；身份、配额、双写、协议兼容必须自己读完再合。

## Prompt 技巧

Vibe Coding 的效果，80% 取决于你的 Prompt 质量：

| 技巧 | 说明 |
| ------ | ------ |
| 说清楚技术栈 | 不要让 AI 自己选，它可能选一个你不熟的 |
| 描述行为而非实现 | "用户登录后跳转首页" 比 "用 redirect" 好 |
| 给出约束条件 | "不要用 class 组件"、"用 Java 25 record" |
| 分步骤描述 | 复杂需求拆成小步骤，每步给 Agent 执行 |
| 提供上下文 | "参考 UserService 的写法" 比从零开始好 |
| 先写领域词表 | `CONTEXT.md` / `AGENTS.md` 写清楚后，Agent 少发明术语 |

## 风险

几个实际风险。技术债：你不理解代码就没法优化和重构，跑得快但债务在涨。安全漏洞：AI 会生成有 SQL 注入、XSS 问题的代码，它不替你把安全关。调试困难：出了 bug 你不懂逻辑，排查起来很痛苦。能力退化：长期依赖 AI，手写代码的感觉会变钝。多租户与密钥：Agent 很爱把本地配置、真实 Key、个人路径写进文档——公开仓库必须单独过一遍脱敏。

---

# Hermes Agent 深度解析

Claude Code、Cursor Agent 我都用过，最后选了 Hermes Agent 当**日常自动化主力**。编码主战场仍在 Cursor / JetBrains；Hermes 更擅长「跨消息平台网关 + 定时任务 + 可复用技能」。

## 为什么选 Hermes Agent

```mermaid
graph LR
    subgraph Hermes["Hermes Agent"]
        H1["开源"] --- H2["多平台网关"] --- H3["技能系统"] --- H4["持久记忆"] --- H5["20+ 模型"] --- H6["定时任务"]
    end
    subgraph Others["其他 Agent"]
        O1["Claude Code<br>终端为主"] --- O2["Codex CLI<br>终端为主"] --- O3["Cursor Agent<br>以 IDE 为主"]
    end
    style Hermes fill:#238636,stroke:#7ee787,color:#fff
    style Others fill:#21262d,stroke:#30363d
```

| 特性 | Hermes Agent | Claude Code | Codex CLI |
| ------ | :---: | :---: | :---: |
| 开源 | ✅ | ❌ | ✅ |
| 多平台网关 | ✅ (Telegram/Discord/Slack/钉钉...) | ❌ | ❌ |
| 技能系统 | ✅ (跨 IM + Cron 可复用) | ✅ (终端/IDE Skills) | 有限 |
| 持久记忆 | ✅ (跨 session) | 有限 | ❌ |
| 多模型切换 | ✅ (20+ provider) | 仅 Claude | 仅 OpenAI |
| 定时任务 | ✅ (cron) | ❌ | ❌ |

Hermes 的差异不在「有没有技能文件」，而在**网关 + Cron + 技能**能拼成可无人值守的日常流水线。

## 核心原理

```mermaid
graph TB
    subgraph Core["Agent 核心循环"]
        A["1. 构建 System Prompt"] --> B["2. 调用 LLM"]
        B --> C{有 tool_calls?}
        C -->|"是"| D["3. 分发工具调用"] --> E["4. 收集结果"] --> B
        C -->|"否"| F["5. 返回文本响应"]
    end
    subgraph Memory["记忆系统"]
        M1["Memory<br>用户主动告诉"] --> Session["当前会话"]
        M2["Hindsight<br>Agent 自己学到"] --> Session
    end
    subgraph Skills["技能系统"]
        S1["SKILL.md<br>步骤 + 规范"] --> S2["加载到上下文"]
        S2 --> S3["Agent 按步骤执行"]
    end
    Core --- Memory --- Skills
    style Core fill:#161b22,stroke:#30363d
    style Memory fill:#161b22,stroke:#30363d
    style Skills fill:#161b22,stroke:#30363d
```

**关键机制：**

- **工具调用（Tool Use）**：LLM 通过 JSON Schema 定义的工具接口与外部世界交互
- **上下文压缩**：对话接近 token 上限时自动压缩历史，保留关键信息
- **技能加载**：SKILL.md 注入 System Prompt，Agent 严格按步骤执行
- **子任务委派**：`delegate_task` 可以并行生成多个子 Agent 处理不同任务
- **MCP 协议**：通过 Model Context Protocol 连接任意外部工具

## 插件与工具生态

Hermes Agent 厉害的地方不是自带多少功能，而是你能往上面加东西。插件、工具、技能、消息平台，按需拼。

```mermaid
graph TB
    subgraph Platforms["消息平台"]
        P1["Telegram"] --- P2["Discord"] --- P3["Slack"] --- P4["钉钉"] --- P5["飞书"] --- P6["微信"]
    end
    subgraph Tools["工具集"]
        T1["web"] --- T2["terminal"] --- T3["file"] --- T4["browser"] --- T5["vision"]
        T6["tts"] --- T7["image_gen"] --- T8["video"] --- T9["spotify"] --- T10["homeassistant"]
    end
    subgraph Plugins["插件"]
        PL1["security-guidance"] --- PL2["browser-use"] --- PL3["firecrawl"]
        PL4["fal · xai"] --- PL5["google_meet"] --- PL6["tavily"]
    end
    subgraph Skills["技能"]
        SK1["content-pipeline"] --- SK2["auto-chat"] --- SK3["xurl"]
        SK4["humanizer"] --- SK5["claude-code"] --- SK6["blogwatcher"]
    end
    Platforms --- Tools --- Plugins --- Skills
    style Platforms fill:#161b22,stroke:#30363d
    style Tools fill:#161b22,stroke:#30363d
    style Plugins fill:#161b22,stroke:#30363d
    style Skills fill:#161b22,stroke:#30363d
```

## 我的实战案例

### 案例 1：内容生产管线

这是我搭的最复杂的一条自动化流水线，每天定时跑，从热点采集到多平台分发全自动：

```mermaid
graph LR
    A["采集<br>web_search / RSS"] --> B["提炼<br>LLM 摘要 / 实体"]
    B --> C["润色<br>humanizer"]
    C --> D["分发<br>公众号 · 小红书<br>知乎 · 掘金"]
    D --> E["归档<br>Wiki · IM"]
    style A fill:#1f6feb,stroke:#58a6ff,color:#fff
    style B fill:#238636,stroke:#7ee787,color:#fff
    style C fill:#9e6a03,stroke:#e3b341,color:#fff
    style D fill:#8957e5,stroke:#bc8cff,color:#fff
    style E fill:#da3633,stroke:#f85149,color:#fff
```

踩过的坑不少。去 AI 味是第一优先级，LLM 直接生成的文章一眼就能看出来。多平台格式差异也大，公众号要排版、小红书要图片、知乎要长文、掘金要代码示例，不能一套内容硬发。定时任务必须幂等，网络波动随时可能打断。归档目录也必须和本地结构严格对齐，差一层就会失败。

**可量化的工程证据**：本地 Wiki 的每日热点条目逐日记录「**10 渠道稿全生成校验通过**」，`content-pipeline/` 自 2026-05 起持续积累。**待补充**：多平台实际发布成功率、阅读量 / 订阅增长、Cron 稳定性数据。

### 案例 2：个人知识库（Wiki）

这套 Wiki 跑在**本机知识库**里，不在 `my-ai-stack` 仓库中。

```mermaid
graph TB
    Wiki["本地 Wiki 知识库"] --> E["entities/<br>实体页面"]
    Wiki --> C["concepts/<br>概念页面"]
    Wiki --> CP["comparisons/<br>对比页面"]
    Wiki --> PL["content-pipeline/<br>每日热点"]
    E -->|"[[wikilinks]]"| C
    C -->|"[[wikilinks]]"| CP
    PL -->|"自动提取"| E
    style Wiki fill:#1f6feb,stroke:#58a6ff,color:#fff
    style E fill:#238636,stroke:#7ee787,color:#fff
    style C fill:#9e6a03,stroke:#e3b341,color:#fff
    style CP fill:#8957e5,stroke:#bc8cff,color:#fff
    style PL fill:#da3633,stroke:#f85149,color:#fff
```

几个关键设计：每个页面有 YAML Frontmatter 元数据，页面之间用 wikilinks 互相引用，综合多个来源的页面会标注出处，热点里的新公司新概念会自动建页。最大的好处是知识会复利——以前每次遇到问题都要重新搜，现在大半已经沉淀在 Wiki 里。

**规模与证据**：`wiki/index.md` 记录 **549 页（截至 2026-12-06）**，按 entities / concepts / comparisons / content-pipeline 等分区，另有 `SCHEMA.md` 规定 frontmatter、wikilinks 与溯源标记。**待补充**：检索命中率、跨会话复用次数。

## 使用心得

用下来最深的体会：

1. **技能系统是核心。** 解决过的问题沉淀成技能，下次直接用。技能不是文档，更像是 Agent 的肌肉记忆。
2. **上下文工程比选模型重要。** 同样用 Claude，项目指令写得好和写得差，效果差一个数量级。花时间写好 `AGENTS.md` / `CONTEXT.md`，比换贵模型划算。
3. **定时任务是我用得最多的功能。** 大多数人把 Agent 当聊天工具，但真正省时间的是后台自动化。你不用盯着，只看结果。
4. **多平台网关解决了"在哪用"的问题。** IM 发指令，本机执行，另一个 IM 收通知。不用守在一个地方。
5. **记忆系统让 Agent 记住你。** 不用每次重新说你是谁、用什么技术栈、有什么偏好。
6. **造系统和用系统是两条线。** 写 my-agent / edu-all 时我更信 IDE Agent；跑内容管线时我更信 Hermes。不要用一把锤子敲所有钉子。

---

## 周边工具链

Hermes Agent 不是一个人在战斗。它周围还有一圈工具，各自干各自的活，组合起来才是一套完整的 AI 工作流。

```mermaid
graph TB
    subgraph Core["核心 Agent"]
        Hermes["Hermes Agent<br>日常自动化"]
    end
    subgraph Coding["编码工具"]
        CC["Claude Code"]
        Codex["OpenAI Codex"]
        OC["OpenCode"]
        Cursor["Cursor / Qoder"]
    end
    subgraph Skills["技能管理"]
        SM["Skills Manager"]
        Curator["Curator"]
        FindSkills["find-skills"]
    end
    subgraph Config["配置管理"]
        CCSwitch["CC Switch"]
        Profile["Profile"]
        Auth["Credential Pool"]
        CCConn["cc-connect"]
    end
    subgraph Automation["自动化"]
        Cron["Cron"]
        Kanban["Kanban"]
        Webhook["Webhook"]
    end
    subgraph External["外部集成"]
        MCP["MCP"]
        Gateway["Gateway"]
        ACP["ACP"]
    end
    Core --> Coding
    Core --> Skills
    Core --> Config
    Core --> Automation
    Core --> External
    style Core fill:#1f6feb,stroke:#58a6ff,color:#fff
    style Coding fill:#238636,stroke:#7ee787,color:#fff
    style Skills fill:#9e6a03,stroke:#e3b341,color:#fff
    style Config fill:#8957e5,stroke:#bc8cff,color:#fff
    style CCConn fill:#8957e5,stroke:#bc8cff,color:#fff
    style Automation fill:#da3633,stroke:#f85149,color:#fff
    style External fill:#21262d,stroke:#30363d,color:#fff
```

### Skills Manager（技能管理）

技能就是把解决过的问题存成 SKILL.md，下次遇到类似问题直接加载。Curator 会自动管理技能的生命周期，闲置久了会提醒你归档。find-skills 可以根据你的需求搜索和推荐新技能。

编码侧我还会叠三套「流程型」技能（详见上文 [常用 Skills](#常用-skills)）：**Superpowers** 管交付节奏，**grill-me** 管决策对齐，**OpenSpec** 管规格落仓——和 Hermes 的内容生产技能不是同一层，但都是「别让 Agent 每次从零猜流程」。

### CC Switch（模型切换）

支持 20 多个 Provider 切换，OpenRouter、Anthropic、OpenAI、DeepSeek、Google Gemini、xAI、小米 MiMo、月之暗面、阿里 DashScope 都在列。Credential Pool 可以配多个 API Key 自动轮换，单个 key 被限流了会自动切到下一个。

### cc-connect（远程桥接）

把本地 AI 编程 Agent 接入即时通讯平台的桥梁工具。支持 Claude Code、Cursor、Gemini CLI、Codex 等主流 Agent，可接入飞书、钉钉、Slack、Telegram、Discord、LINE、微信等 IM。核心场景：手机随时随地远程向工作机上的 Agent 下达指令，支持多 Agent 多平台组合。

### 其他周边工具

| 工具 | 说明 |
| ------ | ------ |
| **Profile** | 多配置隔离，不同项目用不同模型/技能/记忆 |
| **Kanban** | SQLite 任务板，多 Agent 协作，任务分发+回收 |
| **Webhook** | 事件驱动，外部系统触发 Agent 执行 |
| **Cron** | 定时任务，duration/cron/ISO 三种调度方式 |
| **MCP** | Model Context Protocol，连接任意外部工具 |
| **ACP** | Agent Client Protocol，IDE 集成标准 |
| **Gateway** | 20+ 消息平台统一接入（Telegram/Discord/Slack/钉钉/飞书/微信...） |

---

## 推荐

- **OrcaRouter**：多模型路由 / 治理网关（改 `base_url` 即可喂给 Claude Code、Codex、OpenCode 等）。
- **Orca ADE**：并行多 Agent 的桌面编排环境（worktree 隔离）。两者名字相近，职责完全不同。

[![Powered by OrcaRouter](https://img.shields.io/badge/Powered_by-OrcaRouter-2563eb)](https://www.orcarouter.ai/ref/ref_825d8fa7b6be0d049af3)
