# Travel Code MCP server

Travel Code in Claude, ChatGPT, Gemini, Cursor and any other MCP client. Everything you do in
[Travel Code](https://travel-code.com) with a mouse, you can do in words: 130+ tools for flights and
hotels, orders and documents, payments, visas, expenses, cards, company events and approvals. The
assistant works with your own rights, and nothing changes without your confirmation.

**Endpoint:** `https://mcp.travel-code.com/mcp` (remote, Streamable HTTP, OAuth 2.1 with PKCE)

**Setup guide:** https://travel-code.com/mcp

This repository holds documentation only. The server runs in the cloud; there is nothing to install.

## Connect

| Client | How |
|---|---|
| Claude (web) | claude.ai → Settings → Connectors → Add connector → `https://mcp.travel-code.com/mcp` |
| Claude Desktop | Settings → MCP Servers → add `{"travelcode": {"type": "http", "url": "https://mcp.travel-code.com/mcp"}}` |
| Claude Code | `claude mcp add --transport http travelcode https://mcp.travel-code.com/mcp` |
| ChatGPT | Settings → Tools → Add MCP Server → `https://mcp.travel-code.com/mcp` |
| Gemini | Settings → Extensions → Add MCP → `https://mcp.travel-code.com/mcp` |
| Cursor | Settings → MCP → Add Server → `{"travelcode": {"url": "https://mcp.travel-code.com/mcp"}}` |
| Others (Windsurf, VS Code + Copilot, …) | Use the URL above in the MCP settings |

On first use the Travel Code sign-in window opens. Sign in, click **Allow**, and the assistant can
work in your Travel Code account.

## What the tools cover

- Flights and hotels: search and book
- Trains, transfers and car rental: search
- Orders: tickets, vouchers, invoices
- Fare rules, changes and cancellations
- Payment from the balance, by invoice or by card link
- Visas and entry rules
- Expenses, receipts and expense reports
- Virtual cards and card requests
- Trip approvals and travel policies
- Company events and hotel room blocks
- Flight status, delays and travel risk alerts

## Security

OAuth 2.1 with PKCE: your password is never shared with the assistant, which only receives a
temporary access token. The assistant has the same rights as your login, and every change needs your
confirmation. Travel Code is SOC 2 Type II and GDPR compliant.

## Links

- Product: https://travel-code.com
- MCP setup: https://travel-code.com/mcp
- Official MCP Registry: `com.travel-code/travel-code`
- Support: help@travel-code.com
