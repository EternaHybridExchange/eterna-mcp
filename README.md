# Eterna MCP Gateway

**The fastest way to give your AI agent real trading capabilities.**

**No KYC. Sandboxed TypeScript SDK. Isolated sub-accounts. Connecting is free. Perpetual fees are 0.034% maker / 0.055% taker, only when an order fills.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![MCP Protocol](https://img.shields.io/badge/MCP-Streamable_HTTP-green.svg)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/Tools-3-orange.svg)](#mcp-tools)
[![SDK](https://img.shields.io/badge/SDK_methods-30-blue.svg)](#sdk-methods-via-execute_code)
[![Eterna MCP connector](https://glama.ai/mcp/connectors/io.github.EternaHybridExchange/eterna-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.EternaHybridExchange/eterna-mcp)

---

## 30-Second Install

Add to your MCP client and complete OAuth when prompted:

```json
{
  "mcpServers": {
    "eterna": {
      "type": "streamable-http",
      "url": "https://mcp.eterna.exchange/mcp"
    }
  }
}
```

Your agent is auto-provisioned on first sign-in. There is **no** `register_agent` tool.

See [QUICKSTART.md](QUICKSTART.md) for Claude, Cursor, and Openclaw walkthroughs.

Product site: [ai.eterna.exchange](https://ai.eterna.exchange)

---

## How it works

Eterna is **not** a one-MCP-tool-per-exchange-endpoint server.

1. Agent calls **`search_sdk`** to find the right `eterna.*` method.
2. Agent calls **`execute_code`** with TypeScript that uses the full SDK in one round-trip.
3. Code runs in a sandboxed Deno runtime. Result is returned as JSON.

That model uses ~**90% fewer tokens** than wrapping every Bybit call as a separate MCP tool.

---

## MCP tools

| Tool | Description |
|---|---|
| `execute_code` | Run TypeScript in a Deno sandbox with the `eterna.*` trading SDK |
| `search_sdk` | Search SDK docs (`list` / `summary` / `full` / `params` / `keywords`) |
| `search_examples` | Semantic search over curated trading examples |

### Prompts

| Prompt | Description |
|---|---|
| `getting_started` | How to use `execute_code`, deposit flow, sandbox rules |
| `sdk_reference` | Full `eterna.*` method signatures and response shapes |
| `error_handling` | Error categories and recovery |
| `technical_analysis` | RSI, MACD, EMA, SMA, Bollinger, VWAP |
| `strategy_momentum_scalping` | Optional strategy template |
| `strategy_mean_reversion` | Optional strategy template |
| `strategy_funding_rate_arbitrage` | Optional strategy template |

### Resources

| URI | Description |
|---|---|
| `eterna://docs/sdk` | Complete SDK reference |
| `eterna://docs/errors` | Error reference |
| `eterna://docs/examples` | Example snippets |

Full parameter docs: [docs/tools-reference.md](docs/tools-reference.md)

---

## SDK methods (via `execute_code`)

30 methods on the `eterna` object inside the sandbox (linear perps default; USDT spot via `market: "spot"` and `sellSpotBalance`):

| Category | Methods |
|---|---|
| **Market data** | `getTickers`, `getOrderbook`, `getInstruments` (optional `market`: linear or spot) |
| **Technical analysis** | `getRsi`, `getMacd`, `getEma`, `getSma`, `getBollingerBands`, `getVwap` |
| **Trading** | `placeOrder`, `sellSpotBalance`, `closePosition`, `cancelOrder`, `cancelAllOrders`, `setLeverage`, `setTradingStop` |
| **Account** | `getBalance`, `getAccountInfo`, `getAllCoinsBalance`, `getPositions`, `getOrders` |
| **Funding** | `getDepositAddress`, `getDepositRecords`, `getAllowedDepositCoins`, `transferToTrading`, `swapToUsdt`, `getCoinInfo`, `getWithdrawableAmount`, `submitWithdrawal`, `getWithdrawalStatus` |

Example:

```typescript
const balance = await eterna.getBalance();
const ticker = await eterna.getTickers("BTCUSDT");
return { equity: balance.totalEquity, last: ticker.list?.[0]?.lastPrice };
```

---

## Why Eterna?

| | Eterna (managed) | Self-hosted MCP servers | Direct API wrappers |
|---|---|---|---|
| **Setup time** | ~30 seconds | 15-30 min | Hours |
| **Auth** | OAuth (or legacy API key) | You create & rotate keys | You create & rotate keys |
| **Agent isolation** | Dedicated sub-account per agent | Shared account | Shared account |
| **Execution model** | Sandboxed TypeScript SDK | Usually one tool per endpoint | Custom code |
| **Transport** | Streamable HTTP (remote) | Often stdio (local only) | HTTP |
| **Maintenance** | Zero — we handle updates | You manage | You manage |
| **Futures fees** | 0.034% maker / 0.055% taker, only on a fill. Connect is $0. | Retail unless you negotiate VIP | Retail unless you negotiate VIP |

### What you don't have to build

- Sub-account provisioning
- Rate limiting and request validation
- Deposit address management and fund routing
- Error handling for exchange API changes
- A Deno sandbox + typed trading SDK

---

## Works with your stack

### Claude (claude.ai)

Add a custom connector with URL `https://mcp.eterna.exchange/mcp`, complete OAuth, Approve.

### Claude Code / Cursor

Use the JSON config above (Claude Code: `.mcp.json`, Cursor: `.cursor/mcp.json`). Complete OAuth when prompted.

### Openclaw

```bash
openclaw plugins install @eterna-hybrid-exchange/openclaw-plugin
npm install -g @eterna-hybrid-exchange/cli
eterna login
```

### Any Streamable HTTP MCP client

Point the client at `https://mcp.eterna.exchange/mcp` and authenticate with OAuth (`mcp:full`) or a legacy Bearer API key. Polished guides for LangChain / CrewAI / AutoGen / ChatGPT are expanding.

---

## Authentication

**Preferred:** OAuth via [`https://ai-auth.eterna.exchange`](https://ai-auth.eterna.exchange) with scope `mcp:full`.

**Legacy:** long-lived agent API keys as `Authorization: Bearer …` (Argon2 hashed at rest).

Details: [docs/authentication.md](docs/authentication.md)

---

## Markets

- **USDT-margined perpetual futures** (800+ pairs, default `market: "linear"`)
- **USDT spot** via `placeOrder({ …, market: "spot" })`, `sellSpotBalance(symbol)`, and spot-aware market data / order methods

See [docs/tools-reference.md](docs/tools-reference.md#markets-linear-vs-spot).

---

## Roadmap

See [ROADMAP.md](ROADMAP.md).

**Shipped:** code execution sandbox, OAuth agent provisioning, 30 SDK methods (perps + USDT spot), technical analysis, funding/withdrawal flows.

**Next:** broader SDK coverage, cron strategy runtime, backtesting.

---

## Skills

Claude Code skills for trading knowledge:

- **[skills/claude-code/trading/SKILL.md](skills/claude-code/trading/SKILL.md)** — Risk management, position sizing, deposit flow, order lifecycle
- **[skills/claude-code/scalping/SKILL.md](skills/claude-code/scalping/SKILL.md)** — Momentum scalping strategy

Or grab the latest bundle: https://ai.eterna.exchange/claude-skills

---

## Documentation

- [QUICKSTART.md](QUICKSTART.md) — Connect and trade
- [Tools Reference](docs/tools-reference.md) — MCP tools + SDK overview
- [Authentication](docs/authentication.md) — OAuth and API keys
- [Architecture](docs/architecture.md) — Isolation and transport
- [CHANGELOG.md](CHANGELOG.md) — Version history
- [ROADMAP.md](ROADMAP.md) — What's next

Machine-readable product facts: https://ai.eterna.exchange/llms.txt

---

## Marketplace plugin (Cursor and Grok Bot)

This repository is a free plugin. Installing it and connecting to the MCP server costs $0. There is no subscription, no seat fee, and no charge for calling the server.

When an order is filled, the exchange charges its published trading fees. Regular-tier USDT perpetual fees are 0.034% maker and 0.055% taker ([pricing](https://ai.eterna.exchange/pricing.md)). Those are execution fees on the venue, not a fee for the plugin. A reviewer can connect, read a ticker, and read a zero balance without depositing and without placing an order.

How to test without a deposit:

1. Install the plugin from this repo, or add `https://mcp.eterna.exchange/mcp` as a Streamable HTTP server. The plugin manifest is [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) and the server entry is [`mcp.json`](mcp.json). No API key is baked in.
2. Complete OAuth when the client receives HTTP 401 (`mcp:full` at `https://ai-auth.eterna.exchange`). The first sign-in creates an isolated sub-account. No KYC and no deposit.
3. Call `search_sdk` for `getTickers`, then `execute_code` with `return await eterna.getTickers("BTCUSDT")`.
4. `eterna.getBalance()` may be 0. Do not place an order.

Terms and privacy: https://eterna.exchange/terms-privacy

Eterna does not use plugin or marketplace user content to train AI or machine learning models. The published privacy policy says personal information is not shared with third parties.

Support: **contact@eterna.exchange**

The marketplace bundle is only [`skills/marketplace`](skills/marketplace) and [`rules/`](rules). Claude Code strategy skills under `skills/claude-code/` stay in the repo and are not part of the installed plugin. Paste-ready form text is in [docs/marketplace-submission.md](docs/marketplace-submission.md).

Logo for the listing: [`assets/logo.png`](assets/logo.png) (square mark on a background plate). Public URL after this file is on `main`: `https://raw.githubusercontent.com/EternaHybridExchange/eterna-mcp/main/assets/logo.png`

---

## Contact

Questions, partnerships, or support: **contact@eterna.exchange**

---

## License

[MIT](LICENSE) — Copyright 2025-2026 Eterna Exchange
