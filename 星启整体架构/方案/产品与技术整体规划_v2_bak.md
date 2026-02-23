# 企业大模型解决方案公司 12~18 个月产品与技术整体规划

> 文档版本：V2.0 | 日期：2026年Q1 | 保密级别：内部战略文件

---

# 模块一：产品战略规划

**【CPO - 首席产品官】**

---

## 1.1 四条产品线市场定位与目标客户画像

### 产品线一：企业级管控管理平台 + Agent 开发平台

**市场定位：** 企业内部 AI 能力管控与 Agent 应用开发的一体化平台，定位为"企业 AI 操作系统"。

**目标客户画像：**

| 维度 | 描述 |
|------|------|
| 行业 | 金融、制造、政务、零售、能源 |
| 企业规模 | 员工 500 人以上的中大型企业，IT 预算 ≥500 万/年 |
| 决策链 | CIO/CTO（技术决策）→ IT 部门负责人（采购执行）→ 业务部门负责人（需求提出） |
| 核心痛点 | AI 应用无管控、Agent 开发碎片化、难以复用、缺乏统一治理 |
| 典型场景 | 内部已有多个 AI 试点项目，需要统一管理和规范化 |

**决策周期：** 3~6 个月，金额区间 50~300 万元/年

---

### 产品线二：星启智能（Agent 能力平台）

**市场定位：** 面向 ISV、系统集成商、开发者的对外商业化 Agent 开发与托管平台，定位为"Agent PaaS 云市场"。

**目标客户画像：**

| 维度 | 描述 |
|------|------|
| 行业 | 跨行业，优先软件服务商、IT 咨询公司、垂直 SaaS 厂商 |
| 企业规模 | 中小型 ISV（10~200 人）或大企业内部创新孵化团队 |
| 决策链 | CTO/技术负责人直接决策，采购周期短 |
| 核心痛点 | Agent 开发成本高、运维复杂、缺乏标准化发布渠道 |
| 典型场景 | 需要快速将 AI 能力封装成可交付产品售卖给下游客户 |

**决策周期：** 1~2 个月，按使用量付费或年度订阅，客单价 5~50 万元

---

### 产品线三：星启智擎（金融行业 MaaS 管理平台）

**市场定位：** 专为金融机构打造的大模型中台，满足严格合规要求下的多模型统一接入与管理。

**目标客户画像：**

| 维度 | 描述 |
|------|------|
| 行业 | 银行、证券、保险、基金、信托 |
| 企业规模 | 中型及以上金融机构，资产规模 100 亿以上 |
| 决策链 | 科技部/数字化转型部（技术决策）→ 合规/风控部（合规审批）→ 信息安全部（安全审查）→ 采购委员会（最终批复）|
| 核心痛点 | 监管合规压力大、数据不出域、多供应商接入管理混乱、缺乏审计追溯 |
| 典型场景 | 银行已采购多个大模型能力，需要统一管控、计量计费、合规留存 |

**决策周期：** 6~12 个月，客单价 100~500 万元，续约粘性极高

---

### 产品线四：异构芯片微调 + MaaS 底座平台

**市场定位：** 面向国产化替代需求强烈的行业客户（政务、央企、金融），提供在异构芯片上运行大模型的完整技术底座。

**目标客户画像：**

| 维度 | 描述 |
|------|------|
| 行业 | 政务、军工、央企制造、国有银行 |
| 企业规模 | 大型国有企业、政府信息化项目 |
| 决策链 | 主管领导（政策驱动）→ 信息化主管部门（技术选型）→ 采购/招投标流程 |
| 核心痛点 | 必须使用国产芯片，但缺乏成熟大模型运行能力；现有方案要么性能差要么无人支持 |
| 典型场景 | 某省政务云必须基于昇腾芯片部署 AI 能力，但原厂支持力度不足 |

**决策周期：** 6~18 个月（含招投标），客单价 200~1000 万元

---

## 1.2 各产品核心功能清单

### 企业级管控管理平台 + Agent 开发平台

| 功能模块 | MVP（0~3月） | V1.0（4~9月） | V2.0（10~18月） |
|----------|-------------|--------------|----------------|
| Agent 创建与配置 | 基础配置页面、模型绑定、工具注册 | 可视化低代码编排、模板库 | AI 辅助生成 Agent、自动优化建议 |
| Agent 测试 | 基础对话测试 | 多轮测试用例管理、回归测试 | 压测、自动评估、基准对比 |
| Agent 发布管理 | 手动发布/下线 | 灰度发布、版本管理、回滚 | A/B 测试、多环境流水线 |
| 监控告警 | 基础调用日志 | 实时监控大盘、异常告警 | 智能根因分析、预测性告警 |
| 权限管控 | 基于角色的资源访问控制 | 细粒度操作审计、API Key 管理 | 动态权限、零信任接入 |
| Agent 市场 | 内部 Agent 列表 | 分类浏览、搜索、收藏 | 评分评论、推荐算法、订阅通知 |
| 工具链管理 | 内置工具注册 | 自定义工具开发、工具测试 | 工具市场、版本依赖管理 |

### 星启智能（Agent 能力平台）

| 功能模块 | MVP（0~3月） | V1.0（4~9月） | V2.0（10~18月） |
|----------|-------------|--------------|----------------|
| Agent 封装 API | 标准 REST API 发布 | SDK 生成（Python/JS/Java）| Webhook、事件驱动架构 |
| 托管服务 | 基础部署托管 | 弹性扩缩容、多区域部署 | 边缘部署、混合云调度 |
| 计费计量 | 调用次数计费 | Token 计费、套餐包 | 按性能/SLA 计费、预付费 |
| 开发者门户 | API 文档、密钥管理 | 在线调试工具、代码示例 | 社区、知识库、案例展示 |
| 工具链适配 | Stagehand/LangChain 接入 | CrewAI/AutoGen/飞书 | 自定义框架适配器 |

### 星启智擎（金融行业 MaaS 管理平台）

| 功能模块 | MVP（0~3月） | V1.0（4~9月） | V2.0（10~18月） |
|----------|-------------|--------------|----------------|
| 模型接入管理 | 国产+GPT/Claude 统一接入 | 模型健康检查、自动切换 | 模型评测基准、智能路由 |
| 用量计费 | Token 计量统计 | 部门分账、成本分析报表 | 智能预算预警、优化建议 |
| 合规审计 | 调用日志存储（180天）| 敏感词过滤、内容审查 | AI 合规自动检测、监管报告生成 |
| 权限管控 | 用户/应用级权限 | 数据分级分类访问控制 | 动态权限、联邦学习支持 |
| 数据安全 | 传输加密 TLS 1.3 | 数据脱敏、存储加密 | 同态加密试点、隐私计算集成 |
| 多租户隔离 | 逻辑隔离 | 物理隔离方案 | 混合隔离策略、资源保障 |

### 异构芯片微调 + MaaS 底座平台

| 功能模块 | MVP（0~3月） | V1.0（4~9月） | V2.0（10~18月） |
|----------|-------------|--------------|----------------|
| 芯片适配层 | 昇腾 910B 适配 | 寒武纪 MLU370 适配 | 海光 DCU、壁仞适配 |
| 模型微调 | LoRA 微调（LLaMA/Qwen 系列）| QLoRA、全参数微调 | 分布式微调、联邦微调 |
| 推理服务 | 基础推理服务化 | 批量推理、流式推理 | 投机采样、动态量化 |
| 供应链管理 | 芯片资源台账 | 资源调度、利用率监控 | 多厂商对比、采购建议 |
| 一键部署 | 手动部署脚本 | 容器化部署包 | K8s Operator 自动化部署 |

---

## 1.3 产品间协同关系

