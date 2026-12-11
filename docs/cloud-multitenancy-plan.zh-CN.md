# ARTEX 云端多租户改造与部署方案

这次从空库部署。保留现有 ARTEX 源码作为改造依据，云端创建自己的公司、应用、个人登录记录和评估资料。员工用企业账号登录，可访问的应用由企业的权限系统决定。云端入口负责评估资料管理、应用权限检查和全局规则，自动执行入口保持关闭。

已逐表核对现有源码显式定义的 **74 张主数据库（PostgreSQL）表和 9 张本地索引（SQLite）表**。每张表在新部署中的用途、归属字段和源码位置都可以查到。 [数据库表核查清单](cloud-multitenancy-table-inventory.zh-CN.md)

## 从小林的一次登录说起

小林和小周都在甲公司。小林负责采购系统和报销系统，小周只负责采购系统。小林打开云端 ARTEX，用企业账号登录，就能在页面上看到「甲公司」下的「采购」和「报销」。小周登录后只看到「采购」。两人都有采购的维护权限，所以可以共同维护同一条采购评估记录。记录里放的是评估标题、发现的问题摘要和已经审核过的支持材料。

这里把每家公司称作一个**租户**，把公司的采购系统、报销系统称作不同的**应用**。一个应用就是一组可以由授权员工共同使用的资料。比如甲公司在数据库里的编号是 10，采购应用的编号是 101，报销应用的编号是 102。每条业务记录保存公司编号 `tenant_id` 和应用编号 `app_id`。用这两个字段区分共享数据库里的资料，就是逻辑多租户。小林的个人编号用于记录是谁打开、编辑或导出了资料。

企业单点登录（SSO）用来确认登录的人是小林。企业身份与访问管理系统（IAM）提供他的权限，例如他可以在采购应用里查看和修改记录，在报销应用里只能查看记录。页面根据这些权限列出可切换的应用。若小周收到报销记录的直达链接，ARTEX 的后台服务仍会检查他在报销应用里的权限，并拒绝这次访问。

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

旧任务的公司编号可以为空，`task_scope` 又允许一条任务关联多家公司。旧表没有企业采购应用的编号。新评估记录由员工在选定的公司和应用里创建，每条记录都有一个明确归属，后台可以据此判断它属于采购还是报销。

### 其他表怎样判断

除了基础建表文件，核查也覆盖了编号 SQL、程序创建的版本表和本地流量索引。清单对每张表回答三个问题。它原来存什么、新服务用哪个表实现对应功能、表中的数据归谁。列出旧表有助于核对功能范围，部署只创建清单里的新表。

