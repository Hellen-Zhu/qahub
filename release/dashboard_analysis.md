# Mondo Dashboard 模块分析

根据截图分析，Mondo 是一个 QA 测试管理平台，Dashboard 模块包含以下子页面。

## 页面布局概览

### 整体结构

- **顶部导航栏**: 包含平台Logo(Mondo)、搜索框、通知图标、用户头像
- **左侧边栏**: 垂直导航菜单，包含Dashboard及各子模块入口
- **主内容区**: 右侧大面积内容展示区域

### 左侧导航菜单结构

```
Dashboard (展开状态)
├── Release Test Note
├── Equities Overview
├── E2E Metrics
├── Project Metrics
├── Team Metrics
├── QA Self Check
├── Bug Analysis
├── Regression
└── QT Track
```

## Dashboard 子模块分析

| 模块 | 预期展示内容 |
|------|-------------|
| **Release Test Note** | 版本发布测试说明、测试范围、测试结论、风险点 |
| **Equities Overview** | 权益/资产相关测试概览（可能是金融领域业务） |
| **E2E Metrics** | 端到端测试指标：通过率、覆盖率、执行时长、失败趋势 |
| **Project Metrics** | 项目维度指标：用例数、缺陷密度、测试进度、需求覆盖 |
| **Team Metrics** | 团队绩效：人均用例执行量、缺陷发现率、工时统计 |
| **QA Self Check** | QA自检清单：测试完整性、文档规范、流程合规性 |
| **Bug Analysis** | 缺陷分析：分布(模块/严重级别)、趋势、根因分类、修复时效 |
| **Regression** | 回归测试：自动化覆盖率、回归用例执行状态、历史对比 |
| **QT Track** | 质量追踪：里程碑状态、阻塞问题、质量门禁通过情况 |

## 典型 Dashboard 首页建议展示

如果是 Dashboard 的汇总首页，通常需要：

1. **核心KPI卡片** - 测试通过率、缺陷数、自动化率
2. **趋势图** - 用例执行/缺陷数随时间变化
3. **项目健康度** - 各项目RAG状态（红黄绿）
4. **待办事项** - 阻塞问题、待修复缺陷
5. **快速入口** - 跳转到各子模块

## 各子模块详细设计建议

### Release Test Note

基于截图分析，Release Test Note 是一个综合性的版本测试报告模块，包含多个子标签页。

**URL**: `/dashboard/release-test-note`

#### 顶部标签页导航

| 标签页 | 说明 |
| --- | --- |
| **Epics** | Epic 级别的发布说明 |
| **Release Testing** | 版本测试概览 |
| **QA Bugs** | QA 发现的缺陷列表 |
| **Automation \| Services** | 服务层自动化测试 |
| **Automation \| Integration/E2E** | 端到端集成自动化测试 |
| **Automation\|RTH** | RTH 自动化测试 |
| **Automation \| Module** | 模块级自动化测试 |
| **Automation \| Failed Cases** | 自动化失败用例 |
| **DDL Review** | DDL 变更审查 |
| **QA-Additional-Epics** | QA 额外 Epic |
| **Links** | 相关链接 |

#### 通用筛选区域

- **Date 日期选择器** - 预设选项（如 This Week）
- **Project 下拉框** - 项目筛选
- **Search 搜索框** - 关键词搜索（部分标签页）

---

#### 标签页1: Epics

**页面布局**

| 区域 | 组件 | 说明 |
| --- | --- | --- |
| 左侧主区域 | Release Note \| Epics | Epic 列表卡片 |
| 右上区域 | Release Note \| Epics - By Projects | 按项目分组的 Epic |
| 右下区域 | Release Note \| Epics - Status | Epic 状态分布 |

---

#### 标签页2: Automation | Integration/E2E

**左侧表格 - Auto | E2E Automation**

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| projectName | 项目名称（蓝色链接） | ELITE-TRS、Taurus |
| Runs | 运行次数 | 7、15 |
| Pass | 通过数 | 182、2,728 |
| All | 总数 | 264、3,869 |
| Pass Rate | 通过率（颜色编码） | 68.94%（黄色）、70.51%（黄绿色） |

