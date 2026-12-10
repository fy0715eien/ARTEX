# ARTEX 云端多租户改造与部署方案

## 1. 先理解员工会怎么用

员工通过企业 SSO 登录。SSO 证明这个人是谁，企业 IAM 决定他在哪些公司、哪些应用里可以做什么。页面列出他有权访问的应用。比如小林可以使用甲公司的「采购」和「报销」，小周只有「采购」权限。两人可以协作维护「采购」里的评估记录。小周打开「报销」的直达链接时，服务端也要执行权限检查。乙公司的应用遵守相同的规则。

一家公司对应一个租户，每个应用属于一家公司。数据库把记录归给一对 `tenant_id` 和 `app_id`，也就是租户 ID 和应用 ID。用户 ID 用于登录、查权限和审计。同一个应用里的记录可以由多个授权员工共同维护。云服务管理员可以在独立界面发布全局数据规则，应用数据读取仍需要 IAM 授予对应应用的权限。

首版交付云端管理服务，范围包括评估记录、资产与发现摘要、审核过的附件、企业登录和全局规则。源码走读与迁移会涉及原系统的任务表，因为它保存了历史记录的标题、时间和关联。云端记录有自己的管理状态，部署验收用合成数据走完整流程，试点可导入经过审批的历史资料。自动执行入口保持关闭。

## 2. ARTEX 现在如何处理一次访问

以下依据是仓库 `main` 的 `5967e8f0`。源码链接对应这个版本。云端表结构、接口和新增目录是拟实现的设计。

