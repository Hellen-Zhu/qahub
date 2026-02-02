# Automation 模块需求文档

## 1. 概述

### 1.1 模块简介

Automation 模块是 QAHub 平台的 API 自动化测试管理中心，用于管理、配置和执行 API 测试用例，提供测试执行监控、数据统计分析和环境健康检查等功能。

### 1.2 系统架构图

```mermaid
graph TB
    subgraph "用户界面层"
        UI[Web UI]
    end

    subgraph "功能模块层"
        AC[Auto API Case<br/>用例管理]
        DB[Dashboard<br/>测试看板]
        CD[Config & Data<br/>配置数据]
        CR[Config & Run<br/>执行配置]
    end

    subgraph "核心服务层"
        EE[执行引擎]
        SC[调度中心]
        RM[报告管理]
        HC[健康检查]
    end

    subgraph "数据存储层"
        DS[(数据库)]
        CF[(配置存储)]
    end

    UI --> AC & DB & CD & CR
    AC --> EE
    CR --> SC
    SC --> EE
    EE --> RM
    DB --> RM
    HC --> CD
    EE & SC & RM & HC --> DS & CF
```

### 1.3 模块关系图

```mermaid
graph LR
    subgraph "Automation 模块"
        A[Auto API Case] -->|执行| B[Dashboard]
        C[Config & Data] -->|提供配置| A
        D[Config & Run] -->|触发执行| B
        C -->|环境配置| D
    end

    A -->|使用| C
    D -->|查看结果| B
```

### 1.4 核心术语

| 术语 | 定义 |
|------|------|
| Profile | 环境配置标识，由区域(Region)和环境类型(Env)组合而成，如 NAMDEV、EMEAUAT |
| Component | 服务组件，指具体的微服务或功能模块 |
| Step | 测试步骤，用例中的单个 API 请求及其验证规则 |
| IssueKey | 关联的 Jira Issue 标识符 |
| RTH | Real-Time Health，实时健康检查 |
| Sanity | 冒烟测试，核心功能的快速验证 |
| Validation | 响应验证规则，用于断言 API 响应是否符合预期 |

---

## 2. 核心概念

### 2.1 Profile 环境体系

系统支持 9 种环境配置，覆盖 3 个区域和 3 种环境类型：

| Profile | 区域 | 环境类型 | 说明 |
|---------|------|----------|------|
| NAMDEV | 北美 (NAM) | 开发环境 | 北美开发环境 |
| NAMUAT | 北美 (NAM) | UAT 环境 | 北美用户验收测试环境 |
| NAMQA | 北美 (NAM) | QA 环境 | 北美质量保证环境 |
| EMEADEV | 欧洲/中东/非洲 (EMEA) | 开发环境 | EMEA 开发环境 |
| EMEAUAT | 欧洲/中东/非洲 (EMEA) | UAT 环境 | EMEA 用户验收测试环境 |
| EMEAQA | 欧洲/中东/非洲 (EMEA) | QA 环境 | EMEA 质量保证环境 |
| APACDEV | 亚太 (APAC) | 开发环境 | 亚太开发环境 |
| APACUAT | 亚太 (APAC) | UAT 环境 | 亚太用户验收测试环境 |
| APACQA | 亚太 (APAC) | QA 环境 | 亚太质量保证环境 |

### 2.2 用例生命周期

```mermaid
stateDiagram-v2
    [*] --> Draft: 创建用例
    Draft --> Enabled: 启用
    Draft --> Template: 设为模板
    Enabled --> Disabled: 禁用
    Disabled --> Enabled: 重新启用
    Enabled --> Executing: 触发执行
    Executing --> Enabled: 执行完成
    Template --> Draft: 基于模板创建
    Enabled --> [*]: 删除
    Disabled --> [*]: 删除
    Draft --> [*]: 删除
```

### 2.3 执行状态机

