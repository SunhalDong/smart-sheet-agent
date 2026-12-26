# 分层系统总体架构设计

## 1. 架构分层视图

```mermaid
flowchart TB
    subgraph UI["交互层（Vue3）"]
        Chat["需求澄清对话工作台"]
        ProfileView["数据摘要与字段协商清单"]
        TemplateView["模板与复用方案管理"]
        ExportView["校验报告与增量刷新"]
    end

    subgraph Orchestrator["智能体编排与后端服务层（Spring Boot）"]
        Agent["智能体全流程调度器"]
        LLM["大模型适配层（云端 / 本地开源模型）"]
        TaskMgr["异步任务与状态机管理"]
        SchemaRepo["结构定义与方案复用仓库"]
    end

    subgraph Tools["工具执行层（Python / Java 确定性工具）"]
        Connector["数据源接入层（本地文件 / MySQL / PostgreSQL / REST / 目录扫描）"]
        Profiler["结构探测层（类型推断 / 空值率 / 取值范围 / 关联发现）"]
        Loader["数据装载层（分批读写 / 编码修复 / 日期归一化 / 前导零保护）"]
        FormulaGen["公式与视图生成层（跨表公式 / 透视表 / 图表 / 条件格式）"]
        Sandbox["公式沙箱校验层（引用 / 类型 / 除零检测与修正建议）"]
        Renderer["XLSX 渲染导出层（openpyxl 原生工作簿生成与增量刷新）"]
    end

    UI <--> Orchestrator
    Orchestrator <--> Tools
```

## 2. 核心设计原则

1. **计算下沉工具侧**：大模型负责意图理解、需求澄清、字段口径推理与工具调度；所有原始数据读取、统计探测、分批写入、公式校验与 XLSX 渲染均在工具侧确定性执行，避免大表直接进入 LLM 上下文。
2. **结构先确认、后生成**：通过标准化的 JSON Schema（字段清单 + 格式 + 校验规则 + 模板口径）作为“理解数据”与“生成表格”之间的契约，实现可确认、可版本化、可复用。
3. **样式与数据解耦**：底层数据区、公式定义区与样式配置分离，切换主题或表头样式不破坏数据与公式引用。
4. **安全只读接入**：关系型数据库仅允许只读账号与只读 SQL，强制查询超时与行数保护；远程接口支持鉴权配置、分页拉取与异常重试。

## 3. 核心契约对象（规划）

- `DataSourceConfig`：数据源连接配置（类型、只读凭证引用、超时参数、目录扫描规则等）。
- `DataProfileSummary`：自动探测输出的数据摘要（列统计、空值率、取值范围、样例值、关联建议）。
- `SheetSchemaDefinition`：用户确认后的可复用表格结构定义（字段顺序、类型、显示格式、数据验证规则、模板映射）。
- `FormulaValidationReport`：公式沙箱校验结果（错误位置、错误类型、定位说明与自动修正建议）。