例如现有 `task_categories` 是全系统共用的分类。以后采购和报销各有自己的分类，所以分类表也需要公司编号和应用编号。用户表保存个人身份，同一个人可以访问多个应用，用户记录按个人编号查找。平台导出限制由管理员统一设置，规则版本跟平台走。原自动运行、流量采集及外部工具配置所用的表在管理版不建，清单逐张标明原因。 [现有分类表](../db/schema.sql#L528-L535) · [完整逐表清单](cloud-multitenancy-table-inventory.zh-CN.md)

## 新库怎样保存采购和报销的资料

云端继续使用 ARTEX 已采用的 PostgreSQL 数据库。所有租户共用一套以 `cloud.` 开头的管理表。现有任务表把资料和运行状态放在一起。云端建立独立的评估记录表，记录从员工创建草稿开始。评审完成后可标为「已评审」，需要保留但退出日常列表的记录可标为「已归档」。

| 新表 | 它存的内容 | 以采购记录为例 |
| --- | --- | --- |
| `cloud.tenants` | 云端公司目录，包含内部编号和企业 IAM 的公司标识 | 第 10 号租户是甲公司。 |
| `cloud.applications` | 各公司下的应用，保存公司编号、应用编号和 IAM 应用标识 | 第 101 号应用是甲公司采购，第 102 号是报销。 |
| `cloud.assessment_records` | 评估标题、摘要、管理状态和编辑人 | 采购记录 119 存成 `(tenant_id=10, app_id=101, id=119)`。 |

公司和应用使用企业目录里的稳定标识来对应。比如采购应用更名后，原有编号和记录归属依旧有效。每条评估记录都必须填公司和应用。关联的资料也带这两个编号，包括资产（被评估的对象，例如采购系统的登录页面）、发现摘要和附件。采购和报销可以分别保存同名资产，编辑采购里的那一条只影响采购。

空库部署拟建 **19 张表**。其中九张保存应用资料、应用配置和审计，必须填写两个归属字段。公司和应用目录各一张，个人身份与登录三张，另外五张保存平台规则、平台审计和建表版本。 [新表的字段与约束](cloud-multitenancy-table-inventory.zh-CN.md#新部署会建哪些表)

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

## 新记录和附件怎样创建

小林切到采购应用并点击新建，后台先确认他可以在这个应用里写入，再生成记录编号。公司、应用和操作人由服务端填写。新发现必须挂在一条已有的评估记录下，分类和资产也从当前应用里选择。新建、修改和归档的操作都写入应用自己的审计表。

支持材料放在私有对象存储里，也就是一个有访问控制的云文件库。员工提交已审核的文件时，服务端先在当前记录下登记附件，再按公司、应用和附件编号生成文件路径。写入后检查文件大小和内容校验值，确认成功才把附件标为可下载。下载时重新核对权限，从附件表登记的位置读取对应文件版本。

## 从空环境部署管理版

云端管理网站部署在企业内网，浏览器通过加密连接（HTTPS）访问页面和管理接口。管理服务连新建的 PostgreSQL 库存记录，连私有文件库取附件，连 SSO 和 IAM 完成登录与授权。测试和正式环境各自有数据库、文件存储和会话。服务凭据由企业的密钥服务保管。

现有 `cmd/artex` 的启动过程接入任务管理，并会准备原有整套数据库。为使新库只包含 19 张管理表，云端版需要独立的启动入口。入口只装配登录、公司与应用目录、记录、附件、规则和审计。由专用发布账号在空库执行云端建表脚本，记录执行的版本。网站运行账号只有读写现有资料所需的权限，网站启动时核对库版本。 [现有程序装配](../cmd/artex/main.go#L248) · [现有数据库初始化](../db/db.go#L178-L225) · [现有启动行为](OPS.md#L78-L83)

开通时在企业 SSO 登记网站地址，并给管理服务配置查询企业 IAM 的权限。将企业目录里已经批准使用的公司和应用登记到空库，用稳定编号关联企业目录。平台管理权限由企业 IAM 授予，持有相应权限的管理员登录后发布初始规则。业务页面从空的记录列表开始，员工在已授权的应用里创建资料。测试环境可以预置合成账号和记录，用于反复验证。

### 怎样确认表都查到了并且用对了

测试从全新的数据库和文件库开始。把数据库实际列出的表名和清单中的 19 张逐项比对，再检查每张表的归属字段、外键和读写权限。服务启动后再次核对表名和开放接口，确认启动过程只有管理功能。 [空库建表清单](cloud-multitenancy-table-inventory.zh-CN.md#新部署会建哪些表)

用小林、小周、只负责乙公司采购的员工和一个只拥有平台规则权限的管理员验证使用结果。

- 两名员工可以协作编辑同一应用的记录。甲公司采购、甲公司报销和乙公司采购的数据独立保存。列表、统计、修改、批量操作、导出和附件都按同一个范围查找。
- 逐张检查九张应用级表。用网站日常数据库账号验证跨公司、同公司跨应用和缺少范围的读写都被限制。在采购和报销分别创建同名分类与资产，两边都能保存。采购的记录只能关联采购里的资产、发现和附件。
- 两个标签页可以分别保留各自的选择，切换后旧请求无法更新页面。IAM 收回小林的报销权限后，他仍然能访问采购。
- 平台管理员能在空库首次发布规则，再修改和回滚。具备应用权限的员工按新上限导出，平台管理员查看应用记录仍需应用授权。
- 正式环境上线后生成配套的数据库备份和文件版本。用测试环境新建的资料演练恢复，核对恢复后的应用归属、附件内容和访问权限。

## 三个人分别负责哪些改造

### 人员一负责企业登录、权限检查和全局规则

人员一从 `server/auth.go` 的登录和会话查起，再看 `server/routes.go` 怎样给接口登记权限。要改的是企业 SSO 回调、IAM 授权查询、退出和撤权处理，以及每次访问公司、应用或平台管理接口前的权限检查。还要实现规则的编辑、审批、发布、回滚和审计，给界面提供生效版本和变更记录。 [现有登录代码](../server/auth.go#L1058) · [接口权限登记](../server/routes.go#L22-L29)

交给另外两人的内容是统一的公司、应用和动作定义，以及可用于开发的模拟身份。这样人员二可以验证权限范围怎样传进查询，人员三可以按真实接口的形状开发页面。最后用企业测试账号证明小林可切换应用、小周只看到采购、撤权只影响对应的应用，以及平台管理员的规则权限仍受 IAM 管理。

### 人员二负责表结构和数据读写

人员二逐表复核现有清单，并核对资产、发现和附件如何关联。要实现的是空库建表、数据库约束、应用分类、评估记录与附件的读写。每张新表都要能说清楚为什么需要两个归属字段，或为什么按个人、公司、平台来保存。交付空库建表脚本和逐表验证结果，让人员三能把实际数据库和设计清单对上。 [现有表结构](../db/schema.sql) · [现有资产查询](../db/assets.go#L1086) · [现有发现查询](../db/findings.go#L313) · [数据库表核查清单](cloud-multitenancy-table-inventory.zh-CN.md)

人员二和人员一核对授权范围怎样进入数据库，并用日常运行账号演示两种结果。采购和报销能保存同名资产，采购记录也确实无法引用报销资产。人员二再与人员三用同一份备份检查恢复后的文件和归属。

### 人员三负责页面、云端入口和上线验收

人员三从公司切换器、任务页、登录判断和请求封装查起。要改的是公司与应用的选择、评估记录页、附件入口和全局规则页。两个标签页可以各自停留在不同应用。打开一个复制来的链接会先检查权限，切换应用时，页面不会显示刚才那个应用返回的旧数据。 [任务页获取当前公司](../web/src/app/(main)/function/tasks/page.tsx#L293-L299) · [侧栏公司选择](../web/src/app/(main)/_components/sidebar/company-switcher.tsx#L31)

人员三还负责管理版入口、空库建表作业、部署配置、日志和备份。交付是可以从空环境重复搭建的测试环境、部署说明和验收记录。与人员一用企业账号检查可见应用和管理权限，与人员二核对建出的表名、文件存储和备份恢复。仓库已有 PostgreSQL 和前端检查，可以用来放入这些验证。 [数据库测试配置](../.github/workflows/ci.yml#L63) · [前端检查配置](../.github/workflows/ci.yml#L209)

三个人共用一组采购、报销和乙公司采购的合成资料。可以用 AI 查调用关系、整理字段和起草测试，提交时附上源码位置和验证结果。权限检查、表约束和数据恢复由写代码的人与使用这部分成果的同事一起复核。

## 实现时核对的接口和建表约束

### 登录和业务接口怎样落到代码

云端接口拟放在独立的管理服务里。下面的 `/api/cloud/tenants/{tenant}/apps/{app}` 表示带公司与应用编号的统一地址。例如 `{tenant}` 和 `{app}` 用 10、101 替换时，这些接口都操作采购资料。

| 拟新增入口 | 要处理的工作 |
| --- | --- |
| `GET /api/cloud/me`、`GET /api/cloud/spaces` | 返回会话对应的员工，以及员工在 IAM 中获得的公司、应用和动作。平台动作也从 IAM 获取。 |
| 应用地址下的 `GET /records` 和 `GET /records/{id}` | 列表与详情检查 `records.read`，按公司、应用查询。分页查询和计数使用同样的筛选条件。 |
| 应用地址下的 `POST /records` 和 `PATCH /records/{id}` | 创建或修改需要 `records.write`。服务端填公司、应用和操作人。修改时提交原版本，两人写入同一版本时提示后提交的人重新读取。 |
| 应用地址下的 `GET /records/{id}/findings`、`GET /records/{id}/attachments/{attachment}/content` | 查找父记录与同一范围的关联。下载单独检查 `attachments.download`。 |
| 应用地址下的 `POST /records/{id}/attachments` | 检查应用的附件写入权限，登记当前记录和文件状态。 |
| 应用地址下的 `GET /records/export` | 检查 `records.export`，在应用内读取并按生效规则限制条数。 |
| `/api/cloud/admin/policy-drafts` 和草稿的审批、发布入口 | 查询规则、编辑草稿、审批和发布分别登记平台权限。管理员只获得 IAM 分配的动作。 |

实现时保留现有路由的权限登记做法，让所有云端接口都明确声明需要的动作。记录详情里，把公司、应用和记录 ID 一起传给数据库。若记录在当前应用里查不到，服务端返回同一种「找不到记录」结果。应用运行账号与平台规则写入账号使用不同的数据权限。 [现有权限检查入口](../server/routes.go#L41)

企业登录方式由企业身份服务决定。OIDC 和 SAML 是两种常见的企业登录协议，接入代码从经过验证的结果提取同一套身份信息。使用 OIDC 时，服务端验证签发方、接收方、签名、有效期和回调对应的安全参数，并用 PKCE 将临时授权码和发起登录的请求绑定。选择 SAML 时，核对签名后的登录结果及稳定账号字段。两种方式都复用身份与会话表的设计。会话 Cookie 通过 HTTPS 发送，浏览器脚本无法读取它。修改数据前，服务端还要验证请求来自本网站。 [现有外部身份映射结构](../db/migrations/0029_users.sql#L49-L65)

拟用 `cmd/artex-admin` 启动管理服务，`server/cloudadmin` 实现路由和权限，`db/cloud/schema` 保存云端建表定义。前端可新增 `web/src/app/(cloud)/cloud`，用 `/cloud/records?tenant=10&app=101&record=119` 这类可静态导出的页面地址承载选择。页面上的编号以字符串传输，服务端逐项确认其归属。

空库先建立一行平台规则指针，指向的版本留空。获授权的管理员发布首份规则后，指针才有生效版本，业务接口据此开通。建表作业重复执行时用版本和校验值识别已经执行的定义，保留已有规则和资料。 [平台规则和建表版本的字段](cloud-multitenancy-table-inventory.zh-CN.md#平台规则和数据库版本)

### 数据库约束示例

下面的 SQL 用于说明采购记录怎样和应用、资产关联。完整字段与其他表按核查清单中的新表设计建表。服务端连接数据库后，用参数设置两个编号，`set_config` 的第三个参数为 `true`，使编号只在本次数据库事务里生效。行级安全用读取规则限制能看到的行，用写入规则检查要保存的行。服务账号受这些规则约束。 [19 张拟建表](cloud-multitenancy-table-inventory.zh-CN.md#新部署会建哪些表)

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