```mermaid
stateDiagram-v2
    [*] --> Pending: 提交执行
    Pending --> Running: 开始执行
    Running --> Success: 全部通过
    Running --> Failed: 存在失败
    Running --> Cancelled: 用户取消
    Success --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

| 状态 | 说明 | 颜色标识 |
|------|------|----------|
| Pending | 等待执行 | 灰色 |
| Running | 正在执行 | 蓝色 |
| Success | 执行成功 | 绿色 |
| Failed | 执行失败 | 红色 |
| Cancelled | 已取消 | 灰色 |

---

## 3. 功能模块

### 3.1 Auto API Case（用例管理）

**路径**: `/automation2/auto-api-case`

#### 3.1.1 用例列表页面

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  6171 Records                    [Search]  [Add] [Templates] [Trigger]     │
│                                            [Delete] [IssueKey Generate]    │
├─────────────────────────────────────────────────────────────────────────────┤
│  □  ID   │ Component              │ IssueKey        │ Profile    │ Enable │ Action │
├─────────────────────────────────────────────────────────────────────────────┤
│  □  3200 │ CA - Outturn Messaging │ C168462-63357   │ NAMDEV ... │ true   │ ✎ ⎘ 🗑 ▶ │
│  □  3077 │ CA - Announcement      │ C168462-63742   │ NAMDEV ... │ true   │ ✎ ⎘ 🗑 ▶ │
│  □  7546 │ WebUI - Portal         │ C166022-5236    │ NAMUAT     │ true   │ ✎ ⎘ 🗑 ▶ │
│  ...                                                                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

**列表字段说明**

| 字段 | 说明 | 示例 |
|------|------|------|
| ID | 用例唯一标识 | 3200, 3077, 7546 |
| Component | 所属组件/服务 | CA - Outturn Messaging Service |
| IssueKey | 关联的 Jira Issue Key | C168462-63357 |
| Profile | 适用的环境配置（多选标签） | NAMDEV, EMEADEV, APACDEV |
| Enable | 用例启用状态 | true / false |
| Action | 操作按钮 | 编辑(✎)、复制(⎘)、删除(🗑)、执行(▶) |

**操作按钮**

| 按钮 | 功能 |
|------|------|
| Add | 新增 API 用例 |
| Templates | 管理用例模板 |
| Trigger | 触发执行选中的用例 |
| Delete | 删除选中的用例 |
| IssueKey Generate | 生成关联的 Jira IssueKey |

#### 3.1.2 新增/编辑用例页面

**路径**: `/newAutoCaseScenario`

**Basic Info（基本信息）**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Summary | 文本 | ✓ | 用例摘要/标题 |
| Method | 下拉选择 | ✓ | HTTP 方法（GET/POST/PUT/DELETE 等） |
| Component | 下拉选择 | ✓ | 所属组件/服务 |
| Scenario | 文本 | ✓ | 测试场景描述 |
| Profile | 多选 | ✓ | 适用的环境配置 |
| Template | 下拉选择 | - | 使用的模板 |
| Enable | 开关 | - | 是否启用（默认关闭） |
| IsSanity | 开关 | - | 是否为冒烟测试用例 |
| IssueKey | 文本 | - | 关联的 Jira Issue Key |
| EndPoint | 文本 | ✓ | API 端点路径 |
| ComponentLike | 下拉选择 | - | 相似组件 |
| Label | 文本 | - | 标签 |
| IsTemplate | 复选框 | - | 是否保存为模板 |

**Detail Info（详细信息）**

功能按钮：

| 按钮 | 功能 |
|------|------|
| Edit Variables | 编辑变量配置 |
| Pre Check | 执行前置检查 |
| IsJson | 切换 JSON 模式 |
| Add Step | 添加测试步骤 |

Step 配置：

每个 Step 包含以下配置：

| 配置项 | 说明 |
|--------|------|
| serviceName | 服务名称（下拉选择） |
| method | HTTP 方法（下拉选择） |
| path | 请求路径 |

请求详情标签页：

| 标签 | 说明 |
|------|------|
| Pre-Request | 前置请求脚本/配置 |
| Request | 请求配置（Query、Body、Headers） |
| Validation | 响应验证规则 |

**Test Data（测试数据）**

JSON 格式的测试数据编辑器，用于定义测试用例的输入数据。

#### 3.1.3 用例操作流程

```text
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  选择用例   │ ──► │  配置环境   │ ──► │  执行用例   │ ──► │  查看结果   │
│  (列表勾选) │     │  (Profile)  │     │  (Trigger)  │     │  (Dashboard)│
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

**新增用例流程**

1. 点击 **Add** 按钮进入新增页面
2. 填写 Basic Info 基本信息
3. 点击 **Add Step** 添加测试步骤
4. 配置每个 Step 的请求参数和验证规则
5. 填写 Test Data 测试数据
6. 点击 **Save** 保存用例

**使用模板创建**

1. 点击 **Templates** 选择模板
2. 基于模板创建新用例
3. 修改必要的参数
4. 保存为新用例或更新模板

**批量操作**

1. 勾选多个用例
2. 点击 **Trigger** 批量执行
3. 或点击 **Delete** 批量删除
4. 或点击 **IssueKey Generate** 批量生成关联

---

### 3.2 Dashboard（测试看板）

**路径**: `/dashboard2/auto-dash`

Dashboard 是自动化测试平台的核心监控页面，提供测试执行状态的实时监控、数据统计、热力图分析、端点覆盖率、环境健康检查和自动识别 Bug 等功能。

#### 3.2.1 左侧子菜单导航

| 子菜单 | 路径 | 功能说明 |
|--------|------|----------|
| Auto Dash | `/dashboard2/auto-dash` | 自动化测试主看板，包含多个 Tab 视图 |
| Project Detail | `/dashboard2/project-detail` | 项目详情页面 |
| Daily Running | `/dashboard2/daily-running` | 每日执行记录和统计 |
| Case Run Detail | `/dashboard2/case-run-detail` | 用例执行详情 |
| EH RTH Result | `/dashboard2/eh-rth-result` | Event Horizon 实时健康检查结果 |
| PassRate Check | `/dashboard2/passrate-check` | 通过率检查和分析 |
| Fast Run | `/dashboard2/fast-run` | 快速执行入口 |

#### 3.2.2 Tab 概览表

Auto Dash 页面包含以下功能 Tab：

| Tab 名称 | 功能说明 | 主要内容 |
|----------|----------|----------|
| Overview | 总览页面 | 核心统计数据、通过率概览 |
| Running | 当前执行任务 | 正在执行的任务列表、状态监控 |
| Service/API Run | 服务/API 执行记录 | 按服务维度的执行历史 |
| E2E/Integration Run | 端到端/集成测试记录 | E2E 测试执行历史 |
| Release View | 发布版本视图 | 按 Release 版本查看测试结果 |
| Build View | 构建视图 | 按构建版本查看测试结果 |
| Trending | 趋势分析 | 通过率变化趋势图表 |
| Run Details | 执行详情 | 详细执行记录列表 |
| Heatmap | 执行热力图 | 按时间维度的执行频率和通过率热力图 |
| TestCase | 测试用例统计 | 用例分布统计、按项目/组件统计 |
| EndPoints | 端点覆盖率 | API 端点覆盖情况 |
| Environments | 环境健康检查 | 服务实例状态监控 |
| Auto Identified Bug | 自动识别 Bug | 自动发现的 Bug 列表 |
| Links | 外部链接 | 相关资源链接 |

