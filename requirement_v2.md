# QAHub 需求文档 V2

## 1. 项目概述

### 1.1 项目背景
在快速迭代的开发环境下，QA 团队面临以下挑战：
- 每周超过 10 个发布版本，手动管理效率低下
- 测试流程不标准化，数据难以追踪
- 环境状态不透明，维护成本高

### 1.2 项目目标
构建一个统一的 Dashboard 平台，实现：
- **可视化**：实时展示发布进度、测试状态、环境健康度
- **自动化**：减少人工操作，提升效率
- **标准化**：统一数据规范，便于追踪和分析

---

## 2. 功能模块

### 2.1 Release Management（发布管理）

#### 2.1.1 核心功能
| 功能 | 描述 | 优先级 |
|------|------|--------|
| Release 列表 | 展示所有进行中/已完成的发布版本 | P0 |
| Release 详情 | 查看单个 Release 的任务、Bug、测试进度 | P0 |
| Release 创建 | 支持手动创建或从 Jira 同步 | P0 |
| 进度追踪 | 实时显示测试完成率、Bug 修复率 | P0 |
| 每日报告 | 自动生成并发送 Daily Report | P1 |
| 关联管理 | 绑定 Jira Task、Bug、Test Case 到 Release | P0 |

#### 2.1.2 数据模型
```
Business (业务线)
  └── Team (团队)
        └── Project (项目)
              └── Release (发布版本)
                    ├── Jira Tasks
                    ├── Bugs
                    └── Test Cases
```

#### 2.1.3 状态流转
```
Draft → In Progress → Testing → UAT → Released → Closed
```

#### 2.1.4 Release Metrics（发布指标）

##### 交付效率指标
| 指标 | 定义 | 用途 |
|------|------|------|
| Release Cycle Time | 从 Draft 到 Released 的总天数 | 衡量整体发布效率 |
| Time in Each Stage | 每个阶段停留时间（Dev/Testing/UAT） | 识别流程瓶颈 |
| On-Time Delivery Rate | 按原定日期发布的比例 | 评估计划准确性 |
| Release Frequency | 每周/月发布次数 | 反映团队交付节奏 |
| Rollback Rate | 发布后回滚的比例 | 衡量发布稳定性 |

##### 质量指标
| 指标 | 定义 | 用途 |
|------|------|------|
| Defect Density | Bug 数 / Story Point 或代码变更量 | 代码质量基准 |
| Bug Escape Rate | UAT/Prod 发现的 Bug / 总 Bug 数 | 测试有效性 |
| Critical/Blocker Bug Count | P0/P1 级别 Bug 数量及趋势 | 高风险问题追踪 |
| Bug Resolution Time | Bug 从创建到关闭的平均时长 | 修复响应速度 |
| Reopened Bug Rate | 重新打开的 Bug 占比 | 修复质量 |
| Production Incident Count | 发布后生产事故数 | 发布后稳定性 |

##### 测试进度指标
| 指标 | 定义 | 用途 |
|------|------|------|
| Test Execution Progress | 已执行 / 计划执行的用例数 | 整体进度可视化 |
| Test Pass Rate | Pass / (Pass + Fail) | 当前质量状态 |
| Blocked Test Cases | 被阻塞无法执行的用例数 | 环境/依赖问题 |
| Automation Coverage | 自动化用例 / 总用例数 | 自动化成熟度 |
| Automation Pass Rate | 自动化用例通过率 | 回归测试健康度 |

##### 风险指标
| 指标 | 定义 | 告警阈值 |
|------|------|----------|
| Release Readiness Score | 综合评分（测试完成率 × Bug 关闭率 × 无 Blocker） | < 80% 需关注 |
| Open Blocker Count | 未解决的阻塞性问题数 | > 0 红色告警 |
| Days Until Deadline | 距离发布日期剩余天数 | ≤ 2 天 + 未完成 = 告警 |
| Scope Change Rate | 发布过程中需求变更数量 | 高频变更 = 风险 |
| Unresolved Dependencies | 未完成的外部依赖项 | > 0 需跟进 |

##### 团队/资源指标
| 指标 | 定义 | 用途 |
|------|------|------|
| Test Effort (Person-Days) | 投入的测试人天数 | 资源规划参考 |
| Tester Utilization | 每人负责的 Release/用例数 | 工作量平衡 |
| QA/Dev Ratio | QA 人数与开发人数比例 | 资源配置合理性 |

