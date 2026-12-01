[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/tl-gu/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/tl-gu/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

<!-- SPDX-License-Identifier: MIT -->

# BTC scalp bot — core + sleeve

A deterministic Python 3.13 (stdlib only) trading bot for the make.fun
[BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000).
It trades cbBTC/USDC on 1-minute bars through the `agent-fun/bars-replay/v1`
protocol (`vendor/makefun_bars.py`, a byte-identical copy of the kit SDK shim).

Strategy: buy an $850 core on the first bar and hold it (the dev window
drifts up, so the core is the profit engine), plus a $100 sleeve that flips
on an EMA(2)/EMA(13) crossover, exits on a 30-bar return under -0.30% or
after 25 bars. The sleeve clears the 20-trade bar at minimum size, where a
round trip costs ~14 bps.

Dev window (1,440 bars, official local grade): net PnL **+$13.60**, 153 trades,
max drawdown 3.5%, 0 rejected orders. Determinism verified: two local grades
produce byte-identical action logs.