<svg viewBox="0 0 900 520" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:900px;font-family:'PingFang SC','Helvetica Neue',Arial,sans-serif;">
  <defs>
    <linearGradient id="grad-client" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#1e40af;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#1d4ed8;stop-opacity:1"/>
    </linearGradient>
    <linearGradient id="grad-platform" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0f766e;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#0d9488;stop-opacity:1"/>
    </linearGradient>
    <linearGradient id="grad-maas" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#6d28d9;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#7c3aed;stop-opacity:1"/>
    </linearGradient>
    <linearGradient id="grad-infra" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#b45309;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#d97706;stop-opacity:1"/>
    </linearGradient>
    <linearGradient id="grad-shared" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#1e3a5f;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#1e40af;stop-opacity:0.5"/>
    </linearGradient>
    <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#64748b"/>
    </marker>
    <marker id="arrowhead-blue" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#3b82f6"/>
    </marker>
    <filter id="shadow" x="-5%" y="-5%" width="110%" height="110%">
      <feDropShadow dx="0" dy="3" stdDeviation="4" flood-color="#0f172a" flood-opacity="0.4"/>
    </filter>
  </defs>

  <!-- Background -->
  <rect width="900" height="520" fill="#0f172a" rx="16"/>

  <!-- Title -->
  <text x="450" y="38" text-anchor="middle" fill="#f1f5f9" font-size="17" font-weight="700" letter-spacing="2">产品协同架构图</text>
  <line x1="200" y1="48" x2="700" y2="48" stroke="#334155" stroke-width="1"/>

  <!-- Layer 1: 企业客户端 -->
  <rect x="80" y="64" width="740" height="80" rx="10" fill="url(#grad-client)" filter="url(#shadow)"/>
  <text x="450" y="94" text-anchor="middle" fill="#bfdbfe" font-size="12" font-weight="600" letter-spacing="1">企业客户端</text>
  <text x="450" y="116" text-anchor="middle" fill="#e0f2fe" font-size="12">业务人员 ／ IT管理员 ／ 开发者 ／ 数据科学家 ／ ISV合作伙伴</text>

  <!-- Arrows down from client -->
  <line x1="270" y1="144" x2="270" y2="172" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrowhead)"/>
  <line x1="630" y1="144" x2="630" y2="172" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrowhead)"/>

  <!-- Layer 2: Two platforms side by side -->
  <rect x="80" y="172" width="340" height="90" rx="10" fill="url(#grad-platform)" filter="url(#shadow)"/>
  <text x="250" y="200" text-anchor="middle" fill="#99f6e4" font-size="12" font-weight="700">企业管控 + Agent 开发平台</text>
  <text x="250" y="220" text-anchor="middle" fill="#ccfbf1" font-size="11">面向企业内部使用</text>
  <text x="250" y="238" text-anchor="middle" fill="#99f6e4" font-size="10">Agent生命周期管理 · RBAC · 监控告警</text>

  <rect x="480" y="172" width="340" height="90" rx="10" fill="url(#grad-platform)" filter="url(#shadow)"/>
  <text x="650" y="200" text-anchor="middle" fill="#99f6e4" font-size="12" font-weight="700">星启智能（Agent 能力平台）</text>
  <text x="650" y="220" text-anchor="middle" fill="#ccfbf1" font-size="11">面向外部商业化</text>
  <text x="650" y="238" text-anchor="middle" fill="#99f6e4" font-size="10">API托管 · SDK生成 · 开发者生态</text>

  <!-- Shared engine label between the two boxes -->
  <rect x="310" y="195" width="160" height="46" rx="8" fill="url(#grad-shared)" stroke="#3b82f6" stroke-width="1" stroke-dasharray="4,3"/>
  <text x="390" y="214" text-anchor="middle" fill="#93c5fd" font-size="10" font-weight="600">共享核心引擎</text>
  <text x="390" y="229" text-anchor="middle" fill="#bfdbfe" font-size="9">Agent编排 · 工具链 · 记忆</text>

  <!-- Arrows down from two platforms to maas -->
  <line x1="270" y1="262" x2="270" y2="310" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrowhead)"/>
  <line x1="630" y1="262" x2="630" y2="310" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrowhead)"/>
  <!-- converge lines to center -->
  <line x1="270" y1="310" x2="440" y2="310" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="630" y1="310" x2="460" y2="310" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="450" y1="310" x2="450" y2="330" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrowhead)"/>

  <!-- Layer 3: MaaS -->
  <rect x="160" y="330" width="580" height="80" rx="10" fill="url(#grad-maas)" filter="url(#shadow)"/>
  <text x="450" y="358" text-anchor="middle" fill="#ddd6fe" font-size="12" font-weight="700">星启智擎 — MaaS 统一治理平台</text>
  <text x="450" y="378" text-anchor="middle" fill="#ede9fe" font-size="11">统一模型接入层 · 计费计量 · 合规审计 · 权限管控 · 多租户隔离</text>
  <text x="450" y="396" text-anchor="middle" fill="#c4b5fd" font-size="10">金融级合规 · 数据不出域 · 等保三级</text>

  <!-- Arrow down to infra -->
  <line x1="450" y1="410" x2="450" y2="438" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrowhead)"/>

  <!-- Layer 4: Infrastructure -->
  <rect x="80" y="438" width="740" height="66" rx="10" fill="url(#grad-infra)" filter="url(#shadow)"/>
  <text x="450" y="463" text-anchor="middle" fill="#fef3c7" font-size="12" font-weight="700">异构芯片微调 + MaaS 底座平台</text>
  <text x="450" y="484" text-anchor="middle" fill="#fde68a" font-size="11">华为昇腾 910B ／ 寒武纪 MLU370 ／ 海光 DCU ／ NVIDIA GPU 统一调度</text>

  <!-- Layer labels on left -->
  <text x="68" y="108" text-anchor="end" fill="#475569" font-size="10" transform="rotate(-90,68,108)">接入层</text>
  <text x="68" y="220" text-anchor="end" fill="#475569" font-size="10" transform="rotate(-90,68,220)">应用层</text>
  <text x="68" y="375" text-anchor="end" fill="#475569" font-size="10" transform="rotate(-90,68,375)">治理层</text>
  <text x="68" y="476" text-anchor="end" fill="#475569" font-size="10" transform="rotate(-90,68,476)">底座层</text>
</svg>

**协同逻辑说明：**

- **底座支撑关系：** 异构芯片底座是其他所有产品的算力基础，为私有化部署场景提供国产化能力支撑。
- **数据流向关系：** 企业管控平台和星启智能产生的所有模型调用，统一经过星启智擎的计费、审计、路由层，形成统一的治理闭环。
- **能力复用关系：** Agent 编排引擎、工具链管理、记忆管理等核心组件在两个应用平台之间共享，由 CTO 统一维护为公司内部 SDK。
- **销售协同关系：** 金融客户通常从星启智擎切入 → 企业管控平台 → 异构芯片底座，形成"三步走"客户深化路径。
- **市场分层关系：** 星启智能面向中小 ISV/开发者，形成生态护城河；星启智擎+企业管控平台面向大中型企业，形成收入主力。

---

## 1.4 产品差异化卖点

### 企业管控 + Agent 开发平台

1. **全生命周期管理闭环：** 从创建→编排→测试→灰度发布→生产监控→下线，业内唯一覆盖完整 Agent 生命周期的企业级平台。
2. **多框架无缝兼容：** 同时支持 AutoGen、CrewAI、LangGraph、CopilotStudio，企业无需改变现有技术栈，迁移成本为零。
3. **企业级权限与审计内置：** 原生支持 RBAC + 操作审计，满足大型企业 IT 治理要求。

### 星启智能（Agent 能力平台）

1. **分钟级 Agent 上线：** 标准化封装流程 + 自动 SDK 生成，从完成 Agent 到对外可调用 API 的时间 &lt;30 分钟。
2. **弹性托管 + 按需付费：** 零运维负担，自动弹性扩缩容，按实际调用量计费。
3. **工具链生态覆盖最广：** 集成 Stagehand、飞书魔法、Lazy.craft 等国内主流工具链。

### 星启智擎（金融 MaaS 平台）

1. **金融级合规内置：** 原生满足等保三级、数据安全法、银保监相关要求。
2. **多模型统一治理：** 一个平台统一管理 GPT/Claude/文心/通义等所有大模型。
3. **精细化成本管控：** 部门级成本分账、Token 消耗预警，帮助金融机构降低 AI 使用成本 20~40%。

### 异构芯片底座