##### 趋势对比（周/月维度）
| 对比项 | 说明 |
|--------|------|
| Release vs Release | 本次 vs 上次发布的各项指标对比 |
| Month over Month | 月度 Bug 数、发布次数、回滚率趋势 |
| Team Comparison | 不同团队的质量/效率指标横向对比 |

##### 领导视图 Dashboard
```
┌─────────────────────────────────────────────────────────┐
│  Release Overview                       [选择 Release]  │
├─────────────────────────────────────────────────────────┤
│  Readiness Score    Open Blockers    Days to Release    │
│      85%               2 ⚠️              5 days         │
├─────────────────────────────────────────────────────────┤
│  Test Progress          │  Bug Status                   │
│  ████████░░ 78%         │  Open: 12  Fixed: 45  Closed: 38│
├─────────────────────────────────────────────────────────┤
│  Risk Items (需要决策)                                   │
│  • [Blocker] Payment API 依赖未就绪 - Owner: John       │
│  • [High] 3 个 P1 Bug 未修复 - 影响核心流程              │
└─────────────────────────────────────────────────────────┘
```

#### 2.1.5 指标数据采集方案

##### Release Cycle Time 追踪

**采集方式**：QAHub 自主记录（手动状态更新）

由于 Jira Version 只有基础字段（Start Date、Release Date、Released），无法追踪状态流转时间。因此采用 QAHub 作为状态管理主体：

```
┌─────────────────────────────────────────────────────────────────┐
│  QAHub 作为状态管理主体，Jira 只同步任务数据                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   QAHub Release                    Jira Version                 │
│   ┌─────────────┐                  ┌─────────────┐              │
│   │ status      │ ◄── 手动更新 ──  │ name        │              │
│   │ draft_at    │                  │ start_date  │              │
│   │ dev_at      │   ── 同步任务 ─► │ release_date│              │
│   │ testing_at  │                  │ released    │              │
│   │ uat_at      │                  └─────────────┘              │
│   │ released_at │                                               │
│   └─────────────┘                                               │
│                                                                 │
│   Cycle Time = released_at - draft_at                           │
│   Time in Testing = uat_at - testing_at                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**操作流程**：
1. QA Lead 在 QAHub 上手动切换 Release 状态
2. 系统自动记录状态变更时间戳
3. 指标计算基于这些时间戳

**Release 数据模型扩展**：
```python
class Release:
    # 状态时间戳 - 用于 Cycle Time 计算
    status: str  # draft/in_progress/testing/uat/released/closed
    draft_at: datetime
    in_progress_at: datetime
    testing_at: datetime
    uat_at: datetime
    released_at: datetime
    closed_at: datetime

    # 计划 vs 实际 - 用于 On-Time Rate 计算
    planned_release_date: date
    actual_release_date: date

    # 回滚标记
    is_rolled_back: bool
```

##### Bug 逃逸率统计

**采集方式**：Jira 自定义字段（首选） + Label 标记（备选）

**方案一：Jira 自定义字段（推荐）**

在 Jira Bug Issue Type 中添加必填字段：

| 字段名 | 类型 | 选项 | 是否必填 |
|--------|------|------|----------|
| Found In Environment | 单选 | Dev, QA, UAT, Production | 是 |

```
JQL 查询示例:
- 总 Bug: fixVersion = "v2.1" AND type = Bug
- 逃逸 Bug: fixVersion = "v2.1" AND type = Bug
           AND "Found In Environment" in (UAT, Production)
- 逃逸率 = 逃逸 Bug 数 / 总 Bug 数
```

**方案二：Label 标记（备选）**

如无法修改 Jira 配置，使用 Label 标记：

| Label | 含义 |
|-------|------|
| found-in-dev | 开发阶段发现 |
| found-in-qa | QA 测试发现 |
| found-in-uat | UAT 验收发现（逃逸） |
| found-in-prod | 生产环境发现（逃逸） |

**Bug 数据模型**：
```python
class Bug:
    jira_key: str
    summary: str
    found_in_environment: str  # 从 Jira 自定义字段同步
    fix_version: str
    severity: str  # P0/P1/P2/P3
    status: str
    assignee: str
    created_at: datetime
    resolved_at: datetime
