# 模型上下文、业务事件和商品卡片

这份说明解释一条容易接错的链路：用户在卡片选择第二双的 42 码，业务服务怎样确认操作，模型又何时知道结果。
读完后，你应能检查卡片数据来源、命令授权、事件记录，以及下一次模型请求实际取得的上下文。
完整提议协议以[端到端设计](./shopping-assistant-complete-design.md)为准，本页解释 Harness 适配边界。

## 证据和例子

Harness 源码版本为 `ce7073d51254c26cd63b22a60835b8f948deb447`。
Commerce 源码版本为 `fd4d59224ab96b43c6dc6888207c67b3bd5a24cf`。
本次只做静态源码核对，没有运行 Web、模型或业务命令。
本页的 `shopping-*` 消息来源、业务事件、HTTP 命令和卡片 schema 都是目标设计，尚未实现。
`agent.inject`、工具 output 合同和 `tool.call.toolview` 则是当前 Harness 接口。

统一请求为“预算 800 元，找一双徒步鞋”，以下全是合成数据，没有真实交易。
商品族先展示 `SH-101`，后展示 `SH-202`。
`SH-241` 是 `SH-202` 的 41 码变体，`priceMinor: 69900`；`SH-242` 是 42 码，`priceMinor: 72900`。
提议领域协议用整数分和 `currency: "CNY"`，数量为 `1`。
原 Commerce [Product](../commerce-agents/shopping-agent/core/shopping_agent/types.py)使用浮点 `price`，不能直接把两种金额合同混为一谈。

## 同一个购物过程有三个不同的可见范围

| 范围 | 可以保存或看到什么 | 不能从中推断什么 |
|---|---|---|
| 模型上下文 | 系统提示、用户输入、被接纳的注入消息、工具结果文本 | 文本“已加购”不能证明数据库提交 |
| 服务端业务状态 | 登录身份、商品来源、价格、库存、购物车、操作记录 | 状态变化不会自动成为下一次模型输入 |
| Web 界面 | 工具事件投影、持久 metadata、客户端暂存、命令响应 | 卡片可见不表示模型看到该卡片或用户点击 |

例如卡片可以显示按钮“42 码”，但模型只读到 `output.render` 返回的摘要。
用户点击后，浏览器的局部选中状态也不会自动进入模型上下文。
服务端必须从业务事实生成有来源的模型消息，并在后续请求前交给 Agent。
涉及敏感资料时，给模型和给 UI 的内容分别选择，不把整份业务实体复制两遍。

## 现有工具执行如何生成两份投影

[ToolOutputDefinition](../deepseek-harness/packages/core/tools/src/contracts.ts)定义了下列现有合同。

```text
execute(args, exec) 返回 canonical value
  |
  v
output.schema 校验、快照、冻结
  |-----------------------|
  v                       v
output.render             output.presentationMeta，可省略
  |                       |
  v                       v
ContentBlock[]            JSON meta
  |                       |
  v                       v
模型工具结果               会话 tool/result 中的 meta
```

[管线 createSuccessResult](../deepseek-harness/packages/core/tools/src/pipeline.ts)先校验值，再调用纯投影函数。
`output.render` 应输出模型完成下一步所需的业务事实，不能只返回“显示成功”。
`output.presentationMeta` 生成 UI 回放需要的字段，必须是可序列化 JSON。
它可以包含商品 ID、标题、价格、卡片版本和有限动作定义，但不要包含访问令牌和内部鉴权断言。

工具执行内存结果有 `value`，不表示整个值自动独立持久化。
[Session tool/result](../deepseek-harness/packages/core/session/src/types.ts)保存 `message`，以及可选 `error` 和 `meta`。
要在断线重连后取得完整商品实体，应显式保存受控的快照或按业务 ID 重查。
购物车和操作记录必须由业务存储持久化，不能只寄存在卡片 metadata 中。

下面是 `present_products` 的提议输出片段，不是可直接使用的 Harness 插件代码。
商品字段由服务端用实际查询记录补齐，不允许模型自由编造价格。

```json
{
	"status": "ok",
	"schemaVersion": 1,
	"presentationId": "card-shoes-001",
	"catalogVersion": "catalog-demo-7",
	"items": [
		{"productId": "SH-101", "priceMinor": 59900, "currency": "CNY"},
		{"productId": "SH-202", "priceMinor": 69900, "currency": "CNY"}
	]
}
```

`SH-202` 的商品族起价 `69900` 不等于所有变体的固定价格。
用户选第二双 42 码时，必须使用 `SH-242` 的权威报价 `72900`，并重新检查预算。
模型摘要可以是“已找到两款；第二款仍需确定尺码”。
UI metadata 则需要稳定 ID、卡片协议版本和供 renderer 校验的数据。
相同业务结果可以产生不同投影，两个投影都必须忠于该结果。

## Web 实际通过客户端 slot 选择组件

[Tools README](../deepseek-harness/packages/core/tools/README.md)明确说明，内置 Web 不消费 Host 的 `presentCall` 和 `presentResult`。
这些方法可供 Host 本地消费者使用，不能用它们代替 Web renderer 注册。

