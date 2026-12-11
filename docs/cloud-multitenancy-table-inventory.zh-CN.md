# ARTEX 数据库表核查清单

这份清单回答两个问题。当前 ARTEX 源码定义了哪些表，从空库部署云端管理版时，每张表对应的内容和归属字段是什么。部署内容见[改造方案](cloud-multitenancy-plan.zh-CN.md)。

## 清点范围和数量

依据仓库提交 `5967e8f0`。主服务的 PostgreSQL 有 **74 张表**。基础文件声明 58 张，29 个编号 SQL 另有 16 处建表，`task_scope_egress` 在两处重复声明。再计入程序创建的版本记录表，去重后是 74 张。本地 SQLite 流量索引有 **9 张源码声明的表**，包括一张全文搜索虚表。清单共列 **83 张**。用空的临时 PostgreSQL 和 SQLite 执行这些定义后核对了数据库实际列出的表名。 [基础建表文件](../db/schema.sql) · [编号 SQL](../db/migrations) · [程序创建的版本表](../db/migrate.go#L40-L47) · [SQLite 建表定义](../traffic/traffic.go#L43) · [全文索引](../traffic/traffic.go#L176) · [待处理索引](../traffic/fts_queue.go#L11)

统计以项目写出的建表定义为准。SQLite 会为全文搜索自动补建 `ex_fts_config`、`ex_fts_data`、`ex_fts_docsize`、`ex_fts_idx` 四张内部表。它们随 `ex_fts` 一起处理。数据库内置系统表、索引、测试专用临时表也不计入 83 张。 [测试临时表示例](../db/llm_affinity_test.go#L63) · [测试探针表示例](../db/migrate_test.go#L277)

查过两库的实际列名。现有表中有六张带 `company_id`。其中 `company_scope` 要求必填，`assets`、`tasks`、`task_scope`、`task_scope_egress` 和 `rsi_lessons` 都允许为空。两库目前都没有名为 `tenant_id` 或 `app_id` 的列。云端的新表用明确的公司和应用归属来承接 IAM 授权。 [公司范围](../db/schema.sql#L116) · [资产](../db/schema.sql#L41) · [任务](../db/schema.sql#L540) · [任务范围](../db/schema.sql#L785) · [范围记录](../db/schema.sql#L816) · [经验条目](../db/schema.sql#L1581)

下表中的「不建」表示空库部署时不会创建那张表，也不会开放依赖它的旧入口。「公司编号」对应租户。「应用归属」同时需要公司编号和应用编号。用户身份、会话和平台配置有各自的用途，具体字段见[新部署会建哪些表](#新部署会建哪些表)。

11 张原表的用途在云端有对应设计，其余 72 张在这次管理版部署中不建。

## 云端有对应设计的旧表

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `companies` | 公司编号 `tenants.id` | 用 `cloud.tenants` 重新登记企业公司。旧公司名和资产归类不能替代企业 IAM 的目录标识。 | [定义](../db/schema.sql#L28) |
| `tasks` | `tenant_id` 和 `app_id` | 用 `cloud.assessment_records` 保存新建评估记录。管理页用草稿、已评审和已归档状态。 | [定义](../db/schema.sql#L540) |
| `task_categories` | `tenant_id` 和 `app_id` | 用 `cloud.assessment_categories` 让应用维护自己的分类。两应用可以各建一个同名分类。 | [定义](../db/schema.sql#L528) |
| `assets` | `tenant_id` 和 `app_id` | 用 `cloud.assessment_assets` 保存各应用的资产资料。同一个资产键只在当前应用内判断重复。 | [定义](../db/schema.sql#L41) |
| `task_asset_links` | `tenant_id` 和 `app_id` | 用 `cloud.assessment_record_assets` 关联记录和资产。外键检查两端同属一应用。 | [定义](../db/schema.sql#L694) |
| `findings` | `tenant_id` 和 `app_id` | 用 `cloud.assessment_findings` 保存问题摘要，必须关联同一应用的记录。原有资产 ID 数组改用受相同约束的关联表。 | [定义](../db/schema.sql#L1221) |
| `users` | 个人编号 | 用 `cloud.users` 保存通过 SSO 认证的个人。一个人可以有多个应用权限，所以用户行按个人标识归属。 | [定义](../db/migrations/0029_users.sql#L14) |
| `user_identities` | 身份提供方和账号编号 | 用 `cloud.user_identities` 绑定个人身份，唯一键由身份提供方和稳定账号编号组成。 | [定义](../db/migrations/0029_users.sql#L56) |
| `user_sessions` | 个人会话编号 | 用 `cloud.user_sessions` 记住一次登录。应用切换后继续使用会话，每次业务请求独立核对应用权限。 | [定义](../db/migrations/0029_users.sql#L74) |
| `settings` | 平台规则无归属字段，应用规则用两列 | 平台规则用草稿、发布版本和生效指针三张表，应用内收紧规则用 `cloud.app_policy_overrides`。连接配置由部署提供。 | [定义](../db/schema.sql#L367) |
| `schema_migrations` | 库版本号 | 用 `cloud.schema_versions` 记录空库建表版本和校验值。每个部署环境一份。 | [定义](../db/migrate.go#L41) |

## 公司范围、任务过程和归档

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `company_scope` | 不建 | 旧公司范围为任务和资产服务。云端公司及应用的可访问范围来自企业 IAM。 | [定义](../db/schema.sql#L116) |
| `task_scope` | 不建 | 原任务可关联多个公司。新评估记录有且只有一个归属应用。 | [定义](../db/schema.sql#L785) |
| `task_scope_egress` | 不建 | 旧运行过程的网络访问范围。管理端只保存新建评估资料。 | [定义 1](../db/schema.sql#L816) · [定义 2](../db/migrations/0024_task_scope_egress.sql#L12) |
| `task_constraints` | 不建 | 旧任务运行约束。平台数据规则使用自己的版本表。 | [定义](../db/schema.sql#L298) |
| `task_templates` | 不建 | 旧运行任务模板。云端使用评估记录表中的业务字段。 | [定义](../db/schema.sql#L659) |
| `task_relations` | 不建 | 旧运行任务之间的来源关系。云端只保存管理记录与其资料的关系。 | [定义](../db/schema.sql#L682) |
| `task_archives` | 不建 | 旧任务归档包含运行快照与归档包。新记录用归档状态和自己的附件。 | [定义](../db/schema.sql#L617) |
| `explorations` | 不建 | 旧任务的探索过程。管理端保存评估摘要。 | [定义](../db/schema.sql#L157) |
| `exploration_nodes` | 不建 | 探索过程的节点。评估记录直接关联自己的发现。 | [定义](../db/schema.sql#L174) |
| `exploration_edges` | 不建 | 探索节点之间的连接。管理库的关联表只保存评估资料的关系。 | [定义](../db/schema.sql#L259) |
| `exploration_anchors` | 不建 | 原探索节点与资产的连接。新记录通过应用内关系表关联资产。 | [定义](../db/schema.sql#L287) |
| `activity` | 不建 | 运行活动流水。管理端只提供业务审计。 | [定义](../db/schema.sql#L309) |
| `activity_outbox` | 不建 | 旧运行活动待写队列。管理操作和审计按同一数据库事务提交。 | [定义](../db/migrations/0006_activity_outbox.sql#L5) |
| `main_sessions` | 不建 | 旧探索过程的上下文会话。员工登录使用独立身份会话表。 | [定义](../db/schema.sql#L357) |
| `planner_progress` | 不建 | 记录旧任务计划的进度。管理记录只保留资料的评审状态。 | [定义](../db/migrations/0021_planner_progress.sql#L12) |
| `coverage_ledger` | 不建 | 旧任务过程中的覆盖记录。所需结论以经审核的发现摘要呈现。 | [定义](../db/schema.sql#L1629) |
| `coverage_ledger_history` | 不建 | 旧覆盖记录的变化历史。管理端保留自己发生的操作审计。 | [定义](../db/schema.sql#L1643) |

## 模型、代理和工具

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `llm_profiles` | 不建 | 原模型连接配置。管理端的评估资料读写不依赖模型。 | [定义](../db/schema.sql#L373) |
| `llm_profile_health` | 不建 | 模型连接健康状态，随对应模型配置使用。 | [定义](../db/schema.sql#L514) |
| `llm_records` | 不建 | 旧模型调用明细。管理端运行日志只记录自身请求信息。 | [定义](../db/migrations/0001_llm_records.sql#L2) |
| `llm_usage` | 不建 | 旧模型消耗统计。云端管理范围内没有模型用量。 | [定义](../db/migrations/0002_llm_usage.sql#L2) |
| `llm_context` | 不建 | 旧模型调用上下文。云端记录以员工保存的评估资料为准。 | [定义](../db/migrations/0009_llm_context.sql#L4) |
| `task_llm_profiles` | 不建 | 运行任务与模型配置的关联。云端评估记录独立于模型配置。 | [定义](../db/schema.sql#L742) |
| `agents` | 不建 | 原任务运行代理定义。管理服务只装配管理接口。 | [定义](../db/schema.sql#L829) |
| `agent_prompts` | 不建 | 旧代理提示配置版本。平台数据规则有独立的发布表。 | [定义](../db/schema.sql#L869) |
| `agent_prompt_vars` | 不建 | 旧代理提示变量，属于代理配置。 | [定义](../db/schema.sql#L885) |
| `mcp_servers` | 不建 | 旧系统接入外部工具的配置，管理服务的连接只用于登录、授权和存储。 | [定义](../db/schema.sql#L898) |
| `mcp_tools_cache` | 不建 | 旧外部工具列表缓存，随工具接入配置使用。 | [定义](../db/schema.sql#L938) |
| `agent_visibility` | 不建 | 旧代理可见的运行资源。员工的应用权限由企业 IAM 提供。 | [定义](../db/schema.sql#L951) |
| `agent_skill_visibility` | 不建 | 旧代理可见的技能，随代理和技能使用。 | [定义](../db/schema.sql#L962) |
| `skill_usage` | 不建 | 旧运行技能使用记录。员工操作使用应用审计记录。 | [定义](../db/schema.sql#L974) |
| `tool_usage` | 不建 | 旧运行工具使用记录。管理端无此操作面。 | [定义](../db/schema.sql#L993) |
| `tools` | 不建 | 旧运行工具目录。云端公司和应用由自己的目录表提供。 | [定义](../db/schema.sql#L1009) |
| `agent_triggers` | 不建 | 旧代理的自动触发配置。管理页的操作由员工选择和提交。 | [定义](../db/schema.sql#L1069) |
| `scheduler_state` | 不建 | 旧任务调度状态。评估资料管理没有运行队列。 | [定义](../db/schema.sql#L1102) |

## 运行审批、凭据与捕获配置

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `intercept_rules` | 不建 | 旧运行操作的审批规则。新全局规则只约束评估资料管理。 | [定义](../db/schema.sql#L1110) |
| `intercept_pending` | 不建 | 旧运行操作的待审批状态。新规则审批由规则草稿表保存。 | [定义](../db/schema.sql#L1134) |
| `asset_intercept_rules` | 不建 | 旧资产相关的运行审批配置。云端资产表只存资料。 | [定义](../db/schema.sql#L1398) |
| `task_intercept_rules` | 不建 | 旧任务级运行审批配置。评估记录无运行审批对象。 | [定义](../db/schema.sql#L1425) |
| `target_pins` | 不建 | 旧运行目标状态，随原任务运行数据使用。 | [定义](../db/schema.sql#L1181) |
| `target_gate_exemption_log` | 不建 | 旧运行目标规则的变更记录。管理规则采用新的平台审计。 | [定义](../db/schema.sql#L1209) |
| `task_credentials` | 不建 | 旧任务凭据。云端管理表只登记评估资料和经审核的附件。 | [定义](../db/schema.sql#L1445) |
| `proxy_pool` | 不建 | 旧运行网络代理配置。企业内网入口由基础设施配置。 | [定义](../db/migrations/0028_proxy_pool.sql#L15) |
| `traffic_rewrite_rules` | 不建 | 原流量处理配置。云端管理端只读取获授权的附件。 | [定义](../db/migrations/0005_traffic_rewrite_rules.sql#L11) |
| `traffic_tamper_hooks` | 不建 | 原流量处理脚本配置。附件作为资料保存。 | [定义](../db/migrations/0011_traffic_tamper_hooks.sql#L10) |
| `traffic_tamper_hook_versions` | 不建 | 原流量处理脚本历史，属于对应配置。 | [定义](../db/migrations/0011_traffic_tamper_hooks.sql#L28) |

## 对话、消息与通知

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `conversations` | 不建 | 旧运行对话。管理页显示评估资料和自己的操作记录。 | [定义](../db/schema.sql#L1028) |
| `conversation_activities` | 不建 | 旧对话活动，依赖原对话表。 | [定义](../db/schema.sql#L1046) |
| `side_question_sessions` | 不建 | 旧任务问答会话。员工登录会话另用身份表。 | [定义](../db/schema.sql#L1345) |
| `side_question_requests` | 不建 | 旧任务问答请求，依赖同一问答流程。 | [定义](../db/schema.sql#L1363) |
| `chat_bridges` | 不建 | 旧外部聊天连接。企业登录走独立的 SSO 接口。 | [定义](../db/migrations/0015_chat_bridges.sql#L16) |
| `chat_bridge_chats` | 不建 | 旧聊天与任务的关联，属于外部消息能力。 | [定义](../db/migrations/0016_chat_bridge_access.sql#L13) |
| `chat_bridge_approvals` | 不建 | 旧外部聊天审批记录。全局规则审批在管理服务内完成。 | [定义](../db/migrations/0019_chat_bridge_approvals.sql#L11) |
| `notification_channels` | 不建 | 旧外部投递渠道配置。首版管理页显示状态与审计。 | [定义](../db/schema.sql#L1479) |
| `notification_events` | 不建 | 旧通知事件，随外部投递流程使用。 | [定义](../db/schema.sql#L1519) |
| `notification_deliveries` | 不建 | 旧通知投递记录，依赖事件和渠道。 | [定义](../db/schema.sql#L1537) |

## 旧证据、经验记录与日志

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `finding_retests` | 不建 | 旧发现的复测运行记录。管理版只维护被授权的发现摘要。 | [定义](../db/schema.sql#L1253) |
| `traffic_evidence_snapshots` | 不建 | 旧流量证据快照。管理端材料从获授权的员工上传开始。 | [定义](../db/schema.sql#L1302) |
| `finding_traffic_bindings` | 不建 | 旧发现与流量快照的关联。管理端附件可以按自身记录和发现编号关联。 | [定义](../db/schema.sql#L1319) |
| `server_logs` | 不建 | 旧实例日志表。云端运行日志进入平台日志服务。业务审计按应用保存。 | [定义](../db/schema.sql#L1335) |
| `rsi_lessons` | 不建 | 旧任务经验条目。首版管理页保存评估摘要和关联资料。 | [定义](../db/schema.sql#L1581) |
| `rsi_lesson_evidence` | 不建 | 旧经验条目的佐证，随旧经验使用。 | [定义](../db/schema.sql#L1602) |
| `rsi_lesson_usage` | 不建 | 旧经验在任务中的使用记录，随旧任务能力使用。 | [定义](../db/schema.sql#L1617) |

## 本地 SQLite 流量索引

| 现有表 | 云端建表与归属字段 | 判断依据 | 源码 |
| --- | --- | --- | --- |
| `exchanges` | 不建 | 原流量记录索引，管理服务只提供经授权的评估资料。 | [定义](../traffic/traffic.go#L44) |
| `exchange_bodies` | 不建 | 原流量正文，独立于新建附件。 | [定义](../traffic/traffic.go#L65) |
| `blob_refs` | 不建 | 原流量文件引用，随原流量索引使用。 | [定义](../traffic/traffic.go#L75) |
| `stream_messages` | 不建 | 原流量会话内的消息，随原流量索引使用。 | [定义](../traffic/traffic.go#L83) |
| `exchange_rewrites` | 不建 | 原流量记录的变更信息。 | [定义](../traffic/traffic.go#L103) |
| `raw_tcp_streams` | 不建 | 原流量索引里的 TCP 记录。 | [定义](../traffic/traffic.go#L127) |
| `raw_udp_datagrams` | 不建 | 原流量索引里的 UDP 记录。 | [定义](../traffic/traffic.go#L152) |
| `ex_fts` | 不建 | SQLite 为原流量提供的全文搜索虚表。 | [定义](../traffic/traffic.go#L176) |
| `ex_fts_pending` | 不建 | 原全文索引的待处理数据。 | [定义](../traffic/fts_queue.go#L11) |

## 新部署会建哪些表

这里是空库部署的 **19 张拟建表**。一张表的主键是用来唯一找到一行的字段。公司表直接用 `id` 作为公司编号，应用表用 `(tenant_id, id)` 找到某家公司的某个应用。下表里的「两列必填」均指 `tenant_id` 和 `app_id`。业务资料用这两列关联应用，员工可以访问其中哪一项，由 IAM 授权决定。

### 公司目录和员工身份

| 新表 | 归属字段 | 主要字段与约束 |
| --- | --- | --- |
| `cloud.tenants` | `id` 是公司编号 | `id` 主键，另有唯一的 `iam_ref`、名称和启用状态。公司停用时停止它下面所有应用的访问。 |
| `cloud.applications` | `tenant_id` 和代表应用编号的 `id` | `(tenant_id, id)` 为主键，`tenant_id` 引用公司。同一公司下的 `iam_ref` 唯一。 |
| `cloud.users` | 个人编号 | `id` 主键，保存显示名、邮箱和停用状态。 |
| `cloud.user_identities` | 经验证的个人身份 | `user_id` 引用用户，`(provider_id, subject)` 唯一。两列分别代表提供登录的企业身份系统和该系统的个人账号编号。 |
| `cloud.user_sessions` | 个人会话 | `token_hash` 主键，保存 `user_id`、登录有效期和撤销时间。应用权限通过 IAM 单独检查。 |

### 评估资料和应用配置

| 新表 | 归属字段 | 主要字段与约束 |
| --- | --- | --- |
| `cloud.assessment_categories` | 两列必填 | `id`、名称、规范化名称、启用状态。名称只在当前应用内去重。停用后仍可查看已有记录的分类。 |
| `cloud.assessment_records` | 两列必填 | `id`、`title`、`summary`、`status`、`category_id`、`occurred_at`、`created_at`、`updated_at`、`created_by`、`updated_by`、`version`。有分类时必须引用同应用分类。 |
| `cloud.assessment_assets` | 两列必填 | `id`、`kind`、`asset_key`、`display_name`。唯一值由公司、应用、资产类型和资产键共同组成。 |
| `cloud.assessment_record_assets` | 两列必填 | `record_id`、`asset_id`。两条关系分别引用同一应用中的记录和资产。 |
| `cloud.assessment_findings` | 两列必填 | `id`、`record_id`、`title`、`severity`、`summary`、`review_status`。记录必须属于当前应用。 |
| `cloud.assessment_finding_assets` | 两列必填 | `finding_id`、`asset_id`。两端都要属于当前应用。 |
| `cloud.assessment_attachments` | 两列必填 | `id`、`record_id`、可选的 `finding_id`、`object_key`、`object_version`、大小、校验值、文件名和状态。发现还要和附件指向同一条记录。 |
| `cloud.app_audit_events` | 两列必填 | `id`、`actor_user_id`、动作、对象编号、请求编号、生效规则版本、时间和结果。应用员工需要审计阅读权限，服务的写入权限为追加。 |
| `cloud.app_policy_overrides` | 以两列为主键 | 各应用的导出上限、保留期限、额外审计动作、修订号和编辑人。与平台规则取更严格的值。 |

有独立 `id` 的业务表用 `(tenant_id, app_id, id)` 作为主键。两张关联表用两列归属字段和两端编号共同作主键。设置分类、发现和附件的关系时，把归属字段和对象编号一起放进外键。业务查询按应用范围建立索引，例如记录列表按 `(tenant_id, app_id, updated_at, id)` 读取。应用级表统一使用 PostgreSQL 的行级安全策略，把查询和写入限制到本次请求授权的公司与应用。

### 平台规则和数据库版本

| 新表 | 归属字段 | 主要字段与约束 |
| --- | --- | --- |
| `cloud.platform_policy_drafts` | 平台级 | `id`、基准规则版本、草稿修订号、规则内容、修改理由、编辑者、审批人和状态。首次发布时基准版本为空。编辑后重新审批。 |
| `cloud.platform_policy_versions` | 平台级 | `version`、已发布的规则内容、来源草稿、发布者和时间，回滚时记录所引用的版本。 |
| `cloud.platform_policy_current` | 平台级 | 固定主键为 1，一行指向当前发布版本。空库初始化时该行的版本为空。发布版本、更新指针和写审计在一个事务中完成。 |
| `cloud.platform_audit_events` | 平台级 | `id`、操作者、动作、规则版本、对象、请求编号、结果、时间。目录操作可记录被操作的公司和应用编号，只有平台审计权限可读。 |
| `cloud.schema_versions` | 部署环境级 | `version`、文件名、建表定义的校验值和执行时间。只由发布作业维护。 |

## 数据库之外也要核对归属

| 项目 | 空库方案的处理 |
| --- | --- |
| 附件文件 | 文件放入私有云存储，后端用公司、应用与附件编号生成路径。文件校验通过才在附件表标记就绪。下载根据当前授权和表内登记的文件版本取文件。 |
| 页面数据、统计和导出 | 使用同一应用范围查询。浏览器以公司和应用识别当前页的数据，切换后丢弃旧响应。页面缓存相同名称的资产也必须按应用区分。 |
| 审计和运行日志 | 应用审计写应用表。平台规则变更写平台表。普通运行日志进入企业日志服务，仅保留诊断所需信息，日志服务也要限制阅读权限。 |
| 旧工作目录、任务归档和流量文件 | 管理服务只用新附件存储。云端入口的验收检查旧工作区、实时活动和流量接口没有开放。 [现有工作区接口](../server/workspace.go#L571) · [现有活动流](../server/server.go#L3651) · [现有归档存储](task-archive-storage.md) |

评审时可用实际建成的空库核对 19 个表名，再逐张检查字段和约束。九张应用级表应分别有同应用的关系约束或应用外键、行级安全和权限测试。员工的公司和应用菜单按 IAM 授权筛选，管理目录需要单独权限。平台规则和个人会话需要各自的访问检查。新增表时同步在清单里登记它的用途、归属和测试。