**右侧表格 - Auto | E2E Run Details**

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| projectName | 项目名称（蓝色链接） | Taurus、ELITE-TRS |
| suite | 测试套件 | ui-uat-tests、SmokeTests.test.ts、pricingOverride |
| build | 构建版本 | master-358-be3e759、master-185-b83e31a |
| region | 区域 | GLOBAL、NAM、APAC |
| env | 环境 | UAT |
| Pass | 通过数 | 386、19、103 |
| All | 总数 | 503、19、310 |
| Pass Rate | 通过率（颜色编码） | 76.74%（绿色）、100%（深绿）、33.23%（红色）、0%（红色） |
| run_id | 运行详情链接 | Details |
| lastUpdate | 最后更新时间 | 2025-7-18, 03:06:55 |

**Pass Rate 颜色编码规则**

| 范围 | 颜色 |
| --- | --- |
| 90-100% | 深绿色 |
| 70-89% | 浅绿色 |
| 50-69% | 黄色 |
| 30-49% | 橙色 |
| 0-29% | 红色 |

---

#### 标签页3: Automation | Module

**左侧 KPI 卡片（4个模块）**

| 模块 | 通过率 | 时间范围 | 趋势 |
| --- | --- | --- | --- |
| **Lifecycle** | 92.12% | Jun 1-7, 2025 | ↓ 6.89% vs. previous week |
| **Corporate Action** | 97.92% | Jun 1-7, 2025 | ↑ 14.48% vs. previous week |
| **Trade Capture** | 89.89% | Jul 13-19, 2025 | ↓ 8.51% vs. previous week |
| **Infra** | 92.52% | Jun 1-7, 2025 | ↑ 5.79% vs. previous week |

**卡片显示元素**

- 模块名称（标题）
- 通过率百分比（大字体）
- 时间范围
- 与上周对比趋势（绿色上升箭头/红色下降箭头 + 百分比）

**右侧趋势图 - Module | Automation Trend**

- **图表类型**: 多折线图
- **图例**: LIFECYCLE（粉色）、CORPORATEACTION（蓝色）、TRADECAPTURE（绿色）、INFRA（橙色）
- **X轴**: 时间（January 2024 - July 2025）
- **Y轴**: PassRate（0% - 100%）
- **用途**: 追踪各模块自动化测试通过率的长期趋势

---

#### 标签页4: Automation | Failed Cases

**筛选区域**

- **Project 下拉框** - 项目筛选
- **Search Auto 搜索框** - 搜索自动化用例

**左侧表格 - Auto | Failed Cases - Suite**

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| suite | 测试套件名称（蓝色链接） | Elite Inter Region Regression、Elite BTB Regression、Elite CPB Regression、Elite Internal Regression、Elite Normal Regression |
| build | 构建版本（蓝色链接） | master-185-b83e31a |

**右侧表格 - Auto | Failed Cases**

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| projectName | 项目名称（蓝色链接） | ELITE-TRS |
| Release | 版本标识 | -ELITE |
| env | 环境 | APAC-UAT |
| suite | 测试套件（蓝色链接） | Elite Inter Region Regression |
| build | 构建版本 | master-185-b83e31a |
| jira | JIRA 工单号 | C168462-101904、C168462-101905 |
| Test Name | 测试用例名称 | verify able to amend inter region expiry trade triggers HBO |
| Duration | 执行时长 | 00:00:00 |

**表格功能**

- 分页显示（Rows 1-10 of 18）
- 列标题可点击排序
- 支持点击 suite/build 查看详情

### E2E Metrics

基于截图分析，E2E Metrics 页面包含以下组件：

#### 1. 顶部筛选区域
- **日期范围选择器** - 支持预设（如 Last 7 days）和自定义日期范围
- **Environment 下拉框** - 环境筛选（如 dev/staging/prod）
- **刷新按钮** - 手动刷新数据

#### 2. 核心 KPI 卡片（4个）
| 指标 | 说明 | 示例值 |
|------|------|--------|
| Total Runs | 总运行次数 | 1,247 |
| Pass Rate | 通过率（含趋势箭头） | 94.2% ↑ |
| Avg Duration | 平均执行时长（含变化百分比） | 12.5m (+8%) |
| Flaky Tests | 不稳定测试数量 | 23 |

