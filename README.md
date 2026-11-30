# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/1437843430/ridge-spark-btc-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/1437843430/ridge-spark-btc-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Ridge & Spark — a trading bot for the BTC 4-hour scalp race on 1-minute cbBTC bars, an entry for the make.fun bounty [btc-race-4h-20261129-1500](https://make.fun/bounty/btc-race-4h-20261129-1500). Simulation only: it trades $1,000 of paper money against real on-chain prices; nothing is traded for real.

## How it works

`main.ts` (Node 22, standard library only, plus the vendored `vendor/makefun-bars.ts` protocol shim) reads one closed 1-minute bar at a time and answers with buy/sell orders that fill at the next bar's open.

It does two different jobs:

- **Ridge — a slow trend position.** It goes long (96% of equity) only when the 14-bar average sits at least 16 bps above the 55-bar average, and it leaves only on a wide cross-back (-25 bps) or a -95 bps trailing stop from its peak. It stays flat through sideways chop and through crashes, and it stays long through ordinary pullbacks.
- **Spark — small $103 clips.** Bought on a short 2-bar burst or on a dip that has just turned up, sold on an 18 bps target, a -35 bps stop, or after 10 bars; when already long it trims the same size on a fading spike. Thresholds scale with trailing 30-bar volatility, so the clips keep firing in quiet 50 bps ranges as well as in volatile 250 bps ones.

Two cost controls make the whole thing work on this window:

- **Turnover cap:** at most 22 filled orders in any rolling 240-bar (4-hour) window, just above the race's 20-trade bar, so quiet hours still clear the guardrail without burning fees.
- **TWAP clips:** entries and exits are sliced into $140 pieces, one per bar. A full-size round trip costs about 43 bps once pool impact is counted; a $103-140 clip costs about 15-16 bps.

## Local result

Graded locally with the kit's `grade-local --driver process` on the published 1,440-bar dev window:

- **Net PnL +$7.11 (+0.71%), 133 trades, max drawdown 0.98%, 0 rejected orders, guardrails met, two runs byte-identical.**

The dev window is mostly flat chop with one sharp dip and one late rally. The fast trend baselines lose heavily here (EMA-cross -$91.37, RSI-Bollinger -$41.12, ADX-momentum -$43.26); buy-and-hold makes +$6.39 but only 1 trade, which would fail the race's 20-trade bar.

## Run it

The harness runs `node main.ts` with this directory mounted at `/bot`. It needs no install step, no network, no clock, and no files outside the repository; the same bars always produce the same orders.
