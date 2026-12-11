# 多租版 ARTEX 改造与部署方案

这里把当前仓库的版本称为**原版 ARTEX**，把改造后的应用称为**多租版 ARTEX**。本方案以评估资料管理、企业登录与权限、全局规则和审计为范围，为这些功能设计了 15 张表，沿用原版 ARTEX 的表名。多租版 ARTEX 按独立应用开发并从空库部署，公司、应用和业务资料都从头登记或新建。

原版 ARTEX 的 74 张 PostgreSQL 表和 9 张 SQLite 表都已经核对。15 张是当前功能范围所需的表数。其他表仍然服务于原版 ARTEX 的相应功能，是否纳入建表清单取决于多租版 ARTEX 要提供哪些功能。 [数据库表核查清单](cloud-multitenancy-table-inventory.zh-CN.md)

## 小林怎样在两个应用之间切换

小林和小周都在甲公司。小林负责采购系统和报销系统，小周只负责采购系统。两人用企业账号登录多租版 ARTEX。小林能在页面上看到「甲公司」下的「采购」和「报销」，小周只看到「采购」。两人都有采购的维护权限，可以共同维护同一条采购评估记录。记录里放评估标题、发现的问题摘要和经审核的附件。

每家公司是一个**租户**，采购系统和报销系统是这个租户下两个**应用**。假设甲公司的编号是 10，采购应用的编号是 101，报销应用的编号是 102。采购评估记录保存 `tenant_id=10` 和 `app_id=101`，表示它属于甲公司的采购应用。相关员工可以共享采购的资料，个人编号用来查权限和记下谁做了操作。这些资料可以存放在同一个数据库里，依靠公司和应用编号隔离。

企业单点登录（SSO）确认这个人是谁，企业身份与访问管理系统（IAM）提供他能访问的公司、应用和动作。小林有采购写入权限和报销查看权限，小周只有采购权限。如果小周收到一条报销记录的直达链接，后台会检查他的报销权限并拒绝这次访问。

## 为什么这份方案选了 15 张表

多租改造解决的是谁可以读写哪家公司的哪个应用。从空库部署决定了系统里的记录从哪里开始。需要建哪些表，由员工在多租版 ARTEX 中要完成的操作决定。