#### 3. Pass Rate Trend（通过率趋势图）
- **图表类型**: 折线图
- **X轴**: 日期（按天展示，如 Mon-Sun）
- **Y轴**: 通过率百分比
- **用途**: 展示一段时间内通过率的变化趋势

#### 4. Test Results Distribution（测试结果分布）
- **图表类型**: 环形图/饼图
- **分类**: Passed（通过）、Failed（失败）、Skipped（跳过）
- **示例**: 94% / 4% / 2%

#### 5. Execution Time by Suite（按套件执行时间）
- **图表类型**: 水平柱状图
- **内容**: 各测试套件的执行耗时对比
- **示例套件**: Checkout Flow, User Auth, Payment, Search, Cart Operations

#### 6. Top Failing Tests（失败率最高的测试）
- **展示形式**: 表格
- **列字段**:
  - Test Name（测试名称）
  - Suite（所属套件）
  - Failure Rate（失败率）
  - Last Run（最后运行时间）

#### 7. Recent Runs（最近运行记录）
- **展示形式**: 表格
- **列字段**:
  - Run ID（运行ID）
  - Trigger（触发方式，如 manual/scheduled/CI）
  - Status（状态，通过/失败）
  - Duration（耗时）
  - Time（运行时间）

### Project Metrics
- 项目卡片墙（显示各项目关键指标）
- 用例执行进度条
- 缺陷密度柱状图
- 需求-用例追溯矩阵

### Team Metrics
- 成员工作量排行
- 团队效率趋势图
- 缺陷发现贡献占比
- 工时分布图

### Bug Analysis

基于截图分析，Bug Analysis 模块包含以下6个主要视图/页面：

#### 页面1: Overview（概览页）

**顶部筛选区域**

- **日期范围选择器** - 支持预设和自定义日期范围
- **Project 下拉框** - 项目筛选
- **Priority 下拉框** - 优先级筛选（Critical/High/Medium/Low）
- **Status 下拉框** - 状态筛选（Open/In Progress/Resolved/Closed）

**KPI 卡片（4个）**

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Bugs | 总缺陷数 | 342 |
| Open Bugs | 未解决缺陷数（含趋势） | 89 ↓ |
| Avg Resolution Time | 平均解决时长 | 3.2 days |
| Critical Bugs | 严重缺陷数 | 12 |

#### 页面2: Trends（趋势分析）

**Bug Trend Chart（缺陷趋势图）**

- **图表类型**: 堆叠面积图/折线图
- **数据系列**: New（新增）、Resolved（已解决）、Open（未解决）
- **X轴**: 时间（按周/月）
- **Y轴**: 缺陷数量

**Bug Distribution by Severity（按严重级别分布）**

- **图表类型**: 环形图
- **分类**: Critical、High、Medium、Low
- **显示**: 各级别数量和占比

**Bug Distribution by Module（按模块分布）**

- **图表类型**: 水平柱状图
- **内容**: 各功能模块的缺陷数量对比

#### 页面3: Bug List（缺陷列表）

**表格字段**

| 列名 | 说明 |
| --- | --- |
| Bug ID | 缺陷编号（可点击跳转详情） |
| Title | 缺陷标题 |
| Priority | 优先级（带颜色标签） |
| Status | 状态（带颜色标签） |
| Assignee | 负责人（头像+姓名） |
| Module | 所属模块 |
| Created | 创建时间 |
| Updated | 最后更新时间 |

**表格功能**

- 分页器
- 每页条数选择
- 排序功能
- 搜索框
- 批量操作按钮

#### 页面4: Bug Detail（缺陷详情）

**详情页布局**

- **左侧主区域**:
  - Bug ID 和标题
  - 描述（Description）
  - 复现步骤（Steps to Reproduce）
  - 期望结果（Expected Result）
  - 实际结果（Actual Result）
  - 附件/截图（Attachments）
  - 评论区（Comments）

