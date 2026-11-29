# 购物助手完整设计：从用户需求到业务执行

本设计用于员工在 DeepSeek Harness 上开发一套完整购物助手。它吸收 commerce-agents 的业务分层，补充真实商城需要的用户隔离、操作幂等、事实同步与故障处理。本文中的商城模块、HTTP接口、数据库表和状态契约是**待实现的目标设计**，不是声称 Harness 已自带这些能力。

首次接触项目时，先读[从一个loop长成完整购物助手](./loop-to-end-to-end.md)，实现到相应步骤时再查本设计。本文提供完整工程契约，供开发与评审按需查阅。

对应框架版本为 DeepSeek Harness `ce7073d51254c26cd63b22a60835b8f948deb447`，业务参考为 commerce-agents `fd4d59224ab96b43c6dc6888207c67b3bd5a24cf`。当前已存在的接口以源码链接为准；目标项目的实际完成状态见 [机制覆盖矩阵](./evaluation-and-debugging.md#11-机制覆盖与证据清单)。

## 1. 产品范围与交付目标

顾客可以通过对话或界面完成选品、比较、成套规划、规格选择与购物车操作。助手可以读取订单、政策和履约选项，保存或应用用户明确表达的偏好，并展示结账交接。

完整实现要求覆盖以下用户旅程：

| 旅程 | 输入 | 输出与边界 |
|---|---|---|
| 发现商品 | 预算、用途、兴趣、收礼人 | 有事实依据的候选商品与推荐理由 |
| 研究选购 | 品类、功能或技术差异 | 选购指南，信息缺失明确说明 |
| 协调采购 | 出游、活动、项目目标 | 步骤、商品和预算分配，修改计划不自动修改购物车 |
| 选择和购买 | 指定候选、规格、数量 | 真实变体ID和已完成的购物车变更 |
| 售后咨询 | 订单状态、退换货疑问 | 当前订单与政策，具体退款或取消交接支持系统 |
| 个性化 | 已知偏好、明确记忆请求或纠正 | 可查看、修改、删除的用户事实 |
| 混合交互 | 用户点击卡片后继续对话 | 助手了解已发生操作与最新状态 |
| 结账 | 用户要求去付款 | 当前购物车摘要与可信结账入口 |

第一版不让模型处理支付凭据，不赋予模型任意SQL、终端、文件写入或全网操作能力。需要退款、取消、促销管理等新写操作时，新增独立业务命令及授权规则，不能因为已有 Skill 提到它就认为具备执行权限。

### 1.1 业务范围必须约束所有输出格式

原 [prompt.py 的 Boundaries](../commerce-agents/shopping-agent/core/shopping_agent/prompt.py) 对购物之外的专业与危险用途有明确规则，需要随提示词和评估一起迁移：医疗、法律、金融及安全关键工作只协助选择普通商品，不提供替代专业人员的操作程序；与病症相关的商品不能宣称疗效；明确用于伤害、威胁或恐吓时不协助选购；危机场景暂停购物并提供适当支持。

这些要求同时适用于普通文字、`present_guide`、推荐卡片和建议按钮。不能正文拒绝后，又在指南或按钮中继续提供同一操作。混合请求仍可完成合法且在范围内的部分。原项目主要通过提示词约束这些行为，目标要增加跨格式评估，不能声称它们全部由工具Schema保证。

## 2. 组件与所有权

```text
Browser / app
  | conversation input          | explicit button command
  v                             v
Authenticated shopping API / session access control
  |                             |
  |                             +--> Shopping command service
  v                                      |
Harness adapter                          v
  |                             Catalog / inventory / cart / orders
  v                                      |
Harness agent + shopping plugins          +--> transaction + operation receipt
  |                                      +--> outbox / business event
  +--> skill registry + skill tool                |
  +--> read tools -------------------------------+
  +--> write tools --> same command service       |
  +--> presentation tools --> bounded UI facts    |
  |                                              v
  +<-- canonical outcome / model text / context bridge
  |
  v
session events + live UI stream --> browser renderer
```

| 组件 | 拥有的职责 | 不承担的职责 |
|---|---|---|
| 购物API | 真实用户认证、会话归属、消息与按钮入口、操作查询 | 不让模型参数决定当前用户身份 |
| Harness适配层 | 创建或恢复agent、上下文、注册范围、事件桥接、生命周期 | 不复制一套自制模型循环 |
| 购物工具插件 | 参数映射、业务服务调用、规范结果和模型文案 | 不绕开业务服务直接改库 |
| Skill | 场景判断、查询顺序、追问、展示、质量要求 | 不代替授权、库存或金额检查 |
| 购物命令服务 | 规格、库存、数量、幂等、事务、操作收据 | 不相信模型给出的价格或用户ID |
| 展示服务 | 读取已授权商品事实，生成有限的界面数据 | 不执行模型生成的任意HTML或React |
| 客户端插件 | 将结果元数据映射为组件，提交明确按钮命令 | 不把显示成功当成后台写入成功 |
| 用户记忆服务 | 用户事实的来源、版本、保存、撤回、保留期 | 不等同于Harness会话日志 |

本手册推荐先扩展 Harness 的现有 Web 界面，再考虑独立商城前端。独立前端需要额外实现认证后的会话follow与流式桥接。官方SDK通过子进程和stdio通信，不能直接假定其通知等价于完整token流；见 [SDK说明](../deepseek-harness/packages/sdk/client/README.md) 与 [架构](../deepseek-harness/docs/architecture.md)。

建议模块目录如下，名称是目标项目规划，尚未随本文创建：

```text
shopping-app/
  domain/             商品、变体、购物车、命令结果
  services/           商品查询、购物车命令、订单政策、用户记忆
  adapters/           假商城、真实商城API、存储与认证
  agent/              agent配置、scope、上下文与事件桥接
  tools/              读取、写入、展示工具注册
  skills/             五类购物SOP
  client/             卡片、比较、计划、购物车、订单、记忆设置
  tests/              业务、工具、回放、真实模型、浏览器与恢复测试
  config/             固定依赖、profile patch、环境配置
```

### 2.1 Harness接口与应用职责的映射

| 需求 | 当前Harness接入点 | 应用仍要实现 |
|---|---|---|
| 模型与工具loop | 原生AgentLoop、工具执行管线 | 购物工具和业务结果，避免重写loop |
| 工具输入与输出 | `defineTool`、`ctx.tools.register` | 正数、ID来源、金额、库存等领域检查 |
| 按agent限制工具 | agent scope中的 `tools.restrict` | 实际注册集合与用户身份绑定 |
| 执行前拒绝 | `tools/pre-execute`（允许、拒绝或询问）与 `ctx.tools.guard`（只能拒绝），二者都在查找工具和校验参数之前运行 | 认证、授权与事务，不能仅靠可见性 |
| 轮数预算 | `agent/pre-step` 返回reject，回合以 `blocked` 结束 | 计数规则与上限，界面区分“未完成” |
| Skill | registry、provider、`tool-skill` | 五类购物SOP及工具契约适配 |
| 当前业务上下文 | system prompt、pre-step、带来源的消息 | 查询、脱敏、版本与刷新时机 |
| 按钮操作回流 | 业务事件桥接到 `agent.inject` | 命令事务、outbox、去重和恢复 |
| 商品卡片 | `output.presentationMeta`、Web `tool.call.toolview` | 商品组件、字段校验、按钮业务接口 |
| 持久会话与压缩 | Session与对应profile插件 | 用户长期记忆、业务记录及恢复来源 |
| 模型请求重试 | 已装载的 `llm-retry` 等机制 | 写操作幂等与未知结果对账 |

`restrict`要求agent作用域，多层限制取共同允许集合；先注册工具再核对最终可见Schema。`guard`可以在执行前拒绝调用。它们不替代真实商城的权限与原子业务检查。见[工具注册表](../deepseek-harness/packages/core/tools/src/index.ts)。

模型重试不等于购物车写入可以重放。Session恢复也不会自动恢复可信授权或跨会话偏好。具体机制按[递进主线](./loop-to-end-to-end.md)理解，按[工具与Skill](./tool-and-skill-development.md)及[上下文与UI](./context-events-and-ui.md)实现。

## 3. 统一领域数据契约

### 原实现与目标实现的责任边界

本设计使用Harness，不需同时实现原项目的Messages API、Agent SDK和Managed Agents三条路径。迁移的是业务行为，缓存、调度和停止条件按所选运行时实现。

例如原 [grounding](../commerce-agents/shopping-agent/core/shopping_agent/grounding.py) 按政策、订单、陌生商品ID优先级强制首次读取，匹配来自配置词表和正则。目标需明确必需证据、触发条件、冲突优先级及读取失败分支，不能仅复制英文关键词或提示语就宣称程序已强制先查再答。

### 3.1 商品与金额

目标设计使用整数最小货币单位，示例币种为 `CNY`。`priceMinor=72900` 表示729元。commerce-agents 原实现使用其自身 `price` 字段；目标项目采用整数是新设计，不能直接拿整数覆盖原API的浮点金额。

商品记录分三种，避免把“商品族”当成可直接购买的SKU：

```text
SimpleProduct
  kind = simple
  productId, title, currency, priceMinor, availability, catalogVersion

ProductFamily
  kind = family
  productId, title, currency, priceMinor, options, catalogVersion
  priceMinor = 当前可售变体的最低价，展示时标注“起”

ProductVariant
  kind = variant
  productId, familyId, title, currency, priceMinor
  optionValues, availability, catalogVersion
```

所有外部数据在适配器入口解析。`priceMinor`、数量等需要检查整数、范围与货币；跨币种金额不能直接相加。父商品的 `options` 负责列举维度，可购买组合以后台返回的变体列表为准，不能用选项笛卡尔积推算库存。

统一合成数据：

| 记录 | 类型 | 归属与规格 | 金额 |
|---|---|---|---|
| `SH-101` | 第一款候选 | 假商品记录，按其真实类型执行 | 59900 CNY minor |
| `SH-202` | 第二款商品族 | 尺码41、42；须选变体 | 69900 CNY minor 起 |
| `SH-241` | 变体 | `familyId=SH-202`、`size=41` | 69900 CNY minor |
| `SH-242` | 变体 | `familyId=SH-202`、`size=42` | 72900 CNY minor |

“第二双的42码”对应 `SH-202 → SH-242`，不是 `SH-101 → SH-242`。价格、库存与ID都来自假后台固定数据，不由模型编造。

### 3.2 身份、会话和视图状态

| 记录 | 必要字段 | 作用 |
|---|---|---|
| ShoppingSession | sessionId、userId、tenantId、agentSessionId、status | 将认证后的用户会话绑定到agent |
| ProductObservation | sessionId、productId、catalogVersion、observedAt、source | 记录本会话查到什么，检查工具操作来源 |
| PresentationSnapshot | presentationId、sessionId、orderedProductIds、version | 保存最终实际展示顺序 |
| Cart | cartId、userId、tenantId、version、currency、lines、totalMinor | 后台购物车事实 |
| CartLine | lineId、productId、optionValues、quantity、unitPriceMinor | 可购买记录，不接受家族ID |
| Operation | operationId、actorId、payloadDigest、state、result、timestamps | 幂等、未知结果查询和审计 |
| WriteGrant | grantId、userId、sessionId、productId、quantity、intentDigest、expiresAt、consumedBy | 绑定用户确认与待执行命令 |
| BusinessEvent | eventId、operationId、sessionId、type、stateVersion、facts | 操作事实的持久记录 |
| OutboxDelivery | eventId、recipientSessionId、deliveryState、attempts | 追踪业务事件向agent的传递 |
| MemoryFact | userId、key、value、category、revision、source、expiresAt | 用户长期事实及生命周期 |

这些是需要实现的应用数据，不要求全部塞进模型。模型只接收当前任务必要的投影。凭据、内部权限对象和其他用户的数据留在服务端。

`PresentationSnapshot` 比单纯保存模型的 `picks` 更明确：若服务端丢弃未知商品，最终顺序仍可追溯。模型使用历史理解“第二双”；需要严格消除歧义时，应用可提供 `resolve_display_reference` 扩展工具按 `presentationId + ordinal` 返回ID。这是可选新工具，原项目没有该接口，第一版也不能假装自然语言指代已经由代码完全证明。

### 3.3 业务命令结果

所有写操作使用可区分的结果形状。下面是设计契约，工具的具体 `output.schema` 应据此定义：

```text
ok:
  status, operationId, resourceVersion, data
blocked:
  status, code, message, nextAction
failed:
  status, code, message, retryPolicy
unknown:
  status, operationId, message, reconcileAction
```

`blocked` 表示业务条件未满足，且已确认本次没有写入。`failed` 用于已经确认失败的操作。`unknown` 用于无法确认结果的请求，例如购物车写入后响应丢失。未知结果不能降格成“失败，可以随便重试”。

`requestId` 是可信入口为一次逻辑业务请求生成的幂等键，`operationId` 是后台为受理操作分配的查询引用；两者建立唯一映射。重发同一请求复用requestId，查询已受理结果使用operationId。本文没有要求模型生成或保管这些控制字段。

Harness 的 `defineTool` 将规范值与模型文案分开。预期的业务拒绝可以作为成功返回的领域结果，由 `output.render` 告知模型；参数契约错误、抛出的异常或不合法输出则成为工具错误。原 commerce-agents 的 `ToolOutcome.blocked` 不是 Harness 自带同名字段，不要原样照搬。

## 4. HTTP与身份边界

以下路径是目标项目拟定的商城API，**不是现有 Harness 原生路由**。初期使用现有Web时，可以用对应的受控Remote业务服务实现同一契约。

| 入口 | 认证后接收的数据 | 返回与约束 |
|---|---|---|
| `POST /shopping/sessions` | 可选已有会话引用 | 创建或恢复当前用户自己的会话 |
| `POST /shopping/sessions/{id}/messages` | messageId、text、可选page | 受理收据；结果通过会话事件流观察 |
| `GET /shopping/sessions/{id}/events` | 恢复游标 | 校验归属后的事件流，不能广播其他用户会话 |
| `POST /shopping/sessions/{id}/stop` | 当前请求引用 | 请求停止等待，不能承诺撤销业务写入 |
| `POST /shopping/cart/commands` | requestId、action、productId、quantity、expectedVersion | 真实命令结果和操作ID |
| `GET /shopping/cart` | 不接受模型决定userId | 当前用户购物车 |
| `GET /shopping/operations/{id}` | operationId | 归属检查后的操作状态 |
| `GET/PATCH/DELETE /shopping/memory` | 指定key及校验后的值 | 用户事实读取、更正或删除 |
| `POST /shopping/checkout` | cartVersion、明确用户确认 | 可信商城结账交接，不把支付凭据交给模型 |

消息、按钮和工具都不能通过自填 `userId` 绕过归属检查。模型的工具参数只描述业务意图，宿主从当前执行上下文解析真实用户。模型调用的身份与前端按钮调用的身份必须经过同一个服务端授权逻辑。

对于Cookie认证的写入口，还需要相应的请求来源和CSRF防护；访问令牌通过宿主持有的凭据系统传给后端，不出现在工具结果、Skill、UI元数据或日志样例中。

### 4.1 可信写入确认如何建立

本参考设计选择可检查的确认方式，并非所有Agent的固定要求：模型从自然语言提出商品、变体和数量，后端生成与当前购物车版本绑定的操作预览，用户通过认证界面确认后，服务端创建短期 `WriteGrant`。后续工具调用或按钮执行必须匹配该grant的用户、会话、商品、数量和有效期，消费记录与操作受理绑定。页面写“已确认”或模型传 `confirmed=true` 都不能替代grant。

用户说“第二双42码加入购物车”足以表达意图，但如果还没有匹配grant，目标实现应返回确认预览，由用户完成一次确认，再执行。纯对话直接写入可以作为后续产品优化；若只凭模型解释用户话语，就必须明确它仍依赖语义判断，不能宣称拥有同样的确定性授权校验。

## 5. 完整用户回合

### 5.1 请求进入模型前

1. 校验用户、会话与消息ID，拒绝跨用户会话引用。
2. 按会话协调进入队列，重复messageId返回已有受理结果。
3. 从业务系统读取购物车版本、必要用户事实和页面上下文。
4. 读取尚未报告的业务事件，确认其操作结果，而非只复述前端按钮请求。
5. 把上下文通过 Harness 已有的注入、运行时上下文或pre-step机制加入可追踪的会话记录。
6. 让当前agent scope仅包含本任务需要的购物工具和Skill。

任何进入模型的信息都应能从会话记录和对应业务记录解释来源。后台查询失败时，传达“未知或暂不可用”；不能用空购物车代替读取失败。

### 5.2 模型与工具循环

```text
user + system rules + current facts + history + tool schemas
                         |
                         v
                  model chooses action
                         |
              +----------+-----------+
              |                      |
       text / question          tool call
              |                      |
              |            policy + scope + schema
              |                      |
              |           business service execution
              |                      |
              |         canonical result / error evidence
              |                      |
              |         model text + persisted UI metadata
              |                      |
              +<----- next model request
                         |
                    turn complete
```

Skill调用、业务查询和展示工具属于工具循环的不同用途。依赖查询结果的写入必须等结果可见再生成，不把“详情查询”和“使用未知变体加购”当成可无条件并发的任务。

模型收到拒绝后可以补参数、查详情、询问、改方案或说明无法完成。运行时需要限制轮数、耗时、输出量和重复调用，不能仅在提示词中写“不要循环太久”。按当前Harness版本分别处理：

- 轮数：AgentLoop不设上限，由应用在 `agent/pre-step` 钩子中计数，达到上限时返回 `{ kind: 'reject' }`，回合以 `blocked` 结束。
- 工具耗时：[timeout-policy](../deepseek-harness/packages/guard/timeout-policy/README.md) 按配置为工具调用设置协作式时限，超时后向模型返回明确错误。
- 模型输出量：输出达到上限时，回合以 `max-tokens` 结束。
- 重复调用：[repeat-tool-reminder](../deepseek-harness/packages/guard/repeat-tool-reminder/README.md) 在相同调用执行后提醒模型改变做法，只提醒不拒绝；需要硬性拒绝时，由应用编写 `tools.guard` 规则或在 `tools/post-execute` 中阻断。

### 5.3 正常结束与用户继续

保存最终回答、调用及结果，确认UI引用的是持久或明确标为临时的数据。后台记忆提取失败不应把已成功的购物操作改成失败。下次用户发言重新读取业务状态，而不是把旧模型上下文当成实时购物车。

原 commerce-agents 还允许在最后一批展示工具完成后直接结束，但要求该批包含成功的建议按钮，且全部调用都是没有拒绝、错误或附加备注的展示调用。混有查询、失败卡片或过滤说明时不能据此结束。它是原运行时的特定策略，不是Harness天然具有的终止条件。目标采用Harness的原生回合生命周期，并单独验证所需停止策略。

## 6. 全部工具与业务服务

保留 commerce-agents 的20个购物业务、记忆和展示工具设计；技能加载改用 Harness 原生 `skill`，合计21类入口。具体启用集合由部署决定，不必一次把所有能力暴露给模型。

| 工具 | 参数与结果重点 | 代码负责的检查 |
|---|---|---|
| `skill` | Harness定义的技能名，返回SOP正文 | 技能可见性与调用策略，名称使用框架实际Schema |
| `search_products` | query、预算与属性过滤；商品列表 | 查询范围、limit、数据格式、当前用户可见目录 |
| `get_product_details` | product_id；详情及真实变体 | 商品可见性、记录版本、返回来源 |
| `get_cart` | 当前上下文；最新购物车 | 用户归属，金额来自后台 |
| `add_to_cart` | product_id、quantity；操作结果 | 来源、具体变体、资格、库存、数量、幂等 |
| `update_cart_item` | 商品或行引用、目标数量 | 当前购物车行归属、版本、上限、幂等 |
| `remove_from_cart` | 商品或行引用 | 当前购物车行归属、幂等 |
| `get_preferences` | 当前用户；profile事实 | 当前用户范围、字段白名单 |
| `get_orders` | limit；自己的订单 | 用户归属、条数与字段限制 |
| `get_order_status` | order_id；当前订单状态 | 不允许读取他人订单 |
| `search_policies` | query；相关政策及版本 | 店铺与业务适用范围，资料身份标记 |
| `get_fulfillment_options` | 商品引用；配送或自提选项 | 地区、库存、资格来自后端 |
| `save_memory` | key、value、category | 用户归属、内容过滤、版本及生命周期 |
| `recall_memories` | topic；相关用户事实 | 归属、保留期、来源，不泄露其他用户记忆 |
| `present_products` | 商品ID、顺序、理由和布局 | 仅补齐可信记录，保存最终展示顺序 |
| `present_comparison` | 候选ID和比较维度 | 足够的有效候选，金额计算与币种 |
| `present_plan` | 目标、步骤、相关商品 | 步骤结构、商品来源，预算来自可信金额 |
| `present_guide` | 章节与相关商品 | 有限内容结构、资料来源和场景范围 |
| `present_order_status` | order_id和说明 | 按授权订单生成UI事实 |
| `checkout` | 当前会话；结账展示结果 | 重新读取购物车，可信交接，不能假定已付款 |
| `present_suggestions` | 下一步操作建议 | 数量与长度限制，禁止建议已经确认不能执行的操作 |

两个可选入口为 `present_disclosure` 和 `web_search`。前者展示服务端提供的条款或费用说明，后者通过已配置的搜索能力查外部资料；不能把 commerce-agents 中的厂商服务端工具定义直接复制成 Harness 本地执行器。

首个实现可以使用扁平 `max_price_minor` 参数；复杂筛选扩展时统一迁移到有版本的过滤器对象。字段变更要同时更新工具Schema、执行器、Skill、UI和测试，不能只改提示词。

教程中可选的 `resolve_product_variant` 是新增领域扩展，它把商品族与选项映射到唯一变体。它不属于原21类入口；启用时单独计数、测试和限制权限。也可保持原设计，让模型读取详情并选变体，再由业务层校验确认记录。

### 6.1 工具的四份输出

```text
execute -> canonical business value
                 |
                 +--> output.schema: 检查结构
                 +--> output.render: 模型可见文字/内容块
                 +--> output.presentationMeta: 选择可持久化的UI事实
                 +--> business operation store: 真实操作收据
```

Harness 规范值不应被假定为自动完整持久化到会话。Web组件需要的商品数据要通过明确的持久元数据或授权业务读取取得。模型看到的短文案、前端卡片和业务数据库有不同用途。

### 6.2 Skill应写什么

| Skill | 流程与质量要求 | 必须留在代码的约束 |
|---|---|---|
| search-discovery | 提取明确条件、少追问、搜索、短名单、比较、缺货替代 | 真实ID、库存、金额、可购买规格 |
| purchase-research | 先解释选择标准，再用事实支撑 | 外部内容来源、工具范围、业务权限 |
| planning-goals | 分步骤、预算、依赖关系，修改计划 | 金额合计、购物车写入授权、幂等 |
| customer-care | 订单与政策先查后答，明确下一步 | 订单归属、真实退款或取消服务权限 |
| memory-personalization | 当前需求优先、已有偏好适度应用、更正和遗忘 | 数据删除、隔离、版本和内容过滤 |

每份Skill写清触发条件、不适用条件、输入证据、工具使用、失败处理、输出要求和业务交接。说明“什么时候用工具”与工具Schema的“参数怎么写”分别维护。没有匹配Skill时仍可以用已授权工具完成简单任务；超出能力时不能靠SOP补出不存在的接口。

### 6.3 迁移Skill时保留具体决策分支

下面是原五份SOP中应保留的业务逻辑。它们是模型指引，除已单独实现的代码检查外，不应宣称框架必然执行。

| 场景 | 条件、执行步骤与结果要求 |
|---|---|
| 搜索为空 | 只说明本次查询未命中；本轮用更宽措辞再查，移除最可能导致空结果的筛选。重试后仍无适合结果才说明目录缺口 |
| 返回相关物品 | 非空不代表找到目标；核对标题与属性，配件或相近商品明确标为替代，不冒充目标商品 |
| 只有超约束选项 | 标出超预算、日期不符等具体缺口，不能悄悄放宽用户条件，也不能把合计超额的组合放成可行按钮 |
| 送礼 | 收礼人的年龄、兴趣、尺寸来自该收礼人资料；不能挪用另一个人的记忆，年龄标识不符需排除或说明 |
| 选购研究 | 缺关键条件时最多一轮集中询问；用户回答或要求直接继续后不重复intake。先查店内指南与目录，有web工具时补品类资料，再读候选详情 |
| 研究来源 | web资料只能支撑品类知识，不能给某个目录商品补造属性、价格或评价；sources只列本次实际取得的资料。无指南时可用一般知识说明，但不得伪造引用或具体商品事实 |
| 研究输出 | 广泛问题可先指南后候选；条件明确的窄问题或intake之后应完整回答，不无休止追问 |
| 多项规划 | 目标、人数、地点、时间和预算缺失时写明合理假设。分3至8步，每步单独搜索与分配预算；用户已经拥有的步骤不再搜索或采购 |
| 计划修改 | 只修改指定步骤，保留其他步骤及历史编辑；轮廓确实不明时才先输出无商品框架并询问。不能把一次局部修改重建成全新计划 |
| 售后解释 | 根据订单状态、交付日期与宿主提供的本地日期，对照政策窗口；估计日期要说明，过期不能承诺例外。费率的最低/最高限额必须按原文计算 |
| 分层政策 | 普通与高级会员、不同套餐的条款保留分组，或明确限定到用户对应等级；已保存记忆不算当前政策证据，不能推导未声明权益 |
| 偏好应用 | 当前明确需求优先；旧的、具体的事实才额外召回。明确更正使用原key更新，真实删除交给记忆服务，不把覆盖写入说成已删除 |

研究调用轨迹示例：`search_policies(店内指南) + search_products(目录) + 可选web_search(品类)`，随后 `get_product_details(候选)`，最后指南和比较。规划轨迹示例：确定步骤与已有物品，给每个未覆盖步骤发独立搜索，分别重试空结果，合计预算，再展示计划；只修改第二步时重查第二步，其余保留。

来源为 [search-discovery](../commerce-agents/shopping-agent/skills/search-discovery/SKILL.md)、[purchase-research](../commerce-agents/shopping-agent/skills/purchase-research/SKILL.md)、[planning-goals](../commerce-agents/shopping-agent/skills/planning-goals/SKILL.md)、[customer-care](../commerce-agents/shopping-agent/skills/customer-care/SKILL.md)、[memory-personalization](../commerce-agents/shopping-agent/skills/memory-personalization/SKILL.md)及[查询结果说明](../commerce-agents/shopping-agent/core/shopping_agent/serialization.py)。

### 6.4 能力缺失、业务不提供与故障不能混用

| 状况 | 原实现行为 | 目标反馈与配置要求 |
|---|---|---|
| 商店没有订单等整个系统 | `enable_*`关闭相应工具、提示规则和grounding；执行器拒绝对应名称 | 明确当前能力不提供，不建议稍后重试；Skill与按钮也不能继续推荐此入口 |
| 某商品或卖家不提供某服务 | backend抛 `NotOffered` | 说明当前对象不支持，不把个别服务限制说成全店故障 |
| 目录存在但目前不可购买 | backend抛 `Unavailable`，反馈未加购 | 说明售罄或不可售，替代品在用户重新选择后才可购买 |
| 有该系统但临时异常 | 记录日志，模型得到temporarily unavailable | 说明暂不可用，可按读取安全性有限重试；写入结果不明仍走对账 |

源行为见 [config.py](../commerce-agents/shopping-agent/core/shopping_agent/config.py)、[backend.py](../commerce-agents/shopping-agent/core/shopping_agent/backend.py)和[executor.py](../commerce-agents/shopping-agent/core/shopping_agent/executor.py)。目标可用领域原因码表达，但不能把所有分支都渲染成“请重试”。

## 7. 三条关键业务流程

### 7.1 从“第二双”到真实42码

```text
最终展示快照: [SH-101, SH-202]
用户: 第二双，42码
  -> 历史与展示快照指向 SH-202
  -> get_product_details(SH-202)
  -> 读取真实 variants
  -> 匹配 size=42，得到 SH-242
  -> 无匹配授权时，展示预览并取得用户确认grant
  -> add_to_cart(SH-242, 1)
  -> 授权 + 业务检查 + 幂等事务
  -> 返回真实结果，展示实际金额729元
```

若缺颜色或多个候选上下文，先澄清。若详情明确无42码，说明不存在并给可用替代，不能拼接 `SH-202-42` 当成真实ID。来源校验只能证明ID曾被查询，无法单独证明模型选择满足“42码”；目标业务层可增加已确认选项与变体属性的一致性检查，但所使用的确认事实也必须可追踪。

### 7.2 按钮与对话共用命令

按钮包含明确的商品或变体ID、展示版本和请求ID。服务端重新校验，不信任卡片中的价格、库存或用户身份。与模型工具共用购物命令服务，成功后从返回购物车刷新UI。

业务事务同时写操作收据与outbox事件。桥接器将已完成事实告知对应agent；`agent.inject()` 把上下文交给下一次符合条件的模型请求，**不自动唤醒idle agent**。因此还要在下一次用户消息前检查待报告事实。注入不是业务事务提交的替代品，也不能仅因调用inject成功就断言模型已经消费该事件。

### 7.3 结账与售后

`checkout` 根据最新购物车生成摘要与可信链接，空车或价格版本失效应要求刷新。用户在商城支付页面确认订单和付款，支付回调经过后端验证后才更新订单。购物助手没有直接拿到支付密钥。

退款、取消、地址变更默认停在查询与支持流程交接。若公司要扩展这些能力，应单独设计确认、幂等、审计和失败恢复，不与普通读订单工具合并。

## 8. 执行状态、幂等与恢复

### 8.1 写操作状态机

```text
received -> validated -> executing -> succeeded
                |            |
                v            +--> failed_known
             rejected        |
                             +--> outcome_unknown
                                      |
                               query operation receipt
                                      |
                       succeeded / failed_known / still_unknown
```

服务端为每个逻辑命令保存稳定的operationId和规范参数摘要。同ID同内容返回既有结果；同ID不同内容是冲突。前端重试复用requestId，不能每点一次重试就生成新ID。模型再次发出语义相同但新的调用ID时，框架不会自动知道它是重试还是第二次购买；应用需要复用已受理操作或要求明确新意图。

若真实商城支持幂等键，适配器传递稳定键。若不支持，靠本地记录无法证明远端“恰好执行一次”；对结果未知的命令先查询远端收据或业务状态，必要时人工处理。

### 8.2 并发和取消

购物车命令使用数据库事务与版本检查处理同一购物车的并发修改。单进程锁可以用于本地mock，但不能作为跨worker的保证。按钮双击、两条模型调用、另一个设备的修改都必须面对同一后台版本。

目标设计的数量策略是拒绝不合法或超限数量，不做部分加购，返回 `QUANTITY_LIMIT` 和允许范围。原 commerce-agents 会在部分情况下截减数量，这是有意改变的目标设计；评估用例按目标策略断言，不混用两种行为。

用户取消生成只表示停止继续推理或等待。业务写入已经完成则保留并告知；尚未确认则保留未知状态以便查询。取消后不自动“反向删除购物车行”，因为无法证明该行没有被其他动作修改。

Harness官方stdio SDK没有独立cancel/session-close RPC。本手册优先使用Web运行方式，并按其原生生命周期适配停止。如果另建SDK宿主，需要明确子进程归属与关闭影响，不能在多个用户共享进程时把关闭进程当成单用户取消。

### 8.3 事件与重启

业务outbox记录eventId、operationId、接收会话和传递状态，重发时按eventId去重。会话历史记录哪个事实已进入模型上下文；业务真相仍以后台记录为准。消息被压缩后，下一轮应从业务系统重建必要状态，不能要求模型永远记住旧工具结果。

重启先恢复会话归属、业务操作状态与事件游标，再恢复agent。对未终结写入执行对账；禁止把每个未完成工具调用一律重放成新命令。需要在故障测试中证明取消、重启、浏览器刷新不会造成重复写入。

## 9. 所有纠错机制放在哪里

| 问题 | 实现位置 | 给模型或用户的反馈 |
|---|---|---|
| 无证据直接答政策或订单 | pre-step策略或业务工具流程要求先读 | 取得真实记录后再回答；关键词规则不是万能语义识别 |
| 参数类型不合法 | `defineTool`输入Schema | 工具错误，模型可修正字段 |
| 数量非正整数、过滤区间冲突 | 业务输入边界 | 指出具体字段及允许范围 |
| 未启用工具或越权 | agent scope、工具guard、API授权 | 拒绝执行，不能靠换提示词绕过 |
| 商品无来源或家族未选规格 | 购物业务校验 | 告知先查详情、选择真实变体 |
| 缺货或价格变化 | 写入时真实后台检查 | 返回最新事实与替代或确认路径 |
| 界面引用未知ID | 展示服务 | 过滤并说明；无有效商品则拒绝展示 |
| 超时、断流或远端状态不明 | 适配器与操作账本 | 标记unknown并对账，不盲目重试 |
| 模型无限调用 | `agent/pre-step` 计数后拒绝（自建）；`repeat-tool-reminder` 提醒（Harness自带，不拒绝）；硬性拒绝用 `tools.guard`（自建规则） | 停止工具循环，交代已完成与未完成部分 |
| 第三方文字夹带指令 | 输入清理、来源标记、工具权限 | 把内容作为资料；硬权限不随文字变化 |
| 用户纠正偏好 | 当前上下文优先、版本化记忆写入 | 当轮应用新事实，持久更正可回查 |
| 聊天历史与购物车不一致 | 每轮业务快照、工具结果、App事件 | 以实际状态纠偏，不重复执行已完成动作 |

这组机制分别控制输入、动作、业务状态与输出。模型修正行动是反馈循环的一部分，但不会自动生成代码未定义的校验条件。

## 10. UI、交互与可见状态

客户端至少实现商品列表、比较、计划、指南、订单状态、购物车、结账摘要、建议按钮及记忆设置。具体组件只消费有限的数据类型，不把模型生成的脚本作为页面执行。

展示状态设计为 `pending → partial → final`，错误时进入可解释的失败或重试状态。部分数据可以用于预览，但涉及写入的按钮必须等最终有效数据和授权条件满足；后台仍再次校验。

Harness Web通过 `tool.call.toolview` 注册客户端工具视图，读取原始调用、结果和持久 `meta`。只写Host侧 `presentResult` 不会自动得到Web商品卡片。详见 [上下文与UI教程](./context-events-and-ui.md) 和 [框架展示契约](../deepseek-harness/docs/cookbook/adding-a-tool.md)。

UI事件游标用于重新连接；业务事件ID用于去重；工具调用ID用于关联执行结果。这三种ID不要混用。浏览器已显示的卡片并不自动成为模型上下文，按钮事实需要显式进入记录与桥接流程。

原展示策略还要求：通常一主组件，只有两个不同任务才增加第二组件；呈现失败要修正payload，不用普通文字偷偷替代卡片；除告别外用1至4个不同下一步建议收尾，投诉未解决时建议推进问题解决。最终组件与建议按钮同轮调用、组件后不追加重复文字，是原提示词策略，不是Harness通用保证。

启用 `present_disclosure` 时，涉及费用或受监管条款的披露数据由backend完整提供，并作为最后组件；无对应商品来源先查询，无披露记录则回到政策查询，不能让模型自填标准条款框。见 [披露enrichment](../commerce-agents/shopping-agent/core/shopping_agent/enrichment.py)及[展示提示规则](../commerce-agents/shopping-agent/core/shopping_agent/prompt.py)。目标若保留这些体验，应通过规则和UI评估验证，不误用“有chips就结束”跳过失败修复。

## 11. 长期记忆与隐私生命周期

偏好默认只作为选择依据，当前用户要求优先。显式保存与后台自动提取共用同一过滤和授权服务。每条事实保存来源、版本、更新时间与到期策略，用户能够查看、更正和删除。

自动提取只处理适合长期保存的信息，不能把商品描述、政策原文或模型推断无条件写成用户事实。地址、身份、健康、财务等内容应按公司的数据政策单独处理，不能靠Skill文案承担全部限制。

并发删除需要独立设计。清空全部记忆时推进用户purgeGeneration；删除单条时使用该key的版本或tombstone。后台提取提交时比较相应版本，避免把已删除事实重新写回。原 commerce-agents 的整库代次检查不覆盖所有单条删除竞争，目标设计在此明确补齐。

目标存储必须让版本比较与写入处于同一事务或原子条件更新。原 `extract_and_store` 在模型调用前后检查代次，但检查后的upsert是独立步骤，文件存储也不是多worker事务实现。不能用“检查了generation”证明检查与提交之间没有竞态。

### 11.1 Commerce记忆与重置的原始行为

| 原机制 | 实际实现及迁移注意 |
|---|---|
| 首层读取 | 每回合预取全部constraint，再补最近的其他事实至默认8条；constraint本身不因cap截断，总数可超过8 |
| 按需召回 | 按当前用户在记忆存储中查主题，参考实现是关键词匹配，不是默认向量检索 |
| 显式保存 | 校验key、value、category与写入过滤器后写入；同key更正，失败给工具错误 |
| 轮后提取 | host正常完成流后后台执行；只提取最近交流的文本，过滤工具块，默认最多3条候选，失败记录后返回空。普通文本形式的App events不因是宿主生成就自动排除 |
| 保留期 | 读取和召回过滤过期事实，该用户下一次写入时删除过期记录；不是始终运行的清理线程 |
| 普通reset | 删除旧会话和相应后台会话数据，创建新会话，保留长期记忆 |
| `clear_memory` | 演示重置：清空后恢复fixture种子，不能在产品中当成彻底遗忘 |
| `purge_memory` | 清空且不重新播种；与clear同时设置时purge优先 |
| 单条删除 | `delete_fact`删除key，不推进整库purge代次；目标单条并发删除需自行补版本保护 |

来源：[MemoryRuntime与存储](../commerce-agents/commerce-common/commerce_common/memory.py)、[记忆更新入口](../commerce-agents/shopping-agent/runtime-messages-api/shopping_agent_runtime/orchestrator.py)、[宿主reset](../commerce-agents/examples/demo_common/storefront.py)。目标产品的“清空”不应默认播种示例个人事实；启动seed与保留策略也要单独验证。

保存聊天记录不等于长期记忆。Harness不因为持久Session就自动知道另一个会话中的用户偏好，必须从授权业务存储读取并注入所需事实。

## 12. 配置、运行观测与部署

### 12.1 配置与权限

固定Node、包管理器、Harness版本、模型路由及插件版本。按支持的profile和patch加载插件。购物环境明确列举可见工具，不沿用默认编码助手的shell和文件能力作为顾客可用能力。

开发、测试与生产使用不同凭据和数据。模型密钥、商城凭据保存在服务端。额度、查询条数、上下文大小、模型输出量、超时、重试和购物车数量限制由配置管理，发布记录包括这些值。

### 12.2 日志与指标

每次会话记录模型路由、prompt或Skill版本、工具名、调用ID、operationId、结果状态、延迟、token用量和业务事件游标。敏感参数要脱敏，不能默认把完整地址或令牌写进DEBUG日志。

至少观察任务完成率、错误SKU率、重复写入次数、未知结果积压、工具失败率、事件传递延迟、首个可见结果时间和每次任务成本。指标以真实试验分母计算；没有运行结果时不要在报告中填虚构成功率。

### 12.3 部署阶段

初期开发使用单实例、固定测试用户和合成商品。具备完整故障测试后，再接共享业务存储与隔离运行环境。对外开放前落实真实认证、跨用户事件过滤、请求限流、凭据管理和审计。

SDK server的原始通知不应直接转发给任意浏览器。服务端必须过滤当前认证用户拥有的会话；客户端隐藏其他会话不是访问控制。

发布前运行数据库迁移、业务测试、固定版本回放、真实模型小样本和浏览器验收。升级Harness或模型单独记录差异并重跑相关案例。会话格式不兼容时不能把覆盖旧日志当回退策略；以框架明确支持的迁移路径和业务数据恢复方案执行。

## 13. 从零到一的实现顺序

| 阶段 | 本设计中的实现范围 | 可检查的完成条件 |
|---|---|---|
| M0 | 第1至4节：范围、模块、数据和身份 | 产品、后端、Agent、前端、测试认可同一契约 |
| M1 | 固定框架与插件加载 | 本地启动，展示实际工具集合 |
| M2 | 假商城和购物车命令 | 无模型也能证明规格、金额、归属和幂等 |
| M3 | 搜索、详情、Skill、模型反馈 | 日志能重建模型用过的证据 |
| M4 | 商品卡片、比较、建议 | 页面值来自真实记录，部分态不能错误写入 |
| M5 | 加购、修改、删除、按钮事件 | 对话和按钮共用命令，下一轮看见真实操作 |
| M6 | 五类Skill、计划、指南、订单、记忆、结账 | 全部业务旅程可演示并有失败路径 |
| M7 | 并发、取消、重启、隔离 | 未知结果可对账，不以回复成功替代业务证据 |
| M8 | 分层评估 | 业务、回放、真实模型、浏览器结果分别报告 |
| M9 | 部署与交接 | 配置、日志、恢复、回退和操作手册可执行 |

接口、工具和Skill可以并行开发，但写入与UI必须依赖统一的业务契约。实现顺序见 [上手指南](./first-shopping-agent-lab.md)，每项机制的完成证据见 [覆盖矩阵](./evaluation-and-debugging.md#11-机制覆盖与证据清单)。

## 14. 源码依据与验证范围

- [Commerce原项目](../commerce-agents/README.md)是业务设计来源；具体函数在主线正文中直接链接。
- [Harness工具开发契约](../deepseek-harness/docs/cookbook/adding-a-tool.md)定义参数验证、规范返回值、render、元数据和工具扩展。
- [Harness Skill工具](../deepseek-harness/packages/skill/tool-skill/README.md)定义目录、按需加载和显式用户调用。
- [Harness架构](../deepseek-harness/docs/architecture.md)说明会话日志、扩展点与受支持应用入口。
- [Harness SDK协议](../deepseek-harness/packages/sdk/protocol/README.md)说明stdio集成及取消限制。

本文是完整目标设计与工程契约，尚未实现其中拟定的商城API、数据库、outbox和客户端插件。框架事实经过静态源码核对；生产可靠性、模型效果和安全隔离必须由实现后的测试与部署证据证明。