例如采购的一条发现变更了状态。本方案让员工在采购页面看到新状态，并在 `activity` 中留下操作记录。如果多租版 ARTEX 还要把变更发到采购团队的通知渠道，就要能保存发给谁、发生了什么、有没有发成功。原版 ARTEX 用 `notification_channels`、`notification_events` 和 `notification_deliveries` 分别保存这三类信息。采用原版 ARTEX 的通知功能时，这三张表都要纳入评审，并核对渠道、事件和投递记录归属的是同一个应用。 [原版 ARTEX 的通知渠道](../db/schema.sql#L1479) · [通知事件](../db/schema.sql#L1519) · [投递记录](../db/schema.sql#L1537)

同样，原版 ARTEX 保存任务运行过程、模型配置和流量记录的表，都有具体的使用者。这份方案的运行范围是评估记录和经审核附件的管理，相关表在清单里标为「本方案未纳入」。这个标记说明省略了哪项功能及其数据，便于确认交付范围。 [原版功能与表的依赖](cloud-multitenancy-table-inventory.zh-CN.md#当前方案未纳入的表)

## 原版 ARTEX 的公司和任务是怎样存的

原版 ARTEX 已有公司切换器。假设甲公司在原版 ARTEX 的编号是 7，任务页切过去后会请求 `/api/tasks?company=7`。这里的地址是页面向后台读数据的接口。选「所有公司」时，这个公司编号会被省略。后台先确认用户已登录，再从管理任务的代码中取出任务列表，按公司筛选。打开某条任务详情则走另一个接口，按任务编号查找。多租版 ARTEX 要让列表、详情和修改操作在查资料之前都检查公司的具体应用。 [原版 ARTEX 的切换器](../web/src/app/(main)/_components/sidebar/company-switcher.tsx#L31) · [公司选项](../web/src/stores/company/company-store.ts#L7-L31) · [任务列表](../server/server.go#L1301) · [任务详情](../server/server.go#L2254) · [接口权限](../server/perm/perm.go#L14)

原版 ARTEX 的 `companies` 存公司，一行有一个公司编号。`company_scope` 用 `company_id` 关联公司并保存范围条目。`tasks` 同时保存任务资料和运行状态，公司的编号可以为空，任务还可以通过 `task_scope` 关联多家公司。多租版 ARTEX 会继续使用表名 `companies`、`company_scope`、`tasks`，并把公司的应用和每条记录的归属定清楚。 [公司表](../db/schema.sql#L28-L35) · [公司范围表](../db/schema.sql#L116) · [任务表](../db/schema.sql#L540-L572) · [任务范围表](../db/schema.sql#L785-L808)

## 多租版 ARTEX 怎样改造这些表

| 沿用的表名 | 多租版 ARTEX 的字段和用途 | 举例 |
| --- | --- | --- |
| `companies` | 保留公司编号 `id` 和名称，增加在企业 IAM 中的稳定标识和启用状态。 | 第 10 号公司是甲公司。 |
| `company_scope` | 每行登记公司下的一个应用。用 `tenant_id` 连接公司，行的 `id` 作为应用编号，保存企业应用标识、显示名称和启用状态。 | 第 101 号应用是甲公司采购，第 102 号是甲公司报销。 |
| `tasks` | 保留名称、描述、分类和时间字段，增加必填的 `tenant_id`、`app_id`。数据库里的 `tasks` 在多租版 ARTEX 中用于保存评估记录，状态为草稿、已评审和已归档。 | 采购记录可以用 `(10, 101, 119)` 找到。 |

这么做使公司和应用改名后仍能用企业目录里的稳定标识找到原来的条目。每条业务记录都有明确的公司和应用。原版 ARTEX 的 `task_categories` 在整个库里按名称去重。改造后，采购和报销可以各自建一个「待评审」分类，因为数据库只在同一应用内判断分类是否重复。资产的规则相同，例如两个应用可以各自记录一张名为「登录页」的资产，修改采购的登录页资料只影响采购。 [原版 ARTEX 的分类表](../db/schema.sql#L528-L535) · [资产索引](../db/schema.sql#L41-L95)

在本方案设计的 15 张表中，七张保存应用里的资料和操作记录，必须同时填公司和应用编号。公司目录、应用目录、员工身份、登录状态和平台规则各按自己的范围保存。具体字段、所保留的键和需要调整的关系在[逐表清单](cloud-multitenancy-table-inventory.zh-CN.md#多租版-artex-沿用并改造的表)里核对。

### 怎样保证关联也在同一个应用

一条评估记录可以关联多个资产，关系放在 `task_asset_links`。多租版 ARTEX 会让每行同时保存公司、应用、评估记录和资产编号。加上可选的发现编号后，同一张表也能保存「这个问题涉及哪个资产」。这时除了核对资产属于本应用，还要核对发现属于这条评估记录。 [原版 ARTEX 的资产关系](../db/schema.sql#L694) · [发现字段](../db/schema.sql#L1221)

数据库用**外键**检查关系里引用的对象确实存在。比如要给采购记录 119 加一条资产关系，后台会传入 `(10, 101)`，数据库也会要求在同一个范围内找到评估记录和资产。如果填入报销的资产编号，在采购应用就找不到它，数据库会拒绝写入。

后台查资料时会主动加公司与应用条件。PostgreSQL 的行级安全再做一次检查，限制本次查询和修改能涉及哪些行。服务端把公司与应用编号交给本次数据库事务，也就是一起处理的一组数据库操作。事务结束后设置失效。即使后续请求复用了同一条数据库连接，也要重新使用当次已授权的范围。列表、统计、搜索、导出和附件下载都用同一套范围判断。

## 多租版 ARTEX 怎样登录并打开记录

原版 ARTEX 已有用户、外部身份和会话表。「会话」是服务端对一次有效登录的记录，包含用户编号、有效期和撤销状态。多租版 ARTEX 沿用 `users`、`user_identities`、`user_sessions`。用户首次用企业 SSO 登录后，服务端用验证过的企业身份提供方和稳定账号编号建立个人记录。之后用同样的身份找到同一个人。浏览器使用受保护的 Cookie 携带会话凭证，用户退出或停用后由服务端撤销。 [原版 ARTEX 的三张身份表](../db/migrations/0029_users.sql#L14-L88) · [身份查询](../db/users.go#L258) · [会话查询](../db/users.go#L310)

页面调用服务端取得 IAM 授权的应用列表，并生成「公司、应用」两级选择。把当前选择放在页面地址里，两个标签页就能一个留在采购、一个留在报销。换应用时清空原列表和已选记录，取消等待中的请求。仍然返回的旧请求也只能更新与它对应的应用。 [原版 ARTEX 的登录判断](../web/src/app/(main)/layout.tsx#L31-L46) · [请求封装](../web/src/lib/api-fetch.ts#L43-L60)

用户打开采购记录 119 时，服务端依据会话确认个人身份，核对应用 101 属于已启用的公司 10，确认员工具有查看权限，再去数据库读取 `(10, 101, 119)`。写入、导出和下载各自检查相应的权限。普通读取可以短时间使用仍有效的授权，权限过期后重新向企业 IAM 查询。缺少有效授权时停止提供业务资料。IAM 收回报销权限后，只影响报销应用，测试用例要确认采购仍可访问。企业登录的协议、授权来源和撤权时效由企业身份团队与开发者在接入时确认。

## 全局规则、附件和审计用哪些原表

平台规则继续写入 `settings`，包括导出上限、资料保留期限和必须审计的操作。一条记录可以是草稿、已经发布的一个版本，或指向当前版本的设置。管理人员有独立的草稿、审批和发布权限。发布时同时保存版本、生效设置和操作记录。若后来需要回滚，就把经审批的旧内容发布成新的版本。应用可在 `company_scope` 自己的那一行收紧规则。比如平台每次导出上限为 500 条，采购设成 200 条，实际就按 200 条处理。平台随后降到 100 条，采购按照更低的 100 条执行。 [原版 ARTEX 的设置表](../db/schema.sql#L367-L371) · [设置读写](../db/settings.go#L14-L48)

评估记录的附件存在私有文件库中。多租版 ARTEX 用 `task_archives` 登记附件属于哪家公司的哪个应用、哪条评估记录，以及文件版本和校验值。每行代表一个附件。同一记录可有多份附件，下载时按记录和附件一起检查应用权限。文件内容校验通过后才开放下载。 [原版 ARTEX 的归档表](../db/schema.sql#L617-L647)

审计用来查明谁在什么时间做了什么。多租版 ARTEX 在 `activity` 按应用保存记录编辑、附件操作和导出等审计，在 `server_logs` 保存平台规则发布与目录变更的审计。管理员如果也要查看采购资料，仍须由 IAM 授予采购应用权限。 [原版 ARTEX 的活动表](../db/schema.sql#L309) · [服务器日志表](../db/schema.sql#L1335)

## 从空环境部署多租版 ARTEX

企业内网通过加密连接（HTTPS）提供多租版 ARTEX 的网页和接口。多租版 ARTEX 使用独立的 PostgreSQL 业务库和私有文件库，接入企业 SSO 与 IAM。测试环境使用与正式环境分开的库、存储和账号。部署凭据由企业统一提供。

原版 ARTEX 在启动时会准备整套数据库和任务运行组件。多租版 ARTEX 以自己的入口启动，装配登录、目录、记录、附件、规则和审计。发布作业在空库建立这 15 张改造后的同名表，在 `schema_migrations` 登记结构版本。网站运行账号只获得业务所需权限，启动时核对结构版本。管理员通过企业登录登记获准的公司和应用并发布初始规则，授权员工在空列表中开始创建资料。 [原版 ARTEX 的启动](../cmd/artex/main.go#L248) · [数据库初始化](../db/db.go#L178-L225) · [版本记录表](../db/migrate.go#L40-L47)

### 要验证哪些结果

- 从空库执行多租版 ARTEX 的建表脚本，核对实际表名与 15 张同名表清单一致。启动网站后再次核对表名和开放的管理接口。
- 用甲公司的采购和报销、乙公司的采购验证七张应用级业务表。分别测试同一应用可正常协作、同公司跨应用和跨公司访问受限，以及缺少范围的数据库读写受限。
- 创建同名分类和资产，两个应用分别保存。用测试数据给采购记录关联报销资产，数据库会拒绝。即使发现与附件在同一应用，也必须属于同一评估记录。
- 核对同一用户的两个标签页各留在各自应用。收回小林的报销权限，验证页面和后台拒绝报销请求，采购仍能访问。
- 验证平台管理员从空库发布初始规则、修改和回滚，并核对审计与导出结果。用测试环境创建的资料验证数据库备份和文件可以一起恢复。

## 三个人分别负责哪些改造

**人员一负责企业身份、应用授权和全局规则。** 从原版 ARTEX 的登录、会话和接口权限代码入手，按多租版 ARTEX 的需求完成企业登录回调和 IAM 权限检查。规则的保存和发布使用 `settings`，平台审计写入 `server_logs`。交付可重复使用的企业账号测试用例和模拟授权数据，与人员二核对范围如何进入数据库。 [原版 ARTEX 的登录](../server/auth.go#L1058) · [路由登记](../server/routes.go#L22-L29)

**人员二负责原表改造、评估资料和附件。** 按清单逐一核对保留的表，设计空库定义、必要字段、关联约束和权限。实现目录、评估记录、分类、资产、发现、附件和应用审计的读写。交付实际建出的表名和隔离验证记录，与人员三核对备份和恢复。 [数据库表核查清单](cloud-multitenancy-table-inventory.zh-CN.md)

**人员三负责页面、部署和验收。** 根据原版 ARTEX 的侧栏和页面调用实现多租版 ARTEX 的应用选择、记录页、附件页及规则页，配置独立入口和空库建表作业。用企业测试账号检查页面和后台得到的权限一致，和人员二逐项验证部署后的数据库与文件库。 [原版 ARTEX 的任务页](../web/src/app/(main)/function/tasks/page.tsx#L293-L299) · [现有前端检查](../.github/workflows/ci.yml#L209)

三人使用同一组公司、应用和合成资料。AI 可协助查找调用、梳理字段和写测试。鉴权、表约束和部署权限由负责实现的人和使用这部分成果的同事一起复核。

## 实现时核对的接口和约束

多租版 ARTEX 的业务接口可用 `/api/cloud/tenants/{tenant}/apps/{app}` 表达公司与应用。将两个编号替换成 10 和 101，表示这次访问甲公司采购。后台逐次核对请求和对象是否属于该应用。查询不到对象时使用同一种「找不到记录」结果。

| 拟新增入口 | 需要的检查 |
| --- | --- |
| `GET /api/cloud/me`、`GET /api/cloud/spaces` | 查询当前会话以及 IAM 授权的应用、动作和平台权限。 |
| 应用路径下的 `GET /records` 和 `GET /records/{id}` | 有 `records.read`。列表、计数和详情一起用公司和应用筛选。 |
| 应用路径下的 `POST /records` 和 `PATCH /records/{id}` | 有 `records.write`。服务端写入范围和操作人，修改时校验记录版本。 |
| 应用路径下的附件登记和下载 | 分别核对附件写入和下载权限，确认附件和记录在当前应用。 |
| 应用路径下的 `GET /records/export` | 有 `records.export`，以当次生效的规则限制结果。 |
| `/api/cloud/admin/policy-drafts` 及审批、发布入口 | 将草稿编辑、审批和发布登记为不同的平台动作。 |

可用 `cmd/artex-admin` 启动多租版 ARTEX，`server/cloudadmin` 放接口和权限代码，`db/multitenant/schema` 保存空库定义。页面可以沿用原版 ARTEX 的静态导出方式，通过 `/cloud/records?tenant=10&app=101&record=119` 表达页面选择。 [原版 ARTEX 的接口登记](../server/routes.go#L22-L29) · [静态导出配置](../web/next.config.mjs)

企业可选择 OIDC 或 SAML 等统一登录协议，服务端从验证过的登录结果提取身份提供方和稳定账号编号。使用 OIDC 时检查签名、签发方、受众、有效期和登录回调的安全参数。会话 Cookie 只通过 HTTPS 发送，并禁止浏览器脚本读取。修改资料和规则时还要校验请求来自本网站。

### 建表约束示例

以下数据库语句使用多租版 ARTEX 选定的原表名，展示公司、应用、评估记录、发现和资产怎样连接。其余字段及表见[逐表清单](cloud-multitenancy-table-inventory.zh-CN.md#多租版-artex-沿用并改造的表)。后台在事务内用带参数的 `set_config` 设置已通过授权的公司编号与应用编号，第三个参数为 `true`，使范围只在本次事务内有效。

```sql
CREATE TABLE companies (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL,
    iam_ref text NOT NULL UNIQUE,
    enabled boolean NOT NULL DEFAULT true
);

CREATE TABLE company_scope (
    tenant_id bigint NOT NULL REFERENCES companies (id),
    id bigint GENERATED ALWAYS AS IDENTITY,
    name text NOT NULL,
    iam_ref text NOT NULL,
    enabled boolean NOT NULL DEFAULT true,
    PRIMARY KEY (tenant_id, id),
    UNIQUE (tenant_id, iam_ref)
);

CREATE TABLE tasks (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    id bigint GENERATED ALWAYS AS IDENTITY,
    name text NOT NULL,
    description text NOT NULL DEFAULT '',
    status text NOT NULL CHECK (status IN ('draft', 'reviewed', 'archived')),
    version bigint NOT NULL DEFAULT 1 CHECK (version > 0),
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, app_id, id),
    FOREIGN KEY (tenant_id, app_id) REFERENCES company_scope (tenant_id, id)
);

CREATE INDEX tasks_app_updated_idx
    ON tasks (tenant_id, app_id, updated_at DESC, id DESC);

CREATE TABLE assets (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    id bigint GENERATED ALWAYS AS IDENTITY,
    type text NOT NULL,
    asset_key text NOT NULL,
    display_name text NOT NULL,
    PRIMARY KEY (tenant_id, app_id, id),
    UNIQUE (tenant_id, app_id, type, asset_key),
    FOREIGN KEY (tenant_id, app_id) REFERENCES company_scope (tenant_id, id)
);

CREATE TABLE findings (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    id bigint GENERATED ALWAYS AS IDENTITY,
    task_id bigint NOT NULL,
    name text NOT NULL,
    PRIMARY KEY (tenant_id, app_id, id),
    UNIQUE (tenant_id, app_id, task_id, id),
    FOREIGN KEY (tenant_id, app_id, task_id)
        REFERENCES tasks (tenant_id, app_id, id)
);

CREATE TABLE task_asset_links (
    tenant_id bigint NOT NULL,
    app_id bigint NOT NULL,
    id bigint GENERATED ALWAYS AS IDENTITY,
    task_id bigint NOT NULL,
    asset_id bigint NOT NULL,
    finding_id bigint,
    PRIMARY KEY (tenant_id, app_id, id),
    UNIQUE NULLS NOT DISTINCT (tenant_id, app_id, task_id, asset_id, finding_id),
    FOREIGN KEY (tenant_id, app_id, task_id)
        REFERENCES tasks (tenant_id, app_id, id),
    FOREIGN KEY (tenant_id, app_id, asset_id)
        REFERENCES assets (tenant_id, app_id, id),
    FOREIGN KEY (tenant_id, app_id, task_id, finding_id)
        REFERENCES findings (tenant_id, app_id, task_id, id)
);
```

```sql
-- artex_app_runtime 是受行级安全限制的网站运行角色。
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks FORCE ROW LEVEL SECURITY;

CREATE POLICY tasks_app_scope ON tasks
    TO artex_app_runtime
    USING (
        tenant_id = nullif(current_setting('artex.tenant_id', true), '')::bigint
        AND app_id = nullif(current_setting('artex.app_id', true), '')::bigint
    )
    WITH CHECK (
        tenant_id = nullif(current_setting('artex.tenant_id', true), '')::bigint
        AND app_id = nullif(current_setting('artex.app_id', true), '')::bigint
    );
```
