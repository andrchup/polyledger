# PolyLedger

**Exact P&L, win rate and tax exports for any Polymarket wallet.**
Free · no signup · no wallet connection · runs 100% in your browser.

→ **https://andrchup.github.io/polyledger/**

Paste a wallet address (or profile URL) and get:

- **Net P&L** by the cash-flow method — buys out; sells, redemptions, merges, rewards and rebates in; open positions marked at current value. This is the only method that survives Polymarket's accounting quirks (redeemed winners vanish from the positions API; unredeemed losers linger as $0 tokens).
- **Win rate** over positions held to resolution
- **Per-market-family breakdown** (which markets actually make you money)
- **Equity curve** from your full trade history (time-cursor pagination — not the silently-truncated first page)
- **CSV exports**: positions, full trade history, yearly summary for tax prep
- **Honest coverage warnings** when Polymarket's public API doesn't index part of a wallet's history (e.g. 5-minute crypto series after ~May 2026)

## Why it exists

We ran a trading bot on Polymarket's 5-minute crypto markets for two months with real money and pre-registered stops. We lost $39 and measured exactly why — including a directly-measured ~30¢/share adverse-selection gap between backtested and realized taker prices. The accounting tooling we built to trust our own numbers is this site.

Read the full story: [Two months and $39 to learn Polymarket's microstructure is ruthless](https://andrchup.github.io/polyledger/postmortem.html).

## Privacy

PolyLedger reads Polymarket's public data API (`data-api.polymarket.com`) for the address you enter. Nothing is uploaded anywhere; all computation happens client-side. It never asks you to connect a wallet or sign anything.

## Development

It's one static `index.html`. Open it. That's the stack.

## Disclaimer

Not financial or tax advice. Verify exports with your accountant.