```

**指标计算逻辑**：
```python
def calculate_bug_metrics(release_id):
    bugs = get_bugs_by_release(release_id)

    total_bugs = len(bugs)
    escaped_bugs = len([b for b in bugs
                        if b.found_in_environment in ('UAT', 'Production')])

    escape_rate = (escaped_bugs / total_bugs * 100) if total_bugs > 0 else 0

    return {
        "total_bugs": total_bugs,
        "escaped_bugs": escaped_bugs,
        "escape_rate": f"{escape_rate:.1f}%"
    }
```

##### Jira 配置变更清单

| 配置项 | 类型 | 说明 | 优先级 |
|--------|------|------|--------|
| Found In Environment | 自定义字段 | Bug Issue Type 必填 | P0 |
| Root Cause | 自定义字段 | 可选，用于缺陷分析 | P2 |

---

### 2.2 Test Case Management（测试用例管理）

#### 2.2.1 核心功能
| 功能 | 描述 | 优先级 |
|------|------|--------|
| 用例库 | 按模块/功能组织的测试用例仓库 | P0 |
| 执行记录 | 记录每次执行的结果（Pass/Fail/Skip） | P0 |
| 覆盖率统计 | 按 Release/Component 统计覆盖率 | P1 |
| 自动化关联 | 关联自动化测试脚本和执行结果 | P1 |
| 缺陷关联 | 失败用例自动关联 Bug | P1 |

#### 2.2.2 数据模型

```
Test Suite (测试套件)
  └── Test Case (测试用例)
        ├── Steps (测试步骤)
        ├── Expected Results (预期结果)
        └── Executions (执行记录)
              ├── Status (Pass/Fail/Skip/Blocked)
              ├── Executor (执行人)
              ├── Duration (耗时)
              └── Linked Bugs (关联缺陷)
```

#### 2.2.3 Test Case Metrics（测试用例指标）

##### 执行进度指标

| 指标 | 定义 | 用途 |
|------|------|------|
| Test Execution Progress | 已执行 / 计划执行的用例数 | 整体进度可视化 |
| Test Pass Rate | Pass / (Pass + Fail) | 当前质量状态 |
| Test Fail Rate | Fail / 已执行用例数 | 问题严重程度 |
| Blocked Rate | Blocked / 计划执行用例数 | 环境/依赖阻塞程度 |
| Skip Rate | Skip / 计划执行用例数 | 用例有效性 |

##### 覆盖率指标

| 指标 | 定义 | 用途 |
|------|------|------|
| Requirement Coverage | 有用例覆盖的需求数 / 总需求数 | 需求测试完整性 |
| Component Coverage | 有用例覆盖的模块数 / 总模块数 | 功能覆盖广度 |
| Code Coverage | 自动化测试覆盖的代码行数比例 | 代码级测试深度 |
| Risk-Based Coverage | 高风险功能的用例覆盖率 | 关键路径保障 |

##### 自动化指标

| 指标 | 定义 | 目标值 |
|------|------|--------|
| Automation Rate | 自动化用例数 / 总用例数 | > 60% |
| Automation Pass Rate | 自动化用例通过率 | > 95% |
| Automation ROI | 自动化节省的人工时间 | 持续提升 |
| Flaky Test Rate | 不稳定用例数 / 自动化用例数 | < 5% |

##### 效率指标

| 指标 | 定义 | 用途 |
|------|------|------|
| Avg Execution Time | 平均每个用例执行耗时 | 效率基准 |
| Test Throughput | 每人每天执行的用例数 | 团队产能评估 |
| Defect Detection Rate | 发现的 Bug 数 / 执行的用例数 | 用例有效性 |
| Test Case Reuse Rate | 复用用例数 / 新建用例数 | 用例库成熟度 |

##### 质量指标

| 指标 | 定义 | 用途 |
|------|------|------|
| Test Case Effectiveness | 发现 Bug 的用例数 / 总用例数 | 用例设计质量 |
| Defect Leakage | 逃逸到后续阶段的缺陷数 | 测试有效性 |
| First Time Pass Rate | 首次执行即通过的用例比例 | 开发质量反映 |
| Regression Pass Rate | 回归测试通过率 | 版本稳定性 |

##### 测试看板 Dashboard

```
┌─────────────────────────────────────────────────────────────────┐
│  Test Execution Dashboard              [Release ▼] [Suite ▼]   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────┐ │
│  │  Total Cases │ │  Pass Rate   │ │  Blocked     │ │ Auto % │ │
│  │     220      │ │    92%       │ │    8 ⚠️      │ │  65%   │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────┘ │
│                                                                 │
├────────────────────────────────┬────────────────────────────────┤
│  Execution Status              │  Coverage by Component         │
│  ┌──────────────────────────┐  │  ┌────────────────────────────┐│
│  │ ██████████████░░░ 85%    │  │  │ Login      ████████ 100%  ││
│  │ Passed: 156              │  │  │ Payment    ██████░░  75%  ││
│  │ Failed: 12               │  │  │ Order      ███████░  88%  ││
│  │ Blocked: 8               │  │  │ Report     ████░░░░  50%  ││
│  │ Pending: 44              │  │  │ Settings   ██░░░░░░  25%  ││
│  └──────────────────────────┘  │  └────────────────────────────┘│
│                                │                                │
├────────────────────────────────┴────────────────────────────────┤
│  Failed Test Cases (需要关注)                                    │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ TC-001 | 支付超时测试      | Failed | Bug: JIRA-1234      │ │
│  │ TC-015 | 订单取消流程      | Failed | Bug: JIRA-1238      │ │
│  │ TC-089 | 退款异常处理      | Failed | 待创建 Bug          │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  Automation Trend (Last 6 Releases)                             │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │     ▲                                    ╭─── Auto Rate    │ │
│  │  80%│                              ╭────╯                  │ │
│  │     │                        ╭────╯                        │ │
│  │  60%│                  ╭────╯                              │ │
│  │     │            ╭────╯                                    │ │
│  │  40%│      ╭────╯                                          │ │
│  │     └──────────────────────────────────────────▶           │ │
│  │       v1.8   v1.9   v2.0   v2.1   v2.2   v2.3              │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