1. **国产芯片覆盖最全：** 同时适配昇腾、寒武纪、海光主流三类国产芯片。
2. **微调能力端到端：** 从数据准备→LoRA/QLoRA微调→量化→部署，提供完整工具链。
3. **与企业系统深度集成：** 原生对接 SAP HANA，解决大型制造和央企客户数据孤岛问题。

---

## 1.5 18 个月产品路线图（按季度）

| 时间 | 企业管控+Agent平台 | 星启智能 | 星启智擎 | 异构芯片底座 |
|------|-------------------|---------|---------|------------|
| **2025 Q1** | MVP：基础 Agent CRUD、单模型接入、基础日志 | MVP：REST API 封装、开发者密钥管理 | MVP：3家模型接入、基础计费、调用日志 | 昇腾910B LoRA微调 MVP、模型部署验证 |
| **2025 Q2** | V1.0：可视化编排、AutoGen/LangGraph 接入、灰度发布 | V1.0：SDK生成、Stagehand集成、弹性托管 | V1.0：5家模型接入、部门分账、敏感词过滤 | 寒武纪适配、vLLM昇腾版集成、推理性能优化 |
| **2025 Q3** | V1.0完善：CrewAI集成、回归测试、多环境管理 | 飞书魔法/Lazy.craft 集成、开发者门户上线 | 合规审计升级、等保三级认证准备、金融首个标杆客户 | QLoRA支持、SAP HANA集成、供应链管理系统MVP |
| **2025 Q4** | Agent市场上线、CopilotStudio对接、监控告警 V2 | 社区功能、开发者生态运营、Agent 模板市场 | 等保三级认证完成、数据不出域方案、第二家金融标杆 | 海光DCU适配、分布式微调、供应链管理V1.0 |
| **2026 Q1** | V2.0：AI辅助生成Agent、智能评估、跨产品联动 | 多区域部署、企业私有化版本、ISV生态合作计划 | 隐私计算集成试点、监管报告自动生成 | K8s Operator、全链路国产化方案、行业解决方案包 |
| **2026 Q2（18月）** | 产品成熟期：行业 Agent 模板库、企业级SLA保障 | 开放平台生态完善、Agent 交易市场 | 产品完整商业化、多金融细分行业覆盖 | 壁仞等新芯片预研、国产化最佳实践白皮书 |

---

# 模块二：整体技术架构

**【CTO - 首席技术官】**

---

## 2.1 公司整体技术平台分层架构