1. 员工当前使用本地账号登录。`authLogin` 校验密码后发放会话，服务端能检查会话是否已撤销或过期。前端请求封装从浏览器本地存储取令牌，并作为 Authorization 请求头发送。已有身份映射和会话表可以复用其结构。 [登录处理](../server/auth.go#L1058) · [会话签发](../server/auth.go#L547) · [前端请求](../web/src/lib/api-fetch.ts#L43) · [用户表迁移](../db/migrations/0029_users.sql#L14)
2. 侧栏公司切换器调用 `api.companies()`，把选中的公司放入浏览器状态。任务页读到这个值后，请求 `GET /api/tasks?company=7`。默认选项「所有公司」会省略 `company`。因此这个参数的作用类似于列表上的分类筛选。 [公司切换器](../web/src/app/(main)/_components/sidebar/company-switcher.tsx#L31) · [公司状态](../web/src/stores/company/company-store.ts#L7) · [任务页调用](../web/src/app/(main)/function/tasks/page.tsx#L423) · [API 封装](../web/src/lib/api.ts#L360)
3. 后端路由建立了统一的权限检查入口。当前权限类型只有公开和已登录。任务列表先调用 `Manager.List()` 取进程维护的任务对象，并查询全量任务指标，再在循环里按公司参数筛选。打开详情时则由 `getTask` 按任务 ID 从 Manager 取对象，详情路径没有公司和应用参数。存储层提供的 `db.GetTask` 也按 ID 取记录。云端版的列表、详情、统计和导出需要在数据查询前校验同一个应用范围。 [权限类型](../server/perm/perm.go#L14) · [路由权限检查](../server/routes.go#L41) · [任务列表](../server/server.go#L1301) · [任务详情](../server/server.go#L2254) · [任务存储](../db/tasks.go#L621)

### 2.1 现有数据库的关键表

下表只摘录与改造有关的字段。主键标识一条记录，外键要求被引用的记录存在。

| 现有表 | 与改造有关的字段和约束 | 这对改造有什么影响 |
| --- | --- | --- |
| `companies`、`company_scope` | `companies.id` 是主键，`nkey` 全局唯一。范围表以 `company_id` 关联公司，并记录范围类型及值。 | 现有公司用于组织资产范围。云端公司的授权身份要与企业 IAM 里的公司逐一认领。 [公司表](../db/schema.sql#L28) · [公司范围表](../db/schema.sql#L116) |
| `tasks` | `id` 是主键，`company_id` 可以为空。另有 `name`、`description`、`goal`、必填且唯一的 `exploration_id`，以及 `status`、`queued`、`paused` 等运行字段。 | 新版要从任务中提取评估记录的展示字段和历史时间，单独建模云端管理状态。 [任务表](../db/schema.sql#L540) |
| `task_scope` | `task_id` 引用任务。`kind='company'` 的行用 `company_id` 引用公司。同一个任务可以写入多行公司关联。 | 迁移要同时检查 `tasks.company_id` 和这些关联行。涉及多家公司时，需要业务负责人确认归属。 [任务范围表](../db/schema.sql#L785) · [关联写入](../db/tasks.go#L357) |
| `assets`、`task_asset_links` | `assets` 有可空的 `company_id`、`company_source` 和旧关联数组 `task_ids`。域名、HTTP URL 等按资产类型在整个库去重。关联表以 `(task_id, asset_id)` 为主键，两个 ID 各自引用一张表。 | 一条旧资产可能关联多个任务。新库按应用独立去重，关联表也要校验两端属于同一个应用。资产类型 `app` 继续表示资产分类。 [资产表和索引](../db/schema.sql#L41-L95) · [任务资产关系](../db/schema.sql#L691) |
| `findings` | `id` 是主键，有 `name`、`severity`、`status`、`summary`、`report`。可空的 `task_id` 引用任务，任务删除时会被置空。`asset_ids` 是 JSON 数组。 | 有任务关联时可从经过确认的任务推导归属。缺少任务的发现以及 JSON 数组里的资产引用需要单独核对。 [发现表](../db/schema.sql#L1221) |
| `traffic_evidence_snapshots`、`finding_traffic_bindings` | 快照使用文本 `id`，有请求和响应摘要、正文哈希与长度。绑定表用 `finding_id` 和 `snapshot_id` 连接两者。正文当前可按哈希从本地文件读取。 | 授权要沿着应用、评估记录、附件来判断。迁移时只提取获准的脱敏证据，不直接复制原始正文目录。 [快照和绑定](../db/schema.sql#L1302-L1329) · [正文存储](../evidence/store.go#L24-L41) |
| `task_archives` | `task_id` 唯一并引用任务。有 `state`、`archive_path`、`sha256`、大小和任务快照字段。归档包可放本地或 S3 兼容存储。 | 归档表示数据来源。云端需要自己的附件元数据和恢复许可，避免恢复时把原任务状态带入管理库。 [归档表](../db/schema.sql#L617) · [归档存储说明](task-archive-storage.md) |
| `users`、`user_identities`、`user_sessions` | 用户有本地 ID、来源和停用时间。外部身份用 `(provider_id, subject)` 唯一绑定用户。会话有 `user_id`、`expires_at`、`revoked_at`。 | 可以沿用身份与会话布局。应用权限由 IAM 返回，进入应用时仍须独立检查。 [身份和会话表](../db/migrations/0029_users.sql#L14-L88) · [身份查询](../db/users.go#L258) |
| `settings` | `key` 是主键，`value` 是文本，整个实例共用一份值。当前设置页的读写路由要求已登录。 | 平台规则需要结构化字段、独立的动作权限、生效版本和变更记录。 [设置表](../db/schema.sql#L367) · [设置读写](../db/settings.go#L14-L48) · [设置路由](../server/server.go#L986) |

旧库还有会话对话、工作区、活动流、通知等入口。实施时把现有路由和后台读写登记到清单，写清数据来源、访问者、目标范围和是否纳入管理版。工作区路径和活动订阅也要经过审查，它们有各自的读取入口。 [工作区下载](../server/workspace.go#L571) · [活动订阅](../server/server.go#L3651) · [广播实现](../server/broadcast.go)

## 3. 改造后的表结构

云端服务使用一套共享 PostgreSQL 数据库，所有公司与应用在同一套管理表内，通过字段和权限隔离。旧库作为历史导入的来源。选择新增管理表，是因为现有 `tasks` 必须关联探索记录，还承载排队和运行状态。管理服务只需要存评估记录和它的资料，独立的记录结构便于逐批导入和验证。

```mermaid
flowchart TD
    T["公司 / 租户"] --> A["应用"]
    A --> R["评估记录"]
    A --> S["应用资产"]
    R --> F["发现摘要"]
    R --> E["审核过的附件"]
    R --> L["记录与资产的关联"]
    L --> S
```

### 3.1 从旧表到新表

| 旧来源 | 云端表与主要字段 | 数据归属和关键约束 |
| --- | --- | --- |
| 企业公司目录，旧 `companies` 供人工核对 | `cloud.tenants(id, iam_ref, name, status)` | `id` 是内部租户 ID，`iam_ref` 是企业目录中的稳定标识且唯一。停用后冻结访问。 |
| 企业应用目录 | `cloud.applications(tenant_id, id, iam_ref, name, status)` | 主键为 `(tenant_id, id)`。同一租户的 `iam_ref` 唯一。应用归属创建后固定，停用使用状态字段。 |
| `tasks` 及获准的历史评估材料 | `cloud.assessment_records(tenant_id, app_id, id, title, summary, status, created_by, updated_by, created_at, updated_at, version)` | 主键为 `(tenant_id, app_id, id)`，两个范围字段均必填。管理状态为草稿、已评审或已归档。导入时间和历史发生时间分字段保存。 |
| `assets` | `cloud.assessment_assets(tenant_id, app_id, id, kind, asset_key, display_name)` | 同一应用内按 `(kind, asset_key)` 去重。不同应用可以各有一条名称和资产键相同的记录。 |
| `task_asset_links` 和 `assets.task_ids` | `cloud.assessment_record_assets(tenant_id, app_id, record_id, asset_id)` | 四列为主键，两个组合外键分别约束记录和资产。到资产的反向索引以范围和资产 ID 开头。 |
| `findings` 与审核后的资产引用 | `cloud.assessment_findings(tenant_id, app_id, id, record_id, title, severity, summary, review_status)`，`cloud.assessment_finding_assets(tenant_id, app_id, finding_id, asset_id)` | 发现通过组合外键引用同应用的评估记录。资产引用改为关系表，分别约束发现和资产的范围。 |
| 经审核的证据文件与归档资料 | `cloud.assessment_attachments(tenant_id, app_id, id, record_id, finding_id, object_key, object_version, sha256, byte_size, filename, content_type, state)` | `record_id` 必填。`finding_id` 可选，填入时还须匹配同一评估记录。文件路径及对象版本由后端登记，文件就绪后才能下载。 |
| 业务操作记录 | `cloud.app_audit_events(tenant_id, app_id, id, actor_user_id, action, resource_type, resource_id, request_id, policy_version, outcome, created_at)` | 业务审计属于具体应用。索引以 `(tenant_id, app_id, created_at, id)` 开头。写入后保留，运行账号只获得所需的追加权限。 |
| 外部身份与登录 | 沿用 `users`、`user_identities`、`user_sessions` 的结构，在管理库建立独立会话数据 | 企业用户通过可信提供方和稳定主体关联。登录用户由会话确定。IAM 应用权限在会话有效期内独立刷新。 |

`created_by`、`updated_by` 引用管理库的用户。由迁移导入的旧记录如果没有可信的个人操作者，保留为空，并在导入台账记录导入批次与来源。应用授权由 IAM 建立和撤销，管理库保存公司与应用目录、身份、会话和审计。对浏览器，所有数据库 ID 以字符串传递，避免 JavaScript 对大整数进行舍入。

### 3.2 两个 ID 怎样真正限制一条关联

假设「采购」在租户 10、应用 101，「报销」在租户 10、应用 102。采购记录的组合键里有 `(10, 101)`。连接表用同样两个字段去找记录和资产。即使传入一个报销资产的 ID，也无法满足指向采购资产的外键。下面的 SQL 保留了运行这个例子需要的目录、评估、资产和关联字段。操作者字段及其外键按上表在正式迁移中补齐。

```sql
CREATE SCHEMA cloud;

CREATE TABLE cloud.tenants (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    iam_ref text NOT NULL UNIQUE,
    name text NOT NULL,
    status text NOT NULL CHECK (status IN ('active', 'disabled'))
);

CREATE TABLE cloud.applications (
    tenant_id bigint NOT NULL REFERENCES cloud.tenants (id),
    id bigint GENERATED ALWAYS AS IDENTITY,
    iam_ref text NOT NULL,
    name text NOT NULL,
    status text NOT NULL CHECK (status IN ('active', 'disabled')),
    PRIMARY KEY (tenant_id, id),
    UNIQUE (tenant_id, iam_ref)
);

CREATE TABLE cloud.assessment_records (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    id bigint GENERATED ALWAYS AS IDENTITY,
    title text NOT NULL,
    summary text NOT NULL DEFAULT '',
    status text NOT NULL CHECK (status IN ('draft', 'reviewed', 'archived')),
    version bigint NOT NULL DEFAULT 1 CHECK (version > 0),
    occurred_at timestamptz,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, app_id, id),
    FOREIGN KEY (tenant_id, app_id) REFERENCES cloud.applications (tenant_id, id)
);

CREATE INDEX assessment_records_page_idx
    ON cloud.assessment_records (tenant_id, app_id, updated_at DESC, id DESC);

CREATE TABLE cloud.assessment_assets (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    id bigint GENERATED ALWAYS AS IDENTITY,
    kind text NOT NULL,
    asset_key text NOT NULL,
    display_name text NOT NULL,
    PRIMARY KEY (tenant_id, app_id, id),
    UNIQUE (tenant_id, app_id, kind, asset_key),
    FOREIGN KEY (tenant_id, app_id) REFERENCES cloud.applications (tenant_id, id)
);

CREATE TABLE cloud.assessment_record_assets (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    record_id bigint NOT NULL,
    asset_id bigint NOT NULL,
    PRIMARY KEY (tenant_id, app_id, record_id, asset_id),
    FOREIGN KEY (tenant_id, app_id, record_id)
        REFERENCES cloud.assessment_records (tenant_id, app_id, id),
    FOREIGN KEY (tenant_id, app_id, asset_id)
        REFERENCES cloud.assessment_assets (tenant_id, app_id, id)
);

CREATE INDEX assessment_record_assets_reverse_idx
    ON cloud.assessment_record_assets (tenant_id, app_id, asset_id, record_id);
```

评估发现、附件和审计按同一原则建表。若附件要关联一条发现，先在发现表建立 `UNIQUE (tenant_id, app_id, record_id, id)`，再用这四列做外键。这样即使两条记录属于同一应用，也不能把甲记录的附件挂到乙记录的发现上。应用停用通过目录状态生效，业务外键保持完整，归档和删除由单独的保留规则处理。

### 3.3 查询范围与数据库的第二道防线

服务端先从已授权请求取出范围，再开启事务。所有应用数据方法都接收这个范围，例如 `GetRecord(ctx, scope, id)` 和 `ListRecords(ctx, scope, filter, cursor)`。详情查询始终匹配 `WHERE tenant_id = $1 AND app_id = $2 AND id = $3`，列表、总数和导出复用同一范围和过滤条件。跨表查询同时连接两个范围字段。创建时由服务端填入范围，更新接口只接受业务字段。批量操作先在当前范围内核对所有 ID，发现一条不属于当前范围就整批拒绝。

在 PostgreSQL 为每张应用级表加行级安全，也就是即使某条查询遗漏筛选条件，数据库仍按当前事务的范围限制读写。执行事务内的 `set_config('artex.tenant_id', $1, true)` 和 `set_config('artex.app_id', $2, true)`，参数来自已经校验的授权范围。第三个参数为 `true`，表示事务结束后配置自动失效，连接池里的下一次请求会重新设置。读取用 `USING`，插入和更新用 `WITH CHECK`。

```sql
-- cloud_app_runtime 由部署流程创建，拥有所需表权限，受行级安全约束。
ALTER TABLE cloud.assessment_records ENABLE ROW LEVEL SECURITY;
ALTER TABLE cloud.assessment_records FORCE ROW LEVEL SECURITY;

CREATE POLICY assessment_records_scope ON cloud.assessment_records
    TO cloud_app_runtime
    USING (
        tenant_id = nullif(current_setting('artex.tenant_id', true), '')::bigint
        AND app_id = nullif(current_setting('artex.app_id', true), '')::bigint
    )
    WITH CHECK (
        tenant_id = nullif(current_setting('artex.tenant_id', true), '')::bigint
        AND app_id = nullif(current_setting('artex.app_id', true), '')::bigint
    );
```

运行角色既不拥有业务表，也不持有数据库的 `BYPASSRLS` 权限。所有查询都使用开启事务时得到的连接。验收时让事务交替访问「采购」与「报销」，再用同一连接执行一个没有范围的事务，验证查询返回空结果、写入被数据库拒绝。平台规则和身份查询使用各自的受限权限，规则管理角色无需读取业务表。

## 4. 登录、切换和权限怎么接起来

### 4.1 先把企业身份接到现有会话结构

现有 `GetUserByIdentity(providerID, subject)` 已能按外部主体找用户，`GetSession` 会联查用户的停用状态。人员一复用这一思路，给云端管理服务建立企业登录入口。企业支持 OIDC 时，用授权码流程与 PKCE，服务端处理回调并验证 `state`、`nonce`、签名、签发方、受众和有效期。企业只提供 SAML 时，改由 SAML 适配器校验受信任的断言并提取稳定主体，之后走同样的应用流程。第一周由人员一与企业身份团队确定协议、稳定主体、回调地址和测试账号。 [身份查询](../db/users.go#L258) · [会话检查数据](../db/users.go#L310)

回调成功后，服务端按 `(provider_id, subject)` 查找或创建个人账号。在同一个事务中建立账号及身份绑定，并发首次登录时根据身份的唯一约束复用已经建立的账号。邮箱和显示名作为资料更新。查到停用账号则拒绝登录。同域 Cookie 保存随机的会话凭证，数据库只保存其摘要及用户和有效期。`HttpOnly` 避免前端脚本读取凭证，`Secure` 要求 HTTPS。写入请求校验来源并使用防跨站请求令牌。退出时撤销服务端会话。云端入口只登记企业登录及其回调、会话查询和登出，原 `/setup` 和本地密码入口留在旧部署。 [现有登录和设置路由](../server/server.go#L825-L829) · [前端登录状态处理](../web/src/lib/auth.ts)

### 4.2 IAM 负责权限，ARTEX 把权限用到每次请求

人员一先实现一个可替换的权限接口。输入是经过验证的企业身份，输出包括权限有效期限、平台权限，以及若干组「公司稳定 ID、应用稳定 ID、动作」。公司和应用的外部 ID 通过云端目录映射到数据库内部 ID。IAM 接口的基地址和服务凭据只在服务端配置。

| IAM 返回的权限 | 系统处理 |
| --- | --- |
| 小林在「采购」拥有 `records.read`、`records.write`，在「报销」拥有 `records.read` | 两个应用都出现在切换器里。「采购」可编辑，「报销」只读。导出需要单独的 `records.export`。 |
| 小周只有「采购」的 `records.read` | 只显示「采购」。复制来的报销地址进入权限检查后显示无权打开。 |
| 管理员拥有 `platform.policy.read`、`platform.policy.edit`、`platform.policy.publish` | 显示全局规则界面。查看某个公司的评估记录仍须通过 IAM 授予该应用的权限。 |
| 授权为空，或授权指向未登记、已停用的应用 | 后端只认已登记且启用的公司与应用和已知动作。无应用权限时，员工能看到已登录状态和空的应用列表。 |

优先向企业 IAM 查询应用级权限。若企业提供 SSO 令牌声明或目录同步，也要先确认可表达同样的应用级动作、有效期和停用信息，再接到相同接口。开发阶段用固定的合成身份和模拟 IAM 开发，真实接口替换以后复用同一套用例。

首版建议普通读取的授权快照最多缓存 60 秒，且不晚于 IAM 授权或会话的过期时间。变更记录、导出下载和管理规则前重新向 IAM 确认相关动作。IAM 刷新失败且没有有效授权时，业务接口返回暂不可用，不返回旧数据。若企业支持撤权事件，收到后清除各实例的相关权限缓存。第一周和 IAM 团队约定端到端撤权时限时，把上游同步延迟也算进去。测试要覆盖用户停用、仅撤掉一个应用、以及 IAM 不可用三种情况。

### 4.3 一个请求经过哪些检查

以小林打开采购记录 119 为例，拟新增的路由是 `GET /api/cloud/tenants/10/apps/101/records/119`。

1. 云端路由根据会话找到个人账号，检查会话有效且用户启用。
2. 授权层把 URL 里的两个 ID 当作请求的范围。它检查应用 101 属于租户 10、二者启用，以及小林在该应用有 `records.read`。通过以后才创建带用户、租户、应用和动作的请求上下文。
3. 评估记录处理器在带范围的事务里读取 `(10, 101, 119)`。要修改记录时则检查 `records.write`，根据客户端提交的版本做乐观并发控制。保存事务同时写入审计，记录操作者、范围、动作、对象和结果。
4. 会话失效返回 401，前端引导重新登录。已能进入应用但缺少该动作时返回 403。请求的应用不可见，或记录在该应用查不到，统一返回 404。接口用相同响应处理不存在的 ID 和属于别的应用的 ID。

| 拟新增接口 | 返回或修改什么 | 权限边界 |
| --- | --- | --- |
| `GET /api/cloud/me` | 当前员工和会话状态 | 有效会话 |
| `GET /api/cloud/spaces` | 已授权的公司与应用、每个应用的动作集合，以及个人的平台动作 | 由服务端按当前员工的 IAM 授权筛选 |
| `GET /api/cloud/tenants/{tenant}/apps/{app}/records` 和 `GET .../records/{record}` | 分页的评估记录、单条详情 | `records.read`，总数与数据查询使用相同范围 |
| `POST .../records`、`PATCH .../records/{record}` | 创建记录、更新元数据及评审状态 | `records.write`。更新时带 `If-Match` 提交原版本。版本冲突返回 412，重新读取后再编辑。 |
| `GET .../records/{record}/findings` 和 `GET .../records/{record}/attachments/{attachment}/content` | 发现摘要和已审核附件 | 服务端从同一应用内的记录查找关联。下载另验 `attachments.download`。 |
| `GET .../records/export` | 当前应用的评估记录导出 | `records.export`，后端应用全局规则版本和行数上限。 |
| `GET /api/cloud/admin/policies/current`、`POST /api/cloud/admin/policy-drafts`、`PATCH /api/cloud/admin/policy-drafts/{id}` | 查看生效策略、建立和编辑草稿 | 查看用 `platform.policy.read`，编辑用 `platform.policy.edit`。 |
| `POST /api/cloud/admin/policy-drafts/{id}/approve` 和 `POST /api/cloud/admin/policy-drafts/{id}/publish` | 审核草稿修订和发布新版本 | 分别校验 `platform.policy.approve` 和 `platform.policy.publish`。平台权限按企业审批职责配置。 |

上表中的 `...` 代表 `/api/cloud/tenants/{tenant}/apps/{app}`。所有路由登记明确的动作。应用级路由共用检查范围的中间件，平台路由共用平台权限检查。旧 `/api/tasks` 和云端记录 API 分属各自的服务入口，云端路由清单只登记经过验收的管理动作。 [现有登记方式](../server/routes.go#L13-L30)

### 4.4 页面具体改哪里

现有 `(main)/layout.tsx` 读取前端令牌决定是否进入主界面，切换器把「所有公司」存为 `null`。新建管理端页面组，入口调用 `/api/cloud/me` 检查会话，再调用 `/api/cloud/spaces` 生成两级切换器。有多个可用应用时给出选择。没有应用权限时展示空状态。具备平台权限的账号可从同一页面进入平台管理。原侧栏组件的展示可复用，数据来源和页面状态要替换。 [现有页面鉴权](../web/src/app/(main)/layout.tsx#L31-L46) · [切换状态](../web/src/stores/company/company-store.ts#L7-L24)

建议管理页面使用静态路由，例如 `/cloud/records?tenant=10&app=101&record=119`。这能沿用项目的 Next.js 静态导出方式，新开一个应用无需重建页面路由。应用 ID 存在当前标签页的地址里。数据加载层用这两个 ID 生成 API 路径和缓存键。切换时取消旧请求、清空旧列表和选择项，再加载新数据。已经发出但未能取消的响应，通过检查它所属的范围防止覆盖新页面。浏览器在授权快照到期前重新检查当前应用，撤权时清空画面并返回选择页。 [静态导出配置](../web/next.config.mjs)

管理端首版展示审批过的记录和审计时间线，可分页加载。现有活动流使用任务 ID 订阅并补发历史，属于旧入口清单中的独立项目。云端管理页只读取按公司与应用授权的审计查询。 [现有活动流](../server/server.go#L3651) · [事件订阅索引](../server/broadcast.go)

## 5. 云服务管理员怎么改全局规则

首版把全局规则做成有类型的数据。示例包括最大保留天数、单次导出行数上限、必须审计的动作。保留规则在首版展示生效期限和预览结果。实际清理需等保留要求、归档备份和恢复演练通过后启用。

| 拟新增表 | 关键字段 | 写入方式 |
| --- | --- | --- |
| `cloud.platform_policy_drafts` | `id` 主键，`base_version`、`revision`、`retention_max_days`、`export_max_rows`、`audit_actions`、`reason`、`created_by`、`approved_by`、`state` | 有编辑权限的管理员保存草稿。草稿每次更新增加修订号。内容变化后重新审核。 |
| `cloud.platform_policy_versions` | `version` 主键，规则字段完整副本，`draft_id`、`published_by`、`published_at`、`restored_from_version` | 发布生成一行完整快照。已发布行按历史记录保存。 |
| `cloud.platform_policy_current` | 固定主键 `id=1`，`version` 引用已发布版本 | 同一个事务里增加版本、切换生效指针并写审计。 |
| `cloud.app_policy_overrides` | `(tenant_id, app_id)` 为主键并引用应用。有可空的保留期限和导出上限、附加审计动作、`revision`、`updated_by` | 应用配置动作由 IAM 单独授予。应用级字段受行级安全保护。 |
| `cloud.platform_audit_events` | `id` 主键，`actor_user_id`、`action`、`entity_id`、`policy_version`、`request_id`、`outcome`、`created_at` | 审批、发布、回滚和目录变更都记录。管理审计权限和业务读取权限分开。 |

发布事务先锁定当前版本行，核对审批的草稿修订号及 `base_version`。如果另一位管理员已发布了新版本，本次返回冲突，界面展示最新规则供重新确认。回滚也从当前版本创建一份草稿，依据所选旧版本填充内容，审核后发布成新的版本。审计能查到操作者以及回滚来源。

读导出策略时从数据库取得当前版本和应用覆盖值。数值上限取两者中较严格的一项，额外审计动作取并集，平台规定的审计动作总是生效。例如平台上限 500 条，应用可以设为 200 条。若平台随后降到 100 条，运行时就按 100 条处理。一次导出全程使用开始时确认的规则版本，将版本和实际条数写入审计。现有 `settings` 中的键逐项登记，只有与云端管理有关的键按新规则结构迁入。 [现有全局设置存储](../db/settings.go#L14-L48)

## 6. 旧数据怎么迁，文件怎么交付

### 6.1 从旧任务认领一个应用

迁移以经授权的只读旧库快照和脱敏资料清单为输入。先建立企业公司、企业应用到云端内部 ID 的对应关系，再由业务负责人认领旧记录。现有公司 ID 是辅助信息。旧库没有企业应用 ID，迁移程序无法只凭域名或任务名可靠地决定应用。

| 示例 | 迁移判断 | 写入结果 |
| --- | --- | --- |
| 旧任务 72 在 `tasks.company_id` 和公司范围行都指向甲公司，负责人确认归采购 | 确认源任务只对应 `(10, 101)`，迁移已批准的标题、摘要和历史时间 | 建立评估记录 119。台账记录旧任务 72 与新键 `(10, 101, 119)` 的关系。 |
| 旧发现 88 的 `task_id=72` | 继承已认领的任务归属，核对关联资产是否也已获准进入采购 | 发现写入 `(10, 101)` 并引用记录 119。资产通过关系表关联。 |
| 旧任务 73 同时关联甲、乙两公司，或数据没有公司、应用信息 | 登入待处理清单，请负责人确认是否能划归唯一应用 | 待归属记录保留在旧快照和台账中。 |
| 一份旧证据被不同应用的记录共同引用 | 审核证据内容和每个引用，核对附件能否单独归属并脱敏 | 首版只迁入可明确归属的副本，其余逐项确认。 |

资产关联先读 `task_asset_links`，再用 `assets.task_ids` 对照并补齐经确认的旧关系。发现的 `asset_ids` 逐个转成经确认的关联行。关联缺失、两端应用不同、归档校验不通过的条目进待处理清单。导入时使用目标库生成的新 ID，导入台账保留旧 ID 和映射。 [现有资产数组与关系表](../db/schema.sql#L691-L706) · [发现表](../db/schema.sql#L1221) · [归档版本和校验字段](../db/schema.sql#L617-L647)

### 6.2 分批导入与对账

人员二交付一个离线导入流程。迁移台账限制在发布作业和运维角色内。拟新增 `cloud.import_batches`，记录旧实例标识、快照标识、清单哈希、映射版本、批次状态和批准人。`cloud.import_items` 记录批次、来源表和 ID、数据摘要、目标范围、记录 ID、状态和异常原因。建立来源实例、来源表、来源 ID 的唯一索引，让同一条已确认唯一归属的记录在重跑时复用已生成的新 ID。映射或内容发生变化时先报告差异，确认修订后再导入。

1. **盘点。** 在脱敏快照上统计各表数量、空公司字段、多公司任务、无任务发现、缺失附件。输出每个应用的拟迁入数量和需要负责人确认的条目。
2. **试导。** 写入公司与应用目录，再按「评估记录和资产、发现与关系、附件和台账」的顺序导入。按应用划分事务。导入发生失败时回滚未提交事务，已提交条目按台账重跑，避免重复。
3. **对账。** 按应用比较记录和关系数量、抽查标题和状态、核验对象哈希。把已导入、待认领、拒绝和失败分别统计，每一项都能追溯来源批次。用另一应用的身份验证这些内容无法读取。
4. **切换。** 试点范围的旧库在窗口内暂停写入，再用最后的快照完成增量对账。管理入口只开放验收通过的应用。开通前用实际运行角色检查外键、行级安全和版本。

### 6.3 文件的访问和恢复

附件按环境分桶，桶内对象键由服务端根据租户、应用和附件 ID 生成，例如 `tenants/10/apps/101/attachments/<id>`。文件名只供显示。导入先登记待上传记录，在对象存储写入并验证大小和 SHA-256，然后登记对象版本，把附件标记为就绪。上传中断时按同一附件 ID 补做，数据库找不到已就绪元数据时不对用户提供对象。利用台账清理落在暂存状态的对象，清理前核对引用。 [归档现有校验与恢复说明](task-archive-storage.md#interruption-recovery)

下载时先在数据库校验当前身份、应用、父记录和附件，再从私有存储读取登记的对象及版本。权限变更后重新发起下载会被拒绝。长时间下载受当前授权的有效期约束。数据恢复也按应用核对记录、附件校验值和对象版本，恢复演练只重建管理记录与附件。

## 7. 云端怎么部署和验证

### 7.1 新服务的运行边界

源码现在由 `cmd/artex` 装配服务，`db.Open` 打开连接时还会自动建库、执行基础 Schema 和编号迁移、写入内置数据。运维文档明确说明现有服务启动会调度和恢复符合条件的任务。现有 Helm 和 Compose 可以帮助识别依赖，管理服务需要独立的启动入口。 [程序装配](../cmd/artex/main.go#L248) · [数据库启动](../db/db.go#L178-L225) · [现有恢复行为](OPS.md#L78-L83) · [Helm 面板配置](../deploy/helm/artex/templates/panel.yaml)

| 部件 | 拟改动与部署要求 |
| --- | --- |
| 管理服务 | 拟新增 `cmd/artex-admin`、`server/cloudadmin`。程序装配云端管理路由、SSO、IAM、数据和审计。逐项核对启动过程、路由表及容器组件，确保服务仅装配管理能力。HTTPS 由企业内网入口提供，页面和 API 同域。 |
| Web | 拟在 `web/src/app/(cloud)/cloud` 建立独立入口、记录页和全局规则页。发布管理端静态页面及其资源。构建流水线以测试验证真实登录入口及云端路由，模拟开发身份只用于测试环境。 |
| PostgreSQL | 使用管理库和 `cloud` Schema。拟在 `db/cloud/migrations` 放独立的编号迁移，由单独发布作业执行，并记录校验和。管理服务仅连接预建库和检查版本。日常的应用数据、平台规则和用户会话使用限定权限的账号，迁移账号单独保管。 |
| 对象存储与凭据 | 选择企业私网的私有对象存储，开启加密和版本控制。开发、测试、试点环境各自使用数据库、会话和存储。密钥由企业密钥服务或运行身份提供。出站依赖限定到身份、授权、数据库、对象存储和遥测服务。 |
| 健康与日志 | 进程健康只验证存活，内部就绪检查校验数据库可连通与版本可用。记录 IAM 刷新失败、拒绝率、导入差异、附件故障、审计写入失败及策略发布冲突。用请求 ID 串联服务日志和审计，日志只保留必要诊断字段。 |

管理服务的迁移作业沿用「编号文件、校验和、前向迁移」的仓库约定。先在空库执行迁移，再对脱敏历史输入重跑导入。测试环境完成 SSO 回调、IAM 授权与撤权、账号停用和附件访问验证后，打同一版本的制品进入试点。人员三基于仓库现有 PostgreSQL 和前端 CI 增加管理端检查。 [现有迁移机制](../db/migrate.go#L95) · [CI 的 PostgreSQL 服务](../.github/workflows/ci.yml#L63) · [前端 CI](../.github/workflows/ci.yml#L209)

### 7.2 验收以同一组数据贯穿前后端

预置甲公司「采购」`(10, 101)`、「报销」`(10, 102)`、乙公司「采购」`(20, 201)`。每个应用有同名资产、不同记录和不同附件。用小林、小周、乙公司员工、平台管理员四个身份执行以下用例，另加无应用权限的员工。

| 用例 | 期望结果 |
| --- | --- |
| 应用切换和多人协作 | 小林的两个已授权应用分别在两个标签页打开。小周只能看甲公司采购。测试中再授予小周采购的维护权限，与小林同时编辑同一条记录，冲突时按版本提示重新读取。 |
| API 与实际存储隔离 | 用采购会话访问报销记录或乙公司的列表、详情、统计、导出、批量修改、附件时，全部遵守范围。替换关联表一端的应用后外键拒绝写入。同名资产仅在同一应用内触发重复。 |
| 连接复用和无范围访问 | 以应用运行角色在同一连接上依次进入两个应用，再执行无范围事务。对真实 PostgreSQL 按预期限制查询、写入和更新，并核对其它应用统计无变化。 |
| 旧响应与撤权 | 慢请求发出后切换到另一应用，旧响应无法更新界面。撤掉小林的报销权限后，等待约定时限，报销页及直达 API 均失去访问，采购权限继续有效。 |
| 平台规则和审计 | 普通应用员工发布规则失败。管理员并发发布一条规则时只有一个操作成功。用同一条样本验证导出限额、回滚的新版本以及审计链。只具备平台权限时应用数据不可见。 |
| 演练回滚 | 导入一半中断再重跑，最终条数、归属和对象哈希一致。用指定恢复点重建管理库与附件，验证每个应用的数据与使用权限。管理服务重启后只开放批准的管理端点。 |

### 7.3 出问题怎么退回

切换前，人员二与人员三共同保存数据库恢复点、对应版本的对象清单和密钥恢复信息，在隔离环境恢复并抽查。试点出现权限错误、跨应用数据暴露或数据对账失败时，先关试点入口并暂停写入，保留审计和切换后的新增记录。应用版本回退要配合兼容的数据库版本。仓库迁移为前向迁移，因此恢复演练采用兼容快照，并由数据负责人确认新增记录如何补录或重放。 [现有备份与恢复约定](OPS.md#3-backup-and-restore)

## 8. 三个人怎么把方案做完

### 8.1 每个人读什么、改什么、交什么

| 人员 | 源码走读 | 负责的改动和交付 | 交叉复核 |
| --- | --- | --- | --- |
| 人员一，身份与治理 | 从 `server/auth.go`、`server/routes.go`、`db/users.go`、`db/settings.go` 追到会话与设置路由，列出旧权限和拟新增的动作。 | 管理端 SSO、IAM 适配器、会话和鉴权中间件。`/me` 与 `/spaces` 的接口契约。规则草稿、发布、审计和回滚 API。交付 IAM 模拟实现与企业联调记录。 | 复核人员二的范围参数和数据库隔离用例。 |
| 人员二，数据与迁移 | 从 `db/schema.sql`、`db/tasks.go`、`db/assets.go`、`db/findings.go` 和归档代码整理旧表、空值、关联、索引和文件路径。 | 新表与迁移脚本、带范围的读写层、记录列表和详情、导入台账、附件取用与恢复。交付表结构图、脱敏演练结果和 PostgreSQL 隔离测试。 | 复核人员三的对象存储、数据库角色和恢复方案。 |
| 人员三，界面与上线 | 从登录页、公司切换器、任务页和 API 封装追到路由。核对 `cmd/artex`、Helm 和 CI 在构建、启动和恢复时的行为。 | 管理端页面、切换与缓存、规则界面。拟新增管理入口和云端部署清单，负责流水线、监控和试点回退。交付双标签页演示及运维验收记录。 | 复核人员一的登录状态、撤权和管理员行为，联合验证浏览器到数据库的完整路径。 |

第一周先共用一份记录清单。每一行写清页面或 API、后端读取函数、表或对象路径、拟采用的权限、负责人和验收用例。先评审接口和测试数据，再并行提交数据库迁移、鉴权和管理页面，集成时共同跑通「采购的一条评估记录」。每组扩展把读取、写入和越权拒绝用例一起提交。可以用 AI 辅助定位调用、写迁移草案和生成合成数据。鉴权逻辑、表约束、导入映射和部署权限由负责人及复核人共同检查。

### 8.2 以五周安排首轮试点

| 时间 | 人员一 | 人员二 | 人员三 | 当周交付 |
| --- | --- | --- | --- | --- |
| 第 1 周 | 确认 SSO 协议候选、IAM 授权来源、撤权时限和动作模型 | 盘点旧表、关联、归档及迁移样本，确认公司与应用 ID 模型 | 核对路由和页面入口，确认内网域名、托管数据库、私有存储和试点环境 | 源码清单、接口契约、表结构评审和合成数据。安排企业 SSO/IAM 联调。 |
| 第 2 周 | 建立模拟身份、会话、应用授权与路由检查 | 落地公司、应用和记录表，完成第一条记录的范围读写 | 完成云端页面入口、应用选择和记录列表详情 | 三人用模拟身份走通两个公司的三应用用例，并验证权限由后端控制。 |
| 第 3 周 | 完成全局规则和审计 API，测试撤权及缓存过期 | 扩展发现、关联和附件表，完成一轮导入重跑与对账 | 接全局规则界面、导出状态和多标签页测试，完成测试环境流水线 | 用真实 PostgreSQL 验证范围约束和批量隔离，记录恢复演练结果。 |
| 第 4 周 | 接入企业测试 SSO/IAM，验证个人停用和应用撤权 | 演练脱敏快照导入，和业务负责人确认差异 | 部署测试环境，完成跨应用验收与回退演练 | 企业身份和授权验收通过，部署及数据恢复可重复执行。 |
| 第 5 周 | 检查授权与审计指标，协同 IAM 团队处理试点问题 | 迁入获准的少量历史资料，完成切换后对账 | 开放少量试点应用，监控状态并记录发布结果 | 试点负责人、身份团队和运维确认结果，再决定后续开放批次。 |

五周是三人并行的初步估算。企业接口与旧数据归属需要在第一周确认负责人和反馈日期。外部联调排期延后时继续走模拟验收和数据演练，试点入口以真实身份、授权和数据验证为开通条件。