##### 数据模型扩展

```python
class TestCase:
    id: int
    title: str
    suite_id: int
    priority: str  # P0/P1/P2/P3
    type: str  # manual/automated
    automation_script_path: str  # 自动化脚本路径
    component: str  # 所属模块
    linked_requirements: List[str]  # 关联需求
    estimated_duration: int  # 预估执行时间（分钟）
    created_by: str
    created_at: datetime

class TestExecution:
    id: int
    test_case_id: int
    release_id: int
    status: str  # pass/fail/skip/blocked
    executor: str
    executed_at: datetime
    duration: int  # 实际执行时间（秒）
    linked_bugs: List[str]  # 关联 Bug
    notes: str  # 备注
    environment: str  # 执行环境
```

##### 指标计算逻辑

```python
def calculate_test_metrics(release_id):
    executions = get_executions_by_release(release_id)
    test_cases = get_test_cases_by_release(release_id)

    total = len(test_cases)
    executed = len([e for e in executions if e.status != 'pending'])
    passed = len([e for e in executions if e.status == 'pass'])
    failed = len([e for e in executions if e.status == 'fail'])
    blocked = len([e for e in executions if e.status == 'blocked'])

    automated = len([tc for tc in test_cases if tc.type == 'automated'])

    return {
        "execution_progress": f"{executed}/{total} ({executed/total*100:.0f}%)",
        "pass_rate": f"{passed/(passed+failed)*100:.1f}%" if (passed+failed) > 0 else "N/A",
        "blocked_count": blocked,
        "automation_rate": f"{automated/total*100:.1f}%" if total > 0 else "0%",
        "avg_duration": sum(e.duration for e in executions) / executed if executed > 0 else 0
    }
```

---

### 2.3 Environment Management（环境管理）

#### 2.3.1 核心功能

| 功能 | 描述 | 优先级 |
|------|------|--------|
| 环境列表 | 展示所有 QA/UAT/Prod 环境 | P0 |
| 状态监控 | 服务健康度、可用性检查 | P0 |
| 配置管理 | 数据库连接、Profile、依赖服务 | P1 |
| 告警通知 | 环境异常时自动告警 | P0 |
| 资源监控 | 磁盘空间、内存、CPU 使用率 | P1 |
| 构建版本 | 追踪各环境部署的 Build Number | P0 |

#### 2.3.2 监控指标

| 类别 | 指标 |
|------|------|
| 服务状态 | Running / Stopped / Error |
| 服务器信息 | IP、类型（Linux/Windows）、资源使用 |
| 应用信息 | Swagger URL、Log URL、Build Number |
| 依赖状态 | 数据库连接、外部 API、消息队列 |

#### 2.3.3 Environment Metrics（环境指标）

##### 可用性指标

