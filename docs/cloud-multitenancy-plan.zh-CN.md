# ARTEX 云端多租户改造与部署方案

## 从小林的一次登录说起

小林和小周都在甲公司。小林负责采购系统和报销系统，小周只负责采购系统。小林打开云端 ARTEX，用企业账号登录，就能在页面上看到「甲公司」下的「采购」和「报销」。小周登录后只看到「采购」。两人都有采购的维护权限，所以可以共同维护同一条采购评估记录。记录里放的是评估标题、发现的问题摘要和已经审核过的支持材料。

这里把每家公司称作一个**租户**，把公司的采购系统、报销系统称作不同的**应用**。一个应用就是一组可以由授权员工共同使用的资料。比如甲公司在数据库里的编号是 10，采购应用的编号是 101，报销应用的编号是 102。每条业务记录保存公司编号 `tenant_id` 和应用编号 `app_id`。用这两个字段区分共享数据库里的资料，就是逻辑多租户。小林的个人编号用于记录是谁打开、编辑或导出了资料。

企业单点登录（SSO）用来确认登录的人是小林。企业身份与访问管理系统（IAM）提供他的权限，例如他可以在采购应用里查看和修改记录，在报销应用里只能查看记录。页面根据这些权限列出可切换的应用。若小周收到报销记录的直达链接，ARTEX 的后台服务仍会检查他在报销应用里的权限，并拒绝这次访问。

本方案中的云端服务负责管理评估资料、检查应用权限和维护全局规则。经过审批的历史资料可以导入。云端入口只开放这些管理功能，原有自动执行入口处于关闭状态。

## 现有 ARTEX 怎样显示公司和记录