- **右侧信息栏**:
  - Status（状态）
  - Priority（优先级）
  - Assignee（负责人）
  - Reporter（报告人）
  - Module（模块）
  - Environment（环境）
  - Created Date（创建日期）
  - Due Date（截止日期）
  - Tags（标签）

#### 页面5: Root Cause Analysis（根因分析）

**Root Cause Distribution（根因分布图）**

- **图表类型**: 饼图/环形图
- **分类示例**: Code Defect、Design Issue、Requirement Gap、Environment、Configuration、Third Party

**Root Cause by Module（各模块根因统计）**

- **图表类型**: 堆叠柱状图
- **X轴**: 模块名称
- **Y轴**: 缺陷数量
- **堆叠维度**: 根因类型

**Root Cause Table（根因统计表）**

| 列名 | 说明 |
| --- | --- |
| Root Cause | 根因类型 |
| Count | 数量 |
| Percentage | 占比 |
| Trend | 趋势（对比上期） |

#### 页面6: Resolution Metrics（修复时效分析）

**Resolution Time Trend（解决时长趋势）**

- **图表类型**: 折线图
- **X轴**: 时间
- **Y轴**: 平均解决时长（天/小时）

**Resolution Time by Priority（按优先级解决时长）**

- **图表类型**: 柱状图
- **分组**: Critical、High、Medium、Low
- **指标**: 平均解决时长

**Resolution Time by Assignee（按负责人解决时长）**

- **图表类型**: 水平柱状图
- **排序**: 按解决时长排序
- **显示**: 负责人头像、姓名、平均时长、处理数量

**SLA Compliance（SLA达标率）**

- **图表类型**: 仪表盘/进度环
- **指标**: SLA达标百分比
- **明细表**: 各优先级SLA达标情况

### Regression

基于回归测试管理需求，Regression 模块包含以下4个主要视图/页面：

#### 页面1: Overview（概览页）

**顶部筛选区域**

- **Project 下拉框** - 项目筛选
- **Release 下拉框** - 版本筛选
- **Environment 下拉框** - 环境筛选（dev/staging/prod）
- **Date Range 日期选择器** - 时间范围筛选

**KPI 卡片（4个）**

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Test Cases | 回归用例总数 | 1,256 |
| Pass Rate | 通过率（含趋势箭头） | 96.8% ↑ |
| Automation Rate | 自动化覆盖率 | 78.5% |
| Failed Cases | 失败用例数 | 40 |

**Automation Coverage（自动化覆盖率仪表盘）**

- **图表类型**: 仪表盘/进度环
- **指标**: 自动化覆盖百分比
- **分类显示**: Automated（已自动化）、Manual（手动）、Pending（待自动化）

**Pass Rate Trend（通过率趋势图）**

- **图表类型**: 折线图
- **X轴**: 版本/时间
- **Y轴**: 通过率百分比
- **用途**: 展示历史版本回归测试通过率变化

#### 页面2: Test Execution（测试执行）

**Regression Test Results（回归测试结果分布）**

- **图表类型**: 环形图/饼图
- **分类**: Passed（通过）、Failed（失败）、Skipped（跳过）、Blocked（阻塞）
- **显示**: 各状态数量和占比

**Test Execution by Module（按模块执行情况）**

- **图表类型**: 堆叠柱状图
- **X轴**: 模块名称
- **Y轴**: 用例数量
- **堆叠维度**: Passed/Failed/Skipped

**Test Case List（用例列表）**

| 列名 | 说明 |
| --- | --- |
| Case ID | 用例编号（可点击跳转详情） |
| Case Name | 用例名称 |
| Module | 所属模块 |
| Priority | 优先级（P0/P1/P2/P3） |
| Type | 类型（Auto/Manual） |
| Status | 执行状态（带颜色标签） |
| Last Run | 最后执行时间 |
| Duration | 执行耗时 |
| Actions | 操作按钮（查看详情/重新执行） |

**表格功能**

- 分页器
- 每页条数选择
- 排序功能
- 搜索框
- 状态筛选标签页（All/Passed/Failed/Skipped）

#### 页面3: Failure Analysis（失败分析）

**Top Failed Tests（失败率最高的测试）**