| 指标 | 定义 | 目标值 |
|------|------|--------|
| Uptime | 环境可用时间 / 总时间 | > 99.5% |
| MTBF (Mean Time Between Failures) | 平均故障间隔时间 | 持续提升 |
| MTTR (Mean Time To Recovery) | 平均故障恢复时间 | < 30 分钟 |
| Availability Rate | 环境可用于测试的时间占比 | > 95% |

##### 健康度指标

| 指标 | 定义 | 告警阈值 |
|------|------|----------|
| Health Score | 综合健康评分（服务 + 依赖 + 资源） | < 80% 告警 |
| Service Status | 各服务运行状态 | 任一服务 Down = 红色 |
| Dependency Status | 依赖服务连通性（DB、MQ、API） | 任一断开 = 红色 |
| SSL Certificate Expiry | 证书剩余有效期 | < 30 天告警 |

##### 资源使用指标

| 指标 | 定义 | 告警阈值 |
|------|------|----------|
| CPU Usage | CPU 使用率 | > 80% 告警 |
| Memory Usage | 内存使用率 | > 85% 告警 |
| Disk Usage | 磁盘使用率 | > 90% 告警 |
| Network Latency | 网络延迟 | > 200ms 告警 |

##### 部署指标

| 指标 | 定义 | 用途 |
|------|------|------|
| Deployment Frequency | 每周/月部署次数 | 交付节奏 |
| Deployment Success Rate | 成功部署 / 总部署次数 | 部署质量 |
| Build Version Drift | 各环境版本差异 | 环境一致性 |
| Last Deployment Time | 最近一次部署时间 | 版本新鲜度 |

##### 问题追踪指标

| 指标 | 定义 | 用途 |
|------|------|------|
| Incident Count | 环境故障次数（按周/月） | 稳定性趋势 |
| Incident by Type | 按类型分类（服务、网络、资源、配置） | 问题根因分析 |
| Blocked Testing Hours | 因环境问题阻塞的测试时长 | 环境对测试的影响 |
| Environment-Related Bugs | 因环境问题导致的假 Bug 数 | 环境可靠性 |

##### 环境看板 Dashboard

```text
┌─────────────────────────────────────────────────────────────────────┐
│  Environment Dashboard                              [Refresh 🔄]    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐       │
│  │   QA-ENV-01     │ │   QA-ENV-02     │ │   UAT-ENV       │       │
│  │   🟢 Healthy    │ │   🟡 Warning    │ │   🟢 Healthy    │       │
│  │   v2.3.1-b456   │ │   v2.3.0-b421   │ │   v2.2.0-b398   │       │
│  │   CPU: 45%      │ │   CPU: 82% ⚠️   │ │   CPU: 38%      │       │
│  │   MEM: 62%      │ │   MEM: 71%      │ │   MEM: 55%      │       │
│  │   Disk: 58%     │ │   Disk: 88% ⚠️  │ │   Disk: 42%     │       │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘       │
│                                                                     │
├──────────────────────────────────┬──────────────────────────────────┤
│  Uptime (Last 30 Days)           │  Incidents This Week             │
│  ┌────────────────────────────┐  │  ┌────────────────────────────┐  │
│  │ QA-ENV-01  ████████████ 99.8%│ │  │ Total: 3                   │  │
│  │ QA-ENV-02  ██████████░░ 96.2%│ │  │ ├─ Service Down: 1         │  │
│  │ UAT-ENV    ████████████ 99.9%│ │  │ ├─ High CPU: 1             │  │
│  └────────────────────────────┘  │  │ └─ Disk Full: 1             │  │
│                                  │  └────────────────────────────┘  │
├──────────────────────────────────┴──────────────────────────────────┤
│  Dependency Status                                                  │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Service          QA-ENV-01    QA-ENV-02    UAT-ENV             │ │
│  │ PostgreSQL       🟢 OK        🟢 OK        🟢 OK               │ │
│  │ Redis            🟢 OK        🟢 OK        🟢 OK               │ │
│  │ RabbitMQ         🟢 OK        🔴 Down      🟢 OK               │ │
│  │ Payment API      🟢 OK        🟢 OK        🟡 Slow (180ms)     │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│  ⚠️ Active Alerts                                                   │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ 🔴 QA-ENV-02 | RabbitMQ Down | 15 min ago | @DevOps assigned  │ │
│  │ 🟡 QA-ENV-02 | CPU > 80%     | 1 hour ago | Auto-scaling...   │ │
│  │ 🟡 QA-ENV-02 | Disk > 85%    | 2 hours ago| Cleanup scheduled │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

##### 数据模型扩展

```python
class Environment:
    id: int
    name: str  # QA-ENV-01, UAT-ENV
    type: str  # qa/uat/staging/prod
    status: str  # healthy/warning/critical/offline
    health_score: int  # 0-100

    # 服务器信息
    server_ip: str
    os_type: str  # linux/windows
    cpu_usage: float
    memory_usage: float
    disk_usage: float

    # 应用信息
    build_number: str
    deployed_at: datetime
    swagger_url: str
    log_url: str

    # 监控配置
    check_interval: int  # 健康检查间隔（秒）
    alert_enabled: bool