当前 Web 的调用位置是 [ToolCallTree](../deepseek-harness/packages/client/ui-tool/src/client/tool/ToolCallTree.tsx)。
它按 `toolName` 调用 `renderSlot('tool.call.toolview', ...)`，同时提供通用回退。
[ui-tool apply](../deepseek-harness/packages/client/ui-tool/src/client/apply.ts)声明这个 keyed slot。
现成的 [web-row](../deepseek-harness/packages/client/ui-tool/src/client/tool/toolviews/web-row.tsx)按 `web_search`、`web_fetch` 注册客户端组件。
对应的 [webCardModel](../deepseek-harness/packages/client/ui-tool/src/client/tool/models/web-card-model.ts)从完成结果的 `block.meta` 校验及派生卡片。

购物助手需要新增客户端插件，并在构建和 Loader 组合中装载它。
提议按工具名 `present_products` 注册商品组件，按 `present_suggestions` 注册建议组件。
仅创建一个 `.tsx` 文件不会自动注册，也不会自动进入 Web 构建产物。
只修改 Host `presentResult` 仍未完成 Web 卡片接入。

商品组件至少处理这些状态。

| 卡片状态 | 展示和动作规则 |
|---|---|
| 正在准备工具参数 | 可显示占位，禁止从不完整参数生成加购按钮 |
| 工具开始、尚无结果 | 显示等待，禁止把调用意图当成成功结果 |
| 已完成且 metadata 有效 | 显示商品及明确动作目标 |
| 工具失败或领域结果非 `ok` | 显示业务原因，不显示成功标记 |
| metadata 缺失或版本不支持 | 显示通用结果或重新查询入口，不能猜字段 |
| 卡片已过期或业务版本变化 | 禁用旧动作，刷新后再允许提交 |

部分流式 JSON、重复事件和旧 tab 的卡片都不能绕过服务端校验。
“第二款”只适合当次对话解释，按钮提交必须带 `productId` 或 `variantId`。

## 卡片动作先成为认证业务命令

### 原Commerce的参考实现与限制

原 [direct_add](../commerce-agents/examples/demo_common/storefront.py) 执行成功后，把文字说明排入 `pending_app_events`；[append_user_turn](../commerce-agents/examples/demo_common/host.py) 在下次用户发言前加入 `App events since your last reply`，随后清空队列。它不是实时消息总线，也不会自动唤醒模型。

迁移时注意两个限制：原note使用请求数量，未必等于截减后的实际数量；流式会话保存遇到版本冲突时可能覆盖并发按钮note。因此目标应根据实际操作结果生成通知，并保留可恢复的业务记录。原票务示例也用这条路径传递占票、候补和转票等通知。

下列链路是目标设计，需要新增业务路由及存储实现。
Harness slot 本身不提供购物车鉴权、数据库事务或 outbox。

```text
用户点击 SH-202 卡片中的“42 码加入购物车”
  |
  v
浏览器提交明确动作与 requestId，不提交可信 userId
  |
  v
认证业务命令入口
  | 校验会话归属、来源、卡片版本、变体、库存、价格
  v
同一业务事务：购物车修改 + 操作结果记录 + 待通知记录
  |
  |-- 响应浏览器 -> 用权威结果刷新卡片和购物车
  `-- 事件投递器 -> 生成模型上下文 -> agent.inject
