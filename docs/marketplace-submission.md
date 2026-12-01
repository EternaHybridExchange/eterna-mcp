# Marketplace submission copy

One public repo, two forms, the same text. Do not submit from an agent account. The person who accepts the publisher terms must be a human at Eterna, because the terms include arbitration, indemnity, and a $100 liability cap.

Repo: https://github.com/EternaHybridExchange/eterna-mcp

Forms:

- https://x.ai/bot/marketplace/submit-a-plugin (check Grok Bot and Cursor, leave Grok "coming soon" unchecked)
- https://cursor.com/marketplace/publish

Check "I tested this locally and in the app" only after the OAuth read test in README passes.

## Fields

| Field | Value |
|---|---|
| Work email | bartek.bilicki@eterna.exchange or contact@eterna.exchange |
| Organization name | Eterna |
| Organization handle | eterna (if taken: eterna-exchange) |
| Website | https://ai.eterna.exchange |
| Logo URL | https://raw.githubusercontent.com/EternaHybridExchange/eterna-mcp/main/assets/logo.png |
| Server or repo | https://github.com/EternaHybridExchange/eterna-mcp |
| Where to list | Grok Bot and Cursor |

The logo file is a 512x512 PNG of the existing Eterna mark on a mint plate. It is in this repo at `assets/logo.png`. Until that path is on `main`, the same image is already public at https://raw.githubusercontent.com/EternaHybridExchange/eterna-mcp/main/marketing/directory-submissions/assets/logo-512.png

## Brief description

Free MCP plugin for Eterna. Connect an agent to a managed crypto exchange: market data, balances, and perpetual futures through a sandboxed TypeScript SDK. Installing and connecting costs nothing. Exchange trading fees apply only when an order is filled (0.034% maker, 0.055% taker).

## Testing instructions

Connect is free. No API key, no deposit. 1) Add Streamable HTTP https://mcp.eterna.exchange/mcp or install this repo. 2) On 401, finish OAuth at ai-auth.eterna.exchange, scope mcp:full. Sign-in creates an empty sub-account. No KYC. 3) search_sdk for getTickers, then execute_code: return (await eterna.getTickers('BTCUSDT')).list[0].lastPrice. Expect a price. 4) getBalance() may be 0. Do not place an order. Fees (0.034% maker, 0.055% taker) apply only when a later order fills. Exchange fees, not a plugin fee. Support: contact@eterna.exchange Terms: https://eterna.exchange/terms-privacy

## Glama listing description

Use this on the claimed connector after the test profile is healthy. It replaces the previous taker figure and the "500+ pairs" line.

Free remote MCP for Eterna. Sandboxed TypeScript trading SDK and an isolated sub-account. 800+ USDT perpetual pairs and 380+ USDT spot pairs. Connecting is $0. Perpetual trading fees are 0.034% maker and 0.055% taker, charged only when an order is filled.

## Glama claim

The domain connector https://glama.ai/mcp/connectors/exchange.eterna.mcp/eterna-mcp is claimed with a DNS TXT record on `mcp.eterna.exchange`, name `_glama-claim`. The token is shown only in the Glama claim screen. Do not commit it.

`glama.json` names GitHub user `bbzoe` so the second listing, https://glama.ai/mcp/connectors/io.github.EternaHybridExchange/eterna-mcp, can be claimed after the Glama GitHub App is installed on the EternaHybridExchange organization. Give that listing the same empty OAuth test account, or mark it deprecated so search does not keep a second unhealthy card.