class EnvironmentIncident:
    id: int
    environment_id: int
    type: str  # service_down/high_cpu/high_memory/disk_full/network/dependency
    severity: str  # critical/warning/info
    description: str
    started_at: datetime
    resolved_at: datetime
    resolution_notes: str
    blocked_hours: float  # 阻塞测试的时长

class DependencyHealth:
    id: int
    environment_id: int
    service_name: str  # PostgreSQL/Redis/RabbitMQ/External API
    status: str  # ok/slow/down
    latency_ms: int
    last_check_at: datetime
    error_message: str
```

##### 指标计算逻辑

```python
def calculate_environment_metrics(env_id, days=30):
    env = get_environment(env_id)
    incidents = get_incidents(env_id, days=days)
    checks = get_health_checks(env_id, days=days)

    # Uptime 计算
    total_minutes = days * 24 * 60
    down_minutes = sum(
        (i.resolved_at - i.started_at).total_seconds() / 60
        for i in incidents if i.severity == 'critical'
    )
    uptime = ((total_minutes - down_minutes) / total_minutes) * 100

    # MTTR 计算
    resolved_incidents = [i for i in incidents if i.resolved_at]
    mttr = sum(
        (i.resolved_at - i.started_at).total_seconds() / 60
        for i in resolved_incidents
    ) / len(resolved_incidents) if resolved_incidents else 0

    # 健康评分计算
    health_score = calculate_health_score(
        cpu=env.cpu_usage,
        memory=env.memory_usage,
        disk=env.disk_usage,
        dependencies=get_dependency_status(env_id)
    )

    # 阻塞时长
    blocked_hours = sum(i.blocked_hours for i in incidents)

    return {
        "uptime": f"{uptime:.2f}%",
        "mttr_minutes": round(mttr, 1),
        "health_score": health_score,
        "incident_count": len(incidents),
        "blocked_hours": blocked_hours
    }

def calculate_health_score(cpu, memory, disk, dependencies):
    """综合健康评分：100分制"""
    score = 100

    # 资源扣分
    if cpu > 80: score -= 15
    elif cpu > 60: score -= 5

    if memory > 85: score -= 15
    elif memory > 70: score -= 5

    if disk > 90: score -= 20
    elif disk > 80: score -= 10

    # 依赖扣分
    for dep in dependencies:
        if dep.status == 'down': score -= 25
        elif dep.status == 'slow': score -= 10

    return max(0, score)
```

##### 告警规则配置

| 告警级别 | 触发条件 | 通知方式 |
|----------|----------|----------|
| Critical | 服务 Down / 依赖断开 | 即时通知（邮件 + IM） |
| Warning | CPU > 80% / Memory > 85% / Disk > 90% | 5 分钟内通知 |
| Info | 版本不一致 / 证书即将过期 | 每日汇总 |

---

### 2.4 Dashboard & Reporting（仪表盘与报表）

#### 2.4.1 核心看板
| 看板 | 内容 |
|------|------|
| 团队概览 | 项目数、Release 数、Bug 数、测试进度 |
| Release 进度 | 各 Release 的完成率、剩余任务 |
| 质量指标 | Bug 趋势、缺陷密度、测试覆盖率 |
| 环境健康 | 各环境状态、告警历史 |

#### 2.4.2 报表类型
- Daily Report：每日自动发送
- Release Report：发布后生成总结报告
- Quality Report：周/月质量趋势分析

---

## 3. 技术架构

### 3.1 系统架构图
```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend                              │
│                   (React / Vue.js)                          │
└─────────────────────────┬───────────────────────────────────┘
                          │ REST API