- **展示形式**: 表格
- **列字段**:
  - Test Name（测试名称）
  - Module（所属模块）
  - Failure Count（失败次数）
  - Failure Rate（失败率）
  - Last Failure（最后失败时间）
  - Root Cause（根因分类）

**Failure Trend（失败趋势图）**

- **图表类型**: 折线图
- **X轴**: 时间/版本
- **Y轴**: 失败用例数
- **用途**: 追踪失败用例数量变化

**Failure by Category（按类别失败分布）**

- **图表类型**: 饼图/环形图
- **分类示例**: Code Bug、Environment Issue、Data Issue、Flaky Test、Configuration

**Failed Test Detail（失败用例详情）**

点击失败用例可查看：

- **Test Case Info** - 用例基本信息
- **Error Message** - 错误信息
- **Stack Trace** - 堆栈跟踪
- **Screenshots** - 失败截图
- **Execution Log** - 执行日志
- **History** - 历史执行记录
- **Related Bugs** - 关联缺陷

#### 页面4: Version Comparison（版本对比）

**Release Comparison Table（版本对比表格）**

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

**Pass Rate Comparison（通过率对比）**

- **图表类型**: 柱状图
- **X轴**: 版本号
- **Y轴**: 通过率
- **用途**: 直观对比各版本回归测试质量

**Regression Issues（回归问题列表）**

- **展示形式**: 表格
- **内容**: 本版本相比上一版本新增的失败用例
- **字段**: Case ID、Case Name、Previous Status、Current Status、Introduced In

**Trend Analysis（趋势分析）**

- **图表类型**: 多折线图
- **数据系列**: Total Cases、Passed、Failed、Automation Rate
- **X轴**: 版本/时间
- **用途**: 长期质量趋势追踪

#### 通用功能

**导出功能**

- Export to Excel - 导出用例列表
- Export Report - 导出回归测试报告（PDF）
- Share Link - 生成分享链接

**通知设置**

- Failure Alert - 失败告警通知
- Daily Summary - 每日汇总邮件
- Threshold Alert - 阈值告警（通过率低于设定值）

### QA Self Check

基于截图分析，QA Self Check 模块包含以下组件：

#### 1. 顶部筛选区域

- **Project 下拉框** - 项目筛选
- **Release 下拉框** - 版本筛选
- **Status 下拉框** - 状态筛选（All/Pending/Completed/Failed）
- **Search 搜索框** - 搜索检查项

#### 2. 进度概览卡片

| 指标 | 说明 | 示例值 |
| --- | --- | --- |
| Total Items | 总检查项数 | 45 |
| Completed | 已完成项数 | 38 |
| Pending | 待检查项数 | 5 |
| Failed | 未通过项数 | 2 |
| Completion Rate | 完成率（进度环） | 84.4% |

#### 3. 检查项分类

检查项按类别分组展示：

| 类别 | 说明 |
| --- | --- |
| Test Coverage | 测试覆盖率检查（用例覆盖、代码覆盖） |
| Documentation | 文档完整性检查（测试计划、测试报告） |
| Environment | 环境准备检查（测试环境、数据准备） |
| Regression | 回归测试检查（自动化执行、结果验证） |
| Performance | 性能测试检查（基准测试、压力测试） |
| Security | 安全测试检查（漏洞扫描、权限验证） |

#### 4. 检查项列表

**表格字段**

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

#### 5. 检查项详情弹窗

点击检查项可展开详情：

- **Check Item Name** - 检查项名称
- **Description** - 详细描述
- **Acceptance Criteria** - 验收标准
- **Evidence Upload** - 证据上传区域
- **Comments** - 评论/备注
- **History Log** - 操作历史记录

#### 6. 批量操作

- **Mark as Completed** - 批量标记完成
- **Assign To** - 批量分配负责人
- **Export** - 导出检查清单（Excel/PDF）
- **Generate Report** - 生成自检报告

#### 7. 历史记录视图

- **Release History** - 按版本查看历史自检记录
- **Comparison** - 版本间自检结果对比
- **Trend Chart** - 自检完成率趋势图

### QT Track

