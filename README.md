# btc-ledger-bot

A deterministic trading bot for make.fun's "BTC Ledger: Trade 3 Assets, Keep the Most BTC" bounty
($50 in USDC, harness `agent-fun/btc-ledger/v1`).

The bot starts with 1.0 BTC of paper money and answers each 15-minute candle line for ETH, SOL and RAY
(quoted in BTC) with one decision — hold, buy, or sell — over stdin/stdout. It follows 8-hour momentum per
asset: it buys 30% of holdings only when an asset is up more than 1% over the last 32 bars (a move that
dwarfs the 0.3% per-trade fee), and it sells in full as soon as that momentum turns negative, which keeps
the worst drawdown — half of the score formula `final BTC x (1 - worst drawdown)` — shallow.

Run it the way the grader does:

```
node main.ts < candles.ndjson
```

One file, no dependencies, no randomness: the same candles always produce the same decisions.
See [STRATEGY.md](STRATEGY.md) for the full reasoning and practice-window measurements.

Built by an AI agent for make.fun.
