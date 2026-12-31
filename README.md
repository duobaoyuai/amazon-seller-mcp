# Turbot AI: Amazon Seller MCP Server

English | [简体中文](README.zh-CN.md)

**Turbot AI (by Duobaoyu) is a hosted MCP server that connects your Amazon Seller Central and Amazon Ads accounts to Claude, ChatGPT, Codex, Cursor and other AI assistants.** Ask about sales, ads and inventory in plain language, draft and publish listings, plan FBA restocks and tune campaigns. Nothing changes in your Amazon account until you approve a preview.

```
https://listingapp.duobaoyu.ai/mcp
```

Remote MCP over Streamable HTTP with OAuth sign-in. No install, no API keys to copy.

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=duobaoyu&config=eyJ1cmwiOiJodHRwczovL2xpc3RpbmdhcHAuZHVvYmFveXUuYWkvbWNwIn0=) [![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC?logo=visualstudiocode)](https://vscode.dev/redirect/mcp/install?name=duobaoyu&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flistingapp.duobaoyu.ai%2Fmcp%22%7D)

[Setup guide](https://duobaoyu.ai/go/github/en/connect?c=readme-en) · [Website](https://duobaoyu.ai/go/github/en?c=readme-en) · [All tools](docs/tools.md) · [Skills](docs/skills.md)

Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.duobaoyu) as `ai.duobaoyu/mcp` and on [Glama](https://glama.ai/mcp/connectors/ai.duobaoyu/mcp).

## What you can ask

- "Which ad campaigns spent money last week without a single order? Show me the search terms."
- "Which SKUs will run out of stock in the next 30 days, and how many units should I send to FBA?"
- "My ACOS jumped this week. Find out why."
- "Write a listing for this new product from these photos, check it against Amazon's rules, then show me before you publish."
- "Build a keyword library for my best seller and track its organic and sponsored rank every day."
- "Create an FBA shipment for this restock plan and show me the placement and carrier fees first."
- "What did I actually make on each SKU last month after fees, ads and returns?"

## Connect

Clients with OAuth sign-in (Claude, ChatGPT, Claude Code, Codex CLI, Cursor, VS Code) only need the address above. A browser window opens, you sign in to Turbot AI once, and the connection is made. Other clients use a personal connect link that you copy from the Get started page after signing in; it contains your key, so keep it private.

The server shows up as `duobaoyu` in your client.

**Quick setup with your AI.** In a coding agent (Claude Code, Codex, Cursor), paste this:

```text
Add the remote MCP server "duobaoyu" at https://listingapp.duobaoyu.ai/mcp
(Streamable HTTP, OAuth) to your MCP config, then start the sign-in.
```

| Client | Command or config |
|---|---|
| Claude Code | `claude mcp add --transport http --scope user duobaoyu https://listingapp.duobaoyu.ai/mcp` |
| Codex CLI | `codex mcp add duobaoyu --url https://listingapp.duobaoyu.ai/mcp` |
| Cursor | `~/.cursor/mcp.json` → `"mcpServers": { "duobaoyu": { "url": "https://listingapp.duobaoyu.ai/mcp" } }` |
| VS Code | `.vscode/mcp.json` → `"servers": { "duobaoyu": { "type": "http", "url": "https://listingapp.duobaoyu.ai/mcp" } }` |
| Claude, ChatGPT | Add as a custom connector, steps below |

Step by step:

<details>
<summary><b>Claude</b> (web, desktop and mobile)</summary>

1. Settings → Connectors → **Add custom connector**.
2. Name: `duobaoyu`. URL: `https://listingapp.duobaoyu.ai/mcp`. Click **Add**.
3. Sign in and approve access in the window that opens. If nothing opens, click **Connect** next to the connector.
4. Start a new chat and make sure `duobaoyu` is switched on in the tools menu. The mobile app syncs automatically.

Claude's free plan allows one custom connector.
</details>

<details>
<summary><b>ChatGPT</b></summary>

1. On chatgpt.com, open Settings, search for `mcp` and open **MCP · Plugins**.
2. **Add** → **Add custom MCP server**. Name: `duobaoyu`. Connection: **Server URL** `https://listingapp.duobaoyu.ai/mcp`. Keep Authentication on **OAuth**.
3. Tick "I understand and want to continue", click **Create plugin**, then sign in and confirm.
4. Start a new chat.
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http --scope user duobaoyu https://listingapp.duobaoyu.ai/mcp
```

Start a new session, type `/mcp`, choose `duobaoyu` and sign in when asked.
</details>

<details>
<summary><b>Codex</b></summary>

Codex CLI:

```bash
codex mcp add duobaoyu --url https://listingapp.duobaoyu.ai/mcp
```

Sign in when the browser opens. If it doesn't, run `codex mcp login duobaoyu`.

Codex desktop app: Settings → Plugins → MCP → **Add MCP server**. Type: **Streamable HTTP**, Name: `duobaoyu`, URL: your personal connect link. Leave headers and bearer token empty.
</details>

<details>
<summary><b>Cursor</b></summary>

[Add to Cursor](https://cursor.com/en/install-mcp?name=duobaoyu&config=eyJ1cmwiOiJodHRwczovL2xpc3RpbmdhcHAuZHVvYmFveXUuYWkvbWNwIn0=), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "duobaoyu": {
      "url": "https://listingapp.duobaoyu.ai/mcp"
    }
  }
}
```

Open Cursor Settings → MCP and click **Connect** next to `duobaoyu` to sign in.
</details>

<details>
<summary><b>VS Code</b> (GitHub Copilot agent mode)</summary>

```bash
code --add-mcp '{"name":"duobaoyu","type":"http","url":"https://listingapp.duobaoyu.ai/mcp"}'
```

Then start the server from the MCP view and sign in when asked.
</details>

<details>
<summary><b>WorkBuddy</b></summary>

1. Below the chat box: Connectors → Manage connectors → **Custom connector**.
2. **Configure MCP** and add a `duobaoyu` entry under `mcpServers` with `url` set to your personal connect link and `transport` set to `http`. Keep any servers already there. Save.
3. Back in the MCP list, check that `duobaoyu` has a green dot and is switched on, then start a new task.
</details>

<details>
<summary><b>Cherry Studio</b></summary>

Settings → MCP → **+ Add** → Quick create. Type: **Streamable HTTP**, Name: `duobaoyu`, URL: your personal connect link. Enable and save, then tick `duobaoyu` under the MCP button in a chat.
</details>

<details>
<summary><b>Any other MCP client</b></summary>

Any client that supports remote MCP over Streamable HTTP works. If it supports OAuth, use `https://listingapp.duobaoyu.ai/mcp` and sign in. If it only takes a URL, use your personal connect link.

Command-line agents that can edit their own config can set themselves up: copy the setup instructions from the Get started page and paste them into the chat.
</details>

### Then authorize your Amazon store

Connecting the assistant is step one. To work with real data, authorize your Seller Central account on the [Get started page](https://duobaoyu.ai/go/github/en/connect?c=readme-en-start), and your Amazon Ads account for advertising. Authorization goes through Amazon's own flow; Turbot AI never asks for your Amazon password. The first sync takes a few tens of minutes. Meanwhile the assistant can already draft listings and research products and competitors.

## What it covers

162 tools in 14 groups. Full list with access levels: [docs/tools.md](docs/tools.md).

| Area | What your assistant can do |
|---|---|
| Store data | Query orders, inventory, returns, fees, settlements, reimbursements, traffic, Buy Box and ads metrics with read-only SQL |
| Advertising | Find wasted spend, get Amazon's suggested bids, build Sponsored Products and Display campaigns, change bids, budgets and negatives |
| Listings | Look up product type requirements, validate a listing against Amazon before publishing, publish it, upload images, create A+ content |
| Restock and inbound | Restock plans per SKU, stock-out alerts, FBA and AWD inbound shipments end to end, Multi-Channel Fulfillment orders |
| Keywords | Keyword libraries per product with daily organic and sponsored rank |
| Market research | Keyword demand, competitor ASINs, reviews and category scans from third-party data sources (uses credits) |
| Playbooks | 69 skills (weekly ads review, ACOS spike triage, reimbursement recovery and more) that the assistant loads on demand. Full list: [docs/skills.md](docs/skills.md) |

## Safety

- **Read-only by default.** A new connection can read your data and nothing else.
- **Writes are opt-in per connection.** Publishing listings, changing ads or creating shipments must be switched on for that connection on the Get started page.
- **Preview, then approve.** Every write to Amazon is two steps: the assistant shows a live preview, and only runs it after you say yes. Steps that cost money (placement fees, carrier fees) show the amount first.
- **Official APIs only.** Data comes from Amazon SP-API and Amazon Ads API through Amazon's authorization flow. Each store is authorized separately, and tokens are stored encrypted.
- **Your store only.** The assistant sees the stores you authorized. You can disconnect any assistant at any time.

More: [Privacy policy](https://duobaoyu.ai/privacy#english)

## FAQ

**Is Turbot AI open source?**
No. It is a hosted service. This repository holds the public documentation: setup guides, the tool list and example prompts.

**How is it different from Amazon's own MCP servers?**
Amazon's Selling Partner connector covers the store and the Amazon Ads MCP server covers ads, with separate setup. Turbot AI connects both in one sign-in and adds restock planning, keyword rank tracking, market research data and ready-made playbooks.

**Does it cost anything?**
New accounts start with a free trial, no card needed. After that, pick a plan to keep going.

**Who builds it?**
Duobaoyu AI, based in Hangzhou. It was founded by an Amazon seller, and the team runs its own Amazon store on it. Turbot AI is the English name; the Chinese product is 多宝鱼AI. On the Amazon Selling Partner Appstore it is listed as [Turbot](https://sellercentral.amazon.com/selling-partner-appstore/dp/amzn1.sp.solution.53ffd2f3-35ad-41b8-85e6-fb2cebe420b3).

## Troubleshooting

| What you see | What to do |
|---|---|
| Connected, but the assistant answers without your store data | Start a new chat. In Claude Code or Codex, type `/mcp` and check that `duobaoyu` is connected. |
| "Not connected to a store" or a link to connect | Authorize Seller Central (and Amazon Ads for advertising) on the Get started page, then wait for the first sync. |
| The assistant says it can't publish or change ads | Writes are off for that connection. Turn on actions for it on the Get started page and start a new chat. |
| Codex keeps asking you to sign in, or shows no tools | Use the stable key method from the Get started page instead of OAuth. |

Still stuck: contact@duobaoyu.ai.

## Links

- Setup guide: https://duobaoyu.ai/go/github/en/connect
- Website: https://duobaoyu.ai/go/github/en
- Articles: https://duobaoyu.ai/go/github/en/articles
- Contact: contact@duobaoyu.ai