- 里程碑时间线
- 质量门禁状态指示灯
- 阻塞问题看板
- 风险预警列表

---

## Release 模块分析

Release 是独立于 Dashboard 的版本发布管理模块，包含以下页面：

### Release Entry（发布记录列表）

基于截图分析，Release Entry 页面用于管理所有版本发布记录。

**URL**: `/release/`

#### 1. 页面头部

- **页面标题**: Release entry | 9048 Records（显示总记录数）
- **顶部导航**: Release、Automation 标签切换
- **用户信息**: Demo 用户标识

#### 2. 搜索与筛选

- **搜索框**: 支持多字段搜索（name, release_date, version_id, project_name, QA, version_id, status, tag）
- **Add Filter 按钮**: 添加筛选条件

#### 3. 发布记录表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| Project Name | 项目名称 | Central Risk Inventory Optimization |
| Projectkey | 项目标识 | C168756-NAM、C168756-EMEA、C168756-APAC |
| Name | 版本名称 | 10.8.0-n、10.4.3-e、UAT Stability |
| Version Id | 版本ID | 381985、392311、395815 |
| Start Date | 开始日期（可点击，蓝色链接） | 2025-03-06、2025-04-10 |
| Release Date | 发布日期（可点击，蓝色链接） | 2026-03-06、2025-12-31 |
| QA | QA负责人标识 | sx46796、rs69842、ar60786 |
| Status | 状态 | InProgress |
| Tag | 标签 | UAT Stability、Empty（红色显示） |
| Actions | 操作按钮组 | 编辑、删除、复制、查看（4个图标按钮） |

#### 4. 表格特性

- 列标题可点击排序（蓝色下划线标识）
- 支持批量选择操作
- 日期字段为可点击链接
- Empty 标签以红色突出显示

### Release Data（发布数据汇总）

基于截图分析，Release Data 页面用于展示版本发布的测试数据汇总。

**URL**: `/releasedata/`

#### 1. 页面头部

- **页面标题**: Release data | 9097 Records（显示总记录数）
- **顶部导航**: Release、Automation 标签切换

#### 2. 搜索区域

- **搜索框**: 支持按 name, version_id, RAG 搜索

#### 3. 发布数据表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Name | 版本名称 | 20201017_CyberArk Release、gemfire pp Phase1 |
| RAG | 状态标识（Red/Amber/Green） | G（绿色表示正常） |
| All Jira | 关联的 JIRA 总数 | 6、37、14 |
| QA Bug | QA 发现的缺陷数 | 0、27、12 |
| New TC | 新增测试用例数 | 11、85、0 |
| Drops | 放弃/删除数 | 1、61、204 |
| Dev Complete | 开发完成数 | 6、37、14 |
| Qa Complete | QA 完成数 | 6、37、14 |
| Functional | 功能测试用例数 | 11、0、0 |
| Regression | 回归测试用例数 | 61、217、198 |
| Progress | 进度 | 1.0（表示100%） |
| Auto | 自动化用例数 | 44、89、70 |
| Lastupdate | 最后更新时间 | 2021-01-08 09:01:54 |
| Actions | 操作按钮 | 编辑图标 |

#### 4. 数据说明

- **RAG 状态**: 使用红绿灯机制（Red/Amber/Green）标识版本健康度
- **Progress**: 数值 1.0 表示 100% 完成
- **时间格式**: YYYY-MM-DD HH:MM:SS

#### 5. 表格特性

- 列标题可点击排序（蓝色下划线标识）
- 紧凑的数据展示布局
- 单行操作按钮

---

## Report 模块分析

Report 是独立的报告管理模块，用于配置和管理自动化报告的生成与发送。

### Report List（报告列表）

基于截图分析，Report 页面用于管理所有报告配置。

**URL**: `/report/`

#### 1. 页面头部

- **页面标题**: Report | 206 Records（显示总记录数）
- **顶部导航**: Release、Automation 标签切换
- **Create 按钮**: 右上角蓝色按钮，用于创建新报告

#### 2. 搜索区域

- **搜索框**: 支持按 id, reportName, email_title, team, jira_filter, projectKey, tag, email_from 多字段搜索