当前 ARTEX 已经有公司切换器和任务列表。公司切换器记住用户选中的公司。假设旧库里的甲公司编号是 7，选中它时，任务页会向服务端请求 `/api/tasks?company=7`。这样的地址是页面读取数据的入口，下面称为接口。选「所有公司」时，任务页就省略公司编号。公司选项在这里相当于列表上的筛选条件。 [公司切换器](../web/src/app/(main)/_components/sidebar/company-switcher.tsx#L31) · [保存公司选择的代码](../web/src/stores/company/company-store.ts#L7-L31) · [任务列表接口调用](../web/src/lib/api.ts#L360)

后台先检查用户已登录，再从管理任务的代码 `Manager` 取出列表，按传入的公司编号筛选。打开一条任务详情会走另一个接口，由 `getTask` 按任务编号取出记录。目前检查接口权限的代码只区分公开入口和需要登录的入口。云端改造需要在这里补上员工、公司、应用和具体操作之间的权限检查，并让查列表和打开详情遵守同样的规则。 [接口权限类型](../server/perm/perm.go#L14) · [列表处理](../server/server.go#L1301) · [详情处理](../server/server.go#L2254)

### 旧库里一条任务有哪些数据

下面以仓库提交 `5967e8f0` 为依据。数据库的表可以看成一份记录清单。同一行通常有一个编号，其他表用编号把关联资料接起来。

| 旧表 | 它存的内容 | 和改造有关的字段 |
| --- | --- | --- |
| `companies` | ARTEX 现有的公司目录 | `id` 是公司编号，还有 `name` 和用于识别公司的 `nkey`。 [公司定义](../db/schema.sql#L28-L35) |
| `tasks` | 一次任务的名称、描述和运行状态 | `id` 是任务编号。它有可为空的 `company_id`，还记录 `status`、`queued`、`paused` 和关联过程记录的 `exploration_id`。 [任务定义](../db/schema.sql#L540-L572) |
| `task_scope` | 一次任务关联的范围 | 一行可以记录任务涉及的一家公司，用 `task_id` 和 `company_id` 关联两边。同一个任务可以有多行。 [范围定义](../db/schema.sql#L785-L808) · [公司关联写入](../db/tasks.go#L357-L370) |

假设旧任务 72 写着「甲公司采购系统评估」，`tasks.company_id` 为 7。这个编号提供了一个归属线索。旧表还可能在 `task_scope` 中给同一任务关联多家公司，而且两张表都没有企业采购应用的编号。迁移时要让业务负责人确认任务 72 属于哪个应用，再让程序导入。用旧公司编号直接推算应用，会把同一家公司的采购、报销资料混在一起。

## 新库怎样保存采购和报销的资料

云端继续使用 ARTEX 已采用的 PostgreSQL 数据库。所有租户共用一套以 `cloud.` 开头的管理表。现有任务表同时保存任务资料、运行状态和过程记录引用。这次为云端管理服务建立独立的评估记录表，把已经确认归属的历史资料写进去。这样可以给云端记录设置自己的「草稿」「已评审」「已归档」状态。

| 新表 | 它存的内容 | 以采购记录为例 |
| --- | --- | --- |
| `cloud.tenants` | 云端公司目录，包含内部编号和企业 IAM 的公司标识 | 第 10 号租户是甲公司。 |
| `cloud.applications` | 各公司下的应用，保存公司编号、应用编号和 IAM 应用标识 | 第 101 号应用是甲公司采购，第 102 号是报销。 |
| `cloud.assessment_records` | 评估标题、摘要、管理状态和编辑人 | 采购记录 119 存成 `(tenant_id=10, app_id=101, id=119)`。 |

公司和应用使用企业目录里的稳定标识来对应。比如采购应用更名后，原有编号和记录归属依旧有效。每条评估记录都必须填公司和应用。关联的资料也带这两个编号，包括资产（被评估的对象，例如采购系统的登录页面）、发现摘要和附件。采购和报销可以分别保存同名资产，编辑采购里的那一条只影响采购。

### 采购记录怎样关联自己的资产

日常评估里，一条记录可以引用多个资产，一个资产也可能被多条记录引用。数据库用一张关系表记录这些联系。每一行既带评估记录编号，也带资产编号，还带两边共同的公司和应用编号。

数据库能检查「被引用的记录必须存在」，这个约束叫外键。标准做法是把公司、应用和对象编号一起拿去检查，这里称为组合外键。比如要给采购记录 119 关联资产，两个引用都要落在 `(10, 101)`。如果填的是报销资产的编号，数据库在采购应用里找不到这个目标，就会拒绝保存关联。同理，附件要关联一条发现时，还要确认它们同属一条评估记录。

### 数据库怎样补上第二道检查

服务端查询记录 119 时，要同时传入 10 和 101，数据库只找这三个编号都匹配的那一行。列表、搜索、统计、导出、批量修改也使用同一个范围。比如统计采购有多少条记录时，统计语句从采购的资料里计数。

PostgreSQL 还可以通过行级安全（RLS），按每次操作的公司和应用范围限制哪些行能读写。服务端把完成一次操作所需的查询放在一起交给数据库，这叫一个事务。两个已授权的编号只在这组查询中生效。即使下一次查询用的是同一条连接，也要重新提交编号。这样即使某条查询漏写了应用筛选，数据库仍会限制它能看到的行。验收用网站日常使用的数据库账号，在同一连接上交替检查采购和报销的读写。

## 从企业登录到打开采购记录

### 登录后怎样认出同一个人

当前系统有本地登录、用户表和会话表。「会话」是服务端对一次有效登录的记录，包含用户、有效期和撤销状态。另有一张外部身份映射表，可以把身份服务提供的稳定账号编号和 ARTEX 用户绑在一起。已有的字段适合用来承接企业登录。 [现有登录](../server/auth.go#L1058) · [用户和会话表](../db/migrations/0029_users.sql#L14-L88) · [按外部身份查用户](../db/users.go#L258) · [会话读取](../db/users.go#L310)

云端登录入口跳转到企业 SSO。登录完成后，企业身份服务把验证结果送回 ARTEX，这一步叫登录回调。ARTEX 验证结果，用身份提供方和稳定账号编号找到小林已有的用户记录，或建立新的用户记录。邮箱和姓名用于显示。服务端保存会话，浏览器把会话凭证存在受保护的 Cookie 中，之后每次请求都带上它。员工退出或账号被停用后，服务端会让会话失效。企业的接入方式仍待确认，需要与身份团队核对登录协议、回调地址、稳定账号字段和测试账号。

### 选择应用后，服务端检查什么

登录后，页面向服务端请求可访问的公司和应用。服务端从 IAM 取得授权，把企业公司和应用标识换成内部编号。假设用户打开甲公司的采购记录 119，服务端依次确认三件事。

1. 员工的会话有效，账号仍启用。
2. 应用 101 属于公司 10，两个目录项都启用，员工拥有采购应用的查看权限。编辑、导出、下载分别检查相应的权限。
3. 记录 119 在采购应用的资料里存在。然后读取它的标题、发现和附件，每个关联也沿用采购的范围。

企业 IAM 可以由服务端主动查询，也可以通过企业提供的登录结果或定期同步取得授权。无论选择哪一种方式，授权都要说明「哪个人在哪个公司、哪个应用可以做什么，以及授权何时到期」。企业 IAM 收回报销权限后，采购权限仍然有效。普通读取可以短时间复用仍有效的授权，过期后重新确认。导出、下载和修改全局规则前要重新核对权限。无法取得有效授权时，业务接口停止返回数据。验收时要打开报销页，在 IAM 里收回权限，再检查页面和服务端是否停止提供报销数据。

### 页面切换时具体改什么

把现有「所有公司」筛选改成两级选择。先选公司，再从该公司下已获授权的应用里选一个。页面地址带上这两个编号，这样两个标签页可以分别留在采购和报销。员工切换到报销时，页面清空采购的列表和选择，取消还在等待的请求。若旧请求稍后才返回，页面只接受属于当前应用的响应。

现有主界面的登录判断依赖浏览器本地令牌。管理版页面改为向服务端确认会话，再读取应用列表。登录成功但没有应用权限的员工看到空状态。有平台管理权限的人可以打开管理界面。前端界面的显示权限和服务端校验使用同一份 IAM 授权，各自完成检查。 [现有主界面登录判断](../web/src/app/(main)/layout.tsx#L31-L46) · [现有请求封装](../web/src/lib/api-fetch.ts#L43-L60) · [前端静态导出配置](../web/next.config.mjs)

## 云服务管理员能修改哪些规则

举例说，管理员把每次导出的上限设为 500 条。采购应用根据需要把自己的上限收紧到 200 条，服务端就按 200 条处理。管理员后来把平台上限降为 100 条，采购实际生效的上限也变为 100 条。只有被 IAM 授予采购导出权限的人，才可以发起这项操作。管理员如果也要看采购资料，同样需要该应用的权限。

当前 `settings` 是一张以设置名称为键、文本为值的全局表，整个实例共用。需要新增专门的规则表，保存导出上限、保留期限、必须记录的操作，以及各应用的收紧配置。一份已发布规则有自己的版本号。管理员修改时先保存草稿，审核后发布。两个人同时发布时，后一个操作须按当前生效版本重新确认。要回滚时，把选中的旧规则作为一个新版本发布，变更经过可查。 [现有设置表](../db/schema.sql#L367-L371) · [设置读写](../db/settings.go#L14-L48) · [设置入口](../server/server.go#L986-L987)

审计记录保存谁在什么时间对哪项规则或哪条记录做了什么。发布、回滚、下载和导出都要能查到对应的权限范围和规则版本。管理员查看平台配置的变更记录，业务审计跟随各应用保存。资料保留规则提供生效期限和清理预览，实际清理要经过备份和恢复验收。

## 旧数据和附件怎样搬进来

旧任务 72 由业务负责人确认为甲公司采购后，导入程序建立新记录 119，并在导入清单记录「旧任务 72 对应甲公司采购记录 119」。旧发现表 `findings` 用 `task_id` 指向任务。如果发现 88 指向任务 72，就能依照这份清单归到采购。旧任务删除后，这个字段可能为空。历史任务涉及多家公司、发现没有任务归属，或文件被不同应用的记录共享时，都先留下待处理条目，由负责人确认归属后才导入。 [旧发现的任务和资产字段](../db/schema.sql#L1221-L1241) · [旧任务和资产的关联](../db/schema.sql#L691-L706)

导入使用获准的旧库快照，也就是保存一份旧数据副本供核对。传输的资料先经审核，按要求遮盖敏感内容。每批记录来源编号、目标编号、匹配依据、导入状态和异常。程序重跑时根据这份清单复用已导入的记录，避免重复。对账时逐个应用核对记录数、资产与发现的关系，以及附件数量和内容校验值。遇到无对应评估记录的资料、跨应用关联或校验失败的文件，留在异常清单里处理。

旧系统用文件内容的校验值（哈希）管理证据正文，任务归档包可以放在本地或对象存储。云端附件用私有对象存储，也就是一个有访问控制的云文件库。导入程序只保存已审核的文件，并登记它属于哪条记录、文件版本和校验值。下载时，服务端先核对当前员工、应用和附件的访问权限，再拿着登记的地址取文件。归档恢复只恢复评估资料和获准附件。 [证据文件路径](../evidence/store.go#L24-L41) · [证据表与关联](../db/schema.sql#L1302-L1329) · [任务归档字段](../db/schema.sql#L617-L647) · [归档存储说明](task-archive-storage.md)

## 云上需要部署什么

云端管理网站部署在企业内网，浏览器通过加密连接（HTTPS）访问页面和管理接口。管理服务连共享 PostgreSQL 存记录，连私有文件库取附件，连 SSO 和 IAM 完成登录与授权。测试与试点环境各自有数据库、文件存储和会话。服务连接这些系统需要的登录凭据，由企业统一保管和提供。

当前 `cmd/artex` 启动程序会接入任务管理。现有运维文档也说明，旧服务启动时会恢复符合条件的任务。云端管理版增加独立的服务入口，只装配登录、目录、记录、文件、规则和审计。用已经存在历史任务的测试数据验证启动过程，确认开放的路由和组件在管理范围内。现有启动过程还会执行数据库迁移。管理版将这部分放在发布作业里，网站运行账号只获得日常业务所需的权限。 [现有程序装配](../cmd/artex/main.go#L248) · [现有恢复行为](OPS.md#L78-L83) · [数据库初始化](../db/db.go#L178-L225) · [Helm 面板配置](../deploy/helm/artex/templates/panel.yaml)

验收沿用小林、小周的例子，再加入只负责乙公司采购的员工和一个只拥有平台规则权限的管理员。用合成记录和同名资产检查以下结果。

- 同一应用的两个人能协作，甲公司采购、甲公司报销和乙公司采购的数据各在其应用。换一个列表地址、记录编号或附件编号时，服务端依照同一个范围检查。
- 列表、总数、导出和批量操作涵盖同样的资料。应用切换后旧请求无法更新页面。IAM 撤掉报销权限后，小林的采购访问继续有效。
- 应用员工无法发布全局规则。平台管理员可发布和回滚，导出用新规则，审核人员能查到对应记录。
- 导入中断后重跑，条数和附件校验值一致。恢复演练能按记录和对象版本找回预期资料，恢复后的权限与恢复前一致。

切换时暂停旧系统中要迁入的资料写入，核对最后一份快照。需要配套保存数据库备份和文件版本，并实际验证可以一起恢复。若实际权限错误或数据对账失败，暂停云端入口和写入，保留新增记录及操作审计。由数据负责人确认恢复到哪一份备份，以及切换后数据如何补录。旧仓库的数据库迁移按向前升级设计，应用版本回退也要检查数据库版本是否匹配。 [备份与恢复](OPS.md#3-backup-and-restore) · [数据库迁移约定](../db/migrate.go#L95)

## 三个人分别负责哪些改造

### 人员一负责企业登录、权限检查和全局规则

人员一从 `server/auth.go` 的登录和会话查起，再看 `server/routes.go` 怎样给接口登记权限。要改的是企业 SSO 回调、IAM 授权查询、退出和撤权处理，以及每次访问公司、应用或平台管理接口前的权限检查。还要实现规则的编辑、审批、发布、回滚和审计，给界面提供生效版本和变更记录。 [现有登录代码](../server/auth.go#L1058) · [接口权限登记](../server/routes.go#L22-L29)

交给另外两人的内容是统一的公司、应用和动作定义，以及可用于开发的模拟身份。这样人员二可以验证权限范围怎样传进查询，人员三可以按真实接口的形状开发页面。最后用企业测试账号证明小林可切换应用、小周只看到采购、撤权只影响对应的应用，以及平台管理员的规则权限仍受 IAM 管理。

### 人员二负责表结构、数据读写和历史导入

人员二从 `db/schema.sql` 的公司、任务、资产和发现表查起，沿着关联继续追到证据文件和归档。要改的是新表、数据库约束、评估记录的查询和写入、附件的访问以及旧数据导入。交付中需要有一份来源和去向的清单，能查到旧任务 72 迁到哪条记录、为什么归到采购、哪些关联或附件还待确认。 [表结构](../db/schema.sql) · [旧资产查询](../db/assets.go#L1086) · [旧发现分页查询](../db/findings.go#L313) · [旧归档查询](../server/task_archives.go#L537)

人员二和人员一核对授权范围怎样进入数据库，并用日常运行账号演示两种结果。采购和报销能保存同名资产，采购记录也确实无法引用报销资产。人员二再与人员三用同一份备份检查恢复后的文件和归属。

### 人员三负责页面、云端入口和上线验收

人员三从公司切换器、任务页、登录判断和请求封装查起。要改的是公司与应用的选择、评估记录页、附件入口和全局规则页。两个标签页可以各自停留在不同应用。打开一个复制来的链接会先检查权限，切换应用时，页面不会显示刚才那个应用返回的旧数据。 [任务页获取当前公司](../web/src/app/(main)/function/tasks/page.tsx#L293-L299) · [侧栏公司选择](../web/src/app/(main)/_components/sidebar/company-switcher.tsx#L31)

人员三还负责管理版入口与部署配置、数据库迁移作业的接入、日志指标和恢复流程。交付是可以重复使用的测试环境、部署说明和验收记录。上线前与人员一核对企业账号实际看到的页面，与人员二核对文件存储及备份能否恢复。仓库已有 PostgreSQL 和前端检查，可以用来放入这些验证。 [数据库测试配置](../.github/workflows/ci.yml#L63) · [前端检查配置](../.github/workflows/ci.yml#L209)

三个人共用一组采购、报销和乙公司采购的合成资料。可以用 AI 查调用关系、整理字段和起草测试，提交时附上源码位置和验证结果。权限检查、表约束和数据恢复由写代码的人与使用这部分成果的同事一起复核。

## 实现时核对的表和接口

### 业务资料在表里怎样关联

以下是云端表结构的设计。所有业务表里的 `tenant_id`、`app_id` 均必填。`(tenant_id, app_id)` 指向 `cloud.applications`。数据库把识别记录的一组列称为主键。记录、资产、发现、附件的主键使用 `(tenant_id, app_id, id)`，关系表则用这两个范围字段加上所连接的对象编号。浏览器按字符串接收编号，避免把数据库中的大整数截短。

| 云端表 | 还需要哪些字段 | 需要检查的关系 |
| --- | --- | --- |
| `cloud.assessment_records` | `title`、`summary`、`status`、`occurred_at`、`created_at`、`updated_at`、`created_by`、`updated_by`、`version` | 记录时间和导入时间分开保存。操作者引用用户表。旧记录没有可信操作者时留空，导入清单留下来源。 |
| `cloud.assessment_assets` | `kind`、`asset_key`、`display_name` | `(tenant_id, app_id, kind, asset_key)` 在库里唯一。同名资产可以分别存在于多个应用。 |
| `cloud.assessment_record_assets` | `record_id`、`asset_id` | 两条组合外键分别指向同一应用的记录和资产。 |
| `cloud.assessment_findings` | `record_id`、`title`、`severity`、`summary`、`review_status` | 发现必须属于当前应用的一条评估记录。旧 `findings.asset_ids` 数组改成 `assessment_finding_assets` 的关联行，两端受相同范围约束。 |
| `cloud.assessment_attachments` | `record_id`、可选的 `finding_id`、`object_key`、`object_version`、`sha256`、`byte_size`、`filename`、`state` | 必须属于当前应用的评估记录。填了发现编号时，用 `(tenant_id, app_id, record_id, finding_id)` 检查它也属于这条记录。对象上传并通过大小和哈希核对后才可下载。 |
| `cloud.app_audit_events` | `actor_user_id`、`action`、`resource_id`、`request_id`、`policy_version`、`outcome`、`created_at` | 按应用保存。应用服务能追加操作记录，读取要有对应的审计权限。 |

旧资产的公司编号可为空，一些域名和 URL 在整个库里只留一条，此外还有旧的 `task_ids` 数组和更细的任务资产关联表。导入要对照这两处旧关系。新表的资产键按应用限制重复，迁移时核对的同名资料可以在不同应用独立保存。 [旧资产字段和唯一约束](../db/schema.sql#L41-L95) · [任务资产关联](../db/schema.sql#L691-L706)

### 登录和业务接口怎样落到代码

云端接口拟放在独立的管理服务里。下面的 `/api/cloud/tenants/{tenant}/apps/{app}` 表示带公司与应用编号的统一地址。例如 `{tenant}` 和 `{app}` 用 10、101 替换时，这些接口都操作采购资料。

| 拟新增入口 | 要处理的工作 |
| --- | --- |
| `GET /api/cloud/me`、`GET /api/cloud/spaces` | 返回会话对应的员工，以及员工在 IAM 中获得的公司、应用和动作。平台动作也从 IAM 获取。 |
| 应用地址下的 `GET /records` 和 `GET /records/{id}` | 列表与详情检查 `records.read`，按公司、应用查询。分页查询和计数使用同样的筛选条件。 |
| 应用地址下的 `POST /records` 和 `PATCH /records/{id}` | 创建或修改需要 `records.write`。服务端填公司、应用和操作人。修改时提交原版本，两人写入同一版本时提示后提交的人重新读取。 |
| 应用地址下的 `GET /records/{id}/findings`、`GET /records/{id}/attachments/{attachment}/content` | 查找父记录与同一范围的关联。下载单独检查 `attachments.download`。 |
| 应用地址下的 `GET /records/export` | 检查 `records.export`，在应用内读取并按生效规则限制条数。 |
| `/api/cloud/admin/policy-drafts` 和草稿的审批、发布入口 | 查询规则、编辑草稿、审批和发布分别登记平台权限。管理员只获得 IAM 分配的动作。 |

实现时保留现有路由的权限登记做法，让所有云端接口都明确声明需要的动作。记录详情里，把公司、应用和记录 ID 一起传给数据库。若记录在当前应用里查不到，服务端返回同一种「找不到记录」结果。应用运行账号与平台规则写入账号使用不同的数据权限。 [现有权限检查入口](../server/routes.go#L41)

企业登录方式由企业身份服务决定。OIDC 和 SAML 是两种常见的企业登录协议，接入代码从经过验证的结果提取同一套身份信息。使用 OIDC 时，服务端验证签发方、接收方、签名、有效期和回调对应的安全参数，并用 PKCE 将临时授权码和发起登录的请求绑定。选择 SAML 时，核对签名后的登录结果及稳定账号字段。两种方式都复用身份与会话表的设计。会话 Cookie 通过 HTTPS 发送，浏览器脚本无法读取它。修改数据前，服务端还要验证请求来自本网站。 [现有外部身份映射结构](../db/migrations/0029_users.sql#L49-L65)

拟用 `cmd/artex-admin` 启动管理服务，`server/cloudadmin` 实现路由和权限，`db/cloud/migrations` 保存管理库的编号迁移。前端可新增 `web/src/app/(cloud)/cloud`，用 `/cloud/records?tenant=10&app=101&record=119` 这类可静态导出的页面地址承载选择。URL 里的编号仍需由服务端检查。

### 规则和导入清单怎样保存

| 拟新增表 | 保存的内容和约束 |
| --- | --- |
| `cloud.platform_policy_drafts` | 草稿编号、拟修改的规则、生效版本中的基准版本号、草稿修订号、操作者和审批状态。内容改变后须重新审批。 |
| `cloud.platform_policy_versions` 与 `cloud.platform_policy_current` | 版本表保存已发布的规则快照。生效表只保存一行，指向当前版本。发布在一个数据库事务中核对草稿、保存版本、更新指向和写审计。 |
| `cloud.app_policy_overrides` | 用 `(tenant_id, app_id)` 找到应用的配置。应用上限低于平台上限时用应用值，平台降得更低时用平台值。 |
| `cloud.platform_audit_events` | 保存管理员、动作、对象编号、规则版本、时间和结果。查看这张表用平台审计权限。 |
| `cloud.import_batches` 和 `cloud.import_items` | 批次保存快照标识、映射版本、清单哈希和审批人。明细记录源实例、源表、源 ID、目标范围、目标 ID 和状态。按源实例、源表和源 ID 限制重复，重跑时查询已导入的目标记录。 |

### 数据库约束示例

下面的 SQL 用于说明采购记录怎样和应用、资产关联。用户和操作者字段按前面的表补齐。服务端连接数据库后，用参数设置两个编号，`set_config` 的第三个参数为 `true`，使编号只在本次数据库事务里生效。行级安全用读取规则限制能看到的行，用写入规则检查要保存的行。服务账号受这些规则约束。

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
