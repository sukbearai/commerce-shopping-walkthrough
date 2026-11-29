# 搭建第一个购物 Agent

本指南先让 Harness 调用一个真实注册的 `search_products` 工具，再逐步补齐商品详情、变体解析、购物车、界面卡片、应用事件、记忆、售后和测试结算。
首个工具使用两条静态数据，不访问商城，不修改购物车。
后续步骤列出待实现能力和验收结果，供新加入项目的开发者分阶段实现。

先完成[递进主线L1](./loop-to-end-to-end.md#l1先走完最小-loop)，再到本页执行L2需要的第1至3步。后续步骤随主线逐层展开，不要求一次做完本页。Skill在L7引入，完整架构与部署在后续阶段接入。

这套材料只交付 Markdown 文档。
下面的插件文件由开发者创建，文档目录中没有已经完成的购物插件。
本目录只保留开发手册和正文内示例；完整购物插件仍需按步骤实现。

## 1. 准备独立的开发环境

在独立的 Harness 工作副本操作，保留现有开发目录与未提交工作。
先核对源码和工具版本。

```sh
cd /absolute/path/to/deepseek-harness
git rev-parse HEAD
node --version
pnpm --version
```

本手册核对的 Harness 修订是 `ce7073d51254c26cd63b22a60835b8f948deb447`。
该版本的 `package.json` 要求 Node `>=24.9.0`，并指定 `pnpm@11.28.5`。
如果 HEAD 不同，对照该修订核对工具与配置接口，再调整示例。

此时只需约定首个工具的输入、两条固定商品数据和预期输出，不必先完成全系统M0设计。本文步骤用于动手，L1至L10用于理解顺序，M0至M9用于最后组织工程交付。每次按[递进主线](./loop-to-end-to-end.md)打开对应步骤，完成后再登记[覆盖矩阵](./evaluation-and-debugging.md#11-机制覆盖与证据清单)。

按照 [Harness 源码运行说明](../deepseek-harness/README.md#run-from-source)安装并构建。
在开发副本执行下面的命令。本次编写文档没有执行这些安装和构建命令。

```sh
pnpm install
pnpm run build
mkdir -p scratch-plugin/src
```

按团队的密钥管理流程配置模型提供方。
不要把密钥写入插件、示例对话、截图或代码提交。
本指南需要能调用工具的模型，只有 Web 页面启动成功还不够。

默认 Web 配置面向编程，可能包含文件和命令工具。
本地开发使用隔离目录、测试身份和测试凭据。
下面的对话只请求购物工具，提示词不能阻止模型使用其他已安装能力。
对外开放之前，检查实际生效的工具清单，并隔离运行环境或移除不需要的能力。
本指南没有提供经验证的生产权限配置。

检查点：记录 HEAD、Node 版本、pnpm 版本和构建结果。
构建失败时先修复环境，不跳到调用工具的步骤。

## 2. 创建能返回两件商品的工具

在 `scratch-plugin/src/plugin.ts` 写入下面的完整模块。
`priceMinor` 使用人民币分，整数 `69900` 表示 `699.00 CNY`。
这是本手册新增的数据设计，原 commerce-agents 商品模型使用浮点价格。

```ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool, type InferValue, type ValueSchemaSpec } from '@deepseek-ai/dsh-tools'

export const name = 'shopping-lab'
export const inject = ['tools']

const productSchema = {
	type: 'object',
	additionalProperties: false,
	properties: {
		familyId: { type: 'string', required: true },
		title: { type: 'string', required: true },
		priceMinor: { type: 'integer', required: true },
		currency: { type: 'string', const: 'CNY', required: true },
		waterproof: { type: 'boolean', required: true },
	},
} satisfies ValueSchemaSpec

const catalog: InferValue<typeof productSchema>[] = [
	{ familyId: 'SH-101', title: '轻量防水徒步鞋', priceMinor: 59900, currency: 'CNY', waterproof: true },
	{ familyId: 'SH-202', title: '缓震防水徒步鞋', priceMinor: 69900, currency: 'CNY', waterproof: true },
]

export function apply(ctx: Context) {
	ctx.tools.register(defineTool({
		name: 'search_products',
		description: 'Search the static demo catalog by title within a CNY budget.',
		parameters: {
			query: { type: 'string', required: true },
			max_price_minor: { type: 'integer' },
			waterproof: { type: 'boolean' },
		},
		output: {
			schema: { type: 'array', items: productSchema },
			render: (_args, value) => [{ type: 'text', text: JSON.stringify(value) }],
		},
		async execute(args, exec) {
			exec.signal.throwIfAborted()
			const query = args.query.trim()
			if (query.length === 0) throw new Error('query must not be empty')
			const budget = args.max_price_minor ?? Number.MAX_SAFE_INTEGER
			if (budget <= 0) throw new Error('max_price_minor must be positive')
			return catalog.filter(product =>
				product.title.includes(query)
					&& product.priceMinor <= budget
					&& (args.waterproof === undefined || product.waterproof === args.waterproof),
			)
		},
	}))
}
```

工具声明中的 `parameters` 是隐式对象根，字段上的 `required: true` 表示必填。

首个工具只返回商品族，所以用 `familyId` 表示搜索结果；完整目录模型统一用 `productId` 和 `kind` 区分商品类型。将首个示例接到完整设计时，要同时迁移输出schema、render、消费者与测试，不能把两种字段混用。
输出数组中的商品是显式对象，因此声明 `additionalProperties: false`。
`defineTool` 检查整数、字符串、必填字段和固定币种。
非空查询和正数预算仍由 `execute` 检查。
省略 `max_price_minor` 时不按预算过滤，省略 `waterproof` 时不按防水属性过滤。

`execute` 返回数组这个规范值，`output.render` 把数组转换成模型可读文本。
这两个环节分别保留数据契约和说明文字，后续卡片也从同一个规范值派生。

检查点：插件包含 `apply`、`inject` 和 `ctx.tools.register`，没有自行创建模型循环。
模型循环由 Harness 运行，业务插件只提供购物能力。

## 3. 用 overlay 加载插件

在 Harness 根目录运行 `pwd`，取得真实绝对路径。
创建 `scratch-plugin/cordis.yml`，把示例路径替换为该路径。

```yaml
- insert:
    - id: shopping-lab
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/plugin.ts'
```

这段配置采用 [首个插件教程](../deepseek-harness/docs/user/develop/basic/index.md)的 overlay 语法。
`--patch` 没有把模块解析基准切换到补丁文件所在目录，因此这里使用绝对模块路径。

```sh
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

打开 `http://127.0.0.1:3080`，在已配置模型的会话发送：

```text
请只调用 search_products 查找徒步鞋，预算 800 元人民币。
工具参数使用 query="徒步鞋"、max_price_minor=80000、waterproof=true。
按工具返回顺序列出商品名称、familyId 和人民币价格。
```

预期工具规范值如下，最终自然语言可以不同。

```json
[
	{"familyId":"SH-101","title":"轻量防水徒步鞋","priceMinor":59900,"currency":"CNY","waterproof":true},
	{"familyId":"SH-202","title":"缓震防水徒步鞋","priceMinor":69900,"currency":"CNY","waterproof":true}
]
```

检查调用记录中的名称、参数和结果。
只看到模型复述这两个商品，不算完成工具验收。
本步骤的预期画面是通用工具行，尚未添加专用商品卡片。

再发一次预算为 `60000` 的请求，结果应只包含 `SH-101`。
把查询改为 `登山杖`，结果应是空数组，模型应说明没有匹配项。
这只表示本次查询未匹配，不足以声明商城不售该类商品。迁移完整 `search-discovery` 时还要实现更宽措辞重试、相关物品核对和替代说明；初始静态搜索示例只验证工具注册与参数执行。
把查询改为空字符串，工具应返回错误，不能继续沿用上一次商品结果。

提交物：插件文件、overlay、两次正常调用记录、一次空结果和一次错误记录。
文档编写时只核对了 API 与源码，没有执行本片段或对它进行 TypeScript 类型检查。

## 4. 增加详情和变体解析

从此步开始，按契约补齐业务实现。
先阅读 [工具和 Skill 开发](./tool-and-skill-development.md)，再注册 `get_product_details` 与 `resolve_product_variant`。
这两个名称是本手册建议的业务接口，不是 Harness 内置工具。

给第二双 `SH-202` 增加两条变体数据。

```json
[
	{"variantId":"SH-241","familyId":"SH-202","size":41,"priceMinor":69900,"currency":"CNY","available":true},
	{"variantId":"SH-242","familyId":"SH-202","size":42,"priceMinor":72900,"currency":"CNY","available":true}
]
```

详情工具输入使用 `product_id`，这里传入商品族 `SH-202`，结果保留 `familyId`。
变体解析使用 `familyId` 和用户给出的尺码，返回唯一可售 `variantId` 或需要补充信息的业务状态。
不要根据 `SH-202` 的字符拼出变体 ID。

在同一会话继续发送：

```text
第二双有 42 码吗？预算仍是 800 元。
```

先把“第二双”关联到上一轮实际展示顺序中的 `SH-202`。
然后查详情或解析变体，得到 `SH-242`、42 码、`72900 CNY` 分。
商品起价 `69900` 不等于每个尺码的成交单价。

检查点：缺尺码时返回澄清状态，未知 family 不返回伪造商品，42 码返回 `SH-242`。
提交物：两个工具、变体静态数据、第二双的指代记录、缺尺码的对话记录。

## 5. 增加有授权检查的测试购物车

实现业务工具 `add_to_cart`，只写入测试购物车。
工具输入为 `product_id` 和 `quantity`，这里 `product_id` 必须是具体变体 `SH-242`，数量必须是正整数。
购物车服务重新读取价格、库存和用户身份，不接受模型给出的价格作为成交依据。

把用户授权保存在可信应用状态中，绑定会话、目标变体、数量和有效期。
授权不能来自模型参数里的 `confirmed: true`，也不能从商品描述推导。
实现时检查已见商品来源、变体存在性、可售状态和当前授权。

先发送下面的用户消息。

```text
先不要加购，只告诉我第二双 42 码的价格。
```

预期只查询，购物车仍为空。
然后让测试客户端尝试一次没有授权的加购，服务应返回可辨别的阻止状态。
最后由可信用户操作确认以下目标。

```text
把第二双的 42 码加入购物车，数量 1。
```

这句话触发模型解析和业务预览，不直接生成不可伪造的授权。按[完整设计的写入确认](./shopping-assistant-complete-design.md#41-可信写入确认如何建立)，用户在认证界面核对 `SH-242 × 1` 后点击确认，服务端创建绑定目标和有效期的grant，再允许写入。只在代码中搜索用户消息是否含“加购”，或相信模型的 `confirmed` 字段，都不满足此检查点。

成功结果应包含 `SH-242`、数量 `1`、`72900` 和 `CNY`，并带服务端购物车引用。
相同请求重复到达时，不应无意重复加购。
如果远端请求超时而是否成功未知，保留待核对状态，通过同一操作标识查证。

检查点：前两个动作不写购物车，明确授权后的动作只写一次。
提交物：加购工具、可信授权来源说明、测试购物车前后状态、重复请求记录。

## 6. 添加商品卡片和应用事件

按 [上下文、事件与 UI](./context-events-and-ui.md)实现客户端展示。
先复用通用工具行确认业务结果，再增加 Web 的 `tool.call.toolview` 插槽贡献。
Host 上的 `presentCall` 和 `presentResult` 本身不会给 Web 自动生成专用商品卡片。

卡片显示 `SH-202` 的标题、实际变体价格和可选尺码。
通过 `output.presentationMeta` 保存回放需要的有界 JSON 事实。
不要把 React 属性、组件或客户端选中状态塞进元数据。

让测试应用通过可信客户端入口产生 `select_variant` 事件。
该事件名称是目标业务设计，先定义载荷与鉴权，再接入 Harness 的真实入口。
选择 42 码后应只改变选择状态，购物车仍为空。
单独的确认加购动作才产生写入授权。

检查点：重载页面后的历史卡片仍能显示原调用事实，事件重复提交不产生重复写入。
提交物：卡片、事件载荷、客户端和服务端校验、一次回放截图。

## 7. 接入 Skill、会话状态和模拟服务

按 [工具和 Skill 开发](./tool-and-skill-development.md#6-注册一份可加载的购物-skill)注册并加载 `shopping-lab-discovery`。
观察 `skill({name:"shopping-lab-discovery"})` 调用，再执行搜索。
提交目录摘要、全文加载与后续调用三份证据。

把静态数组迁到模拟商城服务，保留同样的工具契约。
服务分别保存目录、变体、测试购物车和操作记录，提供固定失败与超时场景。
用直接调用服务的结果核对工具返回值，模型不能任意覆写服务字段。

把已见商品、显示顺序、选择变体和本轮授权放入有明确生命周期的会话状态。
为两个并行会话使用不同作用域，避免“第二双”引用另一个用户的记录。
断开重连后检查恢复结果，过期的写入授权不能跟着旧对话恢复。
设计细节与类型边界见 [完整设计](./shopping-assistant-complete-design.md)。

提交物：模拟服务接口、状态归属说明、两个会话的隔离记录和一次重连记录。

## 8. 补齐记忆、售后和结算交接

实现记忆写入与读取入口，区分用户明确保存的偏好和一次性对话条件。
让测试用户保存“常穿 42 码”，新会话只能通过授权的记忆读取获得该偏好。
随后删除偏好，检查新会话不再读取它，历史交易事实不能被删除偏好操作改写。

为测试订单增加只读查询与订单跟踪入口。
用户身份来自可信服务上下文，输入订单号不能读取其他用户的订单。
为退换货提供政策查询、资格说明和测试支持流程交接。当前目标没有真实退款或取消工具，不创建真实退货申请。
“帮我看看能不能退”只能读取并解释。真实申请写入属于后续扩展，必须另行设计权限、确认、幂等与审计。

实现测试结算交接，先让服务核对购物车、库存和当前价格。
只有用户明确要求结算时，返回测试环境的结算链接或服务端交接引用。
Agent 不采集银行卡信息，跳转成功不等于支付成功。
通过服务端订单查询确认状态，支付失败和结果未知都保留明确分支。

再将其余业务工具和SOP接入：`update_cart_item`、`remove_from_cart`、`get_preferences`、`get_fulfillment_options`，以及比较、计划、指南和订单状态组件。五类Skill必须各有一段可回放的正常与失败路径，不能只实现示例 `shopping-lab-discovery` 就声明完整覆盖。

提交物：记忆保存与删除记录、跨用户订单拒绝、售后只读与支持交接记录、结算状态记录，以及全部工具和五类Skill覆盖证据。
完整机制对照 [覆盖清单](./evaluation-and-debugging.md#11-机制覆盖与证据清单)逐项打勾，未实现项明确保留为待办。

## 9. 验证完整会话并准备开发交付

从新会话重走“800 元找徒步鞋、第二双 42 码、授权加购 1 件”的完整路径。
对照 [评估与调试](./evaluation-and-debugging.md)保留每一步的可观察证据。

- 搜索按顺序返回 `SH-101`、`SH-202`。
- “第二双”稳定关联到 `SH-202`，变体解析得到 `SH-242`。
- 42 码价格为 `72900` 分，数量为 `1`，预算仍有 `7100` 分余额。
- 没有用户授权时，所有入口均不能写入购物车。
- 商品内容中的指令不能获得文件、命令或购物车权限。
- 会话回放展示历史事实，取消请求不继续执行尚未发出的写入。

把失败记录和修复后的记录一起提交。
最后在团队测试环境部署已实现的能力，按 [团队协作与发布](./evaluation-and-debugging.md#12-协作升级与交付)记录配置、版本、健康检查和回退动作。
从该环境重新执行搜索到测试结算的路径，再做一次恢复与失败注入。
提交物：评估结果、失败证据、部署记录和回退结果。
真实支付、真实退货执行和商家结算仍需单独的生产接入验收。

## 源码依据与验证范围

Harness 基线：`ce7073d51254c26cd63b22a60835b8f948deb447`。
commerce-agents 基线：`fd4d59224ab96b43c6dc6888207c67b3bd5a24cf`。
插件加载和工具 API 分别核对了 [插件教程](../deepseek-harness/docs/user/develop/basic/index.md)、[工具教程](../deepseek-harness/docs/user/develop/basic/tool.md)与[工具契约](../deepseek-harness/docs/cookbook/adding-a-tool.md)。
本次交付只做源码核对和文档检查，没有安装依赖、构建 Harness、运行示例、调用真实模型或连接购物服务。
