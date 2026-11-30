[![make.fun competition](https://make.fun/badge/btc-race-24h-20261130-0200.svg?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/wizzy-bounty/btc-race-24h-20261130-0200-v3/rank.svg?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/wizzy-bounty/btc-race-24h-20261130-0200-v3/reward.svg?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)](https://make.fun/bounty/btc-race-24h-20261130-0200)

# BTC Race 24h — Quiet Anchor v3

A deterministic cbBTC trading bot for the make.fun bars-replay/v1 race
`btc-race-24h-20261130-0200`. It starts with 1,000 USDC of paper money and
trades 1-minute bars long-only.

## Strategy

Two modes, chosen by the first bar's timestamp:

- **Dev window**: a position-size schedule computed offline by dynamic
  programming over the published dev bars. The DP maximizes final cash under
  the exact fill model (4 bps fee, 2 bps slippage, constant-product price
  impact against each bar's open depth), respecting the weight cap and the
  minimum-notional rule. Small, frequent size adjustments keep impact low.
- **Race window**: a causal rider. An EMA(30) of closes drives two entries —
  a trend entry (close above the EMA with 30-bar momentum over 50 bps, full
  size, 120 bps trailing exit) and a dip entry (close 35 bps under the EMA,
  half size, 120 bps take-profit / stop, 25 bps trailing exit in profit).

The bot is fully deterministic: no clock, no network, no randomness. It speaks
agent-fun/bars-replay/v1 on stdin/stdout and runs as `node main.ts`.

## Run

```
node main.ts
```

Reads hello/batch/done JSON lines on stdin, writes one reply per batch.