<svg viewBox="0 0 960 740" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:960px;font-family:'PingFang SC','Helvetica Neue',Arial,sans-serif;">
  <defs>
    <linearGradient id="bg-grad" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#0d1b2e"/>
      <stop offset="100%" style="stop-color:#0f172a"/>
    </linearGradient>
    <linearGradient id="l1-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#1e3a5f"/>
      <stop offset="100%" style="stop-color:#1e40af"/>
    </linearGradient>
    <linearGradient id="l2-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#064e3b"/>
      <stop offset="100%" style="stop-color:#065f46"/>
    </linearGradient>
    <linearGradient id="l3-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#1e1b4b"/>
      <stop offset="100%" style="stop-color:#312e81"/>
    </linearGradient>
    <linearGradient id="l4-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#134e4a"/>
      <stop offset="100%" style="stop-color:#115e59"/>
    </linearGradient>
    <linearGradient id="l5-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#451a03"/>
      <stop offset="100%" style="stop-color:#78350f"/>
    </linearGradient>
    <linearGradient id="chip-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#7c2d12"/>
      <stop offset="100%" style="stop-color:#9a3412"/>
    </linearGradient>
    <filter id="card-shadow">
      <feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#000" flood-opacity="0.5"/>
    </filter>
    <marker id="arr" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
      <polygon points="0 0, 8 3, 0 6" fill="#475569"/>
    </marker>
  </defs>

  <!-- Background -->
  <rect width="960" height="740" fill="url(#bg-grad)" rx="16"/>

  <!-- Title -->
  <text x="480" y="36" text-anchor="middle" fill="#f1f5f9" font-size="18" font-weight="700" letter-spacing="3">整体技术平台分层架构</text>
  <line x1="160" y1="48" x2="800" y2="48" stroke="#1e3a5f" stroke-width="1.5"/>

  <!-- ═══ LAYER 1: Access Layer ═══ -->
  <rect x="36" y="60" width="888" height="92" rx="10" fill="url(#l1-grad)" filter="url(#card-shadow)"/>
  <rect x="36" y="60" width="4" height="92" rx="2" fill="#3b82f6"/>
  <text x="64" y="82" fill="#93c5fd" font-size="12" font-weight="700">接入层  Access Layer</text>
  <!-- chips -->
  <rect x="64" y="92" width="110" height="46" rx="6" fill="#1e3a8a" stroke="#3b82f6" stroke-width="1"/>
  <text x="119" y="113" text-anchor="middle" fill="#bfdbfe" font-size="10" font-weight="600">Web Portal</text>
  <text x="119" y="128" text-anchor="middle" fill="#93c5fd" font-size="9">管理控制台</text>

  <rect x="186" y="92" width="110" height="46" rx="6" fill="#1e3a8a" stroke="#3b82f6" stroke-width="1"/>
  <text x="241" y="113" text-anchor="middle" fill="#bfdbfe" font-size="10" font-weight="600">Mobile App</text>
  <text x="241" y="128" text-anchor="middle" fill="#93c5fd" font-size="9">移动端接入</text>

  <rect x="308" y="92" width="110" height="46" rx="6" fill="#1e3a8a" stroke="#3b82f6" stroke-width="1"/>
  <text x="363" y="113" text-anchor="middle" fill="#bfdbfe" font-size="10" font-weight="600">OpenAPI</text>
  <text x="363" y="128" text-anchor="middle" fill="#93c5fd" font-size="9">REST / GraphQL</text>

  <rect x="430" y="92" width="140" height="46" rx="6" fill="#1e3a8a" stroke="#3b82f6" stroke-width="1"/>
  <text x="500" y="113" text-anchor="middle" fill="#bfdbfe" font-size="10" font-weight="600">SDK</text>
  <text x="500" y="128" text-anchor="middle" fill="#93c5fd" font-size="9">Python / Java / JS / Go</text>

  <rect x="582" y="92" width="150" height="46" rx="6" fill="#1e3a8a" stroke="#3b82f6" stroke-width="1"/>
  <text x="657" y="113" text-anchor="middle" fill="#bfdbfe" font-size="10" font-weight="600">API Gateway</text>
  <text x="657" y="128" text-anchor="middle" fill="#93c5fd" font-size="9">Kong/APISIX · 限流熔断</text>

  <rect x="744" y="92" width="160" height="46" rx="6" fill="#1e3a8a" stroke="#3b82f6" stroke-width="1"/>
  <text x="824" y="113" text-anchor="middle" fill="#bfdbfe" font-size="10" font-weight="600">Auth &amp; 链路追踪</text>
  <text x="824" y="128" text-anchor="middle" fill="#93c5fd" font-size="9">JWT Token · OpenTelemetry</text>

  <!-- Arrow -->
  <line x1="480" y1="152" x2="480" y2="168" stroke="#475569" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- ═══ LAYER 2: Application Layer ═══ -->
  <rect x="36" y="170" width="888" height="100" rx="10" fill="url(#l2-grad)" filter="url(#card-shadow)"/>
  <rect x="36" y="170" width="4" height="100" rx="2" fill="#10b981"/>
  <text x="64" y="192" fill="#6ee7b7" font-size="12" font-weight="700">应用层  Application Layer</text>
  <text x="64" y="207" fill="#a7f3d0" font-size="10">各业务微服务集群，独立部署，共享中间件</text>

  <rect x="64" y="212" width="190" height="44" rx="6" fill="#064e3b" stroke="#10b981" stroke-width="1"/>
  <text x="159" y="231" text-anchor="middle" fill="#a7f3d0" font-size="10" font-weight="600">企业管控 + Agent 开发平台</text>
  <text x="159" y="247" text-anchor="middle" fill="#6ee7b7" font-size="9">Python FastAPI · React 18</text>

  <rect x="268" y="212" width="190" height="44" rx="6" fill="#064e3b" stroke="#10b981" stroke-width="1"/>
  <text x="363" y="231" text-anchor="middle" fill="#a7f3d0" font-size="10" font-weight="600">星启智能（Agent 能力平台）</text>
  <text x="363" y="247" text-anchor="middle" fill="#6ee7b7" font-size="9">Go Gateway · Next.js 14</text>

  <rect x="472" y="212" width="190" height="44" rx="6" fill="#064e3b" stroke="#10b981" stroke-width="1"/>
  <text x="567" y="231" text-anchor="middle" fill="#a7f3d0" font-size="10" font-weight="600">星启智擎（金融 MaaS）</text>
  <text x="567" y="247" text-anchor="middle" fill="#6ee7b7" font-size="9">Java Spring Boot 3 · Vue 3</text>

  <rect x="676" y="212" width="208" height="44" rx="6" fill="#064e3b" stroke="#10b981" stroke-width="1"/>
  <text x="780" y="231" text-anchor="middle" fill="#a7f3d0" font-size="10" font-weight="600">异构芯片底座门户</text>
  <text x="780" y="247" text-anchor="middle" fill="#6ee7b7" font-size="9">K8s Operator · 运维控制台</text>

  <!-- Arrow -->
  <line x1="480" y1="270" x2="480" y2="286" stroke="#475569" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- ═══ LAYER 3: Platform Layer ═══ -->
  <rect x="36" y="288" width="888" height="134" rx="10" fill="url(#l3-grad)" filter="url(#card-shadow)"/>
  <rect x="36" y="288" width="4" height="134" rx="2" fill="#818cf8"/>
  <text x="64" y="310" fill="#a5b4fc" font-size="12" font-weight="700">平台层  Platform Layer</text>

  <rect x="64" y="318" width="178" height="88" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="153" y="337" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">Agent 编排引擎</text>
  <text x="153" y="353" text-anchor="middle" fill="#a5b4fc" font-size="9">LangGraph 核心</text>
  <text x="153" y="367" text-anchor="middle" fill="#818cf8" font-size="9">AutoGen · CrewAI 兼容</text>
  <text x="153" y="381" text-anchor="middle" fill="#818cf8" font-size="9">Dify 低代码接入</text>
  <text x="153" y="395" text-anchor="middle" fill="#818cf8" font-size="9">状态持久化 · Checkpoint</text>

  <rect x="254" y="318" width="178" height="88" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="343" y="337" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">MaaS 路由网关</text>
  <text x="343" y="353" text-anchor="middle" fill="#a5b4fc" font-size="9">多模型统一接入</text>
  <text x="343" y="367" text-anchor="middle" fill="#818cf8" font-size="9">智能路由 · 负载均衡</text>
  <text x="343" y="381" text-anchor="middle" fill="#818cf8" font-size="9">健康检查 · 自动切换</text>
  <text x="343" y="395" text-anchor="middle" fill="#818cf8" font-size="9">OpenAI Compatible API</text>

  <rect x="444" y="318" width="178" height="88" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="533" y="337" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">计费计量服务</text>
  <text x="533" y="353" text-anchor="middle" fill="#a5b4fc" font-size="9">Token / 调用 / 包月</text>
  <text x="533" y="367" text-anchor="middle" fill="#818cf8" font-size="9">部门分账 · 成本分析</text>
  <text x="533" y="381" text-anchor="middle" fill="#818cf8" font-size="9">预算预警 · 智能优化</text>
  <text x="533" y="395" text-anchor="middle" fill="#818cf8" font-size="9">ClickHouse 实时计算</text>

  <rect x="634" y="318" width="130" height="40" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="699" y="335" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">工具链管理</text>
  <text x="699" y="350" text-anchor="middle" fill="#818cf8" font-size="9">Tool Registry · MCP协议</text>

  <rect x="776" y="318" width="128" height="40" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="840" y="335" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">记忆管理服务</text>
  <text x="840" y="350" text-anchor="middle" fill="#818cf8" font-size="9">向量 + KV + 关系存储</text>

  <rect x="634" y="368" width="130" height="38" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="699" y="384" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">沙箱执行环境</text>
  <text x="699" y="399" text-anchor="middle" fill="#818cf8" font-size="9">gVisor · Firecracker</text>

  <rect x="776" y="368" width="128" height="38" rx="6" fill="#1e1b4b" stroke="#6366f1" stroke-width="1"/>
  <text x="840" y="384" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">统一基础服务</text>
  <text x="840" y="399" text-anchor="middle" fill="#818cf8" font-size="9">Keycloak · Kafka · Nacos</text>

  <!-- Arrow -->
  <line x1="480" y1="422" x2="480" y2="438" stroke="#475569" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- ═══ LAYER 4: Model Layer ═══ -->
  <rect x="36" y="440" width="888" height="96" rx="10" fill="url(#l4-grad)" filter="url(#card-shadow)"/>
  <rect x="36" y="440" width="4" height="96" rx="2" fill="#14b8a6"/>
  <text x="64" y="462" fill="#5eead4" font-size="12" font-weight="700">模型层  Model Layer</text>
  <text x="64" y="477" fill="#99f6e4" font-size="10">统一模型接入适配层（OpenAI Compatible API + 私有协议适配）</text>

  <rect x="64" y="484" width="240" height="38" rx="6" fill="#042f2e" stroke="#14b8a6" stroke-width="1"/>
  <text x="184" y="500" text-anchor="middle" fill="#99f6e4" font-size="10" font-weight="600">国产大模型</text>
  <text x="184" y="515" text-anchor="middle" fill="#5eead4" font-size="9">文心 · 通义 · 混元 · Qwen · DeepSeek</text>

  <rect x="320" y="484" width="240" height="38" rx="6" fill="#042f2e" stroke="#14b8a6" stroke-width="1"/>
  <text x="440" y="500" text-anchor="middle" fill="#99f6e4" font-size="10" font-weight="600">海外大模型</text>
  <text x="440" y="515" text-anchor="middle" fill="#5eead4" font-size="9">GPT-4o · Claude · Gemini</text>

  <rect x="576" y="484" width="304" height="38" rx="6" fill="#042f2e" stroke="#14b8a6" stroke-width="1"/>
  <text x="728" y="500" text-anchor="middle" fill="#99f6e4" font-size="10" font-weight="600">私有微调模型</text>
  <text x="728" y="515" text-anchor="middle" fill="#5eead4" font-size="9">LoRA / QLoRA 企业专属模型（私有部署）</text>

  <!-- Arrow -->
  <line x1="480" y1="536" x2="480" y2="552" stroke="#475569" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- ═══ LAYER 5: Infrastructure Layer ═══ -->
  <rect x="36" y="554" width="888" height="158" rx="10" fill="url(#l5-grad)" filter="url(#card-shadow)"/>
  <rect x="36" y="554" width="4" height="158" rx="2" fill="#f59e0b"/>
  <text x="64" y="576" fill="#fcd34d" font-size="12" font-weight="700">基础设施层  Infrastructure Layer</text>

  <!-- Compute -->
  <rect x="64" y="584" width="260" height="56" rx="6" fill="url(#chip-grad)" stroke="#f59e0b" stroke-width="1"/>
  <text x="194" y="601" text-anchor="middle" fill="#fef3c7" font-size="10" font-weight="700">国产异构芯片集群</text>
  <text x="194" y="617" text-anchor="middle" fill="#fde68a" font-size="9">昇腾 910B/C · 寒武纪 MLU370</text>
  <text x="194" y="631" text-anchor="middle" fill="#fde68a" font-size="9">海光 DCU Z100 · CANN / MindIE</text>

  <rect x="336" y="584" width="252" height="56" rx="6" fill="#451a03" stroke="#f59e0b" stroke-width="1"/>
  <text x="462" y="601" text-anchor="middle" fill="#fef3c7" font-size="10" font-weight="700">x86 / GPU 集群</text>
  <text x="462" y="617" text-anchor="middle" fill="#fde68a" font-size="9">NVIDIA A100 / H100 / RTX 4090</text>
  <text x="462" y="631" text-anchor="middle" fill="#fde68a" font-size="9">vLLM · CUDA 12.x · TensorRT</text>

  <rect x="600" y="584" width="284" height="56" rx="6" fill="#451a03" stroke="#f59e0b" stroke-width="1"/>
  <text x="742" y="601" text-anchor="middle" fill="#fef3c7" font-size="10" font-weight="700">容器编排 &amp; 网络</text>
  <text x="742" y="617" text-anchor="middle" fill="#fde68a" font-size="9">Kubernetes（异构节点调度）</text>
  <text x="742" y="631" text-anchor="middle" fill="#fde68a" font-size="9">Cilium CNI · Istio Service Mesh</text>

  <!-- Storage Row -->
  <rect x="64" y="650" width="820" height="48" rx="6" fill="#3b1b05" stroke="#d97706" stroke-width="1"/>
  <text x="474" y="668" text-anchor="middle" fill="#fef3c7" font-size="10" font-weight="700">存储层</text>
  <text x="474" y="685" text-anchor="middle" fill="#fde68a" font-size="9">MinIO（对象）· PostgreSQL（关系）· Redis（缓存）· Milvus（向量）· ClickHouse（分析）· Elasticsearch（搜索）· Ceph（分布式）</text>
