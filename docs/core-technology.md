# 核心技术、开发实现方式与专项技术设计

本文档沉淀「面向多源数据的电子表格智能生成系统（SmartSheet Agent）」的通用 Agent 技术体系、开发实现路线、关键工程保障以及专项技术落地方式（基于 **Spring Boot + Vue 3 + Python 确定性工具侧**，并依托 Antigravity 辅助工程化演进）。

---

## 1. Agent 通用技能与架构

### 1.1 通用运行闭环（感知—决策—执行—反馈）

```dot
digraph agent_loop {

    node [fontname="SimHei"];
    A [label="感知", shape=rect];
    B [label="决策", shape=rect];
    C [label="执行", shape=rect];
    D [label="反馈", shape=rect];
    E [label="记忆", shape=ellipse];
    F [label="校验", shape=ellipse];

    { rank=same; A; B; C; D; }
    { rank=same; E; F; }

    A -> B;
    B -> C;
    C -> D;
    D -> A;

    A -> E [style=dashed];
    E -> B [style=dashed];
    B -> E [style=dashed];
    B -> F [style=dashed];
    F -> C [style=dashed];
}
```

> GitHub 原生 Mermaid 预览视图：

```mermaid
flowchart LR
    A[感知] --> B[决策]
    B --> C[执行]
    C --> D[反馈]
    D --> A
    A -.-> E((记忆))
    E -.-> B
    B -.-> E
    B -.-> F((校验))
    F -.-> C
```

### 1.2 Agent 四层通用架构（规约 / 能力 / 编排 / 服务）

```dot
digraph AgentLayers {
  rankdir=BT;
  newrank=true;
  compound=true;

  graph [fontname="Microsoft YaHei", bgcolor="white", nodesep=0.30, ranksep=0.45, pad=0.25];
  node  [fontname="Microsoft YaHei", shape=box, style="rounded,filled", fontsize=18,
         penwidth=0.8, fixedsize=true, width=2.2, height=1.25,
         margin="0.06,0.06", fillcolor="#FCFCFA", color="#B4B2A9", fontcolor="#2C2C2A"];
  edge  [style=invis];

  subgraph cluster_guiyue {
    label="规约"; labeljust="l"; labelloc="t";
    fontsize=20; fontcolor="#3C3C38";
    style="rounded,filled"; fillcolor="#F1EFE8"; color="#C9C7BE"; penwidth=0.8;
    dingwei  [label="定位"];
    yueshu   [label="约束"];
    huanjing [label="环境"];
    shouming [label="生命周期 / 作用范围"];
    gy_pad   [style=invis, label=""];
    { rank=same; dingwei; yueshu; huanjing; shouming; gy_pad; }
  }

  subgraph cluster_nengli {
    label="能力"; labeljust="l"; labelloc="t";
    fontsize=20; fontcolor="#2F4A16";
    style="rounded,filled"; fillcolor="#EAF3DE"; color="#A3BE86"; penwidth=0.8;
    jineng  [label="技能 Skill"];
    gongju  [label="工具 Tool\n· CLI\n· MCP"];
    zhishi  [label="知识\n· RAG / 检索增强"];
    codeact [label="CodeAct\n· 独立脚本生成\n· 脚本内调用\n  工具 / 库"];
    jiyi    [label="记忆\n· 上下文记忆\n  （短期会话）\n· 长期记忆\n  （向量·实体·轨迹）"];
    { rank=same; jineng; gongju; zhishi; codeact; jiyi; }
  }

  subgraph cluster_bianpai {
    label="编排"; labeljust="l"; labelloc="t";
    fontsize=20; fontcolor="#5A3A1A";
    style="rounded,filled"; fillcolor="#FBEEDC"; color="#D9B584"; penwidth=0.8;
    guihua   [label="规划"];
    ziagent  [label="子 Agent"];
    liucheng [label="流程引擎"];
    jiaoyan  [label="校验与反思"];
    bp_pad   [style=invis, label=""];
    { rank=same; guihua; ziagent; liucheng; jiaoyan; bp_pad; }
  }

  subgraph cluster_fuwu {
    label="服务"; labeljust="l"; labelloc="t";
    fontsize=20; fontcolor="#1B3A4A";
    style="rounded,filled"; fillcolor="#E6F1FB"; color="#9CC2DE"; penwidth=0.8;
    fw_pad1  [style=invis, label=""];
    api      [label="对外 API"];
    fw_pad2  [style=invis, label=""];
    shijian  [label="事件推送"];
    fw_pad3  [style=invis, label=""];
    { rank=same; fw_pad1; api; fw_pad2; shijian; fw_pad3; }
  }

  kernel [label=" LLM模型",
          style="rounded,dashed,filled", fillcolor="#F5F4EF", color="#8A8A82",
          fontcolor="#6E6E68", fixedsize=false, margin="0.20,0.12"];

  kernel -> dingwei;
  kernel -> yueshu;
  kernel -> huanjing;
  kernel -> shouming;
  kernel -> gy_pad;

  dingwei  -> jineng;
  yueshu   -> gongju;
  huanjing -> zhishi;
  shouming -> codeact;
  gy_pad   -> jiyi;

  jineng   -> guihua;
  gongju   -> ziagent;
  zhishi   -> liucheng;
  codeact  -> jiaoyan;
  jiyi     -> bp_pad;

  guihua   -> fw_pad1;
  ziagent  -> api;
  liucheng -> fw_pad2;
  jiaoyan  -> shijian;
  bp_pad   -> fw_pad3;
}
```

