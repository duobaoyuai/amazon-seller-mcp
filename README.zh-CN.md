# 多宝鱼AI：亚马逊卖家 MCP

[English](README.md) | 简体中文

**多宝鱼AI（英文名 Turbot AI）是面向亚马逊卖家的 MCP 服务：把你的亚马逊卖家后台和广告账户接入 Claude、ChatGPT、Codex、WorkBuddy、扣子等 AI 助手。** 用中文问销量、广告和库存，写 listing 并上架，算 FBA 补货，调广告。任何改动店铺的操作，都要你先看预览、点头之后才提交。

```
https://listingapp.duobaoyu.ai/mcp
```

远程 MCP（Streamable HTTP），登录授权，不用装软件，不用复制密钥。[接入教程](https://duobaoyu.ai/go/github/connect?c=readme-zh) · [官网](https://duobaoyu.ai/go/github?c=readme-zh) · [全部工具](docs/tools.md) · [Skill 清单](docs/skills.md)

已收录于 [MCP 官方 Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.duobaoyu)（名称 `ai.duobaoyu/mcp`）和 [Glama](https://glama.ai/mcp/connectors/ai.duobaoyu/mcp)。

## 可以这样问

- 「上周哪些广告活动花了钱一单没出？把搜索词列出来。」
- 「未来 30 天哪些 SKU 会断货？每个该补多少发 FBA？」
- 「这周 ACOS 突然涨了，帮我查原因。」
- 「按这几张产品图写一条新品 listing，先用亚马逊的规则校验，给我看过再上架。」
- 「给我的主力款建一个关键词库，每天追踪自然排名和广告排名。」
- 「按这份补货计划建 FBA 货件，分仓费和运费先给我看。」
- 「上个月每个 SKU 扣掉佣金、广告和退货，到底赚了多少？」

## 连接

支持登录授权的客户端（Claude、ChatGPT、Claude Code、Codex 命令行、Cursor、VS Code）只要填上面的地址，浏览器会打开多宝鱼登录页，登录一次就连上了。其他客户端用**专属连接地址**：登录多宝鱼后在「开始使用」页复制，地址里含有你的密钥，不要发给别人。

连上后在客户端里显示为 `duobaoyu`。

**让 AI 自己装**：在 Claude Code、Codex、Cursor 这类编程 AI 里粘贴这句：

```text
把远程 MCP 服务器 duobaoyu（地址 https://listingapp.duobaoyu.ai/mcp ，Streamable HTTP，OAuth 登录）加到你的 MCP 配置里，然后发起登录。
```

<details>
<summary><b>Claude</b>（网页版、桌面版、手机 App）</summary>

1. 设置 → 连接器（Connectors）→ **添加自定义连接器**。
2. 名称填 `duobaoyu`，URL 填 `https://listingapp.duobaoyu.ai/mcp`，点添加。
3. 在弹出的窗口里登录并授权。没弹出的话，点连接器旁边的「连接」。
4. 新开一个对话，在输入框的工具菜单里确认 `duobaoyu` 已打开。手机 App 会自动同步。

Claude 免费版只能加一个自定义连接器。
</details>

<details>
<summary><b>ChatGPT</b></summary>

1. 在 chatgpt.com 打开设置，搜索 `mcp`，进入 **MCP · Plugins**。
2. 右上角 **Add** → **Add custom MCP server**。名称填 `duobaoyu`，连接方式选 **Server URL**，填 `https://listingapp.duobaoyu.ai/mcp`，认证保持 **OAuth**。
3. 勾选确认，点 **Create plugin**，在打开的页面登录并确认。
4. 新开一个对话。
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http --scope user duobaoyu https://listingapp.duobaoyu.ai/mcp
```

新开会话，输入 `/mcp`，选 `duobaoyu`，按提示在浏览器登录。
</details>

<details>
<summary><b>Codex</b></summary>

命令行版：

```bash
codex mcp add duobaoyu --url https://listingapp.duobaoyu.ai/mcp
```

浏览器打开后登录；没打开就运行 `codex mcp login duobaoyu`。

桌面版：设置 → Plugins → MCP → **Add MCP server**。类型选 **Streamable HTTP**，名称 `duobaoyu`，URL 填专属连接地址，Header 和 Bearer token 留空。
</details>

<details>
<summary><b>WorkBuddy</b></summary>

1. 聊天框下方点「连接器」→「管理连接器」→ 右上角「自定义连接器」。
2. 点「配置 MCP」，在 `mcpServers` 下加一条 `duobaoyu`，`url` 填专属连接地址，`transport` 填 `http`。原有的服务器保留。保存。
3. 回到 MCP 列表，确认 `duobaoyu` 亮绿点、开关打开，然后新建任务。
</details>

<details>
<summary><b>扣子 Coze</b></summary>

1. 打开扣子编程，左侧「资源库」→ 右上角「+ 资源」→「插件」。
2. 类型选「MCP」，插件名称 `duobaoyu`，插件 URL 填专属连接地址，Header 不填，授权方式选「不需要授权」，确认。
3. 进入插件页点右上角「发布」，「服务状态」变成「在线」就好了。
4. 在你的智能体里添加 `duobaoyu` 插件。
</details>

<details>
<summary><b>Cursor</b></summary>

[一键添加到 Cursor](https://cursor.com/en/install-mcp?name=duobaoyu&config=eyJ1cmwiOiJodHRwczovL2xpc3RpbmdhcHAuZHVvYmFveXUuYWkvbWNwIn0=)，或者在 `~/.cursor/mcp.json` 里加：

```json
{
  "mcpServers": {
    "duobaoyu": {
      "url": "https://listingapp.duobaoyu.ai/mcp"
    }
  }
}
```

在 Cursor 设置 → MCP 里点 `duobaoyu` 旁边的「Connect」登录。
</details>

<details>
<summary><b>Cherry Studio、MiniMax Agent、Accio Work 和其他客户端</b></summary>

只要支持远程 MCP（Streamable HTTP）都能连。支持 OAuth 的填公共地址并登录；只能填 URL 的填专属连接地址，类型选 HTTP 或 Streamable HTTP，不用加 Header。各客户端的图文步骤见[接入教程](https://duobaoyu.ai/go/github/connect?c=readme-zh-clients)。

能自己改配置的命令行 AI，可以在「开始使用」页复制安装指令，粘贴给它，让它自己配好。
</details>

### 连上之后：授权亚马逊店铺

连 AI 只是第一步。要读到真实数据，还要在[「开始使用」页](https://duobaoyu.ai/go/github/connect?c=readme-zh-start)授权亚马逊卖家账户；做广告再授权广告账户。授权走亚马逊官方流程，多宝鱼不会、也不需要你的亚马逊密码。首次同步大约几十分钟，这期间 AI 已经可以写 listing、做选品和竞品研究。

## 能做什么

162 个工具，分 14 组，完整清单和权限见 [docs/tools.md](docs/tools.md)。

| 方向 | AI 能帮你做的事 |
|---|---|
| 店铺数据 | 用只读 SQL 查订单、库存、退货、费用、结算、赔付、流量、Buy Box 和广告指标 |
| 广告 | 找白花的钱、拿亚马逊建议竞价、建 SP 和 SD 广告、改竞价预算和否定词 |
| Listing | 查品类要求、上架前先用亚马逊规则校验、发布、传图、做 A+ |
| 补货和入库 | 按 SKU 出补货计划、断货预警、FBA 和 AWD 货件全流程、多渠道配送（MCF） |
| 关键词 | 每个产品一个关键词库，每天追踪自然排名和广告排名 |
| 市场研究 | 关键词热度、竞品 ASIN、竞品评论、类目扫描（第三方数据，扣积分） |
| 运营打法 | 69 份 Skill（广告周报、ACOS 突涨排查、赔付追讨等），AI 按需加载，清单见 [docs/skills.md](docs/skills.md) |

## 安全

- **默认只读**：新连接只能读数据，改不了任何东西。
- **写入按连接单独开**：上架、改广告、建货件，要在「开始使用」页给这个连接打开「允许AI执行操作」。
- **先预览，再确认**：所有写入亚马逊的操作都分两步，AI 先给你看实时预览，你同意后才执行；要花钱的步骤（分仓费、运费）先把金额给你看。
- **只走官方接口**：数据来自亚马逊 SP-API 和广告 API，走亚马逊官方授权；每个店铺单独授权，授权令牌加密存储。
- **只看你的店**：AI 只能看到你授权的店铺，任何一个 AI 连接都能随时断开。

更多：[安全与合规](https://duobaoyu.ai/go/github/security?c=readme-zh) · [隐私政策](https://duobaoyu.ai/privacy)

## 常见问题

**多宝鱼AI 开源吗？**
不开源，是托管服务。这个仓库放公开文档：连接教程、工具清单和示例问法。

**和亚马逊官方的 MCP 有什么区别？**
亚马逊官方的 Selling Partner 连接器管店铺，Amazon Ads MCP Server 管广告，要分别配置。多宝鱼一次授权同时接入店铺和广告，另外有补货计划、关键词每日排名、市场研究数据和现成的运营打法。详见[这篇对比](https://duobaoyu.ai/go/github/articles/amazon-mcp-comparison?c=readme-zh)。

**收费吗？**
新账号免费试用，不用绑卡。试用结束后按需选套餐，见[价格](https://duobaoyu.ai/go/github/pricing?c=readme-zh)。

**是谁做的？**
杭州多宝鱼人工智能有限公司。创始人本身是亚马逊卖家，团队自己的店铺也在用它运营。英文名 Turbot AI；在亚马逊 Selling Partner Appstore 上叫 [Turbot](https://sellercentral.amazon.com/selling-partner-appstore/dp/amzn1.sp.solution.53ffd2f3-35ad-41b8-85e6-fb2cebe420b3)。

## 连不上怎么办

| 现象 | 怎么办 |
|---|---|
| 显示已连接，但 AI 回答没用店铺数据 | 新开一个对话。Claude Code、Codex 里输入 `/mcp`，看 `duobaoyu` 是否已连接 |
| 提示「未连接店铺」或给了一个授权链接 | 在「开始使用」页授权亚马逊卖家账户（做广告再授权广告账户），等首次同步完成 |
| AI 说没法上架或改广告 | 这个连接还没开写入。在「开始使用」页给它打开「允许AI执行操作」，再新开对话 |
| Codex 反复要求登录，或连上了没有工具 | 改用「开始使用」页的「手动连接（稳定密钥）」 |

还不行就发邮件到 contact@duobaoyu.ai，或加微信 bibibivera。

## 链接

- 接入教程：https://duobaoyu.ai/go/github/connect
- 官网：https://duobaoyu.ai/go/github
- 文章：https://duobaoyu.ai/go/github/articles
- 联系：contact@duobaoyu.ai