#### 3. 报告配置表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| Id | 报告ID | 264、141、2、278 |
| ReportName | 报告名称（蓝色链接，可点击） | CitiBLOC、COBRA APAC、COMET EMEA、Margin Calc |
| Jira Filter | JIRA过滤器ID | 527536、256070、215193 |
| Email From | 发件人邮箱 | sk93731@citi.com、maria.mukhina@citi.com |
| Team | 团队名称 | MO-QA、COBRA-APAC、COMET EMEA、IOI & Crossing QA |
| Tag | 标签 | Market Making、Brexit（部分为空） |
| ProjectKey | 项目标识 | C155399M- CitiBLOC、C163659-COBRA-APAC |
| Schedule Enable | 定时任务启用状态 | 绿色勾（启用）/ 红色横线（禁用） |
| Email Enable | 邮件通知启用状态 | 绿色勾（启用）/ 红色横线（禁用） |
| Actions | 操作按钮组 | 编辑、删除、复制、发送（4个蓝色图标按钮） |

#### 4. 表格特性

- ReportName 为蓝色可点击链接，点击可查看/编辑报告详情
- Schedule Enable 和 Email Enable 使用绿色勾/红色横线直观显示状态
- 操作按钮组包含4个功能图标：
  - 编辑（铅笔图标）
  - 删除（垃圾桶图标）
  - 复制（复制图标）
  - 发送/查看（箭头图标）

#### 5. 报告功能说明

| 功能 | 说明 |
| --- | --- |
| **JIRA 集成** | 通过 Jira Filter ID 关联 JIRA 数据源 |
| **定时发送** | Schedule Enable 控制是否定时自动生成报告 |
| **邮件通知** | Email Enable 控制是否自动发送邮件 |
| **团队归属** | 报告按 Team 分类，便于管理和权限控制 |
| **项目关联** | 通过 ProjectKey 关联到具体项目 |

#### 6. 典型使用场景

- **日报/周报自动生成**: 配置 JIRA Filter 抓取数据，定时生成测试报告
- **项目状态汇报**: 按项目配置报告模板，自动汇总测试进度
- **团队邮件通知**: 将报告自动发送给相关团队成员

---

## Project 模块分析

Project 是项目管理模块，用于管理平台中的所有项目及其基本信息配置。

### Project List（项目列表）

基于截图分析，Project 页面用于管理所有项目配置。

**URL**: `/project/`

#### 1. 页面头部

- **页面标题**: Project | 162 Records（显示总记录数）
- **顶部导航**: Release、Automation 标签切换
- **Add Filter 按钮**: 添加筛选条件
- **Create 按钮**: 右上角蓝色按钮，用于创建新项目

#### 2. 搜索区域

- **搜索框**: 支持按 projectName, business, Sub-LOB, projectKey, QA Lead, CSI, team 多字段搜索

#### 3. 项目配置表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| Projectname | 项目名称（蓝色链接，可点击） | AEE/FS NAM、AnalyticLens、Area51、ARESNAM |
| Business | 业务线 | Cash、Others、Derivatives |
| Sub-LOB | 子业务线 | IOI、DataFabric、Risk、HT、PostTrade、Equities、OneConnect、MO、MAG/PreTrade |
| Team | 团队名称 | IOI & Crossing QA、AnalyticLens、Risk、ARES NAM、TradeManagement、Global Caerus、MO-QA |
| Projectkey | 项目标识 | C35318、C170662、C165550、C35151-ARESNAM |
| QA Lead | QA负责人 | Rao, Ganesh、DM33928、Dev Tested、Mishra, Pranjal |
| CSI | CSI编号 | 170662、165550、174813、175934 |
| Description | 项目描述 | ARES NAM Principal Trading、Global Risk Engine、CB2 EMEA QA、Middle office BOW report |
| Qa Coverage | QA覆盖状态 | 绿色勾（已覆盖）/ 红色横线（未覆盖） |
| Actions | 操作按钮组 | 编辑、删除（2个蓝色图标按钮） |

#### 4. 业务线分类