#### 3.2.3 核心 Tab 详解

**Heatmap（热力图）**

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Team ▼]  [Project ▼]  [Search]                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│  Automation Run Heatmap                                                      │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ WeekDay │  Jan  │  Feb  │  Mar  │  Apr  │  May  │  Jun  │              ││
│  │─────────┼───────┼───────┼───────┼───────┼───────┼───────┼              ││
│  │ SUN     │  19   │  19   │  21   │  19   │  19   │  19   │              ││
│  │ MON     │ 1,988 │ 3,470 │ 5,715 │ 4,911 │ 5,545 │ 5,754 │              ││
│  │ TUE     │ 2,928 │ 4,553 │ 7,484 │ 7,311 │ 7,005 │ 4,855 │              ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  Automation Pass-Rate Heatmap                                                │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ WeekDay │  Jan  │  Feb  │  Mar  │  Apr  │  May  │  Jun  │              ││
│  │─────────┼───────┼───────┼───────┼───────┼───────┼───────┼              ││
│  │ SUN     │  79%  │  95%  │ 100%  │  89%  │  89%  │  84%  │              ││
│  │ MON     │  86%  │  87%  │  93%  │  84%  │  93%  │  88%  │              ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

| 热力图 | 说明 | 颜色规则 |
|--------|------|----------|
| Automation Run Heatmap | 按星期几和月份展示执行次数 | 数值越大颜色越深（绿色系） |
| Automation Pass-Rate Heatmap | 按星期几和月份展示通过率 | 通过率高显示绿色，低显示红色/黄色 |

**Run Details（执行详情）**

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Team ▼]  [Project ▼]  [Profile ▼]  [Component ▼]  [Date Range]  [Search] │
├─────────────────────────────────────────────────────────────────────────────┤
│  Run Details                                           [Export] [Refresh]   │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ runId  │ profile │ component            │ startTime        │ passRate  ││
│  ├────────┼─────────┼──────────────────────┼──────────────────┼───────────┤│
│  │ 45678  │ NAMDEV  │ CA-Outturn-Messaging │ 2025-01-15 10:30 │ 95.2%     ││
│  │ 45677  │ EMEADEV │ TC-Trade-Booking     │ 2025-01-15 09:15 │ 88.5%     ││
│  │ 45676  │ APACDEV │ WebUI-Portal         │ 2025-01-15 08:00 │ 100%      ││
│  └────────┴─────────┴──────────────────────┴──────────────────┴───────────┘│
│                                                        Rows 1-20 of 1500    │
└─────────────────────────────────────────────────────────────────────────────┘
```

字段说明：

| 字段 | 说明 | 示例 |
|------|------|------|
| runId | 执行记录唯一标识 | 45678 |
| profile | 执行环境 | NAMDEV, EMEADEV |
| component | 执行的组件/服务 | CA-Outturn-Messaging |
| startTime | 执行开始时间 | 2025-01-15 10:30 |
| endTime | 执行结束时间 | 2025-01-15 10:35 |
| duration | 执行耗时 | 5m 30s |
| passRate | 通过率 | 95.2% |
| total | 总用例数 | 100 |
| passed | 通过数 | 95 |
| failed | 失败数 | 5 |
| status | 执行状态 | Success / Failed / Running |
| triggeredBy | 触发者 | user@example.com / Scheduler |

**Trending（趋势分析）**

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Team ▼]  [Project ▼]  [Component ▼]  [Time Range: Weekly ▼]              │
├─────────────────────────────────────────────────────────────────────────────┤
│  Weekly Pass Rate Trending                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  100% ─────────────────────────────────────────────────────────────────  ││
│  │   95% ────●────●────●────●────●────●────●────●────●────●────●────●────  ││
│  │   90% ─────────────────────────────────────────────────────────────────  ││
│  │        W1   W2   W3   W4   W5   W6   W7   W8   W9  W10  W11  W12        ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  Weekly Statistics Table                                                     │
│  ┌─────────┬────────────┬────────────┬────────────┬───────────────┬────────┐│
│  │ Week    │ Start Date │ End Date   │ Total Runs │ Avg Pass Rate │ Trend  ││
│  ├─────────┼────────────┼────────────┼────────────┼───────────────┼────────┤│
│  │ Week 12 │ 2025-01-13 │ 2025-01-19 │ 156        │ 94.5%         │ ↑ +2.1%││
│  │ Week 11 │ 2025-01-06 │ 2025-01-12 │ 142        │ 92.4%         │ ↓ -1.3%││
│  └─────────┴────────────┴────────────┴────────────┴───────────────┴────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

趋势指标颜色规则：

| 趋势 | 颜色 | 说明 |
|------|------|------|
| ↑ 上升 | 绿色 | 通过率提升 |
| ↓ 下降 | 红色 | 通过率下降 |
| → 持平 | 灰色 | 通过率无变化 |

**Environments（环境健康检查）**

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Project ▼]  [Search]  [Region ▼]  [Env: 2 selections ×]                   │
├─────────────────────────────────────────────────────────────────────────────┤
│  EH | Service Instance Check                                                 │
│  ┌─────┬───────┬─────────────────────┬─────────────────┬───────┬──────┬────┐│
│  │ env │region │ serviceName         │ instance        │ port  │status│build│
│  ├─────┼───────┼─────────────────────┼─────────────────┼───────┼──────┼────┤│
│  │ DEV │ NAM   │ eh-trade-booking-svc│ http://lny...   │ 10061 │ DOWN │mas.││
│  │ UAT │ APAC  │ reg871m-drms-data-..│ http://reg...   │ 80    │ DOWN │mas.││
│  │ DEV │ APAC  │ eh-configuration-svc│ http://vhk...   │ 8903  │ UP   │mas.││
│  └─────┴───────┴─────────────────────┴─────────────────┴───────┴──────┴────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

字段说明：

| 字段 | 说明 | 示例 |
|------|------|------|
| env | 环境类型 | DEV, UAT, QA |
| region | 区域 | NAM, APAC, EMEA |
| serviceName | 服务名称 | eh-trade-booking-service |
| instance | 实例访问地址 | `http://lnyeqelaap8u.nam.nsroot.net:10061` |
| port | 端口号 | 10061 |
| status | 服务状态 | UP (绿色) / DOWN (红色) |
| build | 构建版本 | master.916.5b |

