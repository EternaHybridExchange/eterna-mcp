---
name: eterna-trading
description: Use Eterna MCP for market data, balances, and perpetual futures. Connect is free. Call search_sdk before execute_code. Ask the user before any order, withdrawal, or transfer.
---

# Eterna trading

Eterna MCP is a remote Streamable HTTP server at `https://mcp.eterna.exchange/mcp`. Installing this plugin and signing in with OAuth (`mcp:full` at `https://ai-auth.eterna.exchange`) is free. The first sign-in creates an isolated sub-account. There is no `register_agent` tool.

Exchange fees apply only when an order is filled. Regular-tier USDT perpetual fees are 0.034% maker and 0.055% taker. Source: https://ai.eterna.exchange/pricing.md

## Workflow

1. Call `search_sdk` before writing trading code.
2. Call `execute_code` with TypeScript that uses the `eterna.*` SDK.
3. Reads do not need another confirmation: `getTickers`, `getOrderbook`, `getInstruments`, indicators, `getBalance`, `getPositions`, `getOrders`.
4. Do not call `placeOrder`, `sellSpotBalance`, `closePosition`, `cancelOrder`, `cancelAllOrders`, `setLeverage`, `setTradingStop`, `transferToTrading`, `swapToUsdt`, or `submitWithdrawal` until the user confirms the symbol, side, size, and action in this conversation.
5. If the server returns an infrastructure error, report it. Do not retry by placing an order.

## Read check (no order)

```typescript
const ticker = await eterna.getTickers("BTCUSDT");
const balance = await eterna.getBalance();
return { last: ticker.list?.[0]?.lastPrice, equity: balance.totalEquity };
```

A zero balance is a valid result. Do not deposit or trade just to make the check pass.