</svg>

---

## 2.2 各产品技术栈选型清单

### 企业管控 + Agent 开发平台

| 层次 | 技术选型 | 选型理由 |
|------|---------|---------|
| 前端 | React 18 + TypeScript + Ant Design Pro + ReactFlow | ReactFlow 提供成熟的可视化流程编排能力；Ant Design Pro 加速企业管理后台开发 |
| 后端 | Python FastAPI（AI服务）+ Go（高性能网关/计费）| Python 生态与 AI 框架无缝集成；Go 处理高并发 API 网关场景，性能是 Python 的 5~10 倍 |
| AI 框架 | LangGraph（主编排）+ LangChain（工具链）| LangGraph 支持有状态、可循环的 Agent 工作流；均开源可私有化部署 |
| 数据库 | PostgreSQL 16（主数据）+ Redis 7（缓存/会话）| PostgreSQL 支持 JSONB 存储 Agent 配置；Redis 用于 Agent 运行状态缓存 |
| 向量存储 | Milvus 2.x | 开源最成熟的向量数据库，检索性能和扩展性优于 Chroma/Qdrant |
| 消息队列 | Apache Kafka | Agent 任务异步处理、事件溯源，持久化和回放能力满足审计要求 |
| 容器化 | Docker + Kubernetes | 标准化，便于私有化交付和多环境部署 |
| CI/CD | GitLab CI + ArgoCD | GitLab 国内部署成熟，ArgoCD 实现 GitOps 声明式部署 |

### 星启智能（Agent 能力平台）

| 层次 | 技术选型 | 选型理由 |
|------|---------|---------|
| 前端 | Next.js 14 + Tailwind CSS | SSR 提升 SEO，开发者门户加载速度快 |
| 后端 | Go（API网关/路由）+ Python（Agent运行时）| Go 处理高并发外部 API 请求；Python 负责 Agent 执行逻辑 |
| API 网关 | APISIX | 开源，支持插件扩展，国内社区活跃，计费/限流/认证插件成熟 |
| 运行时隔离 | gVisor + Docker | gVisor 提供内核级沙箱隔离，防止租户间代码逃逸 |
| 存储 | PostgreSQL + MinIO + Redis | 分别承担元数据、文件存储、会话缓存 |
| 监控 | Prometheus + Grafana + OpenTelemetry | 开源全链路可观测，OpenTelemetry 标准化接入 |

### 星启智擎（金融 MaaS 平台）

| 层次 | 技术选型 | 选型理由 |
|------|---------|---------|
| 前端 | Vue 3 + Element Plus | 金融行业 Vue 生态更普及，Element Plus 组件库成熟 |
| 后端 | Java 17 + Spring Boot 3（主体）+ Python（AI适配）| Java 在金融行业有更好的企业级生态，便于金融机构内部团队接管维护 |
| 认证授权 | Keycloak（OIDC/OAuth2）+ 国密SM4/SM2 | 开源企业级 IAM，支持金融级双因素认证；国密算法满足金融合规要求 |
| 数据库 | PostgreSQL（审计日志分区表）+ ClickHouse（计量分析）| PostgreSQL 分区表满足 180 天审计日志存储；ClickHouse 亿级 Token 统计分析 |
| 加密 | Vault（HashiCorp，私有化部署）| 密钥集中管理，支持密钥轮转，满足金融等保要求 |
| 日志 | ELK Stack（私有化）| 日志不出域，私有化部署，满足金融数据安全要求 |

### 异构芯片底座

| 层次 | 技术选型 | 选型理由 |
|------|---------|---------|
| 微调框架 | ms-swift（魔搭）+ LLaMA-Factory | ms-swift 对国产芯片适配最好，LLaMA-Factory 支持模型最广，两者互补 |
| 推理框架 | vLLM（GPU）+ MindIE/CANN（昇腾）| vLLM 是 GPU 推理事实标准；MindIE 是华为官方推理引擎，昇腾性能最优 |
| 训练框架 | DeepSpeed（GPU）+ MindSpore（昇腾）| 分别是对应芯片的最优分布式训练框架 |
| 芯片管理 | Kubernetes Device Plugin + DCGM | 统一异构设备调度，DCGM 提供 GPU/NPU 监控指标 |
| 存储 | Ceph（分布式，私有化）+ NFS | 大模型权重文件分布式存储，Ceph 支持 PB 级扩展 |

---

## 2.3 统一底座设计

### 多租户架构方案

采用**三级隔离策略**，根据客户需求和合规要求灵活配置：

```mermaid
flowchart TD
    classDef l1 fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe,rx:8
    classDef l2 fill:#065f46,stroke:#10b981,color:#a7f3d0,rx:8
    classDef l3 fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe,rx:8
    classDef decision fill:#1e293b,stroke:#475569,color:#94a3b8,rx:8
    classDef tag fill:#0f172a,stroke:#334155,color:#64748b,rx:4

    A([新客户接入]) --> B{合规等级与\n客户规模判断}

    B -->|中小客户 / SaaS 试用| L1
    B -->|中大客户 / 企业订阅| L2
    B -->|金融 / 政务 / 私有化| L3

    subgraph L1["Level 1：逻辑隔离"]
        direction TB
        L1A[共享 K8s 集群]
        L1B[Schema 级数据库隔离]
        L1C[Row-Level Security 强制执行]
        L1D[tenant_id 字段隔离]
    end

    subgraph L2["Level 2：命名空间隔离"]
        direction TB
        L2A[K8s Namespace 隔离]
        L2B[独立 NetworkPolicy]
        L2C[独立数据库实例]
        L2D[共享存储层]
    end

    subgraph L3["Level 3：物理隔离"]
        direction TB
        L3A[独立 K8s 集群]
        L3B[独立所有存储与网络]
        L3C[物理机可选部署]
        L3D[满足等保三级 / 金融监管]
    end

    L1 --> Cost1[💰 成本最低]
    L2 --> Cost2[⚖️ 平衡成本与安全]
    L3 --> Cost3[🔒 最高安全等级]

    class L1A,L1B,L1C,L1D l1
    class L2A,L2B,L2C,L2D l2
    class L3A,L3B,L3C,L3D l3
    class B decision
```

### 统一认证与权限体系（RBAC）

```mermaid
flowchart LR
    classDef client fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef gateway fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef auth fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe
    classDef service fill:#1e293b,stroke:#475569,color:#94a3b8
    classDef store fill:#451a03,stroke:#f59e0b,color:#fde68a

    U([用户 / 应用]):::client -->|1 登录请求| KC

    subgraph KC["Keycloak OIDC Provider"]
        K1[用户名密码\nLDAP/AD · SAML 2.0]
        K2[国密 SM2 签名\nSM4 数据加密]
        K3[MFA 双因素认证]
    end

    KC -->|2 签发 JWT Token\n15min + Refresh 7d| GW

    subgraph GW["APISIX API Gateway"]
        G1[Token 验证]
        G2[限流 · 熔断]
        G3[路由分发]
    end

    GW -->|3 携带 Token| CASBIN

    subgraph CASBIN["Casbin RBAC + ABAC"]
        C1[内置角色\n超管 / 租户管理员 / 开发者 / 审计]
        C2[细粒度资源权限]
        C3[属性级 ABAC\n数据分级访问]
    end

    CASBIN -->|4 鉴权通过| SVC[业务微服务]:::service
    SVC -->|5 mTLS 服务间通信| SVC2[其他微服务]:::service
    SVC -->|审计写入| AUDIT[(审计日志\nClickHouse)]:::store

    class KC auth
    class GW gateway
    class CASBIN auth
```