**EndPoints（端点覆盖率）**

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Project ▼]  [Search]  [Region ▼]                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│  Auto | Project Endpoint Details                                             │
│  ┌─────────────┬───────┬──────┬─────┐                                        │
│  │ projectName │Service│Pend. │Cases│                                        │
│  │             │ Count │Endpt │     │                                        │
│  ├─────────────┼───────┼──────┼─────┤                                        │
│  │EQRMS-Post   │  25   │ 197  │3,090│                                        │
│  │Trade        │       │      │     │                                        │
│  └─────────────┴───────┴──────┴─────┘                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  Auto | Service Endpoint Details                                             │
│  ┌───────────────┬──────┬──────┬────┐                                        │
│  │ serviceName   │Pend. │All   │Cov.│                                        │
│  ├───────────────┼──────┼──────┼────┤                                        │
│  │ocean-sftr-eod │  4   │  4   │ 0% │  (红色表示覆盖率为0)                    │
│  └───────────────┴──────┴──────┴────┘                                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 3.2.4 通用筛选器规范

Dashboard 各 Tab 通用的筛选条件：

| 筛选项 | 类型 | 说明 |
|--------|------|------|
| Team | 下拉选择 | 按团队筛选 |
| Project | 下拉选择 | 按项目筛选 |
| Profile | 下拉多选 | 按环境筛选（支持多选） |
| Component | 下拉多选 | 按组件筛选（支持多选） |
| Date Range | 日期范围 | 选择查询的时间范围 |
| Status | 下拉选择 | 按执行状态筛选 |
| Search | 文本输入 | 关键词搜索 |

通用表格操作：

| 操作 | 说明 |
|------|------|
| 行点击 | 进入详情页面 |
| 排序 | 点击列头进行升序/降序排序 |
| Export | 导出当前筛选结果为 Excel/CSV |
| Refresh | 刷新数据 |
| 分页 | 支持分页浏览 |

---

### 3.3 Config & Data（配置数据）

**路径**: `/automation2/config-data`

Config & Data 模块用于管理自动化测试所需的配置数据，包括服务配置、环境变量、认证信息、共享数据等。

#### 3.3.1 Service Config（服务配置）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Auto | Service Config                                    [Search]           │
├─────────────────────────────────────────────────────────────────────────────┤
│  │ serviceName              │ region │ env │ serviceUrl                     │
│  ├──────────────────────────┼────────┼─────┼────────────────────────────────┤
│  │ eh-ca-event-mgmt-service │ NAM    │ DEV │ http://eh-ca-event-mgmt-ser... │
│  │ eh-ca-event-mgmt-service │ EMEA   │ DEV │ http://eh-ca-event-mgmt-ser... │
│  │ eh-ca-event-mgmt-service │ APAC   │ DEV │ http://eh-ca-event-mgmt-ser... │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                        Rows 1-10 of 1029    │
└─────────────────────────────────────────────────────────────────────────────┘
```

字段说明：

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| serviceName | 文本 | 服务名称 | eh-ca-event-mgmt-service |
| region | 文本 | 区域 | NAM, EMEA, APAC |
| env | 文本 | 环境类型 | DEV, UAT, QA |
| serviceUrl | 文本 | 服务访问 URL | `http://eh-ca-event-mgmt-service.nam.dev...` |

每个服务在不同区域和环境下都有独立的配置记录（3 区域 × 3 环境 = 9 条配置）。

