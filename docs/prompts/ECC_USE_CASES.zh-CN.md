# ECC 使用案例 / erlang_pay

> 本文是 erlang_pay 独立仓库的可复制 ECC 场景库。每个案例的 A/B/C 是三种独立工作模式，执行时只复制其中一种。
>
> **使用约定**
> - 先核对当前仓库 HEAD、分支、工作树、未提交改动和远端状态；保留用户已有 WIP。
> - 修改前阅读 README.md、AGENTS.md、CLAUDE.md（若存在）、CHANGELOG.md、协议参考、真实源码、测试与 CI。
> - 本仓库是纯 Erlang 第三方支付网关库；支付资金语义、网关差异、密钥安全和 OTP 兼容优先于通用重构建议。
> - 默认不得使用真实商户凭据、真实付款/退款、真实账单或生产 Webhook；不读取或打印 secret，不 commit、push、合并、发布或部署。
> - 不得把回调验签等同于订单入账，不得把网络超时解释成支付失败，不得把不同网关的幂等保证混为一谈。
> - 不得通过弱化签名验证、关闭 TLS、跳过测试或伪造沙箱结果制造 PASS。
> - 报告真实命令、退出码、测试结果、未执行项和证据位置。沙箱未联调必须如实标记 NOT VERIFIED。
> - 提示词中的源码路径是当前定位锚点，不是封闭清单；每次执行必须按当前 HEAD 重新定位。
>
> **全局案例编号：ECC-001 至 ECC-133。** 本仓库维护 ECC-127～128。

## 本仓库范围

本文件包含 erlang_pay 支付网关场景 2 个：ECC-127、ECC-128。

## 案例清单

| 编号 | 案例 | A 新增功能 | B 优化复审 | C 独立测试 |
|---|---|---:|---:|---:|
| ECC-127 | 支付网关扩展与统一能力契约 | 90 分钟 | 75 分钟 | 60 分钟 |
| ECC-128 | 支付回调、退款幂等与安全审计 | 120 分钟 | 90 分钟 | 90 分钟 |

时间是单次执行预算，不是完成保证。缺少网关沙箱、证书、公钥或隔离凭据时应标记 BLOCKED/NOT RUN，不得用 mock 冒充真实网关验收。

## 支付网关能力

### ECC-127 · 支付网关扩展与统一能力契约

**场景：** 新增支付网关、扩展现有网关 API、统一错误/状态/金额表示，或优化三家网关能力声明和门面分发。

**权威定位锚点：**
- 统一门面与网关注册：src/erlang_pay.erl、src/epay_gateway.erl
- 网关实现：src/epay_alipay.erl、src/epay_wechat.erl、src/epay_stripe.erl
- 统一状态：src/epay_state.erl
- 货币换算：src/epay_money.erl
- 工具与传输：src/epay_util.erl、src/epay_http.erl
- 测试：test/epay_capabilities_tests.erl、test/erlang_pay_api_contract_tests.erl、test/epay_query_tests.erl、test/epay_notify_state_tests.erl、test/epay_money_tests.erl
- CI：.github/workflows/ci.yml、scripts/gate.sh

**必须保护的设计边界：**
1. 凭据由调用方通过 Cfg map 注入；库不读取 application env，不与 IMBoy 业务订单、用户或数据库耦合。
2. 运行时仅依赖 OTP（最低版本和实际 CI 矩阵以当前 README/rebar.config 为准）；不得引入第三方运行时依赖。
3. 每个网关显式声明 capabilities/0；门面通过能力表判断支持与否，不用 function_exported 等反射猜测能力。
4. 不支持的能力必须返回稳定的 unsupported 错误；不能为统一 API 而伪造网关功能。
5. 金额以最小货币单位整数传递；主单位使用十进制字符串，按 ISO 4217 exponent 换算，不使用浮点，也不能假定所有币种都是两位小数。
6. 网关原始状态映射到 epay_state 的 canonical 状态；未知状态必须保留 unknown，不能乐观映射为 success。
7. 错误结构、字段命名、网关私有字段和原始响应保留策略必须兼容现有调用方。\n8. README 的安装 tag/状态版本必须与 src/erlang_pay.app.src、CHANGELOG 和实际发布 tag 交叉核对；当前 main 曾出现 app.src/CHANGELOG 为 0.3.2、README 安装示例为 0.3.1、README 状态为 0.3.0 的文档漂移，不能据 README 单独判定当前版本。

