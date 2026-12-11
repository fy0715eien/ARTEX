# 原版 ARTEX 与多租版 ARTEX 表核查清单

**83 张表全部纳入评估。** 多租版 ARTEX 的一次性交付设计沿用其中 **30 个表名**，从空库按改后的结构建立。其余 53 张表也列出原版 ARTEX 的用途及相应功能评估。 [改造与部署方案](cloud-multitenancy-plan.zh-CN.md) · [全部功能评估](cloud-multitenancy-feature-inventory.zh-CN.md)

## 原版 ARTEX 的表怎样清点

依据仓库提交 `5967e8f0`。原版 ARTEX 的 PostgreSQL 有 **74 张表**。基础文件声明 58 张，29 个编号 SQL 另有 16 处建表，`task_scope_egress` 在两处重复声明。再计入程序创建的版本记录表，去重后是 74 张。原版 ARTEX 的本地 SQLite 流量索引有 **9 张源码声明的表**，其中一张是全文搜索虚表。合计 **83 张**，已对照两个临时空库执行定义后列出的表名。 [基础建表文件](../db/schema.sql) · [编号 SQL](../db/migrations) · [建表版本](../db/migrate.go#L40-L47) · [SQLite 定义](../traffic/traffic.go#L43) · [全文索引](../traffic/traffic.go#L176) · [索引待处理表](../traffic/fts_queue.go#L11)

SQLite 为全文搜索自动补建的 `ex_fts_config`、`ex_fts_data`、`ex_fts_docsize`、`ex_fts_idx` 随 `ex_fts` 一起处理。它们和数据库系统表、索引、测试专用临时表单独计数。 [测试临时表](../db/llm_affinity_test.go#L63) · [测试探针表](../db/migrate_test.go#L277)

原版 ARTEX 有六张表带 `company_id`。原版 ARTEX 的 `company_scope` 要求必填，`assets`、`tasks`、`task_scope`、`task_scope_egress` 和 `rsi_lessons` 都允许为空。两库的列名经核对均没有 `tenant_id` 或 `app_id`。多租版 ARTEX 按每张表的用途明确公司和应用归属。 [公司范围](../db/schema.sql#L116) · [资产](../db/schema.sql#L41) · [任务](../db/schema.sql#L540) · [任务范围](../db/schema.sql#L785) · [范围记录](../db/schema.sql#L816) · [经验条目](../db/schema.sql#L1581)

## 多租版 ARTEX 沿用并改造的表

下表里的「两列必填」表示这张表中的每条业务记录都要填写公司编号 `tenant_id` 和应用编号 `app_id`。应用目录本身的 `id` 就是应用编号。个人身份和平台规则各有自己的权限入口。

### 公司与应用目录

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `companies` | 原版 ARTEX 按 `id` 和名称管理公司。 | 以 `id` 为公司编号，增加 `iam_ref` 和启用状态。企业公司标识唯一。 | 公司一级，`id` 就是 `tenant_id`。 | [定义](../db/schema.sql#L28) |
| `company_scope` | 原版 ARTEX 用 `company_id` 关联公司，再保存公司范围。 | 用这个从属于公司的表登记应用。每行保存企业应用标识、应用名称、启用状态，以及可选的应用规则。范围类型和范围值换成这些字段。应用表主键为 `(tenant_id, id)`，企业应用标识在公司内唯一。 | 公司编号 `tenant_id` 必填。本行的 `id` 就是应用编号。 | [定义](../db/schema.sql#L116) |

### 评估资料和应用审计

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `tasks` | 原版 ARTEX 同时存任务名称、描述和执行状态，`exploration_id` 必填。 | 保留名称、描述、分类和时间，去掉执行状态及探索记录的依赖，`status` 表示草稿、已评审或已归档。增加编辑版本与操作者。分类必须在同一应用。 | 两列必填。 | [定义](../db/schema.sql#L540) |
| `task_categories` | 原版 ARTEX 的分类名称在整库去重。 | 保存应用自己的分类，`nkey` 改为在同一应用内唯一。 | 两列必填。 | [定义](../db/schema.sql#L528) |
| `assets` | 原版 ARTEX 用可空的 `company_id` 和部分全库唯一索引归类资产。 | 保留资产类型和描述信息。用 `(tenant_id, app_id, type, asset_key)` 识别同一应用中的重复资产。记录关联统一由 `task_asset_links` 保存。 | 两列必填。 | [定义](../db/schema.sql#L41) |
| `task_asset_links` | 原版 ARTEX 用 `task_id` 和 `asset_id` 关联任务和资产。 | 保留这两个字段，加入可选的 `finding_id`。留空时表示评估记录关联资产，填入时表示这条发现关联资产。两个对象必须同属一应用，发现还须属于这条评估记录。 | 两列必填。 | [定义](../db/schema.sql#L694) |
| `findings` | 原版 ARTEX 有可空的 `task_id`，并用数组存资产编号。 | 保留名称、严重程度、摘要和处理状态。`task_id` 必须指向同一应用的评估记录。资产关系写入 `task_asset_links`。 | 两列必填。 | [定义](../db/schema.sql#L1221) |
| `task_archives` | 原版 ARTEX 每条任务最多有一个存档包记录。 | 改为每个经审核的附件一行，保留 `task_id` 和 `sha256`，增加文件对象地址、版本、大小、状态及可选的 `finding_id`。移除 `task_id` 的单列唯一约束，附件与可选的发现须属于同一评估记录。 | 两列必填。 | [定义](../db/schema.sql#L617) |
| `activity` | 原版 ARTEX 按探索记录保存运行活动。 | 保存应用内评估、附件和设置的操作审计。记录操作人、动作、对象、请求编号、应用的规则版本、时间和结果。通过权限控制审计的读取和追加。 | 两列必填。 | [定义](../db/schema.sql#L309) |

### 记录模板、关系和人工复核

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `task_templates` | 原版 ARTEX 保存任务模板和运行配置。 | 保留名称、分类和描述，用于新建空白评估资料。相同应用内按名称去重，分类要引用本应用。模板的资料字段由后台按清单接受。 | 两列必填。 | [定义](../db/schema.sql#L659) |
| `task_relations` | 原版 ARTEX 记录任务之间的来源关系。 | 将 `task_id` 与 `source_task_id` 用于人工登记两条评估记录的引用。两个外键都带归属编号，禁止跨应用和自引用。 | 两列必填。 | [定义](../db/schema.sql#L682) |
| `finding_retests` | 原版 ARTEX 保存复测记录及其运行会话。 | 保留 `finding_id`、结论、备注和时间，记录人工复核人与经审核证据。通过组合外键引用本应用发现。自动复测内容按功能表纳入安全评估。 | 两列必填。 | [定义](../db/schema.sql#L1253) |
| `coverage_ledger` | 原版 ARTEX 记录任务覆盖情况。 | 保存评估记录、检查项、人工填写的评审状态和批准材料。同一评估记录内检查项唯一。 | 两列必填。 | [定义](../db/schema.sql#L1629) |
| `coverage_ledger_history` | 原版 ARTEX 记录覆盖情况的变更。 | 引用本应用的覆盖条目，追加旧值、新值、操作人与时间。当前状态与历史同一次写入。 | 两列必填。 | [定义](../db/schema.sql#L1643) |

### 应用讨论、问答与整改经验

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `conversations` | 原版 ARTEX 保存运行中的对话。 | 保留对话编号、标题和时间，用于本应用的员工讨论。以 `task_id` 关联同应用中已有的评估记录。 | 两列必填。 | [定义](../db/schema.sql#L1028) |
| `conversation_activities` | 原版 ARTEX 保存对话的消息与活动。 | 保存讨论编号、发言人、文字和时间。关联同应用对话，权限来自当前员工的应用授权。 | 两列必填。 | [定义](../db/schema.sql#L1046) |
| `side_question_sessions` | 原版 ARTEX 保存任务问答会话。 | 登记评估资料的人工问答主题，以 `session_key` 在本应用内唯一标识，关联当前评估记录。 | 两列必填。 | [定义](../db/schema.sql#L1345) |
| `side_question_requests` | 原版 ARTEX 保存任务里的问题和答复。 | 保存主题、提问与回答、双方的个人编号和时间。问题只能归入同一应用的问答主题。 | 两列必填。 | [定义](../db/schema.sql#L1363) |
| `rsi_lessons` | 原版 ARTEX 保存任务经验条目。 | 登记员工审核后的整改经验。可指定本应用的分类，按应用查找并核对内容审核状态。 | 两列必填。 | [定义](../db/schema.sql#L1581) |
| `rsi_lesson_evidence` | 原版 ARTEX 保存经验条目的佐证。 | 把整改经验与同应用中已审核的发现或附件建立关系。表约束校验两端归属。 | 两列必填。 | [定义](../db/schema.sql#L1602) |
| `rsi_lesson_usage` | 原版 ARTEX 保存经验条目在任务中的使用。 | 记录员工把某条整改经验引用到哪条评估记录。两个对象都引用同一应用中的资料。 | 两列必填。 | [定义](../db/schema.sql#L1617) |

### 评估状态通知

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `notification_channels` | 原版 ARTEX 保存通知渠道配置。 | 保存应用、企业批准的渠道编号、名称和启用状态。配置权限由企业 IAM 授予。渠道按本应用查找。 | 两列必填。 | [定义](../db/schema.sql#L1479) |
| `notification_events` | 原版 ARTEX 保存发现新增和状态变更事件。 | 和发现变更同一个事务写入，保留发现编号、事件类型、记录版本和发生时间。通知内容只含必要的提示及应用内链接。 | 两列必填。 | [定义](../db/schema.sql#L1519) |
| `notification_deliveries` | 原版 ARTEX 关联通知事件和渠道，保存发送结果。 | 两条组合外键引用同一应用的事件和渠道。`(tenant_id, app_id, event_id, channel_id)` 在库内唯一，记录发送结果和重试状态。应用的接收权限在投递前核对。 | 两列必填。 | [定义](../db/schema.sql#L1537) |

### 员工身份和登录

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `users` | 原版 ARTEX 保存用户资料和本地账号信息。 | 保留个人编号、显示名、邮箱和停用字段。员工通过企业登录建立个人记录。 | 按个人编号归属。 | [定义](../db/migrations/0029_users.sql#L14) |
| `user_identities` | 原版 ARTEX 用身份提供方和账号标识映射个人。 | 保留 `user_id` 和 `(provider_id, subject)` 唯一键。此键由企业登录提供方和稳定账号编号组成。 | 按外部身份归属。 | [定义](../db/migrations/0029_users.sql#L56) |
| `user_sessions` | 原版 ARTEX 保存会话编号、用户、有效期和撤销时间。 | 保留会话结构。将浏览器会话凭证的摘要用于服务端查询，退出或停用时使会话失效。应用权限由 IAM 单独核对。 | 按个人会话归属。 | [定义](../db/migrations/0029_users.sql#L74) |

### 平台规则、审计和建表版本

| 表名 | 原版 ARTEX | 多租版 ARTEX 的改法 | 归属字段 | 原版源码 |
| --- | --- | --- | --- | --- |
| `settings` | 原版 ARTEX 是整套实例共享的一张键值表。 | 继续用 `key` 查设置，把规则内容保存为有确定字段的 JSON。按键区分草稿、已发布版本和指向生效版本的记录。应用的收紧规则存在应用目录 `company_scope`。 | 平台级。 | [定义](../db/schema.sql#L367) |
| `server_logs` | 原版 ARTEX 保存服务器运行日志。 | 改为保存平台操作审计，记录操作人、操作、对象编号、版本和结果。业务审计走 `activity`，诊断日志送企业日志服务。 | 平台级。目录操作可记被操作的公司和应用编号。 | [定义](../db/schema.sql#L1335) |
| `schema_migrations` | 原版 ARTEX 保存数据库结构版本和校验值。 | 保留 `version`、`name`、`checksum` 和 `applied_at`。发布作业在空库建立多租版定义并记录版本。 | 部署环境级。 | [定义](../db/migrate.go#L41) |

有独立编号的应用级业务表用 `(tenant_id, app_id, id)` 查找记录。关系和附件用同样的归属字段约束两端。应用级业务表的读取和写入都受 PostgreSQL 行级安全限制，服务只把本次已授权的公司和应用传给数据库。应用目录在生成员工菜单时按 IAM 返回的权限筛选，编辑目录和应用规则也要检查相应权限。

在 `settings` 里用 `rules.draft.<编号>` 保存规则草稿与审批，`rules.version.<版本>` 保存发布后的内容，`rules.current` 保存当前版本编号。空库先建立一条 `rules.current`，由获授权的管理员发布首个版本。每次发布在一个数据库事务里锁定当前生效设置，核对草稿所基于的版本和审批状态，增加已发布版本，更新生效设置，再向 `server_logs` 追加审计。

应用规则存在 `company_scope` 的应用行，例如 `export_max_rows`、`retention_max_days` 和需要追加的审计动作。修改应用规则只允许编辑这些字段，按 `(tenant_id, id)` 查找应用。使用规则时，上限取应用与平台中较低的值，平台要求审计的动作持续生效。

## 其余 53 张表的功能评估

这些原表和前面的 30 张同样计入评估。表里的「仅评估」表示本方案核查原版 ARTEX 的相关功能、数据和权限风险，部署的实现设计以资料管理、人工评审及企业内协作为范围。原版 ARTEX 的 `tasks.exploration_id` 引用 `explorations`，所以原版 ARTEX 的运行过程确实需要这些表。多租版 ARTEX 中同名的 `tasks` 保存评估资料，其用途与字段改法在上表列明。 [原版任务和外键](../db/schema.sql#L540-L558) · [原版 ARTEX 的数据库启动](../db/db.go#L209-L225) · [功能评估](cloud-multitenancy-feature-inventory.zh-CN.md)

### 任务范围与过程

原版 ARTEX 的任务有运行范围、约束、过程节点和进度。保留原版 ARTEX 的运行范围、过程和进度功能时，这些表承载相应数据。本方案里的记录页显示员工保存的标题、发现和附件，所以只需要保存资料的归属与关系。

| 原版 ARTEX 的表 | 多租版 ARTEX 的处理 | 原版用途与本方案的关系 | 原版源码 |
| --- | --- | --- | --- |
| `task_scope` | 仅评估 | 用于任务范围。多租版 ARTEX 的每条评估记录直接保存一个归属应用。 | [定义](../db/schema.sql#L785) |
| `task_scope_egress` | 仅评估 | 用于任务运行时的网络访问范围。本次部署保存评估资料。 | [定义 1](../db/schema.sql#L816) · [定义 2](../db/migrations/0024_task_scope_egress.sql#L12) |
| `task_constraints` | 仅评估 | 保存任务运行约束。多租版 ARTEX 的资料规则写入 `settings`。 | [定义](../db/schema.sql#L298) |
| `explorations` | 仅评估 | 保存任务探索过程。评估摘要保存在 `tasks` 和 `findings`。 | [定义](../db/schema.sql#L157) |
| `exploration_nodes` | 仅评估 | 保存探索过程的节点。多租版 ARTEX 的发现直接关联评估记录。 | [定义](../db/schema.sql#L174) |
| `exploration_edges` | 仅评估 | 保存探索节点之间的连接。多租版 ARTEX 的关联表用于评估资料。 | [定义](../db/schema.sql#L259) |
| `exploration_anchors` | 仅评估 | 关联探索节点和资产。评估记录和发现使用 `task_asset_links` 关联资产。 | [定义](../db/schema.sql#L287) |
| `activity_outbox` | 仅评估 | 暂存运行活动。多租版 ARTEX 的管理操作与审计在同一数据库事务中写入。 | [定义](../db/migrations/0006_activity_outbox.sql#L5) |
| `main_sessions` | 仅评估 | 保存探索过程的上下文。员工登录使用 `user_sessions`。 | [定义](../db/schema.sql#L357) |
| `planner_progress` | 仅评估 | 记录任务计划的进度。多租版 ARTEX 在 `tasks` 保存评审状态。 | [定义](../db/migrations/0021_planner_progress.sql#L12) |

### 模型、代理和工具

原版 ARTEX 的模型配置、调用统计和运行工具都对应后台的任务运行能力。本方案中的员工操作是录入、查阅和维护资料。页面展示的是已经保存的记录，所以展示和编辑这部分资料的接口可以独立于这些配置和运行记录。

| 原版 ARTEX 的表 | 多租版 ARTEX 的处理 | 原版用途与本方案的关系 | 原版源码 |
| --- | --- | --- | --- |
| `llm_profiles` | 仅评估 | 保存模型连接配置。评估资料的读写由管理服务处理。 | [定义](../db/schema.sql#L373) |
| `llm_profile_health` | 仅评估 | 随原版 ARTEX 的模型配置保存连接状态。 | [定义](../db/schema.sql#L514) |
| `llm_records` | 仅评估 | 存模型调用明细。多租版 ARTEX 记录管理接口的诊断信息。 | [定义](../db/migrations/0001_llm_records.sql#L2) |
| `llm_usage` | 仅评估 | 统计模型消耗。本次部署关注评估资料和管理操作。 | [定义](../db/migrations/0002_llm_usage.sql#L2) |
| `llm_context` | 仅评估 | 保存模型调用上下文。多租版 ARTEX 保存员工维护的资料。 | [定义](../db/migrations/0009_llm_context.sql#L4) |
| `task_llm_profiles` | 仅评估 | 关联任务与模型配置，随原版 ARTEX 的任务运行使用。 | [定义](../db/schema.sql#L742) |
| `agents` | 仅评估 | 定义运行任务的代理。本次部署装配管理接口。 | [定义](../db/schema.sql#L829) |
| `agent_prompts` | 仅评估 | 保存代理提示配置的版本。多租版 ARTEX 的全局规则版本保存在 `settings`。 | [定义](../db/schema.sql#L869) |
| `agent_prompt_vars` | 仅评估 | 保存代理提示配置使用的变量。 | [定义](../db/schema.sql#L885) |
| `mcp_servers` | 仅评估 | 保存原版 ARTEX 接入外部工具的连接配置。 | [定义](../db/schema.sql#L898) |
| `mcp_tools_cache` | 仅评估 | 缓存原版 ARTEX 的外部工具列表。 | [定义](../db/schema.sql#L938) |
| `agent_visibility` | 仅评估 | 记录代理能看到的资源。员工的应用权限来自企业 IAM。 | [定义](../db/schema.sql#L951) |
| `agent_skill_visibility` | 仅评估 | 记录代理能看到的运行技能，随代理配置使用。 | [定义](../db/schema.sql#L962) |
| `skill_usage` | 仅评估 | 记录运行技能的使用。员工操作记在 `activity`。 | [定义](../db/schema.sql#L974) |
| `tool_usage` | 仅评估 | 记录运行工具的使用，随原版 ARTEX 的任务执行使用。 | [定义](../db/schema.sql#L993) |
| `tools` | 仅评估 | 保存运行工具目录，随原版 ARTEX 的工具能力使用。 | [定义](../db/schema.sql#L1009) |
| `agent_triggers` | 仅评估 | 保存代理的自动触发配置，随原版 ARTEX 的代理使用。 | [定义](../db/schema.sql#L1069) |
| `scheduler_state` | 仅评估 | 保存任务调度状态。多租版 ARTEX 的评估记录只保存评审状态。 | [定义](../db/schema.sql#L1102) |

### 运行审批、凭据与捕获配置

原版 ARTEX 这里审批的是任务运行相关的操作。本方案的审批对象是全局资料规则，例如调整导出上限，两种审批保存的信息不同。本方案只为全局规则审批保留数据，规则状态放在 `settings`。

| 原版 ARTEX 的表 | 多租版 ARTEX 的处理 | 原版用途与本方案的关系 | 原版源码 |
| --- | --- | --- | --- |
| `intercept_rules` | 仅评估 | 保存对运行操作的审批规则。多租版 ARTEX 的全局规则约束评估资料管理。 | [定义](../db/schema.sql#L1110) |
| `intercept_pending` | 仅评估 | 保存待审批的运行操作。平台规则草稿与审批状态放在 `settings`。 | [定义](../db/schema.sql#L1134) |
| `asset_intercept_rules` | 仅评估 | 保存与资产关联的运行审批配置，随原版 ARTEX 的运行组件使用。 | [定义](../db/schema.sql#L1398) |
| `task_intercept_rules` | 仅评估 | 保存任务级运行审批配置，随原版 ARTEX 的任务使用。 | [定义](../db/schema.sql#L1425) |
| `target_pins` | 仅评估 | 记录原版 ARTEX 的任务目标状态，随任务运行使用。 | [定义](../db/schema.sql#L1181) |
| `target_gate_exemption_log` | 仅评估 | 记录原版 ARTEX 的运行目标规则变更。平台设置修改写入 `server_logs`。 | [定义](../db/schema.sql#L1209) |
| `task_credentials` | 仅评估 | 存原版 ARTEX 的任务凭据。本次部署的业务记录保存评估资料和经审核的附件。 | [定义](../db/schema.sql#L1445) |
| `proxy_pool` | 仅评估 | 保存原版 ARTEX 运行组件的网络代理配置。 | [定义](../db/migrations/0028_proxy_pool.sql#L15) |
| `traffic_rewrite_rules` | 仅评估 | 保存原版 ARTEX 的流量改写配置。 | [定义](../db/migrations/0005_traffic_rewrite_rules.sql#L11) |
| `traffic_tamper_hooks` | 仅评估 | 保存原版 ARTEX 的流量处理脚本配置。 | [定义](../db/migrations/0011_traffic_tamper_hooks.sql#L10) |
| `traffic_tamper_hook_versions` | 仅评估 | 保存流量处理脚本的历史版本，随脚本配置使用。 | [定义](../db/migrations/0011_traffic_tamper_hooks.sql#L28) |

### 对话、消息与通知

应用状态通知使用上面的三张原表。这里评估原版 ARTEX 的外部聊天接入。它保存聊天、对应任务和操作审批，涉及外部身份的应用权限与运行控制。 [原版 ARTEX 的事件与投递关系](../db/schema.sql#L1519-L1555) · [投递详情的联表查询](../db/notification_delivery.go#L77-L79)

原版 ARTEX 的对话和问答有独立表，多租版 ARTEX 用同名表保存新建的人工讨论与答复。

| 原版 ARTEX 的表 | 多租版 ARTEX 的处理 | 原版用途与本方案的关系 | 原版源码 |
| --- | --- | --- | --- |
| `chat_bridges` | 仅评估 | 保存原版 ARTEX 的外部聊天连接。 | [定义](../db/migrations/0015_chat_bridges.sql#L16) |
| `chat_bridge_chats` | 仅评估 | 关联外部聊天和任务，随外部聊天连接使用。 | [定义](../db/migrations/0016_chat_bridge_access.sql#L13) |
| `chat_bridge_approvals` | 仅评估 | 保存外部聊天审批记录。全局规则审批由多租版 ARTEX 的管理接口处理。 | [定义](../db/migrations/0019_chat_bridge_approvals.sql#L11) |

### 流量证据与经验记录

本方案通过 `task_archives` 让员工挂一份已审核的附件。原版 ARTEX 要让用户从发现详情回看捕获的流量证据，会用到其快照和绑定表。原版 ARTEX 的经验条目、佐证和使用表在多租版 ARTEX 中保存人工编写的整改经验及其引用。 [原版 ARTEX 的证据关联](../db/schema.sql#L1302-L1329) · [经验与佐证](../db/schema.sql#L1581-L1627)

| 原版 ARTEX 的表 | 多租版 ARTEX 的处理 | 原版用途与本方案的关系 | 原版源码 |
| --- | --- | --- | --- |
| `traffic_evidence_snapshots` | 仅评估 | 保存原版 ARTEX 的流量证据快照。经审核的附件登记在 `task_archives`。 | [定义](../db/schema.sql#L1302) |
| `finding_traffic_bindings` | 仅评估 | 关联发现与流量快照。多租版 ARTEX 的附件使用评估记录和发现编号。 | [定义](../db/schema.sql#L1319) |

### 本地 SQLite 流量索引

这一组表为原版 ARTEX 的流量列表、正文查看和搜索服务，部署在原版 ARTEX 的本地索引中。多租版 ARTEX 的本方案从已登记的文件读取附件，因此空库部署的管理入口不使用这组索引。

| 原版 ARTEX 的表 | 多租版 ARTEX 的处理 | 原版用途与本方案的关系 | 原版源码 |
| --- | --- | --- | --- |
| `exchanges` | 仅评估 | 索引原版 ARTEX 记录的流量。 | [定义](../traffic/traffic.go#L44) |
| `exchange_bodies` | 仅评估 | 保存原版 ARTEX 的流量正文。 | [定义](../traffic/traffic.go#L65) |
| `blob_refs` | 仅评估 | 保存原版 ARTEX 的流量文件引用。 | [定义](../traffic/traffic.go#L75) |
| `stream_messages` | 仅评估 | 保存流量会话中的消息，依赖本地流量索引。 | [定义](../traffic/traffic.go#L83) |
| `exchange_rewrites` | 仅评估 | 记录原版 ARTEX 的流量变更。 | [定义](../traffic/traffic.go#L103) |
| `raw_tcp_streams` | 仅评估 | 保存在本地流量索引中的 TCP 记录。 | [定义](../traffic/traffic.go#L127) |
| `raw_udp_datagrams` | 仅评估 | 保存在本地流量索引中的 UDP 记录。 | [定义](../traffic/traffic.go#L152) |
| `ex_fts` | 仅评估 | 为原版 ARTEX 的本地流量索引提供全文搜索。 | [定义](../traffic/traffic.go#L176) |
| `ex_fts_pending` | 仅评估 | 保存本地全文索引待处理的数据。 | [定义](../traffic/fts_queue.go#L11) |

## 数据库之外怎样隔离资料

| 项目 | 多租版 ARTEX 的做法 |
| --- | --- |
| 附件文件 | 文件放在私有存储，后端用公司、应用和附件编号生成路径。`task_archives` 记录文件版本和校验结果。下载根据当前授权读取登记的文件。 |
| 页面、统计和导出 | 查询按同一应用范围计算数据和条数。浏览器切换应用后丢弃之前的响应，缓存键带两个归属编号。 |
| 审计和运行日志 | 应用审计写 `activity`，平台操作审计写 `server_logs`。普通诊断信息进入企业日志服务，控制可查人员和日志内容。 |
| 原版 ARTEX 的工作区、任务包与流量文件 | 多租版 ARTEX 采用自己的附件存储与下载接口。验收对照多租版 ARTEX 的路由清单检查登录、目录、评估记录、附件、规则和审计入口。 [原版 ARTEX 的工作区](../server/workspace.go#L571) · [原版 ARTEX 的活动流](../server/server.go#L3651) · [原版 ARTEX 的归档存储](task-archive-storage.md) |

评审时在空库执行多租版 ARTEX 的建表定义，核对 30 张同名表及其字段。22 张应用级业务表都要验证两个编号、关联约束和行级安全。公司与应用目录、个人身份和平台规则按各自的权限验证。