| Business | 说明 |
| --- | --- |
| **Cash** | 现金业务 |
| **Derivatives** | 衍生品业务 |
| **Others** | 其他业务 |

#### 5. 子业务线（Sub-LOB）分类

| Sub-LOB | 说明 |
| --- | --- |
| **IOI** | Indication of Interest（意向指示） |
| **DataFabric** | 数据平台 |
| **Risk** | 风险管理 |
| **HT** | High Touch（高接触交易） |
| **PostTrade** | 交易后处理 |
| **Equities** | 权益类产品 |
| **OneConnect** | 连接服务 |
| **MO** | Middle Office（中台） |
| **MAG/PreTrade** | 交易前管理 |

#### 6. 表格特性

- Projectname 为蓝色可点击链接，点击可查看/编辑项目详情
- QA Coverage 使用绿色勾/红色横线直观显示覆盖状态
- 支持列标题点击排序
- 操作按钮组包含2个功能图标：
  - 编辑（铅笔图标）
  - 删除（垃圾桶图标）

#### 7. 项目与其他模块关联

| 关联模块 | 说明 |
| --- | --- |
| **Release** | 项目关联版本发布记录 |
| **Report** | 项目关联报告配置 |
| **Dashboard** | 项目数据汇总到 Dashboard 各指标页面 |
| **Team** | 项目归属特定团队管理 |

---

## Config 模块分析

Config 是系统配置模块，用于管理平台的基础配置数据，包括 QA 团队成员、系统参数等。

### QA Team（QA团队管理）

基于截图分析，QA Team 页面用于管理所有 QA 团队成员信息。

**URL**: `/qateam/`

#### 1. 页面头部

- **页面标题**: Qa team | 46 Records（显示总记录数）
- **顶部导航**: Release、Automation 标签切换
- **Add Filter 按钮**: 添加筛选条件
- **Create 按钮**: 右上角蓝色按钮，用于添加新成员

#### 2. 搜索区域

- **搜索框**: 支持按 SOEID, full_name, display_name, projectKey, team 多字段搜索

#### 3. 团队成员表格

| 列名 | 说明 | 示例值 |
| --- | --- | --- |
| Checkbox | 勾选框（批量操作） | - |
| SOEID | 员工ID（系统唯一标识） | al74808、hl03424、my00860、bl42572 |
| Full Name | 员工全名 | Lines, Al、Liu, Huali、Yu, Minxia、Li Bowei |
| Display Name | 显示名称（蓝色链接，可点击） | Al Lines、Micky、Michelle、Bovey、Dasha |
| Team | 所属团队 | EqD、Equity-Data、PreTrade、Risk |
| Projectkey | 关联项目标识 | Empty（红色，表示未关联项目） |
| Available | 可用状态 | 绿色勾（可用）/ 红色横线（不可用） |
| Actions | 操作按钮组 | 编辑、删除（2个蓝色图标按钮） |

#### 4. 团队分类

| Team | 说明 |
| --- | --- |
| **EqD** | Equity Derivatives（权益衍生品） |
| **Equity-Data** | 权益数据团队 |
| **PreTrade** | 交易前处理团队 |
| **Risk** | 风险管理团队 |

#### 5. 表格特性

- Display Name 为蓝色可点击链接，点击可查看/编辑成员详情
- Projectkey 显示 "Empty"（红色）表示该成员未关联到具体项目
- Available 使用绿色勾/红色横线直观显示成员可用状态
- 支持列标题点击排序
- 操作按钮组包含2个功能图标：
  - 编辑（铅笔图标）
  - 删除（垃圾桶图标）

#### 6. 成员状态说明

| 状态 | 图标 | 说明 |
| --- | --- | --- |
| **Available** | 绿色勾 | 成员当前可用，可分配任务 |
| **Unavailable** | 红色横线 | 成员当前不可用（休假、离职等） |

#### 7. 与其他模块关联

| 关联模块 | 说明 |
| --- | --- |
| **Project** | 成员可关联到具体项目 |
| **Release** | 成员作为 QA 负责人关联到版本发布 |
| **Report** | 成员邮箱用于报告发送 |
| **Dashboard Team Metrics** | 成员数据汇总到团队指标页面 |