**A · 新增功能 · product-capability + contract-first + tdd-workflow + test-collaboration**

~~~text
$product-capability $contract-first $tdd-workflow $test-collaboration

业务场景：erlang_pay 支付网关扩展与统一能力契约。本次需求：[填写新增网关、支付方式、网关 API 或统一门面能力]。

任务：为 erlang_pay 新增指定支付网关能力。

先核对当前 HEAD、工作树、README.md、AGENTS.md、CHANGELOG.md、rebar.config、CI、网关 behaviour、门面和现有网关实现。优先检查 erlang_pay.erl、epay_gateway.erl、epay_alipay.erl、epay_wechat.erl、epay_stripe.erl、epay_state.erl、epay_money.erl、epay_http.erl。

先定义 capability contract：支持哪些操作、必需 Cfg、必需请求字段、金额单位、网关状态映射、错误分类、同步响应验签、异步回调验签、查询/关单/撤单/退款能力及其不支持行为。网关能力必须由 capabilities/0 明确声明并由门面按能力门控；不得只因为某模块存在同名函数就声称支持。

保持凭据通过 Cfg 注入、不读 application env、OTP 原生运行时依赖、统一 {error, {Code, Msg}} 错误约定。金额使用最小货币单位整数，币种小数位按 epay_money 的 exponent 规则；不能引入 float，也不能把所有货币乘以 100。状态使用 epay_state canonical vocabulary，未知上游状态映射为 unknown 并要求调用方回查，不得默认 success。

新增或扩展接口必须先写 contract tests，再实现最小功能。测试应覆盖支持/不支持能力、缺失凭据、非法参数、请求签名构造、响应字段缺失、状态映射、币种 exponent、超时错误、未知状态和 OTP 最低版本兼容。只有 mock 的 HTTP 边界测试不能证明网关沙箱已联调。

完成后运行 compile、EUnit、Dialyzer、scripts/gate.sh 以及 CI 对应 OTP 矩阵。记录实际命令、退出码、测试数和未覆盖网关。只修改批准范围，不使用真实资金，不 commit、不 push、不合并、不发布。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：erlang_pay 支付网关扩展与统一能力契约。复审范围：[填写网关模块、公共 API、能力表、状态或金额换算切片]。

任务：由新一代 AI 模型独立复审现有实现，重点发现旧 AI 代码中的能力误报、网关差异丢失、错误映射和兼容性问题；允许实施明确且行为保持的最小修复。

先核对当前 HEAD、工作树、README、AGENTS、CHANGELOG、rebar.config、CI、behaviour、门面、网关模块和测试。重建门面调用链：输入校验 → 凭据校验 → capabilities/supports → 网关实现 → HTTP/密码学 → 响应解析 → canonical state/error。

重点审查：
- capabilities/0 是否与真实实现一致，门面是否对 unsupported 操作稳定拒绝；
- Alipay App orderStr、WeChat JSAPI/Native、Stripe PaymentIntent 的差异是否被错误抽象抹平；
- Cfg 是否始终由调用方传入，是否出现 application env、全局配置或 IMBoy 业务耦合；
- 金额是否错误地按固定两位小数换算，是否使用浮点或错误处理未知币种；
- 原始状态、unknown、pending、终态和退款状态是否被误映射；
- API 返回 map 的 tag、原始字段和错误码是否兼容；
- OTP 版本、内置 json、crypto/public_key/inets/ssl 依赖边界是否保持；
- 测试是否只覆盖公共门面，遗漏具体网关或不支持能力的负向路径。

每项发现给出文件/函数/行号、可复现输入、实际行为、影响、最小修复和回归测试。不得仅根据 README 或注释判定实现正确。先建立改动前测试基线，再写失败测试。涉及公共 API 返回结构、金额语义、状态语义或网关 capability 变化时先请求确认。