### 统一可观测性方案

| 信号类型 | 采集 | 存储 | 展示 |
|---------|------|------|------|
| Traces（链路追踪）| OpenTelemetry SDK | Jaeger（私有化）| Grafana |
| Metrics（指标）| Prometheus | Thanos（长期/跨集群）| Grafana Dashboard |
| Logs（日志）| OpenTelemetry / Fluentd | Loki 或 ELK（金融）| Grafana / Kibana |
| AI 专项指标 | 自研 LLM Exporter | Prometheus | 专项 Dashboard |

**AI 专项监控指标：**
- LLM 调用延迟 P50/P95/P99（首 Token 延迟、完整响应延迟）
- Token 使用量趋势 + 异常检测
- Agent 任务成功率 / 失败原因分布
- 告警通道：Alertmanager → 钉钉 / 企业微信 / 邮件 / PagerDuty（可配置）

---

## 2.4 数据安全与合规架构

### 等保三级核心要求覆盖

| 等保要求域 | 技术实现方案 |
|-----------|------------|
| 身份鉴别 | Keycloak MFA + 国密SM2证书 + 硬件 UKEY（高安全场景）|
| 访问控制 | RBAC + ABAC + Row-Level Security，最小权限原则 |
| 安全审计 | 所有操作写入不可篡改审计日志（Append-Only），ClickHouse 存储，保留 180 天+ |
| 通信加密 | 全链路 TLS 1.3，内网服务间 mTLS，支持国密 TLCP |
| 数据完整性 | 数字签名（审计日志），Checksum 校验（模型文件）|
| 数据保密性 | 存储加密（AES-256/SM4），密钥由 HashiCorp Vault 管理 |
| 入侵防范 | WAF（ModSecurity）+ 网络流量分析（Zeek）|
| 恶意代码防范 | 容器镜像扫描（Trivy）+ 运行时安全（Falco）|

### 金融行业数据不出域方案

```mermaid
flowchart TD
    classDef priv fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef pub fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef proc fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe
    classDef warn fill:#7c2d12,stroke:#ef4444,color:#fca5a5

    REQ([金融业务请求]) --> CLASSIFY{数据敏感度\n分级判断}

    CLASSIFY -->|敏感数据\n姓名/账号/金额| DESENS[自动数据脱敏\n正则+NER识别]:::proc
    CLASSIFY -->|非敏感数据| ROUTE{推理路由}

    DESENS --> LOCAL[私有化部署模型\n昇腾国产芯片]:::priv
    ROUTE -->|优先本地| LOCAL
    ROUTE -->|可出域| CLOUD[公有云模型\nGPT/Claude]:::pub

    LOCAL --> RESTORE[脱敏还原\n客户侧执行]:::proc
    CLOUD --> RESTORE

    RESTORE --> AUDIT[(合规审计日志\n180天留存 ClickHouse)]:::warn
    AUDIT --> RESP([返回业务结果])

    NOTE1[/"🔒 数据不离境原则\nPIPL 合规"/]:::warn
    NOTE2[/"📋 等保三级\n银保监合规"/]:::warn
```

---

## 2.5 微服务演进策略

```mermaid
flowchart LR
    classDef phase fill:#1e293b,stroke:#475569,color:#94a3b8
    classDef mono fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef micro fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef mesh fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe

    P1["⏱ 0~6 月"] -->|模块化单体| MONO
    P2["⏱ 6~12 月"] -->|选择性拆分| SEMI
    P3["⏱ 12+ 月"] -->|完整微服务| FULL

    subgraph MONO["模块化单体 Modular Monolith"]
        M1[按业务域分包]
        M2[内部接口清晰定义]
        M3[优先交付速度]
    end

    subgraph SEMI["选择性拆分"]
        S1[计费服务 - 变更频繁]
        S2[模型调用网关 - 高并发独立扩缩]
        S3[Agent 执行引擎 - CPU密集]
    end

    subgraph FULL["完整微服务 + Service Mesh"]
        F1[Istio Service Mesh]
        F2[按需继续拆分]
        F3[全链路可观测]
    end

    class P1,P2,P3 phase
    class M1,M2,M3 mono
    class S1,S2,S3 micro
    class F1,F2,F3 mesh
```

---

# 模块三：Agent 平台技术深度设计

**【CTO - 首席技术官】**

---

## 3.1 Agent 编排引擎选型对比

| 维度 | LangGraph | AutoGen | CrewAI | Dify |
|------|-----------|---------|--------|------|
| **定位** | 有状态图执行引擎 | 多Agent对话框架 | 角色化多Agent协作 | 低代码 AI 应用平台 |
| **编程模式** | 图结构（节点+边）| 对话消息传递 | 角色+任务分配 | 可视化 + YAML |
| **状态管理** | 原生支持，可持久化 | 有限，基于对话历史 | 任务级状态 | 平台管理，不灵活 |
| **循环/条件** | 原生支持循环、条件分支 | 支持，但复杂 | 支持，基于任务流 | 有限 |
| **多Agent** | 支持子图/嵌套 | 核心能力 | 核心能力 | 支持，较简单 |
| **自定义扩展** | 高，Python原生 | 高，Python原生 | 中 | 低，受平台限制 |
| **私有化部署** | ✅ 完全支持 | ✅ 完全支持 | ✅ 完全支持 | ✅ 支持（但依赖较多）|
| **生产稳定性** | 较成熟（LangChain生态）| 微软背书，成熟 | 较新，快速迭代 | 成熟，但偏向低代码 |
| **学习曲线** | 中（需理解图概念）| 低-中 | 低 | 低（可视化）|
| **适合场景** | 复杂有状态工作流 | 多Agent对话协作 | 角色分工明确任务 | 快速原型/非技术用户 |

**选型建议：以 LangGraph 为核心引擎，兼容 AutoGen/CrewAI，集成 Dify 作为低代码入口**

---

## 3.2 Agent 开发平台核心模块设计

### 工具链（Tool）管理

**工具注册中心核心元数据：** 名称/描述/版本、输入输出 JSON Schema、权限要求、调用方式（HTTP/Python函数/MCP协议）、超时配置与重试策略。

**内置工具分类：** 搜索工具（Web/知识库/企业数据库）、代码执行（Python/JS沙箱）、文件操作、外部系统（REST API/GraphQL）、企业系统（SAP/钉钉/飞书）、通知工具。

**工具调用完整流程：**

```mermaid
flowchart LR
    classDef agent fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef check fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe
    classDef exec fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef audit fill:#7c2d12,stroke:#f59e0b,color:#fde68a

    A([Agent\n发起请求]):::agent
    --> B{权限校验\nTool ACL}:::check
    B -->|拒绝| ERR([返回权限\n错误]):::audit
    B -->|通过| C{输入参数验证\nJSON Schema}:::check
    C -->|格式错误| ERR2([返回参数\n错误]):::audit
    C -->|合法| D[沙箱执行\ngVisor隔离]:::exec
    D --> E[输出结果\n格式化]:::exec
    E --> F[(审计日志\n记录)]:::audit
    F --> G([结果返回\nAgent]):::agent
```

### 记忆（Memory）管理