#### 3.3.2 Global Variable（全局变量）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Auto | Global Variable                      [Add] [Search]                  │
├─────────────────────────────────────────────────────────────────────────────┤
│  │ variableName           │ variableValue            │ profile    │ Action  │
│  ├────────────────────────┼──────────────────────────┼────────────┼─────────┤
│  │ EMEAUAT_EH_USER        │ EMEAUAT_EH_USR           │ EMEAUAT    │ ✎       │
│  │ EMEAUAT_EH_PASSWORD    │ ********                 │ EMEAUAT    │ ✎       │
│  │ NAMUAT_EH_USER         │ NAMUAT_EH_USR            │ NAMUAT     │ ✎       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                         Rows 1-10 of 69     │
└─────────────────────────────────────────────────────────────────────────────┘
```

变量命名规范：

| 变量类型 | 命名格式 | 示例 |
|----------|----------|------|
| 用户名 | `{PROFILE}_EH_USER` | NAMDEV_EH_USER |
| 密码 | `{PROFILE}_EH_PASSWORD` | NAMDEV_EH_PASSWORD |
| Token | `{PROFILE}_AUTH_TOKEN` | EMEAUAT_AUTH_TOKEN |
| URL | `{PROFILE}_BASE_URL` | APACDEV_BASE_URL |

在用例中通过 `{{variableName}}` 语法引用：

```json
{
  "headers": {
    "Authorization": "Basic {{NAMDEV_EH_USER}}:{{NAMDEV_EH_PASSWORD}}"
  }
}
```

#### 3.3.3 Auth Tokens（认证令牌）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Auth Tokens                                 [Add] [Refresh Tokens]          │
├─────────────────────────────────────────────────────────────────────────────┤
│  │ Token Name     │ Service          │ Profile │ Expires At      │ Status  │
│  ├────────────────┼──────────────────┼─────────┼─────────────────┼─────────┤
│  │ admin-token    │ eh-auth-service  │ NAMDEV  │ 2024-02-15 10:00│ ● Valid │
│  │ readonly-token │ eh-auth-service  │ NAMDEV  │ 2024-01-10 08:00│ ○ Expired│
└─────────────────────────────────────────────────────────────────────────────┘
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Token Name | 文本 | ✓ | Token 名称标识 |
| Service | 下拉选择 | ✓ | 关联的认证服务 |
| Profile | 下拉选择 | ✓ | 适用环境 |
| Token Value | 文本 | ✓ | Token 值（加密存储） |
| Expires At | 日期时间 | - | 过期时间 |
| Status | 状态 | - | Valid（有效）/ Expired（过期） |
| Auto Refresh | 开关 | - | 是否自动刷新 |

#### 3.3.4 Shared Test Data（共享测试数据）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Shared Test Data                            [Add] [Import JSON]             │
├─────────────────────────────────────────────────────────────────────────────┤
│  │ Data Name            │ Category    │ Data Type │ Updated At     │ Action │
│  ├──────────────────────┼─────────────┼───────────┼────────────────┼────────┤
│  │ test-user-accounts   │ User        │ JSON      │ 2024-01-15     │ ✎ ⎘ 🗑 │
│  │ valid-trade-data     │ Trade       │ JSON      │ 2024-01-14     │ ✎ ⎘ 🗑 │
│  │ instrument-list      │ Reference   │ Array     │ 2024-01-10     │ ✎ ⎘ 🗑 │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 3.4 Config & Run（执行配置）

**路径**: `/automation2/config-run`

Config & Run 模块用于配置和触发自动化测试执行，支持按模块、组件维度运行测试。

#### 3.4.1 Module Run（模块运行）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Module Run                                          [Run] [Schedule]        │
├─────────────────────────────────────────────────────────────────────────────┤
│  配置选项                                                                    │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ Module:     [Select Module ▼]                                           ││
│  │             □ Trade Module                                              ││
│  │             □ Settlement Module                                         ││
│  │             □ Risk Module                                               ││
│  │                                                                          ││
│  │ Profile:    [NAMDEV ▼]                                                  ││
│  │                                                                          ││
│  │ Run Type:   ○ Sanity   ○ Regression   ● Full                           ││
│  │                                                                          ││
│  │ Options:    ☑ Enable Parallel Execution                                 ││
│  │             ☐ Stop on First Failure                                     ││
│  │             ☑ Send Notification on Complete                             ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  预览: 已选择 3 个模块，共 1,256 个用例                                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

配置字段：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Module | 多选下拉 | ✓ | 选择要执行的业务模块 |
| Profile | 单选下拉 | ✓ | 选择执行环境 |
| Run Type | 单选按钮 | ✓ | Sanity/Regression/Full |
| Enable Parallel Execution | 复选框 | - | 启用并行执行 |
| Stop on First Failure | 复选框 | - | 遇到失败立即停止 |
| Send Notification | 复选框 | - | 执行完成后发送通知 |

#### 3.4.2 Component Run（组件运行）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Component Run                                       [Run] [Schedule]        │
├─────────────────────────────────────────────────────────────────────────────┤
│  配置选项                                                                    │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ Project:    [EQRMS-Post Trade ▼]                                        ││
│  │                                                                          ││
│  │ Component:  [Select Component ▼]                                        ││
│  │             □ CA - Outturn Messaging Service                            ││
│  │             □ CA - Announcement Service                                 ││
│  │             □ TC - Trade Booking Service                                ││
│  │                                                                          ││
│  │ Profile:    [NAMDEV ▼]                                                  ││
│  │                                                                          ││
│  │ Filter:     [IsSanity ▼] [= ▼] [true ▼]                                ││
│  │                                                                          ││
│  │ Case Count: 256 cases matched                                           ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 3.4.3 RTH Config（实时健康配置）

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  RTH Config                                          [Add] [Refresh]         │
├─────────────────────────────────────────────────────────────────────────────┤
│  │ serviceName              │ region │ env │ healthEndpoint    │ interval │ Action │
│  ├──────────────────────────┼────────┼─────┼───────────────────┼──────────┼────────┤
│  │ eh-trade-booking-service │ NAM    │ DEV │ /actuator/health  │ 60s      │ ✎ 🗑   │
│  │ eh-trade-booking-service │ EMEA   │ DEV │ /actuator/health  │ 60s      │ ✎ 🗑   │
└─────────────────────────────────────────────────────────────────────────────┘
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| serviceName | 文本 | ✓ | 服务名称 |
| region | 下拉选择 | ✓ | 区域 (NAM/EMEA/APAC) |
| env | 下拉选择 | ✓ | 环境 (DEV/UAT/QA) |
| healthEndpoint | 文本 | ✓ | 健康检查端点路径 |
| interval | 数字 | ✓ | 检查间隔时间 (秒) |
| timeout | 数字 | - | 超时时间 (秒) |
| enabled | 开关 | - | 是否启用检查 |

---

## 4. 数据模型

### 4.1 用例模型

```python
class AutoAPICase:
    id: int                          # 用例ID
    summary: str                     # 用例摘要
    method: str                      # HTTP 方法
    component: str                   # 所属组件
    component_like: str              # 相似组件
    scenario: str                    # 测试场景
    profile: List[str]               # 环境配置列表
    template_id: int                 # 模板ID
    is_template: bool                # 是否为模板
    enable: bool                     # 是否启用
    is_sanity: bool                  # 是否冒烟测试
    issue_key: str                   # Jira Issue Key
    endpoint: str                    # API 端点
    label: str                       # 标签
    test_data: dict                  # 测试数据（JSON）
    steps: List[AutoAPIStep]         # 测试步骤列表
    created_at: datetime
    updated_at: datetime
    created_by: str