运行相关 EUnit、compile、Dialyzer、gate.sh 和 CI 对应 OTP 矩阵。真实网关环境不可用时只报告本地证据，不能声称沙箱通过。不使用真实资金，不读取 secret，不 commit、不 push、不合并、不发布。
~~~

**C · 测试现有功能 / 独立验收 · test-collaboration + ai-regression-testing + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：erlang_pay 支付网关扩展与统一能力契约。测试范围：[填写公共 API、网关、能力声明、状态或金额换算]。

任务：不先修改业务实现，独立验证现有实现和旧 AI 生成代码。建立“接口/资金语义不变量 → 测试资产 → 命令 → 证据”矩阵。

先核对 HEAD、工作树、README、AGENTS、CHANGELOG、rebar.config、src、test 和 CI。逐个比较三家网关 capabilities/0、门面 supports/2、输入/凭据校验、错误结构和状态映射。

至少覆盖：
- 三家网关支持/不支持的操作、未知 gateway、缺失/错误 Cfg、缺失请求字段；
- Alipay App orderStr、WeChat JSAPI/Native、Stripe PaymentIntent 的请求结构；
- canonical states success/pending/closed/refunded/revoked/error/unknown；
- 未知网关状态不能被映射为 success，pending/unknown 不能当作终态；
- USD/EUR/CNY 两位、JPY/KRW 零位、BHD/KWD/JOD/OMR 三位及不支持币种；
- 金额精度、负数、超出 exponent 的小数、整数最小单位和字符串主单位；
- 错误 tuple、响应缺字段、原始响应保留和兼容性。

优先复用 test/epay_capabilities_tests.erl、test/erlang_pay_api_contract_tests.erl、test/epay_query_tests.erl、test/epay_notify_state_tests.erl、test/epay_state_tests.erl、test/epay_money_tests.erl。测试路径以当前仓库为准。

运行 rebar3 compile、rebar3 eunit、rebar3 dialyzer、bash scripts/gate.sh，并核对 OTP 28/29 CI（如当前 CI 已变化，以实际为准）。逐项记录真实命令、退出码、用例数和证据位置。HTTP mock 通过仅证明本地请求/响应逻辑，不等于真实网关沙箱联调；没有沙箱凭据时标 NOT VERIFIED。

不触发真实支付、退款、关单、撤单或真实账单下载，不修改业务实现，不降低测试门禁，不读取/输出 secret，不 commit、不 push、不合并、不发布。
~~~

### ECC-128 · 支付回调、退款幂等与安全审计

**场景：** 新增或修复支付通知、同步响应验签、退款、查单、重放防护、TLS、密码学和支付异常恢复。

**权威定位锚点：**
- 密码学：src/epay_crypto.erl
- HTTP/TLS：src/epay_http.erl
- 微信：src/epay_wechat.erl
- 支付宝：src/epay_alipay.erl
- Stripe：src/epay_stripe.erl
- 状态与金额：src/epay_state.erl、src/epay_money.erl
- 测试：test/epay_crypto_tests.erl、test/epay_webhook_tests.erl、test/epay_wechat_security_tests.erl、test/epay_wechat_response_tests.erl、test/epay_alipay_contract_tests.erl、test/epay_stripe_contract_tests.erl、test/epay_http_tests.erl、test/epay_notify_state_tests.erl、test/epay_query_tests.erl

