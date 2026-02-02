# QAHub 测试管理平台 - 产品需求文档

## 目录

- [1. 平台概述](#1-平台概述)
- [2. My Workspace 我的工作台](#2-my-workspace-我的工作台)
- [3. Dashboard 仪表盘](#3-dashboard-仪表盘)
- [4. Test Management 测试管理](#4-test-management-测试管理)
- [5. Automation 自动化中心](#5-automation-自动化中心)
- [6. Analytics 分析中心](#6-analytics-分析中心)
- [7. Settings 系统设置](#7-settings-系统设置)
- [附录](#附录)

---

## 1. 平台概述

### 1.1 产品定位

QAHub 是一个面向 QA 团队的测试管理平台，提供版本发布管理、自动化测试监控、质量指标分析等核心能力。

### 1.2 整体布局

| 区域 | 说明 |
| --- | --- |
| 顶部导航栏 | Logo(QAHub)、全局搜索(Cmd+K)、通知图标、用户头像 |
| 左侧边栏 | 垂直导航菜单，包含各模块入口 |
| 主内容区 | 右侧大面积内容展示区域 |

### 1.3 导航结构

```text
QAHub
├── 🏠 Home (My Workspace)          # 个人工作台
│
├── 📊 Dashboard（仪表盘）
│   ├── Executive View              # 管理驾驶舱
│   ├── Release Health              # 版本健康度
│   ├── Quality Overview            # 质量概览
│   └── Team Pulse                  # 团队脉搏
│
├── 📋 Releases（发布管理）
│   ├── Active Releases             # 活跃版本
│   ├── Release Calendar            # 发布日历
│   ├── Release Data                # 发布数据
│   └── Release Notes               # 发布说明
│
├── 🧪 Testing（测试中心）
│   ├── Test Execution              # 测试执行
│   ├── Test Cases                  # 用例管理
│   ├── Self Check                  # QA 自检
│   └── Defects                     # 缺陷管理
│
├── 🤖 Automation（自动化中心）
│   ├── API Test Cases              # API 用例管理
│   ├── E2E Tests                   # 端到端测试
│   ├── Module Tests                # 模块测试
│   ├── Execution Monitor           # 执行监控
│   ├── Failed Analysis             # 失败分析
│   └── Configuration               # 配置管理
│
├── 📈 Analytics（分析中心）
│   ├── Quality Metrics             # 质量指标
│   ├── Team Performance            # 团队绩效
│   ├── Trend Analysis              # 趋势分析
│   └── Reports                     # 报告中心
│
└── ⚙️ Settings（系统设置）
    ├── Projects                    # 项目管理
    ├── Team Members                # 团队管理
    └── Integrations                # 集成配置
```

### 1.4 URL 路由规范

```text
/workspace                         # 我的工作台

/dashboard                         # 仪表盘首页
/dashboard/executive               # 管理驾驶舱
/dashboard/release-health          # 版本健康度
/dashboard/quality-overview        # 质量概览
/dashboard/team-pulse              # 团队脉搏

/releases                          # 活跃版本列表
/releases/:id                      # 版本详情
/releases/calendar                 # 发布日历
/releases/data                     # 发布数据汇总
/releases/notes                    # 发布说明

/testing/execution                 # 测试执行
/testing/cases                     # 用例管理
/testing/self-check                # QA 自检
/testing/defects                   # 缺陷管理
/testing/defects/:id               # 缺陷详情
/testing/defects/analysis          # 缺陷分析

/automation/api-cases              # API 用例管理
/automation/e2e                    # E2E 自动化
/automation/module                 # 模块自动化
/automation/monitor                # 执行监控
/automation/failed-analysis        # 失败分析
/automation/config                 # 配置管理

/analytics/quality-metrics         # 质量指标
/analytics/team-performance        # 团队绩效
/analytics/trends                  # 趋势分析
/analytics/reports                 # 报告中心

/settings/projects                 # 项目管理
/settings/team                     # 团队管理
/settings/integrations             # 集成配置
```

### 1.5 用户角色与核心场景

| 角色 | 核心诉求 | 主要使用模块 |
| --- | --- | --- |
| QA Engineer | 每日任务清单、高效执行测试、快速提交缺陷 | My Workspace、Testing、Automation |
| QA Lead | 团队进度监控、资源调配、质量把控 | Dashboard、Analytics、Team Pulse |
| Project Manager | 发布决策、风险预警、向上汇报 | Executive View、Release Health、Reports |
| Dev Lead | 缺陷修复进度、测试阻塞反馈 | Defects、Release Health |
| Stakeholder | 质量总览、发布状态 | Executive View、Reports |

### 1.6 设计原则

| 原则 | 说明 |
| --- | --- |
| 5秒规则 | 核心 KPI 控制在 4-6 个，用户 5 秒内获取关键信息 |
| 渐进披露 | 概览→详情→原始数据三层结构 |
| 上下文关联 | 点击任意指标可 drill-down 到详情 |
| 异常突出 | 红色醒目标注异常值，优先展示问题 |
| 可操作性 | 每个问题提供 Action 按钮，不止于展示 |

### 1.7 系统架构图

#### 1.7.1 整体架构

```mermaid
flowchart LR
    subgraph Sources["数据源"]
        Jira[(Jira)]
        ExtDB[(External DB)]
        API[Service API]
    end

    subgraph Core["QAHub Core"]
        Scheduler[定时调度器]
        Jobs[Python Jobs]
        DB[(PostgreSQL)]
    end

    subgraph UI["展示层"]
        WebUI[QAHub UI]
        Metabase[Metabase]
    end

    User((用户))

    Sources -->|定时抓取| Jobs
    Scheduler -->|触发| Jobs
    Jobs -->|写入| DB
    DB -->|查询| WebUI
    DB -->|查询| Metabase
    User --> WebUI
    User --> Metabase
```

#### 1.7.2 数据流向

```mermaid
flowchart TB
    subgraph Collect["1. 数据采集"]
        J1[Jira 数据]
        J2[测试结果]
        J3[自动化报告]
        J4[服务状态]
    end

    subgraph Process["2. 定时处理"]
        Cron[Cron/Scheduler]
        Job[Python Job]
    end

    subgraph Store["3. 数据存储"]
        PG[(PostgreSQL)]
    end

    subgraph Display["4. 数据展示"]
        UI[QAHub UI]
        MB[Metabase Dashboard]
    end

    Collect --> Cron
    Cron -->|定时触发| Job
    Job -->|ETL| Store
    Store --> Display
```

#### 1.7.3 问题发现闭环

```mermaid
flowchart LR
    A[发现问题] --> B[定义指标]
    B --> C[采集数据]
    C --> D[可视化展示]
    D --> A

    C -.->|未来可扩展| E[自动告警]
    E -.-> A
```

#### 1.7.4 技术栈

| 层级 | 技术选型 | 说明 |
| --- | --- | --- |
| 数据源 | Jira API / DB / Service API | 多源数据采集 |
| 调度 | Cron / APScheduler | 定时任务触发 |
| 处理 | Python | ETL 数据处理 |
| 存储 | PostgreSQL | 关系型数据库 |
| 展示 | QAHub UI / Metabase | Web 界面 + BI 看板 |

---

## 2. My Workspace 我的工作台

**URL**: `/workspace`

**定位**: 个人工作中心，让 QA 每天打开系统就知道该做什么

### 2.1 页面布局

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Good morning, Summer! 👋                         Feb 2, 2026 | Week 6      │
├─────────────────────────────────────────────────────────────────────────────┤
│  Today's Focus                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ 🔴 2 Blockers need attention                                            ││
│  │ 📋 5 Test cases assigned to you                                         ││
│  │ 🐛 3 Bugs pending verification                                          ││
│  │ ⏰ 1 Release sign-off due today                                         ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  My Tasks                                              [View All] [+ Add]   │
│  ┌────┬───────────────────────────────┬──────────┬─────────┬──────────────┐│
│  │ ⬜ │ Verify fix for C168462-101904 │ v10.8.0  │ High    │ Due: Today   ││
│  │ ⬜ │ Execute regression suite P0   │ v10.8.0  │ Critical│ Due: Today   ││
│  │ ⬜ │ Review UAT test results       │ v10.7.5  │ Medium  │ Due: Tomorrow││
│  │ ✅ │ Complete self-check items     │ v10.8.0  │ Medium  │ Completed    ││
│  └────┴───────────────────────────────┴──────────┴─────────┴──────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  My Stats This Week                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ Executed    │ │ Bugs Found  │ │ Bugs Verified│ │ Pass Rate   │           │
│  │    127      │ │     8       │ │     12       │ │   94.5%     │           │
│  │   ↑ 15%     │ │   ↑ 2       │ │   ↓ 3       │ │   ↑ 2.1%    │           │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────────────────────┤
│  Recent Activity                                       [View All]           │
│  • You verified bug C168462-101850 as fixed              2 hours ago       │
│  • Test suite "Smoke-NAM" completed with 98% pass rate   3 hours ago       │
│  • You were assigned to release v10.8.0 UAT testing      Yesterday         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Today's Focus 今日聚焦

智能汇总当天需要关注的事项：

| 类型 | 图标 | 说明 |
| --- | --- | --- |
| Blockers | 🔴 | 阻塞项，需要立即处理 |
| Assigned Cases | 📋 | 分配给我的待执行用例 |
| Pending Verification | 🐛 | 待验证的已修复缺陷 |
| Due Today | ⏰ | 今日到期的任务/签核 |
| Mentions | 💬 | 他人 @我 的评论 |

### 2.3 My Tasks 我的任务

| 列名 | 说明 |
| --- | --- |
| Checkbox | 完成状态勾选 |
| Task Name | 任务描述（可点击跳转详情） |
| Release | 关联版本 |
| Priority | 优先级（Critical/High/Medium/Low） |
| Due Date | 截止日期（过期显示红色） |

**任务来源**：
- 手动创建的任务
- 被分配的测试用例
- 待验证的缺陷
- 自检清单项
- 发布签核项

### 2.4 My Stats 我的统计

| 指标 | 说明 | 对比维度 |
| --- | --- | --- |
| Executed | 本周执行用例数 | vs 上周 |
| Bugs Found | 本周发现缺陷数 | vs 上周 |
| Bugs Verified | 本周验证缺陷数 | vs 上周 |
| Pass Rate | 本周执行通过率 | vs 上周 |

### 2.5 Recent Activity 最近活动

展示个人最近的操作记录，支持快速回溯：
- 缺陷状态变更
- 测试执行结果
- 任务分配
- 评论和 @提及

### 2.6 Quick Actions 快捷操作

| 快捷键 | 功能 |
| --- | --- |
| Cmd/Ctrl + K | 打开命令面板 |
| Cmd/Ctrl + N | 新建缺陷 |
| Cmd/Ctrl + E | 快速执行测试 |
| Cmd/Ctrl + / | 显示快捷键帮助 |

---

## 3. Dashboard 仪表盘

**定位**: 一站式概览，快速了解全局状态，支持管理决策

### 3.1 Executive View 管理驾驶舱

**URL**: `/dashboard/executive`

**目标用户**: PM、Director、Stakeholder

#### 3.1.1 页面布局

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Executive Dashboard                              [Export PDF] [Share Link] │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ Release     │ │ Quality     │ │ Risk        │ │ Resource    │           │
│  │ Readiness   │ │ Score       │ │ Index       │ │ Utilization │           │
│  │   72%       │ │   B+        │ │   Medium    │ │   85%       │           │
│  │   ↑ 5%      │ │   (8.2/10)  │ │   3 issues  │ │   ↓ 2%      │           │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────────────────────┤
│  Release Countdown                                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ v10.8.0  ████████████████░░░░  72%  │ 8 days left │ 🟡 At Risk         ││
│  │ v10.7.5  ████████████████████  100% │ Released    │ 🟢 Complete        ││
│  │ v10.9.0  ████░░░░░░░░░░░░░░░░  25%  │ 21 days     │ 🟢 On Track        ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  Go/No-Go Decision Matrix                                                   │
│  ┌────────────────────┬─────────┬─────────┬─────────────────────────────┐  │
│  │ Criteria           │ Target  │ Actual  │ Status                      │  │
│  ├────────────────────┼─────────┼─────────┼─────────────────────────────┤  │
│  │ P0/P1 Bugs         │ 0       │ 2       │ 🔴 FAIL - 2 Critical open   │  │
│  │ Regression Pass    │ ≥95%    │ 96.2%   │ 🟢 PASS                     │  │
│  │ E2E Automation     │ ≥90%    │ 88.5%   │ 🟡 WARNING                  │  │
│  │ Performance        │ <500ms  │ 420ms   │ 🟢 PASS                     │  │
│  │ Security Scan      │ 0 High  │ 0       │ 🟢 PASS                     │  │
│  └────────────────────┴─────────┴─────────┴─────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 核心 KPI 卡片（4个）

| 指标 | 计算方式 | 说明 | 示例值 |
| --- | --- | --- | --- |
| Release Readiness | 综合门禁通过率加权 | 一眼判断能否发布 | 72% ↑ |
| Quality Score | 缺陷密度+通过率+覆盖率综合评分 | 向上汇报的标准化指标 | B+ (8.2/10) |
| Risk Index | 阻塞项×严重程度 | 提前识别风险 | Medium (3 issues) |
| Resource Utilization | 团队实际产出/计划产出 | 资源使用效率 | 85% ↓ |

#### 3.1.3 Release Countdown 发布倒计时

| 字段 | 说明 |
| --- | --- |
| Version | 版本名称 |
| Progress Bar | 完成进度可视化 |
| Progress % | 完成百分比 |
| Days Left | 距离发布天数 |
| Status | 🟢 On Track / 🟡 At Risk / 🔴 Delayed |

#### 3.1.4 Go/No-Go Decision Matrix 发布决策矩阵

| 检查项 | 目标值 | 说明 |
| --- | --- | --- |
| P0/P1 Bugs | 0 | 严重缺陷必须全部关闭 |
| Regression Pass Rate | ≥95% | 回归测试通过率 |
| E2E Automation Pass | ≥90% | 端到端自动化通过率 |
| Performance Benchmark | <500ms | 核心接口响应时间 |
| Security Scan | 0 High | 无高危安全漏洞 |
| Code Coverage | ≥80% | 代码覆盖率 |

#### 3.1.5 Release Timeline 发布时间线

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Release Timeline: v10.8.0                                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ●────────●────────●────────●────────◐────────○────────○                   │
│  Dev      Code     QA       UAT      Perf     Sign-    Release             │
│  Complete Freeze   Start    Start    Test     off                          │
│  Jan 15   Jan 20   Jan 22   Feb 1    Feb 5    Feb 8    Feb 10              │
│  ✓        ✓        ✓        ✓        → Now    Pending  Pending             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

| 里程碑 | 说明 | 状态标识 |
| --- | --- | --- |
| Dev Complete | 开发完成 | ● 已完成 / ○ 待完成 / ◐ 进行中 |
| Code Freeze | 代码冻结 | ✓ 已达成 / ⚠️ 延期 |
| QA Start | 测试开始 | 显示实际日期 vs 计划日期 |
| UAT Start | UAT 开始 | 同上 |
| Sign-off | 发布签核 | 需要多人审批 |
| Release | 正式发布 | 目标日期 |

#### 3.1.6 Stakeholder Reports 一键生成汇报

| 报告类型 | 内容 | 格式 |
| --- | --- | --- |
| Weekly Status | 本周进展、下周计划、风险项 | Email / PPT / PDF |
| Release Summary | 发布版本质量总结 | PDF |
| Quality Trend | 月度/季度质量趋势 | PPT |
| Risk Report | 当前风险清单及缓解措施 | PDF |

### 3.2 Quality Overview 质量概览

**URL**: `/dashboard/quality-overview`

#### 3.2.1 核心 KPI 卡片（4个）

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Test Pass Rate | 测试通过率（含趋势箭头） | 94.2% ↑ |
| Open Defects | 未解决缺陷数 | 89 ↓ |
| Automation Rate | 自动化覆盖率 | 78.5% |
| Blocked Items | 阻塞项数量 | 3 |

#### 3.2.2 活跃版本状态

- **展示形式**: 卡片列表
- **内容**: 当前活跃版本的 RAG 状态（红黄绿）
- **字段**: 版本名称、项目、进度、预计发布日期

#### 3.2.3 本周趋势图

- **图表类型**: 双轴折线图
- **数据系列**: 用例执行数、缺陷数
- **X轴**: 日期（Mon-Sun）

#### 3.2.4 待办事项

- **展示形式**: 列表
- **内容**: 我的待办任务、阻塞问题、待签核项
- **操作**: 点击跳转到 My Workspace

### 3.3 Release Health 版本健康度

**URL**: `/dashboard/release-health`

#### 3.3.1 筛选区域

- **Project 下拉框** - 项目筛选
- **Status 下拉框** - 状态筛选（All/InProgress/Released）
- **Date Range** - 日期范围

#### 3.3.2 版本健康度卡片墙

| 字段 | 说明 |
| --- | --- |
| Version Name | 版本名称 |
| Project | 所属项目 |
| RAG Status | 健康状态（红黄绿） |
| Progress | 完成进度 |
| Test Pass Rate | 测试通过率 |
| Open Defects | 未解决缺陷数 |
| Release Date | 预计发布日期 |

#### 3.3.3 质量门禁状态

- **展示形式**: 检查项列表
- **状态**: Pass / Fail / Pending
- **门禁项**: 单元测试、集成测试、E2E测试、安全扫描、性能测试

### 3.4 Team Pulse 团队脉搏

**URL**: `/dashboard/team-pulse`

#### 3.4.1 成员工作量分布

- **图表类型**: 水平柱状图
- **内容**: 各成员本周用例执行量

#### 3.4.2 缺陷发现贡献

- **图表类型**: 饼图
- **内容**: 各成员发现缺陷占比

#### 3.4.3 响应时效

- **展示形式**: 表格
- **字段**: 成员、平均响应时间、处理缺陷数、SLA达标率

---

## 4. Test Management 测试管理

**定位**: 测试生命周期核心流程

### 4.1 Releases 版本管理

#### 4.1.0 UI/UX 设计规范

##### 设计系统

| 属性 | 规范 |
| --- | --- |
| **风格** | Dark Mode (OLED) - 高对比度、护眼、适合长时间监控 |
| **字体** | Fira Code (数据/版本号) + Fira Sans (正文/标题) |
| **主色调** | Primary: #3B82F6 (蓝), Secondary: #6366F1 (靛蓝), CTA: #22C55E (绿) |
| **背景色** | Dark: #0F172A (slate-900), Card: #1E293B (slate-800) |
| **文字色** | Primary: #F8FAFC (slate-50), Muted: #94A3B8 (slate-400) |

##### 版本状态颜色编码

| 状态 | 颜色 | Hex | 说明 |
| --- | --- | --- | --- |
| Released | 绿色 | #22C55E | 已发布，流程完成 |
| InProgress | 蓝色 | #3B82F6 | 进行中，正常推进 |
| At Risk | 琥珀色 | #F59E0B | 有风险，需要关注 |
| Delayed | 红色 | #EF4444 | 已延期，需要干预 |
| Planning | 灰色 | #64748B | 规划中，未开始 |

##### 发布就绪度颜色规则

| 就绪度范围 | 颜色 | Hex | 状态 |
| --- | --- | --- | --- |
| 95-100% | 深绿 | #16A34A | 可发布 |
| 85-94% | 浅绿 | #22C55E | 基本就绪 |
| 70-84% | 黄色 | #EAB308 | 需要关注 |
| 50-69% | 橙色 | #F97316 | 存在风险 |
| < 50% | 红色 | #DC2626 | 严重阻塞 |

##### KPI 卡片设计

```text
┌────────────────────────────────────┐
│  Release Readiness       🟢 Ready  │  ← 状态指示（右上角）
│                                    │
│            85%                     │  ← 核心数值（大字体 36px）
│         ████████░░                 │  ← 进度条可视化
│                                    │
│  v10.8.0  |  8 days left          │  ← 版本信息 + 倒计时
│  ↑ 12% vs. last week              │  ← 对比说明
└────────────────────────────────────┘
     ↑ 悬停显示：Epics: 37/37 | Tests: 94.2% | Bugs: 5 open
```

| 元素 | 样式 |
| --- | --- |
| 卡片背景 | bg-slate-800/50 backdrop-blur-sm |
| 卡片边框 | border border-slate-700/50 rounded-xl |
| 指标名称 | text-slate-300 text-sm font-medium |
| 核心数值 | text-4xl font-bold (颜色根据阈值) |
| 进度条 | h-2 rounded-full bg-slate-700, 填充色根据状态 |
| 悬停效果 | hover:border-blue-500/50 transition-all duration-200 |

##### 时间线设计

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Release Timeline                                                           │
│                                                                             │
│  ●──────────●──────────●──────────●──────────◐──────────○──────────○       │
│  │          │          │          │          │          │          │       │
│  Dev        Code       QA         UAT        Perf       Sign-      Release │
│  Complete   Freeze     Start      Start      Test       off                │
│                                                                             │
│  Jan 15     Jan 20     Jan 22     Feb 1      Feb 5      Feb 8      Feb 10  │
│  ✓ Done     ✓ Done     ✓ Done     ✓ Done     → Now      Pending    Pending │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

| 节点状态 | 样式 | 说明 |
| --- | --- | --- |
| 已完成 ● | w-4 h-4 bg-green-500 rounded-full | 实心绿色圆点 |
| 进行中 ◐ | w-4 h-4 bg-blue-500 rounded-full animate-pulse | 蓝色圆点带脉冲动画 |
| 待完成 ○ | w-4 h-4 border-2 border-slate-500 rounded-full | 空心灰色圆点 |
| 连接线 | h-0.5 bg-gradient-to-r from-green-500 to-slate-600 | 渐变连接线 |

##### 交互规范

| 元素 | 交互行为 |
| --- | --- |
| 版本卡片 | cursor-pointer, 点击进入版本详情页 |
| 时间线节点 | 悬停显示日期详情和负责人 |
| 表格行 | hover:bg-slate-700/50, 点击展开或跳转 |
| 状态标签 | 悬停显示状态变更历史 |
| 进度条 | 悬停显示具体数值 (Passed/Total) |

##### 响应式断点

| 断点 | 宽度 | 布局调整 |
| --- | --- | --- |
| Mobile | < 640px | 卡片单列，时间线垂直显示 |
| Tablet | 640-1024px | 卡片 2 列，时间线简化 |
| Desktop | 1024-1440px | 卡片 4 列，完整时间线 |
| Wide | > 1440px | 最大宽度 1440px 居中 |

#### 4.1.1 Release Entry 发布记录列表

**URL**: `/releases`

##### 页面布局

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Releases                                              [+ Create Release]   │
├─────────────────────────────────────────────────────────────────────────────┤
│  [Search...] [Project ▼] [Status ▼] [Date Range] [QA ▼]    [Export] [⟳]    │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────────┐│
│  │ Active         │ │ At Risk        │ │ Released       │ │ Avg Readiness  ││
│  │ Releases       │ │                │ │ This Month     │ │                ││
│  │     12         │ │      3         │ │      8         │ │    78.5%       ││
│  │ ↑ 2 vs last wk │ │ ⚠️ Attention   │ │ ↑ 3 vs last mo │ │ ↓ 2.1%         ││
│  └────────────────┘ └────────────────┘ └────────────────┘ └────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌────┬──────────────┬─────────────┬──────────┬───────────┬────────┬──────┐│
│  │ ⬜ │ Release      │ Project     │ Status   │ Readiness │ Date   │ Act  ││
│  ├────┼──────────────┼─────────────┼──────────┼───────────┼────────┼──────┤│
│  │ ⬜ │ v10.8.0-n    │ Khayyam     │ 🔵 InProg│ ████░ 72% │ Feb 10 │ ···  ││
│  │ ⬜ │ v10.7.5-e    │ ArtemisTC   │ 🟢 Ready │ █████ 98% │ Feb 5  │ ···  ││
│  │ ⬜ │ v10.9.0-a    │ EH-Lifecycle│ 🟡 AtRisk│ ██░░░ 45% │ Feb 28 │ ···  ││
│  └────┴──────────────┴─────────────┴──────────┴───────────┴────────┴──────┘│
│                                              Showing 1-10 of 127 releases   │
└─────────────────────────────────────────────────────────────────────────────┘
```

##### 页面头部

| 元素 | 说明 | 样式 |
| --- | --- | --- |
| 页面标题 | "Releases" | text-2xl font-bold text-slate-50 |
| 记录数量 | 动态显示总数 | text-slate-400 text-sm |
| Create 按钮 | 创建新版本 | bg-blue-600 hover:bg-blue-500 rounded-lg |

##### KPI 卡片（4个）

| 指标 | 说明 | 计算方式 |
| --- | --- | --- |
| Active Releases | 活跃版本数量 | Status = InProgress 的数量 |
| At Risk | 风险版本数量 | Status = AtRisk 或 Delayed 的数量 |
| Released This Month | 本月已发布数量 | 本月 Released 的数量 |
| Avg Readiness | 平均就绪度 | 所有活跃版本就绪度平均值 |

##### 搜索与筛选

| 筛选项 | 类型 | 说明 |
| --- | --- | --- |
| Search | 文本框 | 支持 name, version_id, project_name, QA |
| Project | 下拉选择 | 按项目筛选 |
| Status | 多选下拉 | InProgress / AtRisk / Released / Planning |
| Date Range | 日期范围 | 按发布日期范围筛选 |
| QA | 下拉选择 | 按 QA 负责人筛选 |

##### 数据表格

| 列名 | 说明 | 样式 |
| --- | --- | --- |
| Checkbox | 批量操作勾选 | w-4 h-4 rounded |
| Release | 版本名称 (可点击) | text-blue-400 hover:text-blue-300 font-mono |
| Project | 项目名称 | text-slate-300 |
| Status | 状态标签 | 带颜色的 badge |
| Readiness | 就绪度进度条 | 迷你进度条 + 百分比 |
| Release Date | 发布日期 | text-slate-400 |
| Actions | 操作菜单 | 三点菜单图标 |

##### Actions 操作按钮

| 图标 | 按钮名称 | 功能说明 |
| --- | --- | --- |
| Pencil (SVG) | Edit Release | 编辑版本信息 |
| Trash (SVG) | Delete Release | 删除版本记录 |
| RefreshCw (SVG) | Process Release | 处理发布流程 |
| Zap (SVG) | Trigger Automation | 触发自动化测试 |
| ExternalLink (SVG) | View in Jira | 在 Jira 中查看 |

> **交互说明**: 使用 Lucide 或 Heroicons SVG 图标，禁止使用 emoji。悬停显示 tooltip，过渡动画 150-200ms。

#### 4.1.2 Epics 需求管理

**URL**: `/releases/epics`

**定位**: 展示所有 Epics 的完整视图，帮助 PM 和 QA 了解需求完成情况，支持多维度筛选和统计分析

##### 页面布局

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Release: v10.8.0                                    [Edit] [Export] [Share]│
│  Project: Khayyam(Eqrisk)  |  QA: Summer Liu  |  Release Date: 2025-06-12   │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐            │
│  │ Readiness   │ │ Epics       │ │ Test        │ │ Open Bugs   │            │
│  │   72%       │ │ 37 Total    │ │ Pass Rate   │ │   5         │            │
│  │   🟡        │ │ 82% Done    │ │   94.2%     │ │   ⚠️ 2 P1   │            │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘            │
├─────────────────────────────────────────────────────────────────────────────┤
│  [Overview] [Epics] [Testing] [Bugs] [Automation] [Timeline]                │
└─────────────────────────────────────────────────────────────────────────────┘
```

##### 页面头部信息

| 字段 | 说明 |
| --- | --- |
| Release Name | 版本名称（如 v10.8.0） |
| Project | 所属项目 |
| QA | QA 负责人 |
| Release Date | 计划发布日期 |
| Actions | Edit（编辑）、Export（导出）、Share（分享） |

##### KPI 卡片（4个）

| 指标 | 说明 | 计算方式 |
| --- | --- | --- |
| Readiness | 发布就绪度 | 综合门禁通过率 + Epics 完成率 |
| Epics | Epic 完成情况 | Closed / Total，显示完成百分比 |
| Test Pass Rate | 测试通过率 | (Passed / Total) × 100% |
| Open Bugs | 未解决缺陷 | 按 Priority 分类显示 |

##### Tab 导航

| Tab | 内容 | 数据来源 |
| --- | --- | --- |
| Overview | KPI 卡片 + Go/No-Go 矩阵 + 时间线 | 汇总计算 |
| Epics | Epic 列表 + 状态分布 + 项目分组 | 按 version_name 过滤 |
| Testing | 功能测试 + 回归测试进度 | Test Execution 数据 |
| Bugs | QA 发现的缺陷列表 | 按 version 过滤 |
| Automation | 自动化测试结果 | E2E/Module 测试数据 |
| Timeline | 发布里程碑时间线 | Release Entry |

##### Tab: Overview 概览

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Go/No-Go Decision Matrix                                                   │
│  ┌────────────────────┬─────────┬─────────┬─────────────────────────────┐  │
│  │ Criteria           │ Target  │ Actual  │ Status                      │  │
│  ├────────────────────┼─────────┼─────────┼─────────────────────────────┤  │
│  │ P0/P1 Bugs         │ 0       │ 2       │ 🔴 FAIL - 2 Critical open   │  │
│  │ Epics Completed    │ 100%    │ 82%     │ 🟡 WARNING - 7 in progress  │  │
│  │ Regression Pass    │ ≥95%    │ 96.2%   │ 🟢 PASS                     │  │
│  │ E2E Automation     │ ≥90%    │ 88.5%   │ 🟡 WARNING                  │  │
│  │ Performance        │ <500ms  │ 420ms   │ 🟢 PASS                     │  │
│  │ Security Scan      │ 0 High  │ 0       │ 🟢 PASS                     │  │
│  └────────────────────┴─────────┴─────────┴─────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────────┤
│  Release Timeline                                                           │
│  ●────────●────────●────────●────────◐────────○────────○                   │
│  Dev      Code     QA       UAT      Perf     Sign-    Release             │
│  Complete Freeze   Start    Start    Test     off                          │
│  Jan 15   Jan 20   Jan 22   Feb 1    Feb 5    Feb 8    Feb 10              │
│  ✓        ✓        ✓        ✓        → Now    Pending  Pending             │
└─────────────────────────────────────────────────────────────────────────────┘
```

##### Tab: Epics 需求视图

**定位**: 展示该版本关联的所有 Epics，帮助 PM 和 QA 了解需求完成情况

###### 页面布局

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Project ▼] [Prioritized ▼] [Due Date ▼] [Size ▼] [Search..] [Version ▼] [Initiative ▼] │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─ Status Summary ──────────┐  ┌─ By Project ─────────────┐  ┌─ By Label ─┐│
│  │                           │  │                          │  │            ││
│  │     ████████████          │  │ ● EH-Corporate Actions 2 │  │ ProdIssue  ││
│  │   ██            ██        │  │   5.41%                  │  │        725 ││
│  │  █     82.24%     █       │  │ ● TicketBlotter       8  │  │ Recent     ││
│  │  █    Closed      █       │  │   21.62%                 │  │        448 ││
│  │   ██            ██        │  │ ● Trade Capture       8  │  │ BoW-BAU    ││
│  │     ████████████          │  │   21.62%                 │  │        430 ││
│  │                           │  │ ● EH - Lifecycle      6  │  │ TC-Regula..││
│  │ ● Closed      82.24%      │  │   16.22%                 │  │        405 ││
│  │ ● Open         6.92%      │  │ ● EH - Tech           4  │  │ CA-Automa..││
│  │ ● In Progress  4.14%      │  │   10.81%                 │  │        404 ││
│  │ ● Requirements 2.87%      │  │ ● QSDB & CVD          3  │  │            ││
│  │ ● Other        3.83%      │  │   8.11%                  │  │ Rows 1-6   ││
│  │                           │  │ ● Event Horizon       3  │  │  of 427    ││
│  │   Total: 37    100%       │  │   8.11%                  │  │            ││
│  └───────────────────────────┘  │ ● Trade Capture Legacy 2 │  └────────────┘│
│                                 │   5.41%                  │                │
│                                 │ ● Markitwire          1  │                │
│                                 │   2.70%                  │                │
│                                 └──────────────────────────┘                │
├─────────────────────────────────────────────────────────────────────────────┤
│  Epics (In Progress)                                          10 items      │
│  ┌──────────────┬─────────────┬────────────┬──────────────┬────────┬───────┐│
│  │ projectName  │ epic_id     │ status     │ issueSummary │Progress│version││
│  ├──────────────┼─────────────┼────────────┼──────────────┼────────┼───────┤│
│  │ Khayyam(Eqr) │ C173052K-2734│ In Progress│ Spot UI Conv│   0%   │   -   ││
│  │ Khayyam(Eqr) │ C173052K-2731│ Pending Test│ Gateway ena.│   0%   │20250619│
│  │ Khayyam(Eqr) │ C173052K-2729│ Open       │ Khayyam MDH..│   0%   │   -   ││
│  │ EH-Lifecycle │ C168462-108745│ Open      │ EH Payment..│   0%   │   -   ││
│  │ Khayyam(Eqr) │ C173052K-2653│ In Progress│ Re-architect│ 45.45% │   -   ││
│  └──────────────┴─────────────┴────────────┴──────────────┴────────┴───────┘│
│                                                   Rows 1-10 of 567          │
├─────────────────────────────────────────────────────────────────────────────┤
│  Epics (Pending Prioritized)                                   8 items      │
│  ┌──────────────┬─────────────┬────────────┬──────────────┬────────┬───────┐│
│  │ projectName  │ epic_id     │ status     │ issueSummary │Progress│version││
│  ├──────────────┼─────────────┼────────────┼──────────────┼────────┼───────┤│
│  │ ArtemisTC    │ C175934-3652│ Ready for Release│ Upgrade..│   0%   │CHG000.││
│  │ ArtemisTC    │ C175934-3647│ Ready for Release│ Resolve..│   0%   │CHG000.││
│  │ ArtemisTC    │ C175934-3372│ Open       │ FRTB Migrate │ 73.68% │   -   ││
│  │ Khayyam(Eqr) │ C173052K-2512│ Open      │ Re-architect│   0%   │   -   ││
│  └──────────────┴─────────────┴────────────┴──────────────┴────────┴───────┘│
│                                                   Rows 1-8 of 968           │
├─────────────────────────────────────────────────────────────────────────────┤
│  TM | Epic Trend                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ ● EH - Corporate Actions  ● EH - Lifecycle  ● Event Horizon            ││
│  │ ● QSDB & CVD  ● Trade Capture  ● Trade Capture Legacy  ● TicketBlotter ││
│  │ ● EH - Tech                                                             ││
│  │  80 ─────────────────────────────────────────────────────────────────   ││
│  │  60 ─────────────────────────────────────────────────────────────────   ││
│  │  40 ─█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█  ││
│  │  20 ─█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█▓░█  ││
│  │   0 ─┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬────  ││
│  │     2024-01  03    05    07    09    11  2025-01  03    05    07        ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  Epics Project Status (Prioritized)                                         │
│  ┌──────────────┬─────────┬─────────┬─────────────┬────────────────────────┐│
│  │ projectName  │ Closed  │ All     │ Story Point │ Percentage             ││
│  ├──────────────┼─────────┼─────────┼─────────────┼────────────────────────┤│
│  │ EH - Lifecycle│ 551    │ 675     │ 1,688       │ ████████████████░ 82.0%││
│  └──────────────┴─────────┴─────────┴─────────────┴────────────────────────┘│
│                                                   Rows 1-1 of 13            │
├─────────────────────────────────────────────────────────────────────────────┤
│  Epics Size Status (Prioritized)                                             │
│  ┌──────────────┬─────────┬─────────┬────────────────────────────────────┐  │
│  │ Size         │ Closed  │ All     │ Percentage                         │  │
│  ├──────────────┼─────────┼─────────┼────────────────────────────────────┤  │
│  │ L            │ 120     │ 150     │ ████████████████░░░░ 80%           │  │
│  │ M            │ 85      │ 100     │ █████████████████░░░ 85%           │  │
│  │ S            │ 45      │ 50      │ ██████████████████░░ 90%           │  │
│  └──────────────┴─────────┴─────────┴────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

###### 顶部筛选栏

| 筛选项 | 类型 | 说明 | 预设选项 |
| --- | --- | --- | --- |
| Project | 多选下拉 | 按项目筛选 | All, Khayyam(Eqrisk), ArtemisTC, EH-Lifecycle 等 |
| Prioritized | 单选下拉 | 按优先级排序状态筛选 | All / Yes / No |
| Due Date | 日期范围 | 按截止日期筛选 | 日期选择器 |
| Size | 多选下拉 | 按规模筛选 | L / M / S |
| Search | 文本框 | 关键词搜索 | 支持 epic_id, issueSummary |
| Version | 下拉选择 | 按版本筛选 | 版本列表 |
| Initiative | 下拉选择 | 按 Initiative 筛选 | Initiative 列表 |

###### 统计视图区域（三栏布局）

**左侧：Status Summary 状态汇总**

| 组件 | 说明 |
| --- | --- |
| 环形图 | 显示整体完成百分比（82.24% Closed 为主体） |
| 状态列表 | 各状态数量及占比 |
| Total | Epic 总数及百分比 |

状态分布示例：
- Closed: 82.24%（绿色）
- Open: 6.92%（黄色）
- In Progress: 4.14%（蓝色）
- Requirements: 2.87%（浅黄色）
- Other: 3.83%（灰色）

**中间：By Project 按项目分组**

| 字段 | 说明 | 示例值 |
| --- | --- | --- |
| 项目颜色标识 | 每个项目有唯一颜色 | ● (圆点) |
| Project Name | 项目名称 | EH - Corporate Actions, TicketBlotter |
| Count | Epic 数量 | 2, 8, 6 |
| Percentage | 占比百分比 | 5.41%, 21.62%, 16.22% |

项目颜色编码：

| 项目 | 颜色 | Hex |
| --- | --- | --- |
| EH - Corporate Actions | 蓝色 | #1890FF |
| TicketBlotter | 红色 | #F5222D |
| Trade Capture | 紫色 | #722ED1 |
| EH - Lifecycle | 青色 | #13C2C2 |
| EH - Tech | 粉色 | #EB2F96 |
| QSDB & CVD | 橙色 | #FA8C16 |
| Event Horizon | 绿色 | #52C41A |
| Trade Capture Legacy | 深紫 | #531DAB |
| Markitwire | 棕色 | #D48806 |

**右侧：By Label 按标签分组**

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Label | 标签名称 | ProdIssue, Recent, BoW-BAU |
| Count | 数量 | 725, 448, 430 |

常见标签：
- ProdIssue（生产问题）
- Recent（近期）
- BoW-BAU（业务照常运行）
- TC-Regulatory（监管合规）
- CA-Automation（自动化）

###### Epic 列表表格

**表格分组显示**

系统将 Epics 按状态分组展示：
- **Epics (In Progress)**: 进行中的 Epic（567 条）
- **Epics (Pending Prioritized)**: 待优先排序的 Epic（968 条）
- **TM Epic List (All)**: 所有 Epic 完整列表

###### Epics 数据表格字段

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Project | 项目名称 | Khayyam(Eqrisk)、ArtemisTC、EH - Lifecycle |
| Epic ID | Epic 编号（蓝色链接，可跳转 JIRA） | C173052K-2734、C175934-3652 |
| Status | Epic 状态（带颜色标签） | Open、In Progress、Pending Test、Ready for Release、Done |
| Summary | Epic 摘要描述 | Spot UI - Convert spot UI to DS React 6.10 format |
| Components | 关联组件 | Lifecycle |
| Assignee | 负责人 | Unnithan, Vipin |
| Updated | 最后更新日期 | 2025-6-11 |
| Due Date | 截止日期 | 2025-06-12 |
| Progress | 完成进度（进度条 + 百分比） | 45.45%、100%、0% |
| Version Name | 关联版本 | 20250619、CHG0000322785 |
| Size | 规模（Story Points） | L、M、S |
| Prioritized | 是否已优先级排序 | Yes / No |

###### Epic 状态颜色规则

| 状态 | 颜色 | Hex | 说明 |
| --- | --- | --- | --- |
| Open | 黄色 | #FAAD14 | 待开始 |
| In Progress | 蓝色 | #1890FF | 开发中 |
| Pending Test | 橙色 | #FA8C16 | 待测试 |
| Requirements | 浅黄色 | #FFC53D | 需求阶段 |
| Ready for Release | 青色 | #13C2C2 | 准备发布 |
| Done / Closed | 绿色 | #52C41A | 已完成 |

###### Progress 进度条颜色规则

| 进度范围 | 颜色 | Hex |
| --- | --- | --- |
| 0% | 红色 | #F5222D |
| 1-25% | 橙红色 | #FA541C |
| 26-50% | 橙色 | #FA8C16 |
| 51-75% | 黄色 | #FADB14 |
| 76-99% | 浅绿色 | #A0D911 |
| 100% | 绿色 | #52C41A |

###### Epics 统计视图

**Status Summary 状态汇总**

| 组件 | 说明 |
| --- | --- |
| 进度环 | 显示整体完成百分比 |
| 状态列表 | 各状态数量及占比 |
| Total | Epic 总数 |

**By Project 按项目分组**

| 列名 | 说明 |
| --- | --- |
| Project Name | 项目名称 |
| Closed | 已完成数 |
| All | 总数 |
| Story Point | 故事点总和 |
| Percentage | 完成百分比（进度条） |

**By Size 按规模分组**

| 列名 | 说明 |
| --- | --- |
| Size | 规模（L/M/S） |
| Closed | 已完成数 |
| All | 总数 |
| Percentage | 完成百分比 |

**By Label 按标签分组**

| 列名 | 说明 |
| --- | --- |
| Label | 标签名称（TechMandatory、ProdIssue、Recent 等） |
| Count | 数量 |

###### Epic Trend 趋势图

- **图表类型**: 堆叠柱状图
- **X轴**: 时间（按周/月）
- **Y轴**: Epic 数量
- **数据系列**: 各项目用不同颜色区分
- **图例**: EH - Corporate Actions、EH - Lifecycle、Trade Capture、TicketBlotter 等

###### 筛选器

| 筛选项 | 类型 | 说明 |
| --- | --- | --- |
| Project | 多选下拉 | 按项目筛选 |
| Prioritized | 单选下拉 | Yes / No / All |
| Due Date | 日期范围 | 按截止日期筛选 |
| Size | 多选下拉 | L / M / S |
| Status | 多选下拉 | 按状态筛选 |
| Search | 文本框 | 关键词搜索 |
| Version | 下拉选择 | 按版本筛选 |
| Initiative | 下拉选择 | 按 Initiative 筛选 |

##### Tab: Testing 测试进度

| 区域 | 内容 |
| --- | --- |
| 测试用例统计 | Functional / Regression / Total 用例数 |
| 执行进度 | Passed / Failed / Pending / Blocked 分布 |
| 通过率趋势 | 折线图展示通过率变化 |
| 用例列表 | 该版本关联的测试用例 |

##### Tab: Bugs 缺陷视图

| 区域 | 内容 |
| --- | --- |
| 缺陷概览 | Open / Resolved / Total 数量 |
| 按优先级分布 | P0 / P1 / P2 / P3 饼图 |
| 缺陷趋势 | New vs Resolved 趋势图 |
| 缺陷列表 | 该版本的缺陷列表 |

##### Tab: Automation 自动化视图

| 区域 | 内容 |
| --- | --- |
| 自动化覆盖率 | 已自动化 / 手动 / 待自动化 |
| E2E 测试结果 | Pass Rate、失败用例 |
| 最近执行记录 | 执行历史列表 |

##### Tab: Timeline 时间线视图

| 里程碑 | 说明 |
| --- | --- |
| Dev Complete | 开发完成日期 |
| Code Freeze | 代码冻结日期 |
| QA Start | 测试开始日期 |
| UAT Start | UAT 开始日期 |
| Performance Test | 性能测试日期 |
| Sign-off | 签核日期 |
| Release | 发布日期 |

#### 4.1.3 Release Data 发布数据汇总

**URL**: `/test/releases/data`

##### 搜索区域

- **搜索框**: 支持 name, version_id, RAG

##### 数据表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Name | 版本名称 | 20201017_CyberArk Release |
| RAG | 状态标识 | G（绿色） |
| All Jira | JIRA 总数 | 37 |
| QA Bug | QA 缺陷数 | 27 |
| New TC | 新增用例数 | 85 |
| Drops | 放弃数 | 61 |
| Dev Complete | 开发完成数 | 37 |
| Qa Complete | QA 完成数 | 37 |
| Functional | 功能用例数 | 11 |
| Regression | 回归用例数 | 217 |
| Progress | 进度 | 1.0 |
| Auto | 自动化用例数 | 89 |
| Lastupdate | 最后更新时间 | 2021-01-08 09:01:54 |
| Actions | 操作按钮 | 编辑 |

#### 4.1.3 Release Test Note 版本测试说明

**URL**: `/test/release-note`

##### 通用筛选区域

- **Date 日期选择器** - 预设选项（如 This Week）
- **Project 下拉框** - 项目筛选
- **Search 搜索框** - 关键词搜索

##### 标签页导航

| 标签页 | 说明 |
| --- | --- |
| Epics | Epic 级别的发布说明 |
| Release Testing | 版本测试概览 |
| QA Bugs | QA 发现的缺陷列表 |
| DDL Review | DDL 变更审查 |
| QA-Additional-Epics | QA 额外 Epic |
| Links | 相关链接 |

> 注：Automation 相关标签页已移至 [4. Automation 自动化中心](#4-automation-自动化中心)

##### Tab: Epics

| 区域 | 组件 | 说明 |
| --- | --- | --- |
| 左侧主区域 | Release Note \| Epics | Epic 列表卡片 |
| 右上区域 | Epics - By Projects | 按项目分组的 Epic |
| 右下区域 | Epics - Status | Epic 状态分布 |

### 4.2 QA Self Check 自检清单

**URL**: `/test/self-check`

#### 4.2.1 筛选区域

- **Project 下拉框** - 项目筛选
- **Release 下拉框** - 版本筛选
- **Status 下拉框** - 状态筛选（All/Pending/Completed/Failed）
- **Search 搜索框** - 搜索检查项

#### 4.2.2 进度概览卡片

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Items | 总检查项数 | 45 |
| Completed | 已完成项数 | 38 |
| Pending | 待检查项数 | 5 |
| Failed | 未通过项数 | 2 |
| Completion Rate | 完成率（进度环） | 84.4% |

#### 4.2.3 检查项分类

| 类别 | 说明 |
| --- | --- |
| Test Coverage | 测试覆盖率检查（用例覆盖、代码覆盖） |
| Documentation | 文档完整性检查（测试计划、测试报告） |
| Environment | 环境准备检查（测试环境、数据准备） |
| Regression | 回归测试检查（自动化执行、结果验证） |
| Performance | 性能测试检查（基准测试、压力测试） |
| Security | 安全测试检查（漏洞扫描、权限验证） |

#### 4.2.4 检查项列表

| 列名 | 说明 |
| --- | --- |
| Checkbox | 勾选框（标记完成） |
| Item ID | 检查项编号 |
| Category | 所属类别（带颜色标签） |
| Check Item | 检查项描述 |
| Status | 状态（Pending/Completed/Failed） |
| Assignee | 负责人（头像+姓名） |
| Due Date | 截止日期 |
| Evidence | 证据/附件链接 |
| Actions | 操作按钮（编辑/删除） |

#### 4.2.5 检查项详情弹窗

- **Check Item Name** - 检查项名称
- **Description** - 详细描述
- **Acceptance Criteria** - 验收标准
- **Evidence Upload** - 证据上传区域
- **Comments** - 评论/备注
- **History Log** - 操作历史记录

#### 4.2.6 批量操作

- Mark as Completed - 批量标记完成
- Assign To - 批量分配负责人
- Export - 导出检查清单（Excel/PDF）
- Generate Report - 生成自检报告

### 4.3 Defects 缺陷管理

**URL**: `/test/defects`

#### 4.3.1 Overview 概览页

##### 筛选区域

- **日期范围选择器** - 支持预设和自定义
- **Project 下拉框** - 项目筛选
- **Priority 下拉框** - 优先级（Critical/High/Medium/Low）
- **Status 下拉框** - 状态（Open/In Progress/Resolved/Closed）

##### KPI 卡片（4个）

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Bugs | 总缺陷数 | 342 |
| Open Bugs | 未解决缺陷数（含趋势） | 89 ↓ |
| Avg Resolution Time | 平均解决时长 | 3.2 days |
| Critical Bugs | 严重缺陷数 | 12 |

#### 4.3.2 Trends 趋势分析

##### Bug Trend Chart 缺陷趋势图

- **图表类型**: 堆叠面积图/折线图
- **数据系列**: New（新增）、Resolved（已解决）、Open（未解决）
- **X轴**: 时间（按周/月）
- **Y轴**: 缺陷数量

##### Bug Distribution by Severity 严重级别分布

- **图表类型**: 环形图
- **分类**: Critical、High、Medium、Low
- **显示**: 各级别数量和占比

##### Bug Distribution by Module 模块分布

- **图表类型**: 水平柱状图
- **内容**: 各功能模块的缺陷数量对比

#### 4.3.3 Bug List 缺陷列表

| 列名 | 说明 |
| --- | --- |
| Bug ID | 缺陷编号（可点击跳转） |
| Title | 缺陷标题 |
| Priority | 优先级（带颜色标签） |
| Status | 状态（带颜色标签） |
| Assignee | 负责人（头像+姓名） |
| Module | 所属模块 |
| Created | 创建时间 |
| Updated | 最后更新时间 |

##### 表格功能

- 分页器
- 每页条数选择
- 排序功能
- 搜索框
- 批量操作按钮

#### 4.3.4 Bug Detail 缺陷详情

##### 左侧主区域

- Bug ID 和标题
- 描述（Description）
- 复现步骤（Steps to Reproduce）
- 期望结果（Expected Result）
- 实际结果（Actual Result）
- 附件/截图（Attachments）
- 评论区（Comments）

##### 右侧信息栏

- Status（状态）
- Priority（优先级）
- Assignee（负责人）
- Reporter（报告人）
- Module（模块）
- Environment（环境）
- Created Date（创建日期）
- Due Date（截止日期）
- Tags（标签）

#### 4.3.5 Root Cause Analysis 根因分析

##### Root Cause Distribution 根因分布图

- **图表类型**: 饼图/环形图
- **分类**: Code Defect、Design Issue、Requirement Gap、Environment、Configuration、Third Party

##### Root Cause by Module 各模块根因统计

- **图表类型**: 堆叠柱状图
- **X轴**: 模块名称
- **Y轴**: 缺陷数量
- **堆叠维度**: 根因类型

##### Root Cause Table 根因统计表

| 列名 | 说明 |
| --- | --- |
| Root Cause | 根因类型 |
| Count | 数量 |
| Percentage | 占比 |
| Trend | 趋势（对比上期） |

#### 4.3.6 Resolution Metrics 修复时效分析

##### Resolution Time Trend 解决时长趋势

- **图表类型**: 折线图
- **X轴**: 时间
- **Y轴**: 平均解决时长（天/小时）

##### Resolution Time by Priority 按优先级解决时长

- **图表类型**: 柱状图
- **分组**: Critical、High、Medium、Low

##### Resolution Time by Assignee 按负责人解决时长

- **图表类型**: 水平柱状图
- **显示**: 负责人头像、姓名、平均时长、处理数量

##### SLA Compliance SLA达标率

- **图表类型**: 仪表盘/进度环
- **指标**: SLA达标百分比
- **明细表**: 各优先级SLA达标情况

---

## 5. Automation 自动化中心

**定位**: 自动化测试运营与治理

### 5.0 模块概述

#### 5.0.0 UI/UX 设计规范

##### 设计系统

| 属性 | 规范 |
| --- | --- |
| **风格** | Dark Mode (OLED) - 高对比度、护眼、适合长时间监控 |
| **字体** | Fira Code (代码/数据) + Fira Sans (正文) |
| **主色调** | Primary: #1E40AF (蓝), Secondary: #3B82F6, CTA: #F59E0B (琥珀) |
| **背景色** | Dark: #0F172A (slate-900), Card: #1E293B (slate-800) |
| **文字色** | Primary: #F8FAFC (slate-50), Muted: #94A3B8 (slate-400) |

##### 颜色语义

| 语义 | 颜色 | Hex | 用途 |
| --- | --- | --- | --- |
| Success | 绿色 | #22C55E | 通过、健康、上升趋势 |
| Warning | 琥珀色 | #F59E0B | 警告、需关注 |
| Error | 红色 | #EF4444 | 失败、错误、下降趋势 |
| Info | 蓝色 | #3B82F6 | 信息、链接、进行中 |
| Neutral | 灰色 | #64748B | 禁用、次要信息 |

##### 通过率颜色编码

| 范围 | 颜色 | Hex | 状态 |
| --- | --- | --- | --- |
| 95-100% | 深绿 | #16A34A | 优秀 |
| 90-94% | 浅绿 | #22C55E | 良好 |
| 80-89% | 黄色 | #EAB308 | 警告 |
| 70-79% | 橙色 | #F97316 | 风险 |
| 60-69% | 浅红 | #F87171 | 严重 |
| < 60% | 深红 | #DC2626 | 危险 |

##### 图表规范

| 图表类型 | 推荐库 | 交互级别 | 适用场景 |
| --- | --- | --- | --- |
| 趋势折线图 | Recharts / ApexCharts | Hover + Zoom | 通过率趋势、执行历史 |
| 热力图 | D3.js / Recharts | Hover + Drilldown | 执行频率、时间分布 |
| 环形图 | Chart.js / Recharts | Hover | 状态分布、覆盖率 |
| 仪表盘 | ApexCharts / Custom SVG | Hover | 单一 KPI 展示 |
| 柱状图 | Recharts / ApexCharts | Hover + Filter | 模块对比、分类统计 |

##### 趋势图配色方案

| 数据系列 | 颜色 | Hex | 说明 |
| --- | --- | --- | --- |
| LIFECYCLE | 粉色 | #EC4899 | 生命周期模块 |
| CORPORATEACTION | 蓝色 | #3B82F6 | 企业行动模块 |
| TRADECAPTURE | 绿色 | #22C55E | 交易捕获模块 |
| INFRA | 橙色 | #F97316 | 基础设施模块 |
| 阈值线 | 虚线灰 | #475569 | 60% 最低通过率线 |

##### KPI 卡片设计

```text
┌────────────────────────────────┐
│  Module Name          ↑ 5.2%  │  ← 趋势指标（右上角）
│                               │
│         92.12%                │  ← 核心数值（大字体 36px）
│                               │
│  Jun 1-7, 2025                │  ← 时间范围（底部小字）
│  ↓ 6.89% vs. previous week    │  ← 对比说明
└────────────────────────────────┘
     ↑ 悬停显示：Pass: 1,205 | Fail: 103 | Total: 1,308
```

| 元素 | 样式 |
| --- | --- |
| 卡片背景 | bg-slate-800/50 backdrop-blur-sm |
| 卡片边框 | border border-slate-700/50 rounded-xl |
| 模块名称 | text-slate-300 text-sm font-medium |
| 核心数值 | text-4xl font-bold (颜色根据阈值) |
| 趋势箭头 | ↑ text-green-400 / ↓ text-red-400 |
| 悬停效果 | hover:border-blue-500/50 transition-all duration-200 |

##### 交互规范

| 元素 | 交互行为 |
| --- | --- |
| KPI 卡片 | cursor-pointer, 点击进入详情页 |
| 表格行 | hover:bg-slate-700/50, 点击展开或跳转 |
| 图表数据点 | 悬停显示 tooltip (数值 + 时间) |
| 筛选器 | 即时过滤，无需点击搜索按钮 |
| 导出按钮 | 加载状态显示 spinner |

##### 响应式断点

| 断点 | 宽度 | 布局调整 |
| --- | --- | --- |
| Mobile | < 640px | 卡片单列，表格横向滚动 |
| Tablet | 640-1024px | 卡片 2 列，图表全宽 |
| Desktop | 1024-1440px | 卡片 4 列，左右分栏布局 |
| Wide | > 1440px | 最大宽度 1440px 居中 |

##### 无障碍要求

| 要求 | 实现 |
| --- | --- |
| 颜色对比度 | 文字对比度 ≥ 4.5:1 (WCAG AA) |
| 键盘导航 | Tab 顺序符合视觉顺序 |
| 屏幕阅读器 | 图表提供数据表格替代 |
| 动画 | 遵循 prefers-reduced-motion |
| 图标 | 使用 SVG (Heroicons/Lucide)，禁用 Emoji |

#### 5.0.1 系统架构图

```mermaid
graph TB
    subgraph "用户界面层"
        UI[Web UI]
    end

    subgraph "功能模块层"
        E2E[E2E/Module Tests<br/>端到端测试]
        AC[Auto API Case<br/>API用例管理]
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

    UI --> E2E & AC & DB & CD & CR
    AC --> EE
    CR --> SC
    SC --> EE
    EE --> RM
    DB --> RM
    HC --> CD
    EE & SC & RM & HC --> DS & CF
```

#### 5.0.2 模块关系图

```mermaid
graph LR
    subgraph "Automation 模块"
        A[Auto API Case] -->|执行| B[Dashboard]
        C[Config & Data] -->|提供配置| A
        D[Config & Run] -->|触发执行| B
        C -->|环境配置| D
        E[E2E Tests] -->|结果| B
        F[Module Tests] -->|结果| B
    end

    A -->|使用| C
    D -->|查看结果| B
```

#### 5.0.3 核心术语

| 术语 | 定义 |
| --- | --- |
| Profile | 环境配置标识，由区域(Region)和环境类型(Env)组合而成，如 NAMDEV、EMEAUAT |
| Component | 服务组件，指具体的微服务或功能模块 |
| Step | 测试步骤，用例中的单个 API 请求及其验证规则 |
| IssueKey | 关联的 Jira Issue 标识符 |
| RTH | Real-Time Health，实时健康检查 |
| Sanity | 冒烟测试，核心功能的快速验证 |
| Validation | 响应验证规则，用于断言 API 响应是否符合预期 |

#### 5.0.4 Profile 环境体系

系统支持 9 种环境配置，覆盖 3 个区域和 3 种环境类型：

| Profile | 区域 | 环境类型 | 说明 |
| --- | --- | --- | --- |
| NAMDEV | 北美 (NAM) | 开发环境 | 北美开发环境 |
| NAMUAT | 北美 (NAM) | UAT 环境 | 北美用户验收测试环境 |
| NAMQA | 北美 (NAM) | QA 环境 | 北美质量保证环境 |
| EMEADEV | 欧洲/中东/非洲 (EMEA) | 开发环境 | EMEA 开发环境 |
| EMEAUAT | 欧洲/中东/非洲 (EMEA) | UAT 环境 | EMEA 用户验收测试环境 |
| EMEAQA | 欧洲/中东/非洲 (EMEA) | QA 环境 | EMEA 质量保证环境 |
| APACDEV | 亚太 (APAC) | 开发环境 | 亚太开发环境 |
| APACUAT | 亚太 (APAC) | UAT 环境 | 亚太用户验收测试环境 |
| APACQA | 亚太 (APAC) | QA 环境 | 亚太质量保证环境 |

#### 5.0.5 用例生命周期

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

#### 5.0.6 执行状态机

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
| --- | --- | --- |
| Pending | 等待执行 | 灰色 |
| Running | 正在执行 | 蓝色 |
| Success | 执行成功 | 绿色 |
| Failed | 执行失败 | 红色 |
| Cancelled | 已取消 | 灰色 |

### 5.1 E2E Tests 端到端测试

**URL**: `/automation/e2e`

#### 5.1.1 筛选区域

- **Date 日期选择器** - 预设选项
- **Project 下拉框** - 项目筛选

#### 5.1.2 左侧表格 - E2E Automation Summary

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| projectName | 项目名称（蓝色链接） | ELITE-TRS、Taurus |
| Runs | 运行次数 | 7、15 |
| Pass | 通过数 | 182、2,728 |
| All | 总数 | 264、3,869 |
| Pass Rate | 通过率（颜色编码） | 68.94%、70.51% |

#### 5.1.3 右侧表格 - E2E Run Details

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| projectName | 项目名称（蓝色链接） | Taurus、ELITE-TRS |
| suite | 测试套件 | ui-uat-tests、SmokeTests |
| build | 构建版本 | master-358-be3e759 |
| region | 区域 | GLOBAL、NAM、APAC |
| env | 环境 | UAT |
| Pass | 通过数 | 386、19 |
| All | 总数 | 503、19 |
| Pass Rate | 通过率（颜色编码） | 76.74%、100% |
| run_id | 运行详情链接 | Details |
| lastUpdate | 最后更新时间 | 2025-7-18, 03:06:55 |

#### 5.1.4 Pass Rate 颜色编码规则

| 范围 | 颜色 |
| --- | --- |
| 90-100% | 深绿色 |
| 70-89% | 浅绿色 |
| 50-69% | 黄色 |
| 30-49% | 橙色 |
| 0-29% | 红色 |

### 5.2 Module Tests 模块测试

**URL**: `/automation/module`

**定位**: 按业务模块维度展示自动化测试健康度，帮助团队快速识别各模块的质量状态

#### 5.2.1 页面布局

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  [Date ▼ This Week ×]  [Project ▼]  [Module ▼]                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────────┐│
│  │ Lifecycle      │ │ Corporate      │ │ Trade Capture  │ │ Infra          ││
│  │    92.12%      │ │ Action 97.92%  │ │    89.89%      │ │    92.52%      ││
│  │ Jun 1-7, 2025  │ │ Jun 1-7, 2025  │ │ Jul 13-19,2025 │ │ Jun 1-7, 2025  ││
│  │ ↓ 6.89%        │ │ ↑ 14.48%       │ │ ↓ 8.51%        │ │ ↑ 5.79%        ││
│  └────────────────┘ └────────────────┘ └────────────────┘ └────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  Module | Automation Trend                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  ● LIFECYCLE  ● CORPORATEACTION  ● TRADECAPTURE  ● INFRA               ││
│  │                                                                          ││
│  │  100% ─────────────────────────────────────────────────────────────     ││
│  │   80% ─  ~~~~/\~~~~  ~~~~~/\~~~~~  ~~~~~/\~~~~~                         ││
│  │   60% ─ ────────────────────────────────────────────────── (threshold)  ││
│  │   40% ─                                                                  ││
│  │   20% ─                                                                  ││
│  │    0% ─┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────         ││
│  │      Jan'24 Apr'24 Jul'24 Oct'24 Jan'25 Apr'25 Jul'25                   ││
│  └─────────────────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────────┤
│  Module Details                                              [Export Excel] │
│  ┌──────────────┬────────┬────────┬────────┬──────────┬──────────┬────────┐│
│  │ Module       │ Pass   │ Fail   │ Total  │ PassRate │ Trend    │ Action ││
│  ├──────────────┼────────┼────────┼────────┼──────────┼──────────┼────────┤│
│  │ Lifecycle    │ 1,205  │ 103    │ 1,308  │ 92.12%   │ ↓ 6.89%  │ View   ││
│  │ Corp Action  │ 2,456  │ 52     │ 2,508  │ 97.92%   │ ↑ 14.48% │ View   ││
│  │ Trade Capture│ 1,890  │ 212    │ 2,102  │ 89.89%   │ ↓ 8.51%  │ View   ││
│  │ Infra        │ 856    │ 69     │ 925    │ 92.52%   │ ↑ 5.79%  │ View   ││
│  └──────────────┴────────┴────────┴────────┴──────────┴──────────┴────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.2.2 筛选区域

| 筛选项 | 类型 | 说明 | 预设选项 |
| --- | --- | --- | --- |
| Date | 日期选择器 | 选择统计时间范围 | This Week, Last Week, This Month, Last Month, Custom |
| Project | 下拉选择 | 按项目筛选 | All, 项目列表 |
| Module | 多选下拉 | 按模块筛选 | Lifecycle, Corporate Action, Trade Capture, Infra |

#### 5.2.3 KPI 卡片（4个模块）

| 模块 | 说明 | 通过率示例 |
| --- | --- | --- |
| Lifecycle | 生命周期管理模块 | 92.12% |
| Corporate Action | 企业行动模块 | 97.92% |
| Trade Capture | 交易捕获模块 | 89.89% |
| Infra | 基础设施模块 | 92.52% |

##### 卡片显示元素

| 元素 | 说明 | 样式 |
| --- | --- | --- |
| 模块名称 | 标题显示 | 白色文字，顶部对齐 |
| 通过率百分比 | 核心指标，大字体 | 36px，根据阈值显示颜色 |
| 时间范围 | 数据统计周期 | 灰色小字，如 "Jun 1-7, 2025" |
| 趋势对比 | 与上周对比变化 | ↑ 绿色上升 / ↓ 红色下降 + 百分比 |

##### 通过率颜色规则

| 通过率范围 | 颜色 | 状态 |
| --- | --- | --- |
| ≥ 95% | 深绿色 (#52c41a) | 优秀 |
| 90% - 94% | 浅绿色 (#73d13d) | 良好 |
| 80% - 89% | 黄色 (#faad14) | 警告 |
| 70% - 79% | 橙色 (#fa8c16) | 风险 |
| < 70% | 红色 (#f5222d) | 严重 |

##### 卡片交互

| 操作 | 行为 |
| --- | --- |
| 点击卡片 | 跳转到该模块的详情页面 |
| 悬停 | 显示更多统计信息（总用例数、失败数等） |

#### 5.2.4 趋势图 - Module Automation Trend

- **图表类型**: 多折线图
- **图例**:
  - LIFECYCLE（粉色 #eb2f96）
  - CORPORATEACTION（蓝色 #1890ff）
  - TRADECAPTURE（绿色 #52c41a）
  - INFRA（橙色 #fa8c16）
- **X轴**: 时间（Last Update，按月显示：January 2024 - July 2025）
- **Y轴**: PassRate（0% - 100%）
- **参考线**: 60% 虚线（最低通过率阈值）

##### 图表交互

| 操作 | 行为 |
| --- | --- |
| 悬停数据点 | 显示具体日期和通过率 |
| 点击图例 | 显示/隐藏对应模块的曲线 |
| 拖拽选择 | 放大选定时间范围 |
| 双击 | 重置缩放 |

#### 5.2.5 Module Details 模块详情表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Module | 模块名称 | Lifecycle |
| Pass | 通过用例数 | 1,205 |
| Fail | 失败用例数 | 103 |
| Total | 总用例数 | 1,308 |
| PassRate | 通过率（带颜色） | 92.12% |
| Trend | 趋势变化 | ↓ 6.89% |
| Action | 操作按钮 | View（查看详情） |

#### 5.2.6 模块详情页

**URL**: `/automation/module/:moduleName`

点击模块卡片或表格中的 View 按钮，进入模块详情页：

##### 详情页内容

| 区域 | 内容 |
| --- | --- |
| 模块概览 | 模块通过率、用例统计、最近执行时间 |
| 服务列表 | 该模块下的所有服务及其通过率 |
| 失败用例 | 该模块最近失败的用例列表 |
| 执行历史 | 该模块的执行记录时间线 |

##### 服务列表表格

| 列名 | 说明 |
| --- | --- |
| Service Name | 服务名称 |
| Pass | 通过数 |
| Fail | 失败数 |
| Total | 总数 |
| PassRate | 通过率 |
| Last Run | 最后执行时间 |
| Action | 操作（查看详情、重新执行） |

#### 5.2.7 导出功能

| 导出类型 | 格式 | 内容 |
| --- | --- | --- |
| Module Summary | Excel/CSV | 各模块汇总数据 |
| Trend Data | Excel | 趋势图原始数据 |
| Failed Cases | Excel | 失败用例清单 |

### 5.3 Failed Cases 失败用例

**URL**: `/automation/failed-cases`

#### 5.3.1 筛选区域

- **Project 下拉框** - 项目筛选
- **Search Auto 搜索框** - 搜索自动化用例

#### 5.3.2 左侧表格 - Failed Cases by Suite

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| suite | 测试套件名称（蓝色链接） | Elite Inter Region Regression |
| build | 构建版本（蓝色链接） | master-185-b83e31a |

#### 5.3.3 右侧表格 - Failed Cases Detail

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| projectName | 项目名称（蓝色链接） | ELITE-TRS |
| Release | 版本标识 | -ELITE |
| env | 环境 | APAC-UAT |
| suite | 测试套件（蓝色链接） | Elite Inter Region Regression |
| build | 构建版本 | master-185-b83e31a |
| jira | JIRA 工单号 | C168462-101904 |
| Test Name | 测试用例名称 | verify able to amend inter region... |
| Duration | 执行时长 | 00:00:00 |

##### 表格功能

- 分页显示（Rows 1-10 of 18）
- 列标题可点击排序
- 支持点击 suite/build 查看详情

### 5.4 Regression 回归测试

**URL**: `/automation/regression`

#### 5.4.1 Overview 概览页

##### 筛选区域

- **Project 下拉框** - 项目筛选
- **Release 下拉框** - 版本筛选
- **Environment 下拉框** - 环境筛选
- **Date Range 日期选择器** - 时间范围

##### KPI 卡片（4个）

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Test Cases | 回归用例总数 | 1,256 |
| Pass Rate | 通过率（含趋势箭头） | 96.8% ↑ |
| Automation Rate | 自动化覆盖率 | 78.5% |
| Failed Cases | 失败用例数 | 40 |

##### Automation Coverage 自动化覆盖率仪表盘

- **图表类型**: 仪表盘/进度环
- **分类显示**: Automated（已自动化）、Manual（手动）、Pending（待自动化）

##### Pass Rate Trend 通过率趋势图

- **图表类型**: 折线图
- **X轴**: 版本/时间
- **Y轴**: 通过率百分比

#### 5.4.2 Test Execution 测试执行

##### Regression Test Results 结果分布

- **图表类型**: 环形图/饼图
- **分类**: Passed、Failed、Skipped、Blocked

##### Test Execution by Module 按模块执行情况

- **图表类型**: 堆叠柱状图
- **X轴**: 模块名称
- **Y轴**: 用例数量
- **堆叠维度**: Passed/Failed/Skipped

##### Test Case List 用例列表

| 列名 | 说明 |
| --- | --- |
| Case ID | 用例编号（可点击） |
| Case Name | 用例名称 |
| Module | 所属模块 |
| Priority | 优先级（P0/P1/P2/P3） |
| Type | 类型（Auto/Manual） |
| Status | 执行状态（带颜色标签） |
| Last Run | 最后执行时间 |
| Duration | 执行耗时 |
| Actions | 操作按钮 |

##### 表格功能

- 分页器、每页条数选择
- 排序功能、搜索框
- 状态筛选标签页（All/Passed/Failed/Skipped）

#### 5.4.3 Failure Analysis 失败分析

##### Top Failed Tests 失败率最高的测试

| 列名 | 说明 |
| --- | --- |
| Test Name | 测试名称 |
| Module | 所属模块 |
| Failure Count | 失败次数 |
| Failure Rate | 失败率 |
| Last Failure | 最后失败时间 |
| Root Cause | 根因分类 |

##### Failure Trend 失败趋势图

- **图表类型**: 折线图
- **X轴**: 时间/版本
- **Y轴**: 失败用例数

##### Failure by Category 按类别失败分布

- **图表类型**: 饼图/环形图
- **分类**: Code Bug、Environment Issue、Data Issue、Flaky Test、Configuration

##### Failed Test Detail 失败用例详情

- Test Case Info - 用例基本信息
- Error Message - 错误信息
- Stack Trace - 堆栈跟踪
- Screenshots - 失败截图
- Execution Log - 执行日志
- History - 历史执行记录
- Related Bugs - 关联缺陷

#### 5.4.4 Version Comparison 版本对比

##### Release Comparison Table 版本对比表格

| 列名 | 说明 |
| --- | --- |
| Release | 版本号 |
| Total Cases | 总用例数 |
| Passed | 通过数 |
| Failed | 失败数 |
| Pass Rate | 通过率 |
| New Failures | 新增失败 |
| Fixed | 已修复 |
| Regression | 回归问题 |

##### Pass Rate Comparison 通过率对比

- **图表类型**: 柱状图
- **X轴**: 版本号
- **Y轴**: 通过率

##### Regression Issues 回归问题列表

- **内容**: 本版本相比上一版本新增的失败用例
- **字段**: Case ID、Case Name、Previous Status、Current Status、Introduced In

#### 5.4.5 通用功能

##### 导出功能

- Export to Excel - 导出用例列表
- Export Report - 导出回归测试报告（PDF）
- Share Link - 生成分享链接

##### 通知设置

- Failure Alert - 失败告警通知
- Daily Summary - 每日汇总邮件
- Threshold Alert - 阈值告警

### 5.5 Auto API Case API用例管理

**URL**: `/automation2/auto-api-case`

#### 5.5.1 用例列表页面

##### 页面头部

- **页面标题**: Auto API Case | 6171 Records
- **Add 按钮**: 新增 API 用例
- **Templates 按钮**: 管理用例模板
- **Trigger 按钮**: 触发执行选中的用例
- **Delete 按钮**: 删除选中的用例
- **IssueKey Generate 按钮**: 生成关联的 Jira IssueKey

##### 数据表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| ID | 用例唯一标识 | 3200, 3077, 7546 |
| Component | 所属组件/服务 | CA - Outturn Messaging Service |
| IssueKey | 关联的 Jira Issue Key | C168462-63357 |
| Profile | 适用的环境配置（多选标签） | NAMDEV, EMEADEV, APACDEV |
| Enable | 用例启用状态 | true / false |
| Actions | 操作按钮 | 编辑(✎)、复制(⎘)、删除(🗑)、执行(▶) |

#### 5.5.2 新增/编辑用例页面

**URL**: `/newAutoCaseScenario`

##### Basic Info（基本信息）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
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

##### Detail Info（详细信息）

功能按钮：

| 按钮 | 功能 |
| --- | --- |
| Edit Variables | 编辑变量配置 |
| Pre Check | 执行前置检查 |
| IsJson | 切换 JSON 模式 |
| Add Step | 添加测试步骤 |

Step 配置（每个 Step 包含）：

| 配置项 | 说明 |
| --- | --- |
| serviceName | 服务名称（下拉选择） |
| method | HTTP 方法（下拉选择） |
| path | 请求路径 |

请求详情标签页：

| 标签 | 说明 |
| --- | --- |
| Pre-Request | 前置请求脚本/配置 |
| Request | 请求配置（Query、Body、Headers） |
| Validation | 响应验证规则 |

##### Test Data（测试数据）

JSON 格式的测试数据编辑器，用于定义测试用例的输入数据。

#### 5.5.3 用例操作流程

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

### 5.6 Auto Dashboard 自动化测试看板

**URL**: `/dashboard2/auto-dash`

Dashboard 是自动化测试平台的核心监控页面，提供测试执行状态的实时监控、数据统计、热力图分析、端点覆盖率、环境健康检查和自动识别 Bug 等功能。

#### 5.6.1 左侧子菜单导航

| 子菜单 | 路径 | 功能说明 |
| --- | --- | --- |
| Auto Dash | `/dashboard2/auto-dash` | 自动化测试主看板，包含多个 Tab 视图 |
| Project Detail | `/dashboard2/project-detail` | 项目详情页面 |
| Daily Running | `/dashboard2/daily-running` | 每日执行记录和统计 |
| Case Run Detail | `/dashboard2/case-run-detail` | 用例执行详情 |
| EH RTH Result | `/dashboard2/eh-rth-result` | Event Horizon 实时健康检查结果 |
| PassRate Check | `/dashboard2/passrate-check` | 通过率检查和分析 |
| Fast Run | `/dashboard2/fast-run` | 快速执行入口 |

#### 5.6.2 Tab 概览表

Auto Dash 页面包含以下功能 Tab：

| Tab 名称 | 功能说明 | 主要内容 |
| --- | --- | --- |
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

#### 5.6.3 Heatmap 热力图

| 热力图 | 说明 | 颜色规则 |
| --- | --- | --- |
| Automation Run Heatmap | 按星期几和月份展示执行次数 | 数值越大颜色越深（绿色系） |
| Automation Pass-Rate Heatmap | 按星期几和月份展示通过率 | 通过率高显示绿色，低显示红色/黄色 |

#### 5.6.4 Run Details 执行详情

| 字段 | 说明 | 示例值 |
| --- | --- | --- |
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

#### 5.6.5 Trending 趋势分析

趋势指标颜色规则：

| 趋势 | 颜色 | 说明 |
| --- | --- | --- |
| ↑ 上升 | 绿色 | 通过率提升 |
| ↓ 下降 | 红色 | 通过率下降 |
| → 持平 | 灰色 | 通过率无变化 |

#### 5.6.6 Environments 环境健康检查

| 字段 | 说明 | 示例值 |
| --- | --- | --- |
| env | 环境类型 | DEV, UAT, QA |
| region | 区域 | NAM, APAC, EMEA |
| serviceName | 服务名称 | eh-trade-booking-service |
| instance | 实例访问地址 | `http://lnyeqelaap8u.nam.nsroot.net:10061` |
| port | 端口号 | 10061 |
| status | 服务状态 | UP (绿色) / DOWN (红色) |
| build | 构建版本 | master.916.5b |

#### 5.6.7 EndPoints 端点覆盖率

**Project Endpoint Details**

| 列名 | 说明 |
| --- | --- |
| projectName | 项目名称 |
| Service Count | 服务数量 |
| Pending Endpoint | 待覆盖端点数 |
| Cases | 用例数量 |

**Service Endpoint Details**

| 列名 | 说明 |
| --- | --- |
| serviceName | 服务名称 |
| Pending | 待覆盖端点数 |
| All | 总端点数 |
| Coverage | 覆盖率（0%显示红色） |

#### 5.6.8 通用筛选器规范

Dashboard 各 Tab 通用的筛选条件：

| 筛选项 | 类型 | 说明 |
| --- | --- | --- |
| Team | 下拉选择 | 按团队筛选 |
| Project | 下拉选择 | 按项目筛选 |
| Profile | 下拉多选 | 按环境筛选（支持多选） |
| Component | 下拉多选 | 按组件筛选（支持多选） |
| Date Range | 日期范围 | 选择查询的时间范围 |
| Status | 下拉选择 | 按执行状态筛选 |
| Search | 文本输入 | 关键词搜索 |

通用表格操作：

| 操作 | 说明 |
| --- | --- |
| 行点击 | 进入详情页面 |
| 排序 | 点击列头进行升序/降序排序 |
| Export | 导出当前筛选结果为 Excel/CSV |
| Refresh | 刷新数据 |
| 分页 | 支持分页浏览 |

### 5.7 Config & Data 配置数据

**URL**: `/automation2/config-data`

Config & Data 模块用于管理自动化测试所需的配置数据，包括服务配置、环境变量、认证信息、共享数据等。

#### 5.7.1 Service Config 服务配置

| 字段 | 类型 | 说明 | 示例 |
| --- | --- | --- | --- |
| serviceName | 文本 | 服务名称 | eh-ca-event-mgmt-service |
| region | 文本 | 区域 | NAM, EMEA, APAC |
| env | 文本 | 环境类型 | DEV, UAT, QA |
| serviceUrl | 文本 | 服务访问 URL | `http://eh-ca-event-mgmt-service.nam.dev...` |

每个服务在不同区域和环境下都有独立的配置记录（3 区域 × 3 环境 = 9 条配置）。

#### 5.7.2 Global Variable 全局变量

变量命名规范：

| 变量类型 | 命名格式 | 示例 |
| --- | --- | --- |
| 用户名 | `{PROFILE}_EH_USER` | NAMDEV_EH_USER |
| 密码 | `{PROFILE}_EH_PASSWORD` | NAMDEV_EH_PASSWORD |
| Token | `{PROFILE}_AUTH_TOKEN` | EMEAUAT_AUTH_TOKEN |
| URL | `{PROFILE}_BASE_URL` | APACDEV_BASE_URL |

在用例中通过 `{{variableName}}` 语法引用。

#### 5.7.3 Auth Tokens 认证令牌

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| Token Name | 文本 | ✓ | Token 名称标识 |
| Service | 下拉选择 | ✓ | 关联的认证服务 |
| Profile | 下拉选择 | ✓ | 适用环境 |
| Token Value | 文本 | ✓ | Token 值（加密存储） |
| Expires At | 日期时间 | - | 过期时间 |
| Status | 状态 | - | Valid（有效）/ Expired（过期） |
| Auto Refresh | 开关 | - | 是否自动刷新 |

#### 5.7.4 Shared Test Data 共享测试数据

| 列名 | 说明 |
| --- | --- |
| Data Name | 数据名称 |
| Category | 分类（User/Trade/Reference） |
| Data Type | 数据类型（JSON/Array/Object） |
| Updated At | 更新时间 |
| Action | 操作按钮（编辑/复制/删除） |

### 5.8 Config & Run 执行配置

**URL**: `/automation2/config-run`

Config & Run 模块用于配置和触发自动化测试执行，支持按模块、组件维度运行测试。

#### 5.8.1 Module Run 模块运行

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| Module | 多选下拉 | ✓ | 选择要执行的业务模块 |
| Profile | 单选下拉 | ✓ | 选择执行环境 |
| Run Type | 单选按钮 | ✓ | Sanity/Regression/Full |
| Enable Parallel Execution | 复选框 | - | 启用并行执行 |
| Stop on First Failure | 复选框 | - | 遇到失败立即停止 |
| Send Notification | 复选框 | - | 执行完成后发送通知 |

#### 5.8.2 Component Run 组件运行

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| Project | 下拉选择 | ✓ | 选择项目 |
| Component | 多选下拉 | ✓ | 选择组件 |
| Profile | 单选下拉 | ✓ | 选择执行环境 |
| Filter | 条件筛选 | - | 用例筛选条件（如 IsSanity=true） |
| Case Count | 显示 | - | 匹配的用例数（自动计算） |

#### 5.8.3 RTH Config 实时健康配置

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| serviceName | 文本 | ✓ | 服务名称 |
| region | 下拉选择 | ✓ | 区域 (NAM/EMEA/APAC) |
| env | 下拉选择 | ✓ | 环境 (DEV/UAT/QA) |
| healthEndpoint | 文本 | ✓ | 健康检查端点路径 |
| interval | 数字 | ✓ | 检查间隔时间 (秒) |
| timeout | 数字 | - | 超时时间 (秒) |
| enabled | 开关 | - | 是否启用检查 |

---

## 6. Analytics 分析中心

**定位**: 数据洞察与决策支持

### 6.1 E2E Metrics 端到端指标

**URL**: `/analytics/e2e-metrics`

#### 6.1.1 筛选区域

- **日期范围选择器** - 支持预设（Last 7 days）和自定义
- **Environment 下拉框** - 环境筛选
- **刷新按钮** - 手动刷新数据

#### 6.1.2 核心 KPI 卡片（4个）

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Runs | 总运行次数 | 1,247 |
| Pass Rate | 通过率（含趋势箭头） | 94.2% ↑ |
| Avg Duration | 平均执行时长（含变化百分比） | 12.5m (+8%) |
| Flaky Tests | 不稳定测试数量 | 23 |

#### 6.1.3 Pass Rate Trend 通过率趋势图

- **图表类型**: 折线图
- **X轴**: 日期（按天展示）
- **Y轴**: 通过率百分比

#### 6.1.4 Test Results Distribution 测试结果分布

- **图表类型**: 环形图/饼图
- **分类**: Passed（通过）、Failed（失败）、Skipped（跳过）
- **示例**: 94% / 4% / 2%

#### 6.1.5 Execution Time by Suite 按套件执行时间

- **图表类型**: 水平柱状图
- **内容**: 各测试套件的执行耗时对比
- **示例套件**: Checkout Flow, User Auth, Payment, Search

#### 6.1.6 Top Failing Tests 失败率最高的测试

| 列名 | 说明 |
| --- | --- |
| Test Name | 测试名称 |
| Suite | 所属套件 |
| Failure Rate | 失败率 |
| Last Run | 最后运行时间 |

#### 6.1.7 Recent Runs 最近运行记录

| 列名 | 说明 |
| --- | --- |
| Run ID | 运行ID |
| Trigger | 触发方式（manual/scheduled/CI） |
| Status | 状态（通过/失败） |
| Duration | 耗时 |
| Time | 运行时间 |

### 6.2 Project Metrics 项目指标

**URL**: `/analytics/project-metrics`

#### 6.2.1 项目卡片墙

- **展示形式**: 卡片网格
- **卡片内容**: 项目名称、用例总数、通过率、缺陷数、进度

#### 6.2.2 用例执行进度

- **图表类型**: 堆叠柱状图
- **X轴**: 项目名称
- **Y轴**: 用例数量
- **堆叠**: Passed/Failed/Pending/Blocked

#### 6.2.3 缺陷密度

- **图表类型**: 柱状图
- **X轴**: 项目名称
- **Y轴**: 缺陷密度（缺陷数/千行代码）

#### 6.2.4 需求-用例追溯矩阵

| 列名 | 说明 |
| --- | --- |
| Requirement ID | 需求编号 |
| Requirement Name | 需求名称 |
| Test Cases | 关联用例数 |
| Coverage | 覆盖率 |
| Pass Rate | 通过率 |

### 6.3 Team Metrics 团队指标

**URL**: `/analytics/team-metrics`

#### 6.3.1 成员工作量排行

- **图表类型**: 水平柱状图
- **内容**: 各成员用例执行量排名

#### 6.3.2 团队效率趋势

- **图表类型**: 折线图
- **X轴**: 时间（按周）
- **Y轴**: 人均用例执行量

#### 6.3.3 缺陷发现贡献

- **图表类型**: 饼图
- **内容**: 各成员发现缺陷占比

#### 6.3.4 工时分布

- **图表类型**: 堆叠柱状图
- **X轴**: 成员
- **Y轴**: 工时
- **堆叠**: 测试执行、缺陷验证、文档编写、会议

### 6.4 QT Track 质量追踪

**URL**: `/analytics/qt-track`

#### 6.4.1 里程碑时间线

- **展示形式**: 横向时间线
- **内容**: 各里程碑节点及状态

#### 6.4.2 质量门禁状态

- **展示形式**: 指示灯列表
- **状态**: Pass（绿灯）/ Warning（黄灯）/ Fail（红灯）

#### 6.4.3 阻塞问题看板

- **展示形式**: 卡片列表
- **内容**: 当前阻塞问题及影响范围

#### 6.4.4 风险预警列表

| 列名 | 说明 |
| --- | --- |
| Risk ID | 风险编号 |
| Description | 风险描述 |
| Severity | 严重程度 |
| Impact | 影响范围 |
| Mitigation | 缓解措施 |
| Owner | 负责人 |

### 6.5 Reports 报告中心

**URL**: `/analytics/reports`

#### 6.5.1 页面头部

- **页面标题**: Report | 206 Records
- **Create 按钮**: 创建新报告

#### 6.5.2 搜索区域

- **搜索框**: 支持 id, reportName, email_title, team, jira_filter, projectKey, tag, email_from

#### 6.5.3 报告配置表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| Id | 报告ID | 264、141 |
| ReportName | 报告名称（蓝色链接） | CitiBLOC、COBRA APAC |
| Jira Filter | JIRA过滤器ID | 527536、256070 |
| Email From | 发件人邮箱 | sk93731@citi.com |
| Team | 团队名称 | MO-QA、COBRA-APAC |
| Tag | 标签 | Market Making、Brexit |
| ProjectKey | 项目标识 | C155399M- CitiBLOC |
| Schedule Enable | 定时任务启用 | 绿色勾 / 红色横线 |
| Email Enable | 邮件通知启用 | 绿色勾 / 红色横线 |
| Actions | 操作按钮 | 编辑、删除、复制、发送 |

#### 6.5.4 报告功能说明

| 功能 | 说明 |
| --- | --- |
| JIRA 集成 | 通过 Jira Filter ID 关联 JIRA 数据源 |
| 定时发送 | Schedule Enable 控制定时自动生成 |
| 邮件通知 | Email Enable 控制自动发送邮件 |
| 团队归属 | 按 Team 分类管理 |
| 项目关联 | 通过 ProjectKey 关联具体项目 |

---

## 7. Settings 系统设置

**定位**: 低频配置，管理员操作

### 7.1 Projects 项目管理

**URL**: `/settings/projects`

#### 7.1.1 页面头部

- **页面标题**: Project | 162 Records
- **Add Filter 按钮**: 添加筛选条件
- **Create 按钮**: 创建新项目

#### 7.1.2 搜索区域

- **搜索框**: 支持 projectName, business, Sub-LOB, projectKey, QA Lead, CSI, team

#### 7.1.3 项目配置表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| Projectname | 项目名称（蓝色链接） | AEE/FS NAM、AnalyticLens |
| Business | 业务线 | Cash、Others、Derivatives |
| Sub-LOB | 子业务线 | IOI、DataFabric、Risk |
| Team | 团队名称 | IOI & Crossing QA |
| Projectkey | 项目标识 | C35318、C170662 |
| QA Lead | QA负责人 | Rao, Ganesh |
| CSI | CSI编号 | 170662、165550 |
| Description | 项目描述 | ARES NAM Principal Trading |
| Qa Coverage | QA覆盖状态 | 绿色勾 / 红色横线 |
| Actions | 操作按钮 | 编辑、删除 |

#### 7.1.4 业务线分类

| Business | 说明 |
| --- | --- |
| Cash | 现金业务 |
| Derivatives | 衍生品业务 |
| Others | 其他业务 |

#### 7.1.5 子业务线（Sub-LOB）分类

| Sub-LOB | 说明 |
| --- | --- |
| IOI | Indication of Interest |
| DataFabric | 数据平台 |
| Risk | 风险管理 |
| HT | High Touch |
| PostTrade | 交易后处理 |
| Equities | 权益类产品 |
| OneConnect | 连接服务 |
| MO | Middle Office |
| MAG/PreTrade | 交易前管理 |

### 7.2 QA Team 团队管理

**URL**: `/settings/qa-team`

#### 7.2.1 页面头部

- **页面标题**: Qa team | 46 Records
- **Add Filter 按钮**: 添加筛选条件
- **Create 按钮**: 添加新成员

#### 7.2.2 搜索区域

- **搜索框**: 支持 SOEID, full_name, display_name, projectKey, team

#### 7.2.3 团队成员表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| SOEID | 员工ID | al74808、hl03424 |
| Full Name | 员工全名 | Lines, Al、Liu, Huali |
| Display Name | 显示名称（蓝色链接） | Al Lines、Micky |
| Team | 所属团队 | EqD、Equity-Data |
| Projectkey | 关联项目标识 | Empty（红色） |
| Available | 可用状态 | 绿色勾 / 红色横线 |
| Actions | 操作按钮 | 编辑、删除 |

#### 7.2.4 团队分类

| Team | 说明 |
| --- | --- |
| EqD | Equity Derivatives |
| Equity-Data | 权益数据团队 |
| PreTrade | 交易前处理团队 |
| Risk | 风险管理团队 |

#### 7.2.5 成员状态说明

| 状态 | 图标 | 说明 |
| --- | --- | --- |
| Available | 绿色勾 | 成员当前可用 |
| Unavailable | 红色横线 | 成员当前不可用 |

---

## 附录

### A. 通用 UI 规范

#### A.1 表格通用功能

- 列标题可点击排序（蓝色下划线标识）
- 分页器（显示当前页/总页数）
- 每页条数选择（10/20/50/100）
- 批量选择操作
- 搜索框实时过滤

#### A.2 操作按钮图标

| 图标 | 功能 |
| --- | --- |
| 铅笔 | 编辑 |
| 垃圾桶 | 删除 |
| 复制 | 复制/克隆 |
| 箭头 | 查看/发送 |
| 眼睛 | 预览 |

#### A.3 状态颜色规范

| 状态 | 颜色 |
| --- | --- |
| Success / Pass | 绿色 (#52c41a) |
| Warning / Pending | 黄色 (#faad14) |
| Error / Fail | 红色 (#f5222d) |
| Info / In Progress | 蓝色 (#1890ff) |
| Default / N/A | 灰色 (#8c8c8c) |

#### A.4 日期时间格式

| 场景 | 格式 |
| --- | --- |
| 日期 | YYYY-MM-DD |
| 日期时间 | YYYY-MM-DD HH:mm:ss |
| 相对时间 | 2 hours ago, Yesterday |

### B. 模块关联关系

```
Project ──────┬──────> Release ──────> Release Data
              │                  │
              │                  └──> Release Test Note
              │
              ├──────> Report
              │
              └──────> QA Team Member

Automation Results ──────> Failed Cases
                    │
                    └────> Regression

Defects <────────────────> Test Cases
    │
    └──────> Root Cause Analysis
```

### C. 数据刷新策略

| 页面类型 | 刷新策略 |
| --- | --- |
| Dashboard KPI | 每 5 分钟自动刷新 |
| 自动化测试结果 | 每 15 分钟自动刷新 |
| 列表页面 | 用户操作后刷新 |
| 详情页面 | 用户操作后刷新 |
| 报告页面 | 按计划生成 |