- **规约（定义层）**：它是什么、能做什么、不能做什么、跑在哪、活多久
  - 定位 / 约束 / 环境 / 生命周期与作用范围
- **能力（资源层）**：可调用的手段
  - 技能 Skill
  - 工具 Tool（CLI / MCP）
  - 知识（RAG / 检索增强）
  - CodeAct（独立脚本生成、脚本内调用工具/库）
  - 记忆：上下文记忆（短期会话）、长期记忆（向量、实体、轨迹）
- **编排（控制层）**：怎么组织行动
  - 规划 / 子 Agent / 流程引擎 / 校验与反思
- **服务（接口层）**：怎么对外暴露
  - 对外 API（RESTful） / 事件推送（SSE / WebSocket）

---

## 2. 开发与实现方式

### 2.1 基础框架选型

系统可根据模块复杂度组合以下一种或多种方案：
- **LangChain + LangGraph**（Python 侧编排备选）：LangChain 提供模型、工具、知识与记忆组件；LangGraph 负责状态化工作流编排与运行时控制。
- **自研轻量状态机编排**（Spring Boot 侧主控）：将 9 步表格生成链路建模为可持久化、可暂停（等待人工字段确认）、可回退的状态机。
- **成熟 Agent Harness 二次开发**：参考 DeepSeek Harness、OpenClaw、Hermes Agent 等工程化范式。
- **流程引擎类平台**：可兼容 Dify、Coze 等工作流接口扩展。

### 2.2 各层具体落地方式

| 架构层 | 载体与实现方式 | 在本系统（Spring Boot + Vue3 + Python）中的落点 |
| :--- | :--- | :--- |
| **规约层** | Markdown、YAML、JSON、数据库表 | `templates/` 模板口径 YAML/JSON、Spring Boot 系统提示词与只读安全约束表 |
| **能力层** | 复用开源工具（MCP / CLI / Skill）+ 自建工具（MCP 框架 / CLI 规范 + 配套 Skill） | `agent-tools/` 提供标准化 CLI / MCP 工具（数据探测、分批装载、`openpyxl` 渲染、公式沙箱校验）与 CodeAct 脚本执行 |
| **编排层** | 状态机流程引擎 + 子 Agent + 校验反思闭环 | Spring Boot 编排服务（任务状态机、子任务调度、公式校验失败自修复循环） |
| **服务层** | RESTful API + SSE / WebSocket 事件推送 | Spring Boot 对外 API + 实时进度/日志推送；Vue 3 前端人机协作交互界面 |

---

## 3. 关键工程技术

### 3.1 成本控制
- **模型选择**：按任务难度分层路由（需求澄清与结构推理用强模型，简单分类/格式整理用轻量模型，支持云端 API 与本地开源模型切换）。
- **Token 节省**：
  - 上下文卸载（原始大表数据留在工具侧与存储层，不进入 LLM 上下文）
  - 上下文压缩（仅向模型传递结构化数据摘要 `DataProfileSummary` 与关键样例）
  - 子 Agent 隔离上下文
  - 工具复用与结果缓存
  - 检索过滤与结构化输出约束（JSON Schema）

### 3.2 效率提升
- **多范式动作执行**：确定性原子操作走 MCP / CLI 工具，复杂数据清洗与跨表计算走 CodeAct 脚本执行。
- **记忆检索与管理**：短期会话追踪当前协商状态，长期记忆复用历史模板方案与字段映射轨迹。
- **子 Agent 并行调度**：多表探测、多视图生成等独立步骤支持并行执行。
- **工具资源池复用**：数据库连接池（只读）、Python 工具执行环境与模板缓存复用。

### 3.3 准确性保障
- **能力描述与约束**：严格定义工具入参/出参 Schema 与只读安全边界。
- **规划**：先探测、后协商、再生成的确定性分阶段计划。
- **反思自校验**：公式沙箱检出 `#REF!` / `#VALUE!` / `#DIV/0!` 时自动反馈给模型触发修正。
- **输出格式与业务规则校验**：校验字段类型、数据验证规则、跨表引用合法性与统计口径一致性。
- **任务终止、回退策略与异常兜底机制**：设置最大重试次数、检查点回退（回退到字段确认或模板选择阶段）以及可解释错误报告。

---

## 4. 面向多源数据的电子表格智能生成专项技术

1. **多源数据**
   - 数据清洗（编码异常修复、日期歧义消解、前导零保护、空值处理）
   - 数据分析、理解与处理（自动画像摘要、潜在关联字段发现、口径聚合）
   - 数据可视化（按字段类型与分布自动匹配折线/柱状/饼图与数据透视表）
2. **电子表格**
   - 表格结构设计（多工作表组织、字段清单、数据验证、复用 Schema）
   - 表格内容生成（大表分批读写、真实可复算跨表公式、增量刷新）
   - 表格样式设计（表头样式、冻结窗格、数字格式、条件格式，样式与数据/公式解耦）
3. **人机协作及交互（Spring Boot + Vue 3）**
   - 核心模块开发：Spring Boot 后端（数据源管理、Agent 状态机编排、任务与方案持久化、工具侧调用网关）+ Python 工具侧
   - 人机交互开发：Vue 3 前端（对话澄清工作台、数据摘要审阅、字段协商可视化清单、模板配置与差异映射、公式校验报告与原生 XLSX 下载/一键增量刷新）