**必须保护的资金与安全语义：**
1. 先验签后解析；签名失败必须 fail-closed，不得继续解析或产生业务成功结果。
2. 微信/Stripe 回调以原始 body 字节验签；不能 decode 后重新编码再验签。
3. 微信时间戳 ±300 秒窗口、serial 匹配、公钥注入和 AES-256-GCM 解密必须按现有协议实现；支付宝通知必须校验 app_id；Stripe Webhook 使用 HMAC-SHA256 和常量时间比较。
4. 验签只证明 AUTHENTICATED，不等于订单匹配、幂等或允许入账；ORDER_MATCHED / IDEMPOTENT / POSTABLE 由调用方负责。
5. Stripe 退款必须有稳定退款号或显式 idempotency_key；不能从 payment_intent 派生退款幂等键，因为同一 PaymentIntent 可多次部分退款。
6. 网络超时/连接错误可能意味着结果未知；先查单或查退款，再决定是否重试。Stripe 同键重试也必须符合当前网关幂等窗口和 API 语义。
7. 不得把 WeChat/Alipay 的退款能力描述成 Stripe 相同的幂等保证。
8. 出站只接受 HTTPS，并校验 TLS 证书链和主机名；禁止记录密钥、签名、原始敏感报文和账单内容。
9. 当前 README 明确真实支付沙箱联调尚未完成；除非存在新的可追溯证据，不得宣称三家网关均已生产验收。

**A · 新增功能 · security-review + contract-first + tdd-workflow + test-collaboration**

~~~text
$security-review $contract-first $tdd-workflow $test-collaboration

业务场景：erlang_pay 支付回调、退款幂等与安全审计。本次需求：[填写网关、接口或安全控制]。

任务：实现指定支付安全或资金交易能力。

先核对当前 HEAD、工作树、README、AGENTS、CHANGELOG、官方协议参考、src/ 和 test/。重点阅读 epay_crypto、epay_http、epay_alipay、epay_wechat、epay_stripe、epay_state。先画出请求/响应/通知的数据流和信任边界，区分商户私钥、平台公钥、Webhook secret、APIv3 key、原始 body、解密明文和调用方订单状态。

先写安全合同和失败测试，再实施。必须明确：
- 哪些字节被签名、签名算法、编码方式、时间戳窗口、serial/app_id 绑定和密钥来源；
- 验签失败时是否在任何 JSON/form 解析之前终止；
- 微信 AES-GCM 的 key/nonce/AAD/tag 语义和认证失败行为；
- 支付成功、处理中、失败、退款和未知状态的映射；
- AUTHENTICATED、ORDER_MATCHED、IDEMPOTENT、POSTABLE 的职责分界；
- 超时、连接断开、HTTP 5xx、响应缺字段和状态未知时的查单/恢复步骤；
- 退款幂等键来源、重复请求、部分退款和网关各自保证；
- TLS 证书链、主机名、HTTPS-only、敏感日志和凭据生命周期。

保持 Stripe 退款必须有稳定 out_refund_no 或显式 idempotency_key，禁止用 payment_intent 派生；不要把这个 Stripe 专有约束机械套用到其他网关。未知支付状态必须保留 unknown。金额使用最小货币单位整数和正确 exponent。

只用即时生成的测试密钥、固定测试 fixture 和 HTTP mock 做本地测试。没有明确授权不得连接真实商户、真实沙箱或真实支付环境；不得执行真实付款/退款。任何新密钥管理、证书轮换闭环或自动入账能力都需单独设计和审批。

完成后运行相关 EUnit、compile、Dialyzer、gate.sh 和 CI OTP 矩阵。报告命令、退出码、测试证据和未验证的真实网关行为。不 commit、不 push、不合并、不发布。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：erlang_pay 支付回调、退款幂等与安全审计。复审范围：[填写 webhook、同步响应、退款、TLS 或密码学切片]。

任务：由新一代 AI 模型独立复审旧 AI 生成的支付代码，找出可能导致伪造回调、重复退款、错误入账、凭据泄漏或支付状态误判的问题；只实施明确且行为保持的最小修复。

先核对 HEAD、工作树、协议文档、CHANGELOG、源码和测试。逐个重建 Alipay、WeChat、Stripe 的请求签名、同步响应验签、异步回调验签、状态归一、退款、查单和异常恢复路径。不得假设三个网关协议相同。