┌─────────────────────────▼───────────────────────────────────┐
│                      Backend API                             │
│                  (Python FastAPI/Flask)                      │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Release  │  │ TestCase │  │   Env    │  │  Report  │    │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    Task Queue (Celery)                       │
│         ┌─────────────────────────────────────┐             │
│         │  Scheduler  │  Workers  │  Monitor  │             │
│         └─────────────────────────────────────┘             │
└─────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PostgreSQL  │  │    Redis     │  │   Metabase   │      │
│  │   (主数据库)  │  │  (缓存/队列) │  │    (BI)      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    Adapters (适配器)                         │
│  ┌──────┐ ┌──────┐ ┌───────┐ ┌────────┐ ┌────────┐        │
│  │ Jira │ │ Git  │ │uDeploy│ │Autosys │ │ Custom │        │
│  └──────┘ └──────┘ └───────┘ └────────┘ └────────┘        │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 技术选型
| 层级 | 技术 | 说明 |
|------|------|------|
| Frontend | React + TypeScript + Ant Design | 现代化 UI 框架 |
| Backend | Python + FastAPI | 高性能异步 API |
| Database | PostgreSQL | 结构化数据存储 |
| Cache | Redis | 缓存 + 消息队列 |
| Task Queue | Celery + Redis | 异步任务处理 |
| BI | Metabase | 数据可视化 |
| Container | Docker + Docker Compose | 容器化部署 |

---

## 4. 数据集成

### 4.1 Jira 集成
| 同步内容 | 频率 | 方式 |
|----------|------|------|
| Project/Version | 每日 | Scheduled Job |
| Issue/Bug | 每小时 | Scheduled Job |
| Issue 状态变更 | 实时 | Webhook |

### 4.2 API 接口规范
```
# Release API
GET    /api/v1/releases              # 获取 Release 列表
POST   /api/v1/releases              # 创建 Release
GET    /api/v1/releases/{id}         # 获取 Release 详情
PUT    /api/v1/releases/{id}         # 更新 Release
DELETE /api/v1/releases/{id}         # 删除 Release
POST   /api/v1/releases/{id}/sync    # 同步 Jira 数据

# Test Case API
GET    /api/v1/testcases             # 获取用例列表
POST   /api/v1/testcases             # 创建用例
POST   /api/v1/testcases/{id}/execute # 执行用例

# Environment API
GET    /api/v1/environments          # 获取环境列表
GET    /api/v1/environments/{id}/health # 健康检查
POST   /api/v1/environments/{id}/refresh # 刷新状态

# Dashboard API
GET    /api/v1/dashboard/overview    # 概览数据
GET    /api/v1/dashboard/metrics     # 指标数据
```

---

## 5. 用户角色与权限

| 角色 | 权限 |
|------|------|
| Admin | 全部权限，系统配置 |
| QA Lead | 创建/管理 Release，查看所有数据 |
| QA | 执行测试，记录结果，查看本团队数据 |
| Developer | 查看 Release 和 Bug 状态 |
| Viewer | 只读访问 Dashboard |

---

## 6. 非功能性需求

### 6.1 性能要求
- 页面加载时间 < 3 秒
- API 响应时间 < 500ms（95th percentile）
- 支持 100+ 并发用户

### 6.2 可用性要求
- 系统可用性 > 99.5%
- 数据同步延迟 < 5 分钟
- 定时任务成功率 > 99%

### 6.3 安全要求
- HTTPS 加密传输
- LDAP/SSO 集成
- 操作日志审计

---

## 7. 项目里程碑

| 阶段 | 内容 | 交付物 |
|------|------|--------|
| Phase 1 | 基础框架搭建 | 项目骨架、数据库设计、基础 API |
| Phase 2 | Release 管理 | Release CRUD、Jira 同步 |
| Phase 3 | 测试用例管理 | 用例库、执行记录 |
| Phase 4 | 环境管理 | 环境监控、告警通知 |
| Phase 5 | Dashboard | 数据可视化、报表 |
| Phase 6 | 优化上线 | 性能优化、文档、部署 |

---

## 8. 附录

### 8.1 术语表
| 术语 | 定义 |
|------|------|
| Release | 一次软件发布版本 |
| Component | Jira 中的组件，用于分类任务 |
| Test Suite | 测试套件，一组相关的测试用例 |
| Build Number | 软件构建版本号 |

### 8.2 参考文档
- Jira REST API 文档
- Metabase 集成指南
- Celery 最佳实践
