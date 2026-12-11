# 原版 ARTEX 功能与多租版 ARTEX 改造评估

以下依据原版 ARTEX 的 `5967e8f0`。评估覆盖 29 个页面、8 个程序入口、浏览器扩展和 40 组在源码中登记的后台接口。表清单逐项核对 74 张 PostgreSQL 表和 9 张 SQLite 表。从空库部署多租版 ARTEX，下面的可交付功能在同一次发布中验收。 [改造与部署方案](cloud-multitenancy-plan.zh-CN.md) · [数据库表核查清单](cloud-multitenancy-table-inventory.zh-CN.md)

多租版 ARTEX 的实现设计涵盖企业身份、应用资料、人工评审、团队协作、内部通知、全局规则和审计。自主渗透执行、自动复测、模型与工具编排以及流量操作属于功能和隔离风险评估。对这些部分核对原版 ARTEX 用途和权限边界，部署验收检查管理入口无法调起执行。

## 页面与后台功能

| 功能 | 原版 ARTEX 有哪些操作 | 多租版 ARTEX 的改造或评估结论 | 核查入口 |
| --- | --- | --- | --- |
| 企业登录与工作入口 | 企业登录、账号初始化、首页。 | 员工通过企业 SSO 登录，后台用 IAM 权限给出公司和应用列表。初始平台管理员从企业权限取得身份。退出、停用和撤销单个应用权限都可验收。 | [登录](../web/src/app/(auth)/login/page.tsx) · [初始化](../web/src/app/(auth)/setup/page.tsx) · [首页](../web/src/app/(external)/page.tsx) · [会话和权限](../server/auth.go#L739) |
| 公司、应用和资产目录 | 公司选择、公司与资产列表、资产查看及外部目录同步。 | 公司与应用分别登记。列表、搜索、保存、去重按应用范围查。允许登记企业已批准的资产清单，记录数据来源和应用归属。外部工具连接带来的授权范围问题列入安全评估。 | [资产](../web/src/app/(main)/function/assets/page.tsx) · [同步](../web/src/app/(main)/function/sync/page.tsx) · [公司选择](../web/src/stores/company/company-store.ts#L7) · [外部资产来源](../server/sync_scopesentry.go#L209) |
| 评估记录、分类、模板和关系 | 任务列表、详情、分类、模板、任务关系和运行状态。 | 评估资料用新库中的同名原表保存。分类、文字模板、记录引用、草稿、评审和归档均可在当前应用内处理。可审核运行过程里有哪些数据和权限，启动自动任务的功能列入安全评估。 | [任务列表](../web/src/app/(main)/function/tasks/page.tsx) · [任务详情](../web/src/app/(main)/function/tasks/detail/page.tsx) · [原版表](../db/schema.sql#L528) |
| 发现、人工复核和覆盖 | 发现列表、详情、状态、复测历史、覆盖记录以及导出。 | 保留发现的查看、编辑、筛选和报告导出。复核人录入结论并登记经审核的证明材料。人工填写覆盖说明，保存改动历史。真实目标复测和由服务驱动的验证属于安全评估范围。 | [发现列表](../web/src/app/(main)/function/findings/page.tsx) · [发现详情](../web/src/app/(main)/function/findings/detail/page.tsx) · [发现表](../db/schema.sql#L1221) · [覆盖记录](../db/schema.sql#L1629) · [报告生成](../report/report.go#L79) |
| 工作区、附件与归档 | 工作区文件、任务归档及流量证据相关的正文和附件。 | 在多租版 ARTEX 新建附件，按公司、应用和记录保存归属与文件版本。文字和经审核材料可查看或下载。保留记录归档和本部署的新备份恢复。原版 ARTEX 的工作目录、运行归档包和采集链路纳入安全评估。 | [工作区](../web/src/app/(main)/function/workspace/page.tsx) · [归档表](../db/schema.sql#L617) · [证据关联](../db/schema.sql#L1302) · [归档与文件存储](../docs/task-archive-storage.md#L108) |
| 讨论、问答和整改经验 | 聊天、任务中涉及的问题和答复、经验条目和佐证。 | 在已授权应用里讨论评估记录、提问和答复。整改经验由员工编写，关联获准的发现或附件，保留人工引用。由代理自动生成或消费的对话、复用运行上下文及继续执行属于安全评估范围。 | [聊天](../web/src/app/(main)/chat/page.tsx) · [会话表](../db/schema.sql#L1028) · [问答表](../db/schema.sql#L1345) · [经验记录](../db/schema.sql#L1581) |
| 通知及外部聊天接入 | 原版 ARTEX 可配置通知渠道并记录结果，外部聊天还涉及与任务及运行审批的关联。 | 用原有三张通知表管理评估状态变更提醒。应用只能选企业批准的通知渠道，写入事件和投递历史。外部消息对任务的控制和审批纳入安全评估。 | [通知](../web/src/app/(main)/system/notify/page.tsx) · [聊天接入](../web/src/app/(main)/system/chat-bridge/page.tsx) · [通知表](../db/schema.sql#L1479) · [外部聊天关联](../db/migrations/0016_chat_bridge_access.sql#L13) |
| 统计、审计与平台设置 | 仪表盘、日志、平台设置以及系统上的审批记录。 | 评估统计、趋势、应用操作审计和平台数据规则一次交付。每条应用统计都从同一范围内的记录计算。平台审计由专门权限读取。原版 ARTEX 的运行指标和操作审批作为原能力评估。 | [仪表盘](../web/src/app/(main)/dashboard/page.tsx) · [日志](../web/src/app/(main)/system/logs/page.tsx) · [设置](../web/src/app/(main)/system/settings/page.tsx) · [设置与日志表](../db/schema.sql#L367) |
| 任务执行、模型、代理与工具 | 命令记录、模型连接、调用明细、代理、工具、技能和 MCP。 | 评估当前数据来自哪个任务或配置，哪些内容含凭据、其他应用的数据或完整运行上下文。可部署的评估资料功能使用自己的审计数据。自主渗透执行、模型驱动的工具调用和调度只做现状与隔离风险评估。 | [命令](../web/src/app/(main)/function/commands/page.tsx) · [模型记录](../web/src/app/(main)/function/llm-records/page.tsx) · [模型](../web/src/app/(main)/system/llm/page.tsx) · [代理列表](../web/src/app/(main)/system/agents/page.tsx) · [代理详情](../web/src/app/(main)/system/agents/detail/page.tsx) · [工具](../web/src/app/(main)/system/tools/page.tsx) · [技能](../web/src/app/(main)/system/skills/page.tsx) · [MCP](../web/src/app/(main)/system/mcp/page.tsx) · [表定义](../db/schema.sql#L742) |
| 浏览器、流量与运行审批 | 浏览器、流量列表和搜索、运行规则及审批、资产相关运行规则。 | 核对截图、流量内容、缓存和审批记录的访问风险。多租版 ARTEX 提供当前应用获准的证据文件预览。实时采集、流量改写或重放、主动浏览与运行审批按现有功能评估。 | [浏览器](../web/src/app/(main)/function/browser/page.tsx) · [流量](../web/src/app/(main)/function/traffic/page.tsx) · [审批](../web/src/app/(main)/system/intercept/approvals/page.tsx) · [运行规则](../web/src/app/(main)/system/intercept/page.tsx) · [资产规则](../web/src/app/(main)/system/intercept/assets/page.tsx) · [浏览器扩展](../extension/manifest.json) · [本地流量索引](../traffic/traffic.go#L43) |

## 独立程序、部署与存储

| 原版 ARTEX 的入口 | 多租版 ARTEX 的改造或评估结论 | 核查入口 |
| --- | --- | --- |
| 站点入口 | 原版 ARTEX 的站点入口包含组件装配。多租版 ARTEX 单独装配身份、资料、通知、规则、审计与健康检查。 | [站点入口](../cmd/artex/main.go) · [数据库启动](../db/db.go#L178) |
| 归档检查和证据校验 | 检查功能依赖数据库与文件存储。多租版 ARTEX 只检查本部署登记的文件版本和校验值，使用测试环境新建的资料验收。 | [归档检查](../cmd/artex-archive-check/main.go) · [证据校验](../cmd/artex-evidence-verify/main.go) |
| 执行服务和配套程序 | 这些入口属于原版 ARTEX 的任务执行、网络访问和工具能力。评估记录包括进程边界、凭据可见性和数据泄露风险。管理接口的验收检查这些服务不在部署进程或开放路由内。 | [运行服务](../cmd/artex-runner/main.go) · [执行包装](../cmd/artex-exec-wrap/main.go) · [代理服务](../cmd/artex-egress-proxy/main.go) · [工具连接](../cmd/artex-mcp-bridge/main.go) · [工具入口](../cmd/artex-nmap/main.go) |

把浏览器扩展、外部连接、数据库、文件和运行进程都纳入部署核对。部署设计使用独立的管理接口、新库、私有文件存储和企业批准的通知服务。原版 ARTEX 的发布制品用于核对依赖和边界。测试与正式环境各有自己的库、身份设置及通知配置。 [原版 ARTEX 的组件说明](../docs/ARCHITECTURE.md#2-package-map) · [原版 ARTEX 的部署定义](../deploy/helm/artex/Chart.yaml) · [原版 ARTEX 的启动与恢复](OPS.md#3-backup-and-restore)

### 后台接口覆盖核对

以下以原版 ARTEX 源码中登记的接口名称开头部分为索引。页面是否显示、后台是否提供功能、后台怎样查权限，分别能够核对。 [原版 ARTEX 的路由登记](../server/routes.go#L22-L29) · [原版 ARTEX 的主要接口](../server/server.go#L825)

| 用途 | 原版 ARTEX 的接口组 | 核对内容 |
| --- | --- | --- |
| 登录与站点 | `auth`、`health`、`ready` | 企业登录状态、账户停用、网站和新库就绪。 |
| 公司目录与资产 | `companies`、`assets`、`sync` | 已授权应用目录、应用内的资产读写及企业清单的数据归属。 |
| 评估记录与文件 | `active`、`tasks`、`task-categories`、`task-templates`、`task-archives`、`exploration`、`report`、`workspace` | 评估资料、复核、归档、附件和导出按应用验证。原版 ARTEX 的运行过程和工作目录列入隔离评估。 |
| 协作与通知 | `conversations`、`chat`、`side-questions`、`notify`、`chat-bridges` | 人工讨论和批准的通知渠道按应用验证。外部消息关联任务控制的能力列入隔离评估。 |
| 平台管理 | `settings`、`audit`、`stats`、`logs`、`gc`、`tokens` | 全局规则、平台审计、应用统计、保留期限及运行日志。模型用量和后台清理的访问边界也有核查项。 |
| 模型和工具相关 | `agents`、`commands`、`llm`、`mcp`、`tools`、`skills`、`skill-gaps`、`triggers`、`visibility` | 核查原版 ARTEX 保存的配置、上下文、凭据、使用记录和可见权限。 |
| 浏览器与流量相关 | `browser`、`intercept`、`asset-intercept`、`proxy-pool`、`target-gate`、`traffic` | 核查授权边界、流量数据、运行审批以及目标访问的隔离风险。 |

原版 ARTEX 的代理与工具相关集成也包括沙箱和二进制分析。评估其存储与访问边界，供部署验收时确认管理服务的进程和文件权限。 [原版 ARTEX 的沙箱说明](SANDBOX.md) · [二进制分析集成](ghidra.md)

## 评审需要确认的结果

每项功能的评审记录要能回答四个问题。用户做什么操作、服务读取或写入哪张表、谁有权做、另一个应用的人能看到什么。隔离属于每项功能的验收条件。比如采购的发现改了状态，采购的收件人可以收到通知，报销的通知记录与收件人不会出现这一事件。导出的统计和附件也只能来自同一应用。

对话、通知、手工复核和整改资料都用新建的合成数据测试。涉及自动执行的源码只核对数据和权限边界，从多租版 ARTEX 的正常入口验证这些执行服务和接口无法被调用。 [多租版 ARTEX 的建表验收](cloud-multitenancy-table-inventory.zh-CN.md#数据库之外怎样隔离资料)