class AutoAPIStep:
    id: int                          # 步骤ID
    case_id: int                     # 所属用例ID
    step_order: int                  # 步骤顺序
    service_name: str                # 服务名称
    method: str                      # HTTP 方法
    path: str                        # 请求路径
    pre_request: dict                # 前置请求配置
    query_params: dict               # 查询参数
    body: dict                       # 请求体
    headers: dict                    # 请求头
    validation: dict                 # 验证规则
```

### 4.2 执行模型

```python
class ExecutionRecord:
    id: int                          # 执行记录ID
    task_name: str                   # 任务名称
    task_type: str                   # 任务类型 (daily/regression/sanity)
    status: str                      # 执行状态 (running/success/failed/cancelled)
    profile: str                     # 执行环境
    start_time: datetime             # 开始时间
    end_time: datetime               # 结束时间
    duration: int                    # 耗时(秒)
    total_cases: int                 # 用例总数
    passed_cases: int                # 通过数
    failed_cases: int                # 失败数
    skipped_cases: int               # 跳过数
    created_by: str                  # 执行人

class TestReport:
    id: int                          # 报告ID
    execution_id: int                # 关联的执行记录ID
    summary: dict                    # 汇总统计
    case_results: List[CaseResult]   # 用例执行结果列表
    created_at: datetime

class CaseResult:
    id: int                          # 结果ID
    report_id: int                   # 关联的报告ID
    case_id: int                     # 用例ID
    case_name: str                   # 用例名称
    status: str                      # 执行状态
    duration: float                  # 耗时(秒)
    request: dict                    # 请求详情
    response: dict                   # 响应详情
    error_message: str               # 错误信息
    assertions: List[dict]           # 断言结果列表
```

### 4.3 配置模型

```python
class ServiceConfig:
    id: int                          # 配置ID
    service_name: str                # 服务名称
    region: str                      # 区域 (NAM/APAC/EMEA)
    env: str                         # 环境 (DEV/UAT/QA)
    service_url: str                 # 服务URL
    health_endpoint: str             # 健康检查端点
    port: int                        # 端口号
    description: str                 # 描述
    created_at: datetime
    updated_at: datetime

class EnvironmentVariable:
    id: int                          # 变量ID
    key: str                         # 变量名
    value: str                       # 变量值
    profile: str                     # 适用环境
    category: str                    # 分类
    is_secret: bool                  # 是否敏感数据
    description: str                 # 说明
    created_at: datetime
    updated_at: datetime

class AuthToken:
    id: int                          # Token ID
    token_name: str                  # Token 名称
    service: str                     # 关联服务
    profile: str                     # 适用环境
    token_value: str                 # Token 值（加密）
    expires_at: datetime             # 过期时间
    auto_refresh: bool               # 自动刷新
    status: str                      # 状态 (valid/expired)
    created_at: datetime
    updated_at: datetime

class SharedTestData:
    id: int                          # 数据ID
    data_name: str                   # 数据名称
    category: str                    # 分类
    data_type: str                   # 数据类型 (JSON/Array/Object)
    content: dict                    # 数据内容
    description: str                 # 描述
    created_at: datetime
    updated_at: datetime

class HeadersTemplate:
    id: int                          # 模板ID
    template_name: str               # 模板名称
    description: str                 # 描述
    headers: List[dict]              # 请求头列表
    created_at: datetime
    updated_at: datetime
```

### 4.4 任务模型

```python
class ScheduledTask:
    id: int                          # 任务ID
    name: str                        # 任务名称
    cron_expression: str             # Cron表达式
    enabled: bool                    # 是否启用
    case_filter: dict                # 用例筛选条件
    profile: str                     # 执行环境
    next_run_time: datetime          # 下次执行时间
    last_run_time: datetime          # 最后执行时间
    last_run_status: str             # 最后执行状态
    created_at: datetime
    updated_at: datetime