<svg viewBox="0 0 860 380" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:860px;font-family:'PingFang SC','Helvetica Neue',Arial,sans-serif;">
  <defs>
    <linearGradient id="mem-bg" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#0d1b2e"/>
      <stop offset="100%" style="stop-color:#0f172a"/>
    </linearGradient>
    <linearGradient id="wm-g" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#1e3a5f"/>
      <stop offset="100%" style="stop-color:#1e40af"/>
    </linearGradient>
    <linearGradient id="em-g" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#134e4a"/>
      <stop offset="100%" style="stop-color:#0f766e"/>
    </linearGradient>
    <linearGradient id="sm-g" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#3b0764"/>
      <stop offset="100%" style="stop-color:#6d28d9"/>
    </linearGradient>
    <linearGradient id="pm-g" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#451a03"/>
      <stop offset="100%" style="stop-color:#92400e"/>
    </linearGradient>
    <filter id="ms">
      <feDropShadow dx="0" dy="2" stdDeviation="4" flood-color="#000" flood-opacity="0.5"/>
    </filter>
  </defs>

  <rect width="860" height="380" fill="url(#mem-bg)" rx="14"/>
  <text x="430" y="32" text-anchor="middle" fill="#f1f5f9" font-size="16" font-weight="700" letter-spacing="2">四层记忆架构</text>
  <line x1="120" y1="42" x2="740" y2="42" stroke="#1e3a5f" stroke-width="1"/>

  <!-- Working Memory -->
  <rect x="32" y="56" width="796" height="68" rx="8" fill="url(#wm-g)" filter="url(#ms)"/>
  <rect x="32" y="56" width="4" height="68" rx="2" fill="#60a5fa"/>
  <text x="60" y="77" fill="#93c5fd" font-size="12" font-weight="700">① 工作记忆  Working Memory</text>
  <text x="60" y="95" fill="#bfdbfe" font-size="11">存储：Redis（TTL = 会话时长）</text>
  <text x="60" y="112" fill="#93c5fd" font-size="10">内容：当前对话上下文、中间推理结果 ｜ 特点：高速读写，会话结束自动清理</text>
  <text x="756" y="93" text-anchor="middle" fill="#3b82f6" font-size="28" font-weight="200">⚡</text>

  <!-- Episodic Memory -->
  <rect x="32" y="136" width="796" height="68" rx="8" fill="url(#em-g)" filter="url(#ms)"/>
  <rect x="32" y="136" width="4" height="68" rx="2" fill="#2dd4bf"/>
  <text x="60" y="157" fill="#5eead4" font-size="12" font-weight="700">② 情节记忆  Episodic Memory</text>
  <text x="60" y="175" fill="#99f6e4" font-size="11">存储：PostgreSQL（结构化，支持时间维度检索）</text>
  <text x="60" y="192" fill="#5eead4" font-size="10">内容：历史对话摘要、用户偏好、任务结果 ｜ 特点：跨会话持久化</text>
  <text x="756" y="173" text-anchor="middle" fill="#14b8a6" font-size="26" font-weight="200">🗂</text>

  <!-- Semantic Memory -->
  <rect x="32" y="216" width="796" height="68" rx="8" fill="url(#sm-g)" filter="url(#ms)"/>
  <rect x="32" y="216" width="4" height="68" rx="2" fill="#a78bfa"/>
  <text x="60" y="237" fill="#c4b5fd" font-size="12" font-weight="700">③ 语义记忆  Semantic Memory</text>
  <text x="60" y="255" fill="#ddd6fe" font-size="11">存储：Milvus（向量检索，RAG 核心支撑）</text>
  <text x="60" y="272" fill="#a78bfa" font-size="10">内容：知识库文档、企业知识、经验积累 ｜ 特点：语义相似度检索</text>
  <text x="756" y="253" text-anchor="middle" fill="#8b5cf6" font-size="26">🔍</text>

  <!-- Procedural Memory -->
  <rect x="32" y="296" width="796" height="68" rx="8" fill="url(#pm-g)" filter="url(#ms)"/>
  <rect x="32" y="296" width="4" height="68" rx="2" fill="#fb923c"/>
  <text x="60" y="317" fill="#fed7aa" font-size="12" font-weight="700">④ 程序记忆  Procedural Memory</text>
  <text x="60" y="335" fill="#fde68a" font-size="11">存储：PostgreSQL + 文件系统</text>
  <text x="60" y="352" fill="#fb923c" font-size="10">内容：Agent 执行过的成功流程模板 ｜ 特点：可学习、可复用的执行策略</text>
  <text x="756" y="333" text-anchor="middle" fill="#f97316" font-size="26">⚙️</text>
</svg>

**记忆操作 API：**
- `memory.store(key, value, memory_type, ttl)`
- `memory.retrieve(query, memory_type, top_k)`
- `memory.forget(key, memory_type)`
- `memory.summarize(session_id)` — 会话结束时自动压缩

### 流程编排（Workflow）引擎

```mermaid
flowchart TD
    classDef llm fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef tool fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef ctrl fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe
    classDef io fill:#1e293b,stroke:#475569,color:#94a3b8
    classDef human fill:#7c2d12,stroke:#f59e0b,color:#fde68a

    START([用户输入 / 触发事件]):::io
    --> LLM1[LLMNode\n调用大模型推理]:::llm
    --> COND{ConditionNode\n条件判断}:::ctrl

    COND -->|需要工具| TOOL[ToolNode\n执行工具调用]:::tool
    COND -->|需要子Agent| SUB[SubgraphNode\n嵌套子 Agent]:::llm
    COND -->|需要人工| HIL[HumanInLoopNode\n暂停等待确认]:::human
    COND -->|并行任务| PAR[ParallelNode\n并行执行分支]:::ctrl

    TOOL --> LOOP{LoopNode\n是否满足退出条件}:::ctrl
    SUB --> LOOP
    HIL --> LOOP
    PAR --> LOOP

    LOOP -->|继续循环| LLM1
    LOOP -->|退出| STATE[(状态持久化\nPostgreSQL Checkpoint)]:::io
    STATE --> END([输出最终结果]):::io

    NOTE1["状态变更 → Kafka 事件流"]:::io
```

**执行保障机制：** 超时控制（节点级 + 工作流级）、错误重试（指数退避）、幂等执行（防止重复副作用）、Checkpoint 支持长时任务暂停恢复。

### 沙箱执行环境

```mermaid
flowchart LR
    classDef req fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef sandbox fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef net fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe
    classDef pool fill:#451a03,stroke:#f59e0b,color:#fde68a

    subgraph POOL["沙箱资源池（预热）"]
        P1[预热实例 1]
        P2[预热实例 2]
        PN[预热实例 N]
    end

    REQ([代码执行请求]):::req --> POOL:::pool

    subgraph SBX["gVisor 代码执行沙箱"]
        SB1[独立内核视图\n限制系统调用]
        SB2["CPU 1~2核\n内存 512MB~2GB"]
        SB3[只读文件系统\n临时可写目录]
        SB4[默认无网络\n按需白名单]
        SB5[超时 300s\n强制终止]
    end

    POOL --> SBX:::sandbox

    subgraph NET["HTTP 工具网络沙箱"]
        N1[K8s NetworkPolicy]
        N2[只允许已注册端点]
        N3[出站请求全量审计]
        N4[工具级限流]
    end

    REQ2([API工具请求]):::req --> NET:::net

    SBX --> DESTROY[实例销毁\n不重用防污染]:::req
    NET --> LOG[(请求审计日志)]:::pool
```

---

## 3.3 Agent 监控与可解释性方案

```mermaid
flowchart TD
    classDef rt fill:#1e3a8a,stroke:#3b82f6,color:#bfdbfe
    classDef trace fill:#065f46,stroke:#10b981,color:#a7f3d0
    classDef biz fill:#6d28d9,stroke:#8b5cf6,color:#ddd6fe
    classDef store fill:#451a03,stroke:#f59e0b,color:#fde68a
    classDef ui fill:#1e293b,stroke:#475569,color:#94a3b8

    subgraph RT["① 运行时监控（实时）"]
        R1[Agent 任务状态\n运行中/等待/成功/失败/超时]
        R2[当前执行节点 + 已执行步骤数]
        R3[实时 Token 消耗（流式更新）]
        R4[工具调用次数和延迟]
    end

    subgraph TRACE["② 执行轨迹追踪（可解释性）"]
        T1[LLM 调用记录\n提示词脱敏/响应/延迟/Token]
        T2[工具调用记录\n输入参数/输出/执行时间]
        T3[决策路径可视化\n流程图高亮实际执行路径]
        T4[LangSmith 兼容\n私有部署版本]
    end

    subgraph BIZ["③ 业务质量监控（评估）"]
        B1[Agent 任务完成率\n自动评估 + 人工标注]
        B2[用户满意度反馈]
        B3[关键业务指标同步]
        B4[异常检测\n调用模式突变/错误率飙升]
    end

    RT --> OTEL[(OpenTelemetry\n采集层)]:::store
    TRACE --> OTEL
    BIZ --> OTEL

    OTEL --> JAEGER[Jaeger Traces]:::store
    OTEL --> PROM[Prometheus Metrics]:::store
    OTEL --> LOKI[Loki / ELK Logs]:::store

    JAEGER --> GRAFANA[Grafana 统一 Dashboard]:::ui
    PROM --> GRAFANA
    LOKI --> GRAFANA

    GRAFANA --> ALERT[Alertmanager\n钉钉/企微/邮件/PagerDuty]:::ui

    class R1,R2,R3,R4 rt
    class T1,T2,T3,T4 trace
    class B1,B2,B3,B4 biz
```

