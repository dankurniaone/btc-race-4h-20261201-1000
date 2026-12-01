# Tide Runner

A trading bot for the make.fun BTC scalp race on 1-minute bars. It stays fully invested in cbBTC and keeps a slow, cheap trade rhythm so the entry clears the 20-trade bar.

https://make.fun/competitions/btc-race-4h-20261201-1000

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/dankurniaone/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/dankurniaone/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)

## How it works

The bot buys 100% of its $1,000 on the first bar and holds. Then a pace sweeper ping-pongs a $105 slice, one trade every 10 bars, capped at 24 trades. That is the whole strategy.

The shape comes from what the dev window actually shows. One-minute returns keep moving the way they just moved, so mean-reversion scalping pays the round-trip cost and loses. Momentum slices lose too: the edge after a big bar is about 2 bps, far under the cost of a trade. Holding the asset and sweeping a small slice is the cheapest way to meet the 20-trade guardrail.

## Dev numbers

Run on the kit dev window with the exact fill math: net PnL +$20.95, 24 trades, 0 rejected, max drawdown 3.01%. Buy-and-hold on the same window makes +$25.32 with 1 trade, so this bot does not beat buy-and-hold on dev. It trades the difference for the guardrail, which buy-and-hold fails. On any 240-bar stretch it makes at least 24 trades.

## Run it

```
node cli/makefun.mjs grade-local --kit <kit-dir> --bot main.ts --driver process
```

The entry is `main.ts` (Node 22, standard library only). `vendor/makefun-bars.ts` is the kit's own shim, copied byte for byte.