重点检查：
- 是否在验签之前解析 JSON/form，是否对原始 body 字节验签；
- 微信 Timestamp/Nonce/Signature/Serial、±300 秒窗口、公钥 serial 匹配和 AES-GCM AAD/Tag；
- Alipay app_id 绑定、RSA2 原始响应节点字节验签、签名字段排除和错误响应验签；
- Stripe timestamp、HMAC-SHA256、多个 v1 签名、常量时间比较和事件类型映射；
- HTTPS-only URL 校验、证书链和 hostname 验证是否真正传给 httpc；
- 退款是否需要稳定幂等键，是否错误地从 payment_intent 派生；
- 超时是否被误判为失败，是否存在不安全的自动重试；
- pending/unknown 是否被误认为 success/final；
- 日志是否输出密钥、签名、Webhook body、个人信息或账单内容；
- 证书轮换/平台公钥更新是否被误宣传为自动闭环。

每项发现给出源码行号、真实输入/输出、攻击或资金风险、最小修复、回归测试和残余风险。先建立改动前基线，再写失败测试。涉及资金状态、幂等语义、验签协议、密钥信任、TLS 或公共 API 变化时先请求确认。

仅用测试密钥和隔离 mock 环境。不得连接真实商户或发起真实交易。运行相关 EUnit、compile、Dialyzer、gate.sh 和 CI 矩阵。真实支付平台沙箱未执行时必须标 NOT VERIFIED。不 commit、不 push、不合并、不发布。
~~~

**C · 测试现有功能 / 独立安全验收 · test-collaboration + ai-regression-testing + security-review + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $security-review $verification-loop

业务场景：erlang_pay 支付回调、退款幂等与安全审计。测试范围：[填写网关、回调类型、退款、签名或传输边界]。

任务：不先修改业务实现，独立验证现有支付安全和资金语义。建立“威胁/资金不变量 → 测试资产 → 命令 → 证据”矩阵。

优先复用：
- epay_crypto_tests：RSA、HMAC、AES-GCM、常量时间比较和 PEM；
- epay_webhook_tests、epay_wechat_security_tests：Webhook 验签、重放窗口和安全拒绝；
- epay_wechat_response_tests、epay_alipay_contract_tests、epay_stripe_contract_tests：同步响应和网关合同；
- epay_http_tests：HTTPS-only、TLS 和 URL 前置拒绝；
- epay_notify_state_tests、epay_query_tests：回调/查单状态映射；
- epay_money_tests、epay_state_tests：金额和 canonical state。

至少覆盖：
- 篡改 body、缺签名、错误签名、错误 serial/app_id、过期/未来时间戳、重复通知；
- 微信原始 body 验签、AES-GCM 错 key/nonce/AAD/tag；
- 支付宝原始业务节点验签、转义兼容、失败响应和 app_id 不匹配；
- Stripe 多 v1、错误 timestamp、HMAC 不匹配、未知 event type；
- 缺少 Stripe refund idempotency key 时绝不发 HTTP POST；相同稳定键、部分退款和未知退款状态；
- 超时/连接错误后结果未知，不自动判失败或盲目创建新退款；
- HTTP/FTP、userinfo URL、无 host、无效证书链和 hostname 不匹配；
- 密钥/签名/原始 body 不进入日志；
- unknown/pending 不能被映射为 paid/success；
- 未知币种和错误金额精度明确失败。

本模式先不修改业务实现，不用真实支付数据。运行 rebar3 compile、rebar3 eunit、rebar3 dialyzer、bash scripts/gate.sh，并核对当前 CI 的 OTP 矩阵。所有命令记录退出码和测试数。mock 只能证明本地合同，真实沙箱未跑必须标 NOT VERIFIED；不得声称生产通过。

不得真实付款、退款、关单、撤单、下载真实账单或读取商户 secret。发现问题给出最小复现与修复建议，不降低安全检查、不扩大 skip、不 commit、不 push、不合并、不发布。
~~~

## 维护说明

- 本文件只维护 erlang_pay 的 ECC-127～128；全局编号和跨仓入口由 Backend 主仓统一索引维护。
- 案例编号一经分配不随文件移动而变化；新增案例必须先确认全局编号未占用。
- 资金安全和协议保证必须引用当前官方协议、源码和真实测试证据；本地 mock PASS 不代表网关沙箱或生产验收。