---

## 3.4 多模态 Agent 支持方案

| 模态 | 输入处理 | 输出处理 | 支持模型 | 优先级 |
|------|---------|---------|---------|-------|
| 文本 | 原生支持 | 原生支持 | 所有 LLM | P0 - MVP |
| 图像理解 | 图像编码（base64/URL）| 文本描述/坐标/标签 | GPT-4V/Qwen-VL/InternVL | P1 - V1.0 |
| 代码 | 代码解析+沙箱执行 | 代码生成+执行结果 | Code Llama/DeepSeek-Coder | P0 - MVP |
| 文档 | PDF/Word/Excel 解析 | 结构化提取 | 结合 OCR + LLM | P1 - V1.0 |
| 语音 | ASR（Whisper/FunASR）| TTS（CosyVoice）| 语音模型（国产优先）| P2 - V2.0 |
| 视频 | 关键帧提取 + 理解 | 视频摘要 | 多模态模型（如 Qwen-VL）| P3 - 探索期 |

国产模型优先选型：InternVL（图像）、FunASR（语音识别）、CosyVoice（语音合成）、Qwen-VL（多模态）

---

## 3.5 Agent 安全隔离与权限控制

<svg viewBox="0 0 700 620" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:700px;font-family:'PingFang SC','Helvetica Neue',Arial,sans-serif;">
  <defs>
    <linearGradient id="sec-bg" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#0d1b2e"/>
      <stop offset="100%" style="stop-color:#0f172a"/>
    </linearGradient>
    <filter id="sec-glow">
      <feGaussianBlur in="SourceGraphic" stdDeviation="6" result="blur"/>
      <feComposite in="SourceGraphic" in2="blur" operator="over"/>
    </filter>
    <filter id="sec-shadow">
      <feDropShadow dx="0" dy="2" stdDeviation="5" flood-color="#000" flood-opacity="0.6"/>
    </filter>
  </defs>

  <rect width="700" height="620" fill="url(#sec-bg)" rx="16"/>
  <text x="350" y="34" text-anchor="middle" fill="#f1f5f9" font-size="16" font-weight="700" letter-spacing="2">五层安全防护体系</text>
  <line x1="100" y1="44" x2="600" y2="44" stroke="#1e3a5f" stroke-width="1"/>

  <!-- Layer 5 - outermost -->
  <rect x="28" y="58" width="644" height="528" rx="14" fill="none" stroke="#334155" stroke-width="1.5" stroke-dasharray="6,3"/>
  <rect x="28" y="58" width="644" height="30" rx="14" fill="#0f2744" opacity="0.7"/>
  <text x="350" y="78" text-anchor="middle" fill="#64748b" font-size="11" font-weight="600">Layer 5 · 数据访问控制</text>
  <text x="350" y="568" text-anchor="middle" fill="#475569" font-size="10">Data Proxy · Row-Level Security · 禁止危险 SQL</text>

  <!-- Layer 4 -->
  <rect x="56" y="96" width="588" height="460" rx="12" fill="none" stroke="#1e3a8a" stroke-width="1.5" stroke-dasharray="5,3"/>
  <rect x="56" y="96" width="588" height="28" rx="12" fill="#0f1f40" opacity="0.8"/>
  <text x="350" y="115" text-anchor="middle" fill="#3b82f6" font-size="11" font-weight="600">Layer 4 · 提示注入防护</text>
  <text x="350" y="540" text-anchor="middle" fill="#1d4ed8" font-size="10">系统 Prompt 与用户输入严格分离 · 注入模式检测 · 输出过滤</text>

  <!-- Layer 3 -->
  <rect x="86" y="132" width="528" height="394" rx="12" fill="none" stroke="#065f46" stroke-width="1.5" stroke-dasharray="5,3"/>
  <rect x="86" y="132" width="528" height="28" rx="12" fill="#022c22" opacity="0.8"/>
  <text x="350" y="151" text-anchor="middle" fill="#10b981" font-size="11" font-weight="600">Layer 3 · 工具调用控制</text>
  <text x="350" y="512" text-anchor="middle" fill="#059669" font-size="10">工具白名单 · 参数校验防注入 · 敏感操作 Human-in-the-Loop</text>

  <!-- Layer 2 -->
  <rect x="118" y="168" width="464" height="328" rx="12" fill="none" stroke="#6d28d9" stroke-width="1.5" stroke-dasharray="5,3"/>
  <rect x="118" y="168" width="464" height="28" rx="12" fill="#1e1042" opacity="0.8"/>
  <text x="350" y="187" text-anchor="middle" fill="#8b5cf6" font-size="11" font-weight="600">Layer 2 · Agent 级权限</text>
  <text x="350" y="484" text-anchor="middle" fill="#7c3aed" font-size="10">最小权限集声明 · 未声明工具不可访问 · 管理员审核审批流</text>

  <!-- Layer 1 - innermost, the core -->
  <rect x="152" y="204" width="396" height="264" rx="12" fill="#1a1530" stroke="#f59e0b" stroke-width="2" filter="url(#sec-shadow)"/>
  <rect x="152" y="204" width="396" height="32" rx="12" fill="#451a03" opacity="0.9"/>
  <text x="350" y="226" text-anchor="middle" fill="#fcd34d" font-size="12" font-weight="700">Layer 1 · 租户隔离（核心）</text>

  <!-- Core content -->
  <rect x="172" y="248" width="172" height="60" rx="8" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="258" y="272" text-anchor="middle" fill="#fde68a" font-size="10" font-weight="600">K8s Namespace 隔离</text>
  <text x="258" y="289" text-anchor="middle" fill="#fbbf24" font-size="9">不同租户独立命名空间</text>
  <text x="258" y="302" text-anchor="middle" fill="#fbbf24" font-size="9">NetworkPolicy 隔离</text>

  <rect x="356" y="248" width="172" height="60" rx="8" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="442" y="272" text-anchor="middle" fill="#fde68a" font-size="10" font-weight="600">共享 Agent 只读访问</text>
  <text x="442" y="289" text-anchor="middle" fill="#fbbf24" font-size="9">公共模板只读模式</text>
  <text x="442" y="302" text-anchor="middle" fill="#fbbf24" font-size="9">跨租户通信禁止</text>

  <rect x="172" y="320" width="356" height="60" rx="8" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="350" y="344" text-anchor="middle" fill="#fde68a" font-size="10" font-weight="600">三级隔离策略自适应</text>
  <text x="350" y="361" text-anchor="middle" fill="#fbbf24" font-size="9">逻辑隔离（SaaS）→ 命名空间隔离（企业）→ 物理隔离（金融/政务）</text>
  <text x="350" y="374" text-anchor="middle" fill="#fbbf24" font-size="9">根据客户合规等级动态切换</text>

  <rect x="172" y="392" width="356" height="60" rx="8" fill="#0f172a" stroke="#dc2626" stroke-width="1"/>
  <text x="350" y="416" text-anchor="middle" fill="#fca5a5" font-size="10" font-weight="600">🛡 安全监控</text>
  <text x="350" y="433" text-anchor="middle" fill="#f87171" font-size="9">Falco 运行时检测 · Trivy 镜像扫描 · Zeek 流量分析</text>
  <text x="350" y="448" text-anchor="middle" fill="#f87171" font-size="9">WAF ModSecurity · 实时告警</text>
</svg>

