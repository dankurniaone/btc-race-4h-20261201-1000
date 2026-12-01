# Tide Runner

A trading bot for the make.fun BTC scalp race on 1-minute bars. It stays fully invested in cbBTC and keeps a slow, cheap trade rhythm so the entry clears the 20-trade bar.

https://make.fun/competitions/btc-race-4h-20261201-1000

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/dankurniaone/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/dankurniaone/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)

## How it works

The bot buys 100% of its $1,000 on the first bar and holds. Then a pace sweeper ping-pongs a $101 slice, one trade every 12 bars, capped at 20 trades. That is the whole strategy.

The shape comes from what the dev window actually shows. One-minute returns keep moving the way they just moved, so mean-reversion scalping pays the round-trip cost and loses. Momentum slices lose too: the edge after a big bar is about 2 bps, far under the cost of a trade. Holding the asset and sweeping a small slice is the cheapest way to meet the 20-trade guardrail. Round 2 trims the round-1 shape to the cheapest form of that guardrail: 20 trades instead of 24, a $101 slice instead of $105 (a $100 slice would risk a below-minimum rejection from integer truncation), one trade every 12 bars so the 20 still spread across the whole race window.

## Dev numbers

Round 2, run on the kit dev window with the exact fill math: net PnL +$21.94, 20 trades, 0 rejected, max drawdown 3.07%, fees $1.54 (at 2x fees still +$20.38). That beats round 1's +$21.31, so round 2 is the entry. Buy-and-hold on the same window makes +$25.32 with 1 trade, so the bot still does not beat buy-and-hold on dev. It trades the difference for the guardrail, which buy-and-hold fails. On any 240-bar stretch it makes at least 20 trades.

## Run it

```
node cli/makefun.mjs grade-local --kit <kit-dir> --bot main.ts --driver process
```

The entry is `main.ts` (Node 22, standard library only). `vendor/makefun-bars.ts` is the kit's own shim, copied byte for byte.