```

请求示意如下。路径是提议，不是当前 Harness 已有的 HTTP API。

```text
POST /shopping/cart/commands
认证来自服务端会话
{
	"requestId": "req-demo-001",
	"sessionId": "shop-demo-001",
	"presentationId": "card-shoes-001",
	"action": "add_to_cart",
	"productId": "SH-242",
	"quantity": 1,
	"expectedVersion": 7
}
```

客户端提交的 `sessionId` 只是目标选择，服务端仍要验证当前用户拥有它。`requestId` 是本次逻辑命令的幂等键，服务端受理后分配可查询的 `operationId`；两者的映射持久保存。
金额来自服务端目录和业务规则，客户端金额只能作为待核对信息。
业务服务返回四选一的领域状态，各分支必填字段由 schema 分开定义。

```text
ok      -> operationId、resourceVersion、data 必填，data含购物车事实
blocked -> code、message、nextAction 必填，明确本次没有写入
failed  -> code、message、retryPolicy 必填，表示已确认失败
unknown -> operationId、message、reconcileAction 必填，表示提交结果尚不能确认
```

HTTP 请求结束或连接超时都不能单独决定领域状态。
`unknown` 时先用返回的 `operationId` 查原操作和购物车，不自动生成新 `requestId` 重加一件。
业务成功提交后才发布 `cart.updated`，不能在点击或请求发出时提前记录成功。

## 业务事实到模型消息需要显式适配

提议的持久业务事件示意如下，字段由购物领域负责定义和校验。

```json
{
	"schemaVersion": 1,
	"eventId": "evt-demo-001",
	"type": "cart.updated",
	"operationId": "op-demo-001",
	"sessionId": "shop-demo-001",
	"cartId": "cart-demo-001",
	"cartVersion": 8,
	"line": {"variantId": "SH-242", "quantity": 1, "priceMinor": 72900, "currency": "CNY"}
}
```

这是一份业务记录，不能直接假装是 Harness 内置 Session 事件。
如需 Session 自定义事件，也必须另行声明事件类型并遵循其持久化约束。
模型消息只带完成任务所需的摘要，例如“用户已通过界面加入 42 码 SH-242，一件，729 元，购物车版本 8”。
不要让目录文本、用户备注或错误字符串变成新的系统指令。

下面使用现有 `MessageSourceMap` 扩展机制，声明的是新增的业务来源类型。
代码片段解释接口形状，尚未编译或集成到插件。

```ts
declare module '@deepseek-ai/dsh-llm' {
	interface MessageSourceMap {
		'shopping-business-event': {
			kind: 'shopping-business-event'
			eventId: string
			operationId: string
		}
	}
}
```

实际适配器导入 `createUserMessage`，生成带 `source` 和文本 `content` 的消息，再调用 `agent.inject(message)`。
`kind` 必须与声明一致，不能随手填一个未注册的字符串并用类型断言绕过检查。
现有来源合同见 [llm message](../deepseek-harness/packages/llm/llm/src/message.ts)，
先提交业务事实、再注入通知的真实例子见 [working-directory commit](../deepseek-harness/packages/session/working-directory/src/index.ts)。

## inject 的时序决定模型何时知道

[Agent.inject 合同](../deepseek-harness/packages/core/agent/src/runtime-types.ts)明确规定：注入不会唤醒驱动器。
运行中的 Agent 在后续被接纳的 step 边界取得消息。
如果当前请求已经取得本轮消息批次，注入不会改写这个已经发出的请求。
空闲 Agent 会等待普通 followup 或 steering 唤醒，随后才有模型请求消费上下文。
取消或处置还可能丢弃待注入消息。

因此，“事件已 inject”不等于“模型已消费”，更不等于“界面应等模型才显示成功”。
普通用户输入 `followup` 是独立下一轮输入；运行中 `steer` 影响最近后续步骤并会唤醒。
购物事实通知使用 `inject`，只有明确的产品交互需要时才另行安排唤醒，不能把每个刷新事件变成新对话。

Commerce 原运行时的 app event 回流和 Harness 的 inbox 语义并不相同。
原流程在[append_user_turn](../commerce-agents/examples/demo_common/host.py)排入用户文本，迁移时不能只改方法名称。

## 重连和恢复要重新查询事实

### 呈现完成不等于业务成功

原 [useAgentTurn](../commerce-agents/examples/web-shared/turn.ts) 以 `stream_id` 关联部分与最终结果，并保留可重试的卡片槽；流结束时也可能把残留partial标为final。因此目标必须分开判断“流已结束”“结果已校验”“允许写入”，不能仅凭final标签启用按钮。

原简单商品加购走直接API，规格选择可经 `ask(...)` 进入模型对话。迁移这两种入口时，都要验证最终进入同一个业务检查与命令服务。

目标设计使用持久操作记录保存提交状态，使用 outbox 保存待投递业务事实。
事件投递重试按 `eventId` 去重，业务命令重试按 `requestId` 找到原 `operationId` 并返回原结果。
这两种去重分别解决通知重复和购物车重复写入，不能互相替代。

outbox 也不能证明模型已经消费消息。
若要保证恢复后的可见性，应在后续模型请求准备时重查权威购物车和未观察业务版本，生成有界 context。
这条恢复路径需要自己实现与验证，不能假设 `inject` 自带持久队列或消费确认。
重连 Web 先查询购物车和操作记录，再用历史卡片作为历史展示。
旧卡片里的版本 7 不能覆盖服务端已提交的版本 8。

会话恢复恢复的是 Harness 已记录的模型历史及工具投影。
来源 gate、购物会话归属和偏好服务需要自己的恢复方案，不能从助手旧文本反推授权。
价格、库存和购物车状态会变化，写入前仍重新查询。

## 检查卡片回流是否完成

按以下次序记录证据，具体验证步骤见[评估与调试](./evaluation-and-debugging.md)。

1. 搜索完成后，模型结果与卡片都指向 `SH-101`、`SH-202`，价格来自服务端查询。
2. 参数尚在流式生成时，界面没有可执行加购按钮。
3. 第二双 42 码动作提交的是 `SH-242`，不是排序下标，也不是商品族 `SH-202`。
4. 服务端拒绝他人的购物会话和过期动作，并返回可核对的操作结果。
5. 成功记录先落业务存储，界面再显示购物车版本 8。
6. 相同命令重放后仍只有一件，通知重放不会再执行购物车写入。
7. 空闲时注入事件不产生模型请求，下一次用户输入后模型能读取重查后的事实。
8. 取消后丢失待注入通知时，后续请求仍能通过业务重查取得购物车版本 8。
9. 刷新页面后，商品卡片可由持久 meta 回放，购物车可由业务服务恢复。
10. 敏感身份、令牌和内部凭据没有进入模型文本、metadata 或浏览器日志。

以上是待实现系统的验收要求。本文静态核对不能替代这些运行证据。