class ModuleRunConfig:
    id: int                          # 配置ID
    modules: List[str]               # 选中的模块列表
    profile: str                     # 执行环境
    run_type: str                    # 执行类型 (sanity/regression/full)
    parallel_execution: bool         # 是否并行执行
    stop_on_failure: bool            # 失败时停止
    send_notification: bool          # 发送通知
    created_by: str                  # 创建人
    created_at: datetime

class ComponentRunConfig:
    id: int                          # 配置ID
    project: str                     # 项目名称
    components: List[str]            # 选中的组件列表
    profile: str                     # 执行环境
    filter_conditions: dict          # 筛选条件
    case_count: int                  # 匹配的用例数
    created_by: str                  # 创建人
    created_at: datetime

class RTHConfig:
    id: int                          # 配置ID
    service_name: str                # 服务名称
    region: str                      # 区域
    env: str                         # 环境
    health_endpoint: str             # 健康检查端点
    interval: int                    # 检查间隔 (秒)
    timeout: int                     # 超时时间 (秒)
    enabled: bool                    # 是否启用
    last_check_time: datetime        # 最后检查时间
    last_status: str                 # 最后状态 (UP/DOWN)
    created_at: datetime
    updated_at: datetime
```

### 4.5 ER 关系图

```mermaid
erDiagram
    AutoAPICase ||--o{ AutoAPIStep : contains
    AutoAPICase }o--|| ServiceConfig : uses
    ExecutionRecord ||--|| TestReport : generates
    TestReport ||--o{ CaseResult : contains
    CaseResult }o--|| AutoAPICase : references
    ScheduledTask }o--|| AutoAPICase : triggers
    AutoAPICase }o--o{ EnvironmentVariable : uses
    AutoAPICase }o--o{ AuthToken : uses
    AutoAPICase }o--o{ SharedTestData : uses
    ServiceConfig }o--|| RTHConfig : monitors
```

---

## 5. API 接口规范

### 5.1 通用规范

**基础路径**: `/api/v1`

**响应格式**:

```json
{
  "code": 200,
  "message": "success",
  "data": { },
  "timestamp": "2025-01-15T10:30:00Z"
}
```

**分页参数**:

| 参数 | 类型 | 说明 | 默认值 |
|------|------|------|--------|
| page | int | 页码 | 1 |
| pageSize | int | 每页数量 | 20 |
| sortBy | string | 排序字段 | id |
| sortOrder | string | 排序方向 | desc |

**分页响应**:

```json
{
  "code": 200,
  "data": {
    "items": [],
    "total": 100,
    "page": 1,
    "pageSize": 20,
    "totalPages": 5
  }
}
```

### 5.2 用例管理 API

```text
GET    /api/v1/auto-api-cases                    # 获取用例列表
POST   /api/v1/auto-api-cases                    # 创建用例
GET    /api/v1/auto-api-cases/{id}               # 获取用例详情
PUT    /api/v1/auto-api-cases/{id}               # 更新用例
DELETE /api/v1/auto-api-cases/{id}               # 删除用例
POST   /api/v1/auto-api-cases/{id}/copy          # 复制用例
POST   /api/v1/auto-api-cases/{id}/execute       # 执行用例
POST   /api/v1/auto-api-cases/trigger            # 批量触发执行
POST   /api/v1/auto-api-cases/generate-issue-key # 生成 IssueKey

GET    /api/v1/auto-api-templates                # 获取模板列表
POST   /api/v1/auto-api-templates                # 创建模板
```

### 5.3 执行管理 API

```text
GET    /api/v1/execution-records                   # 获取执行记录列表
GET    /api/v1/execution-records/{id}              # 获取执行记录详情
POST   /api/v1/execution-records/{id}/rerun        # 重新执行
DELETE /api/v1/execution-records/{id}              # 删除执行记录

GET    /api/v1/scheduled-tasks                     # 获取定时任务列表
POST   /api/v1/scheduled-tasks                     # 创建定时任务
PUT    /api/v1/scheduled-tasks/{id}                # 更新定时任务
DELETE /api/v1/scheduled-tasks/{id}                # 删除定时任务
POST   /api/v1/scheduled-tasks/{id}/trigger        # 手动触发执行
PUT    /api/v1/scheduled-tasks/{id}/toggle         # 启用/禁用任务

GET    /api/v1/reports/{execution_id}              # 获取测试报告
GET    /api/v1/reports/{execution_id}/export       # 导出报告 (PDF/Excel)
GET    /api/v1/reports/{execution_id}/cases        # 获取用例执行明细
```

### 5.4 配置管理 API

```text
# 服务配置
GET    /api/v1/config/services                    # 获取服务配置列表
POST   /api/v1/config/services                    # 创建服务配置
GET    /api/v1/config/services/{id}               # 获取服务配置详情
PUT    /api/v1/config/services/{id}               # 更新服务配置
DELETE /api/v1/config/services/{id}               # 删除服务配置

# 环境变量
GET    /api/v1/config/variables                   # 获取环境变量列表
POST   /api/v1/config/variables                   # 创建环境变量
PUT    /api/v1/config/variables/{id}              # 更新环境变量
DELETE /api/v1/config/variables/{id}              # 删除环境变量
POST   /api/v1/config/variables/import            # 批量导入变量
GET    /api/v1/config/variables/export            # 导出变量

# 认证令牌
GET    /api/v1/config/tokens                      # 获取 Token 列表
POST   /api/v1/config/tokens                      # 创建 Token
PUT    /api/v1/config/tokens/{id}                 # 更新 Token
DELETE /api/v1/config/tokens/{id}                 # 删除 Token
POST   /api/v1/config/tokens/{id}/refresh         # 刷新 Token
POST   /api/v1/config/tokens/refresh-all          # 刷新所有过期 Token

