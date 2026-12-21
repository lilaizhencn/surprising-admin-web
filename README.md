# Surprising Admin Web

> **Official Website**: [TokDou](https://tokdou.com) ([English](https://tokdou.com/en)) · **Live Exchange**: [ex.tokdou.com](https://ex.tokdou.com) · **Exchange Backend**: [surprising-ex](https://github.com/lilaizhencn/surprising-ex) · **Docs**: [Architecture Overview](https://tokdou.com/en/tutorials/surprising-ex-four-product-line-architecture-okx-binance-comparison)

## 配套项目

| 项目 | 代码仓库 | 同级目录下的相对路径 |
| --- | --- | --- |
| 交易后端 | [surprising-ex](https://github.com/lilaizhencn/surprising-ex) | `../surprising-ex/` |
| 交易 Web | [surprising-ex-web](https://github.com/lilaizhencn/surprising-ex-web) | `../surprising-ex-web/` |
| 移动端（iOS 和 Android） | [surprising-client](https://github.com/lilaizhencn/surprising-client) | `../surprising-client/` |

## 邀请返佣运营（2026-10-28）

导航新增“邀请与 KOL”，管理普通/顶层默认比例（初始 20%）、结算周期、个人 KOL/自动结算开关和比例、每产品预算账户、来源进度、成熟佣金结算及失败重试。配置写入要求目标确认与原因，手动结算与重试也记录操作者和动作；服务端校验专属读写权限并留审计。

金额按产品与资产展示，表格明确最小单位；停用不撤回已确认应付，未知资金结果沿用原身份。完整规则和验证边界见 [设计](../surprising-ex/docs/affiliate-design.md) 与 [验收](../surprising-ex/docs/validation/affiliate-20261028/README.md)。


2026-10-29：来源表分别显示完整持久化的接收进度、不会越过未解决费用的连续确认进度，以及隔离待核算笔数和最早发生时间；缺字段或错误进度报错，不显示假零。关系异常修复后自动重试，刷新可核对确认进度追平。后端先停写并应用 `20261029-affiliate-team-isolation.sql`，统一升级后端，再发布此后台，旧接口不会被静默兼容为“无异常”。

本轮真实 Spring MVC/PG 桌面和窄屏交互通过，lint、144 项测试和 build 通过；1000 队六产品/10000 队单产品的资金验证、环境限制与未测容量见[多团队报告](../surprising-ex/docs/validation/affiliate-teams-20261029/MULTI_TEAM_VALIDATION.md)。


React / TypeScript 管理后台。开发运行 `npm run dev`；提交前执行 `npm run lint` 和 `npm run build`。

## 客服工单体验（2026-10-27）

客服工作台按用户展示现有接口提供的身份与合规摘要，工单列表和备注分别读取。摘要未包含资产、订单或产品线明细，因此本页不再生成对应的空表或默认零值；缺字段、用户不匹配、错误游标与重复记录显示明确错误。

工单使用中文状态与优先级、原生游标分页，详情完整展示原用户、工单及备注记录。切换用户、工单或筛选取消旧读取并清除旧资料与编辑内容。内部备注和状态变更有长度校验、忙态及回执核对，状态确认包含原工单和变更原因；提交结果不明时暂停重复操作，先重新查询工单和时间线核对。

桌面与窄屏复用平台表格、颜色和间距。复现命令、点击证据和未测范围见 [客服体验验收](docs/validation/support-experience-20261027.md)。浏览器验收使用隔离接口数据，不会创建真实工单或发送用户消息。

## C2C 运营体验（2026-10-27）

商家、收款账户、广告和申诉使用统一表格、状态筛选、每页 30 条分页及窄屏记录卡片。加载、错误与真实空页独立展示，返回对象、版本或分页不匹配时停止载入。详情显示完整标识、金额、币种和处理原因；提交中锁定当前对象，失败后重新读取原记录。

实名资料查阅与具体账户、用户及版本绑定，迟到响应不能覆盖新选择；有效认证和人工实名核对完成后才能通过。申诉先读取原订单双方与原金额，交易参与人不能裁决；完整目标确认后沿用原双人审批与正文摘要绑定。已裁决记录仅供查看，资金处理中的订单不会显示为已完成。

经营配置、质押规则和资金核对分别校验。未知规则不显示为零金额或未配置；资金核对未就绪时可停止新交易，开放新交易需要核对一致。未就绪报告有界重读，后台读取不再清除配置草稿；初始化、规则、市场和收款方式变更均有目标确认。

复现与限制见 [C2C 运营验收](docs/validation/c2c-experience-20261027.md)。本轮没有对真实商家、收款账户、资金或申诉作出操作。

## 权限治理与审批体验（2026-10-27）

角色权限支持搜索勾选和完整代码编辑，保存前显示新增、移除及替换目标；保留目录未列出的已有代码，SUPER_ADMIN 只读。切换角色取消旧请求并清除旧授权，错误响应不能附到另一个角色。提交期间锁定工作区，失败后重新读取核对；保存继续沿用原敏感操作审批和正文摘要绑定。

审批详情用中文标签完整展示申请人、路径、查询参数、正文 SHA-256 和有效期；填写意见并确认目标后才能批准或驳回。本人申请、已处理及过期申请仅可查看；打开的申请到期会自动停止允许决定。筛选变更清除旧详情并提示重新查询，提交失败清除旧结果。批准只记录决定，实际业务仍由原请求人执行。窄屏定位详情保留固定顶栏下的留白，长编号与摘要可换行。

复现与边界见 [安全治理体验验收](docs/validation/security-experience-20261027.md)。本轮浏览器使用隔离接口数据，未修改真实角色或审批。

## 订单审计查询

条件单列表、详情和时间线读取后端 realtime 已提交投影，部署前先应用后端
`deployment/migrations/20261020-trigger-read-projection.sql`。终态不再因离开活动订阅视图而丢失。
表格展示 OCO 组与实际触发价格来源。大整数 ID 保留原始字符串传入详情地址，避免浮点取整查询到错误订单。
切换产品、筛选或排序会清除旧列表和详情；迟到的查询结果不会覆盖当前筛选，接口失败明确显示错误。
统计窗口切换也需要重新查询。
后台全局成交查询现接入后端 realtime 已提交投影，显示产品、双方用户和订单身份，
与公开行情使用相同 tradeId。用户与订单同时筛选时需要命中同一成交侧；同一撮合只显示一行。
部署前应用后端 `deployment/migrations/20261020-execution-read-projection.sql`，等待历史补齐就绪，
未就绪或故障会显示明确 503。真实浏览器验证入口为 `scripts/trade-query-fused-live.mjs`，
使用 `TRADE_QUERY_LIVE_FIXTURE`、`TRADE_QUERY_PLAYWRIGHT_MODULE`、`TRADE_QUERY_CHROMIUM`。
交易统计现通过 `trading-orders/metrics` 读取 realtime 完整采样，明确显示采样时间、窗口起点和命令计数口径；
包含未订阅的做市账户当前委托/持仓，数量按合约列出。不会把跨合约 ticks/steps 的乘积当作统一成交币值。
统计未初始化、采样超过 180 秒或数据库故障明确报错，不显示假零值；其他订单和成交查询可独立展示。
部署前需应用后端 `deployment/migrations/20261020-trading-statistics.sql`。
真实 OPTION 持仓阶段的浏览器验证入口为 `scripts/trading-statistics-fused-live.mjs`，接收
`TRADING_STATISTICS_LIVE_FIXTURE`、`TRADING_STATISTICS_PLAYWRIGHT_MODULE`、`TRADING_STATISTICS_CHROMIUM`。
统计持仓、恢复和清理记录见 `docs/validation/trading-statistics-realtime-20261020.json`。
成交投影与历史补齐的验证记录见 `docs/validation/execution-realtime-queries-20261020.json`。

真实 OPTION FUSED 联调入口为 `scripts/trigger-query-fused-live.mjs`，通过
`TRIGGER_QUERY_LIVE_FIXTURE` 接收后端隔离测试的短期认证 fixture；可指定已有的
`TRIGGER_QUERY_PLAYWRIGHT_MODULE` 和 `TRIGGER_QUERY_CHROMIUM`。该场景只读取真实订单，
延迟真实响应验证请求竞态，并注入一次 503 检查错误显示，不创建或撤销后台订单。
验证记录位于 `docs/validation/trigger-realtime-queries-20261020.json`。

## 交易维护

侧栏「交易维护」按当前产品线连接真实后端
`/api/v1/admin/trading/orders/maintenance?productLine=...`，沿用现有登录、权限、审批和审计。

1. 选择产品线，从下拉框选择真实币对（包含暂停等状态，自动读取全部分页），再选择用户范围和操作方式，填写原因并预览 Core 当前订单/持仓。
   下拉框支持输入关键词实时模糊过滤（忽略大小写），点击或方向键/回车选择；不接受未选中的自由文本。
   切换产品线会清除旧币对；列表加载失败可重试，草稿中的币对须在当前列表中才能提交。
2. 可选撤单、市价 IOC 平仓、指定价格的限价 IOC 平仓、固定价格整币对清退。现货只能撤单；
   期权固定清退填写标的结算价格。所有价格为整数 ticks，ID 和数量保留字符串精度。
3. 输入准确币对二次确认，再通过现有审批流程。请求草稿及 UUID 按管理员保存到 localStorage，
   离开页面办理审批后返回仍保持相同审批参数；修改内容会更新请求身份并要求重新预览。
4. 查看任务步骤、实际错误、命令记录和当前残留。列表每 5 秒刷新；预览有分页边界，不能把当前页条数当作总量。
5. 流动性不足时剩余仓位不会消失，可补充对手盘后审批重试，或明确解除维护。
   未知命令结果必须先核对；固定清退已开始后不能改价或恢复交易。保险不足需补足后重试。

维护限制覆盖整个币对，即使只处理一个用户。撤单/撮合平仓完成仍保留限制，必须另行恢复交易。
固定清退完成后 Core 永久停止该币对交易；产品展示下架仍使用原有市场配置。
订单处理范围是普通单和触发单，算法任务不在此页面删除，子单受 Core 门控约束。

部署前需先应用后端 `migrations/20260906_trading_maintenance.sql` 并部署匹配的 Core/Provider。
本次 Core 快照格式变化，已有数据迁移边界见后端根 README。

验证包括 TypeScript 检查、生产构建，以及真实浏览器上的预览、确认、审批请求头、草稿恢复、长整数显示、
现货/期权选项和窄屏交互。浏览器测试使用接口契约桩，实际财务行为由后端真实 PostgreSQL + Core 集成测试验证，
不能将两者合称为已通过生产网络全栈验收。

## English

Trading maintenance supports cancellation, market/limit IOC reduce-only closing and fixed-price whole-instrument clearance.
The page uses real admin APIs and existing approvals. Task drafts retain their request identity across approval navigation.
Inspect Core residuals before considering a task complete; unfilled positions remain visible. Release is explicit, and
started fixed-price clearance is irreversible. Apply the backend SQL migration and matching Core/provider release first.
Run `npm run lint` and `npm run build` to validate this application.

## 合约编辑与热上线

合约页面集中配置交易规则、费率、资金费、风险档位、行情来源和做市设置，保存前显示变更并要求原因。已有合约的价格单位、数量单位及结算资产不可变更；保存携带期望版本，冲突时要求重新读取。草稿、上线展示、开启交易与暂停交易分别对应后台状态，页面跟踪 Core 应用版本。

做市参数使用结构化表单，数值保留整数文本以避免大整数精度丢失；公共设置按产品线保存，修改影响该产品线的所有策略。策略账户和合约绑定创建后固定，停用后后端撤销所属挂单。风险扫描页展示基础预算及动态增长含义，不要求操作员维护 JSON。

2026-10-05 验证：TypeScript 检查及生产构建通过；使用线上 BTC 合约的只读回放，在本机浏览器检查不可变字段、超界参数拦截、保存版本、桌面与 390px 手机布局。所有测试写请求均本地拦截，没有对线上执行表单写入。本次验证不代替线上热上线验收。


## 产品线接入

“产品市场”页面的“产品线接入”区域通过 `/api/v1/admin/product-lines` 读取六产品设置和本机连接状态。
填写启用原因并确认后，带配置版本调用 `POST /api/v1/admin/product-lines/{productLine}/enable`。
后台设置持久化到数据库，Gateway 自动初始化并重试失败连接，不依赖产品列表环境变量或重启。
接入后保留资金查询和对账连接；停止交易使用下方合约的交易开关，产品接入状态与合约上市/交易状态分别管理。

本次独立导出待提交源码后 lint、build 通过；Chromium 使用真实本机管理员和后端 API 验证桌面/窄屏展示、
原因校验、启用确认和热接入。后端部署前需要应用 `deployment/migrations/20261008-gateway-product-lines.sql`。

## 代码结构与请求边界

`App.tsx` 只负责登录、导航、权限和审批对话框；`pages/` 按运营业务拆分并按路由懒加载。
`components/` 复用表格、分页及页面恢复边界，`features/` 放用户详情与合约表单字段，`api/` 负责接口，`lib/` 放产品映射与输入校验。

金额最小单位、订单数量和 int64 ID 通过十进制字符串传输，提交前验证格式与范围；审批哈希绑定最终发送的同一份 JSON 原文。
网络截止时间覆盖响应头与完整响应体：JSON 默认 15 秒/8 MiB，文件默认 120 秒/64 MiB。超时会取消请求，写操作不自动重发，须先查询原操作结果。
刷新凭证明确收到 401/403 才退出登录；临时服务或网络故障保留会话并显示错误。损坏或过期的本地会话回到登录入口，存储被禁用时只在当前标签页保存会话。

登录响应的用户名、邮箱可为空，显示名称沿用用户名、邮箱、用户 ID 的顺序；会话有效性仍校验 ID、角色、状态、令牌与有效期。

费率配置提供已有的用户费率计划新增、更新、禁用及「用户当前有效费率」查询。查询有效费率须同时输入用户 ID 与合约永久 ID，并选择产品线。
档位代码仅作为计划标签。已移除服务端从未支持的 VIP 阈值配置与自动刷新按钮，避免页面持续请求不存在的接口。

## 导航、主题与数据状态

控制台按工作台、交易管理、资金与风控、平台治理分组，支持功能搜索与未命中反馈。
导航继续按管理员/客服角色显示；窄屏改为独立抽屉，支持键盘循环、Escape、遮罩关闭、焦点返回与滚动恢复。
顶栏提供深浅主题切换，选择在刷新后保留。共享颜色集中在 `src/tokens.css`，同时覆盖表单、表格、聊天和产品接入页面。

运营总览在加载、失败或重新查询期间清除旧指标，未载入数值显示横线，基金和风险列表显示对应状态。
只有成功响应中的空列表才显示真实零值/暂无数据。刷新中禁用重复提交，过期页面请求不会覆盖当前页面。

本地浏览器脚本为 `scripts/navigation-polish-qa.mjs`。启动开发页后，使用 `QA_PLAYWRIGHT_MODULE` 指定已安装的
Playwright 模块，可用 `QA_CHROMIUM` 指定浏览器，再执行 `node scripts/navigation-polish-qa.mjs`。
`QA_URL` 默认 `http://127.0.0.1:5184`；`QA_OUTPUT` 指定截图目录；`QA_SOAK_MS=60000` 增加一分钟反复开关检查。
脚本使用隔离的 HTTP/会话契约桩，不执行真实后台写操作或资金操作；验证详情见
[导航与总览验收记录](docs/validation/navigation-polish-20261026.md)。


## 业务表格与用户详情

可操作表格提供明确的详情入口，支持键盘、选中状态及横向滚动后固定操作列；窄屏显示完整字段卡片，
同时保留原有业务操作。常用字段使用中文标签，ticks/steps/ppm/最小单位仍明确标注，原始字段名保留在表头提示中。
长 ID 与金额完整显示；卡片对长字段使用整行布局。分页区显示可理解的状态和页大小，不展示内部排序参数。

用户切换会清除旧会话/画像，取消旧请求并校验响应所属用户；过期列表响应不会覆盖当前列表。
用户写操作期间禁用重复提交及用户切换。危险业务继续使用原有审批流程，表格详情按钮不会触发其他操作。

浏览器验收脚本为 `scripts/table-experience-qa.mjs`，可设置 `QA_URL`（默认 `http://127.0.0.1:5184`）、
`QA_PLAYWRIGHT_MODULE`、可选的 `QA_CHROMIUM` 与 `QA_OUTPUT`。`QA_SOAK_MS=60000` 增加桌面/窄屏连续切换。
脚本对写请求返回隔离的失败响应，不执行真实撤单、资金或权限修改。详情见
[业务表格验收记录](docs/validation/table-experience-20261026.md)。

## 账户资产查询与资金操作反馈

账户查询先输入用户 ID，并显式选择产品账户；基础余额、流水、产品余额、持仓及调整追溯均携带当前产品线。
选择 FUNDING 时显示独立的产品线选项，产品余额/持仓/产品流水/划转区提示选择产品账户，避免回退到默认产品。
编辑用户、账户、资产或筛选条件立即清除旧结果；旧请求取消，迟到响应不能覆盖新查询。
响应中的用户或产品归属与请求冲突时不展示；格式损坏、加载、真实空记录及失败分别反馈。

全局估值、日终快照和告警独立于用户查询。单个区块失败不隐藏其他成功的余额或记录，未载入指标使用横线。
人工调整保留整数最小单位、目标用户/产品确认及原有审批绑定；提交或等待审批期间锁定表单，切换目标清除调整草稿。

`scripts/account-experience-qa.mjs` 在 `http://127.0.0.1:5184` 验证桌面/窄屏、深浅主题、慢响应隔离与审批失败反馈。
使用 `QA_PLAYWRIGHT_MODULE`、`QA_CHROMIUM`、`QA_OUTPUT` 指定浏览器和证据目录。
全部 API 均为隔离契约夹具，写操作固定返回失败，不执行真实人工调整或生成快照。
详见 [账户资产验收记录](docs/validation/account-experience-20261026.md)。

查询任务页校验任务数组和配额响应格式；坏格式响应显示可重试错误，避免进入整页错误边界。
账户验收脚本同时检查未捕获异常和非预期控制台错误，并覆盖坏响应恢复与反复切页。

## 平台提现申请与托管运营

钱包运营页新增独立的平台提现申请区，读取现有 `/api/v1/admin/wallet/withdrawals`。
该申请从 SPOT 资金账户出款，按平台 UUID 追踪审批、扣款、托管提交和退款；与托管钱包自身的单据/审核分开显示。
可按平台状态读取 50/100/200 条，在已加载申请中按用户、编号、地址、币种或网络搜索；达到读取上限会明确提示。
详情保留完整地址、精确金额与最小单位，客户请求编号便于核对用户提供的原编号，其他处理与审计字段可展开查看。

只有 PENDING_APPROVAL 显示通过/拒绝；DEBIT_UNKNOWN、BROADCAST_UNKNOWN、REFUND_PENDING 显示重试原申请。
操作原因、完整目标确认及原有敏感操作审批均保留。提交中锁定目标，网络或响应异常后必须刷新核对，再决定是否继续。
已知响应会刷新原状态列表，不将审批通过或托管提交当作链上完成。
托管运营服务未连接时不显示假零值，平台申请区仍可独立查询；原托管读取支持取消，防止旧请求覆盖刷新。

验证入口为 `scripts/custody-withdrawal-qa.mjs`，使用 `QA_PLAYWRIGHT_MODULE`、`QA_CHROMIUM`、`QA_OUTPUT`，
开发页为 `http://127.0.0.1:5184`。脚本全部拦截 HTTP，不执行真实审批或资金动作。
详见 [平台提现验收记录](docs/validation/custody-withdrawal-20261026.md)。

## 合规审核体验（2026-10-26）

合规页独立呈现用户、风险标签、AML 与验证器申诉的读取结果，故障不显示假零统计。
切换用户立即移除旧审核资料并取消旧请求；详情、KYC 和材料必须属于同一用户。认证级别与后端 STANDARD / ENHANCED 保持一致。
原件以可关闭、可取消的模态窗口预览，窄屏支持长文件名；敏感审核显示明确目标确认，并保留原有审批和审计要求。
验证器申诉审核说明遵循 8–500 字限制；写入失败后清空旧审核记录，重新查询后才能继续。
隔离浏览器脚本为 `scripts/compliance-experience-qa.mjs`，不执行真实审批或认证决定，详见 [合规审核验收记录](docs/validation/compliance-experience-20261026.md)。

## 公告管理体验（2026-10-26）

公告先显式保存，再发布已保存版本；取消发布不再触发隐式创建或更新。投放确认包含完整目标、版本、范围与时间，并保留现有敏感操作审批。
编辑已发布内容会提示直接更新投放并重置已读记录；日期未改动时保留服务器原始精度。写入失败后须重新核对版本，未保存内容离开时可取消。
列表与审计支持取消旧查询，长整数编号不经浮点转换；窄屏使用共享卡片，中英文可分别预览。
隔离浏览器脚本为 `scripts/announcement-experience-qa.mjs`，详见 [公告管理验收记录](docs/validation/announcement-experience-20261026.md)。本轮不执行真实内容发布或审批。


## 统一网关限流（2026-10-29）

后台请求与导出均识别 429/Retry-After，显示等待秒数并保留结构化错误。网关并发不足和限流存储故障与登录失效区分，写操作不自动重试，提示先核对业务结果。验证记录见后端 `docs/validation/open-platform-20261029/`。

## 安全会话

管理令牌只在内存中保留，通过独立 HttpOnly Cookie 和 CSRF 恢复；管理 Cookie 操作还要求页面 Origin 在 Gateway 管理来源名单中。开发服务默认只监听 127.0.0.1。生产 `/admin/` 使用 `npm run build -- --base=/admin/`，并安装后端部署目录的管理安全头 snippet；第三方源站、防火墙与私有探针策略见后端安全文档。

## KYC 审核约束

保存审核前校验：驳回必须填写用户可理解的原因；通过必须有未来的认证到期时间，不能超过本次证件期限。人工审核要求本次已提交证据；第三方审核保留服务商和原核验等级，不能用人工编辑绕过相应流程。后端会再次校验证据归属、类型和级别要求，并保持审核、回执及通知事务一致。

详情与材料仍绑定同一用户；原件读取沿用访问审计。人工审核建立新的回调时间水位，旧结果不能覆盖审核，但服务商之后新作出的拒绝仍会撤销认证资格。真实本机联调与生产未测范围见 [验证记录](../surprising-ex/docs/validation/kyc-adaptive-themes-20261029/README.md)。

### 平台提现手续费

币种网络中的提现手续费按申请金额内扣；用户总扣款＝平台手续费＋链上收款金额。审批列表、详情和确认框分别显示三项金额。实际 Gas 在 custody 独立结算。新配置仅作用于新报价，原申请保留原手续费和配置版本。

## 提现审批金额口径

平台提现费从用户总扣款内扣，审批明确展示总扣款、平台费与净到账。链上 Gas 独立核算；已有意图始终使用创建时的报价快照。交易所提现由 Core 校验用户权益后使用租户本金池出款，订单保留实际提现用户。


## 公告富文本与协议管理

公告编辑器支持段落、列表、链接及图片、音视频上传，按十二种语言分别保存标题和正文；只发布填写完整的语言。媒体使用项目专用 R2 桶 `surprising-ex-public`，通过 `https://ex-cdn.tokdou.com` 公开读取，上传仍由 Gateway 鉴权处理；部署时须同步后端的管理页 CSP。上传前不要包含身份材料或私有交易附件。连续上传、取消、预览、未保存修改提示与并发版本检查均在编辑流程内。

侧栏“协议管理”管理十类文书：草稿可编辑；全部十二种译文完成后，说明原因并通过既有审批流程发布。已发布正文锁定，修改时复制为新修订；替换后保留历史和审计，必需协议不可无替代撤回。协议正文与导入步骤见后端 deployment/legal/README.md。

本机受控身份交互入口为 e2e/content/editor.html 和 legal.html；对应 workflow.mjs、legal-workflow.mjs 调用独立 QA 服务。仅在本机 QA 环境运行，测试身份不代表生产 OAuth 或真实双管理员审批验收。