# 共享测试数据
GET    /api/v1/config/shared-data                 # 获取共享数据列表
POST   /api/v1/config/shared-data                 # 创建共享数据
GET    /api/v1/config/shared-data/{id}            # 获取共享数据详情
PUT    /api/v1/config/shared-data/{id}            # 更新共享数据
DELETE /api/v1/config/shared-data/{id}            # 删除共享数据

# 请求头模板
GET    /api/v1/config/headers-templates           # 获取模板列表
POST   /api/v1/config/headers-templates           # 创建模板
PUT    /api/v1/config/headers-templates/{id}      # 更新模板
DELETE /api/v1/config/headers-templates/{id}      # 删除模板
```

### 5.5 Dashboard API

```text
# 统计数据
GET    /api/v1/dashboard/stats                     # 获取统计卡片数据
GET    /api/v1/dashboard/trends                    # 获取趋势图数据
GET    /api/v1/dashboard/heatmap                   # 获取热力图数据

# Config & Run
GET    /api/v1/config-run/modules                    # 获取可用模块列表
POST   /api/v1/config-run/module-run                 # 触发模块运行
GET    /api/v1/config-run/module-run/{id}/status     # 获取运行状态
POST   /api/v1/config-run/module-run/schedule        # 创建定时模块运行

GET    /api/v1/config-run/components                 # 获取可用组件列表
POST   /api/v1/config-run/component-run              # 触发组件运行
GET    /api/v1/config-run/component-run/{id}/status  # 获取运行状态
GET    /api/v1/config-run/component-run/preview      # 预览匹配的用例数

GET    /api/v1/config-run/rth-config                 # 获取 RTH 配置列表
POST   /api/v1/config-run/rth-config                 # 创建 RTH 配置
PUT    /api/v1/config-run/rth-config/{id}            # 更新 RTH 配置
DELETE /api/v1/config-run/rth-config/{id}            # 删除 RTH 配置
POST   /api/v1/config-run/rth-config/{id}/check      # 手动触发健康检查
GET    /api/v1/config-run/rth-config/status          # 获取所有服务健康状态
```

---

## 6. 权限与安全

### 6.1 角色定义

| 角色 | 说明 | 权限范围 |
|------|------|----------|
| Admin | 系统管理员 | 全部权限 |
| Manager | 项目经理 | 项目级别管理权限 |
| Developer | 开发人员 | 用例创建、编辑、执行 |
| Tester | 测试人员 | 用例创建、编辑、执行 |
| Viewer | 只读用户 | 只读查看权限 |

### 6.2 权限矩阵

| 功能 | Admin | Manager | Developer | Tester | Viewer |
|------|-------|---------|-----------|--------|--------|
| 查看用例 | ✓ | ✓ | ✓ | ✓ | ✓ |
| 创建用例 | ✓ | ✓ | ✓ | ✓ | - |
| 编辑用例 | ✓ | ✓ | ✓ | ✓ | - |
| 删除用例 | ✓ | ✓ | - | - | - |
| 执行用例 | ✓ | ✓ | ✓ | ✓ | - |
| 查看报告 | ✓ | ✓ | ✓ | ✓ | ✓ |
| 导出报告 | ✓ | ✓ | ✓ | ✓ | - |
| 管理配置 | ✓ | ✓ | - | - | - |
| 管理 Token | ✓ | ✓ | - | - | - |
| 管理定时任务 | ✓ | ✓ | - | - | - |
| 系统设置 | ✓ | - | - | - | - |

### 6.3 敏感数据处理

| 数据类型 | 处理方式 |
|----------|----------|
| 密码 | 加密存储，界面显示为 `********` |
| Token | 加密存储，仅显示部分字符 |
| API Key | 加密存储，创建后不可查看完整值 |
| 请求日志 | 自动脱敏敏感字段 |
| 导出数据 | 排除敏感字段或加密处理 |

---

## 7. 附录

### 7.1 错误码定义

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| 400001 | 请求参数错误 | 检查请求参数格式 |
| 400002 | 必填字段缺失 | 补充必填字段 |
| 401001 | 未授权访问 | 检查登录状态 |
| 401002 | Token 过期 | 刷新 Token |
| 403001 | 无权限操作 | 联系管理员获取权限 |
| 404001 | 资源不存在 | 检查资源 ID |
| 409001 | 资源冲突 | 检查是否重复创建 |
| 500001 | 服务器内部错误 | 联系技术支持 |
| 500002 | 执行引擎错误 | 检查执行配置 |
| 500003 | 第三方服务异常 | 检查外部服务状态 |

### 7.2 左侧导航菜单

| 菜单项 | 说明 |
|--------|------|
| Auto API Case | API 用例管理 |
| Auto API Template | API 用例模板管理 |
| Dashboard | 自动化测试看板（含多个 Tab） |
| Config & Run | 配置与执行管理（含 Module Run / Component Run / RTH Config） |
| Config & Data | 配置数据管理 |
| Help | 帮助文档 |

### 7.3 变更日志

| 版本 | 日期 | 变更内容 |
|------|------|----------|
| 1.0 | - | 初始版本 |
| 2.0 | - | 架构优化：章节重组、Dashboard 精简、数据模型统一、API 接口整合、新增权限模型和错误码定义 |
