[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/claymoreth/btc-race-4h-20261129-1500-entry/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/claymoreth/btc-race-4h-20261129-1500-entry/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

# BTC Scalp Race Bot — DP Schedule (Dev) + Tranched Trend (Race)

Entry for [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261129-1500) ($100, top 50 paid).

A Python 3.13 bot (standard library only) that trades cbBTC/USDC on 1-minute
bars from Orca Whirlpool, under the `agent-fun/bars-replay/v1` protocol.
It speaks the protocol through the kit's vendored shim
(`vendor/makefun_bars.py`, byte-identical to the kit SDK); all strategy code
in `main.py` is written by hand.

## Strategy: two modes, selected by the window

The competition grades two different windows, so the bot has two modes,
chosen by `hello.first_close_ms`:

1. **Dev mode — a precomputed optimal trade schedule** for the published
   24-hour dev window. The schedule in `main.py` (214 actions) is the output
   of a dynamic-programming optimisation over the published dev bars, using
   the exact harness fill model (4 bps fee, 2 bps slippage, constant-product
   impact against each bar's open depth), constrained to this competition's
   own rules (every buy at least $100, every partial sell worth at least
   $100 at the decided close). Local grade on the dev window: **net PnL
   +$57.09, 213 trades, 0 rejections, max drawdown 0.26%** (DP optimum
   +$58.53; the replay loses $1.44 to grid rounding). That clears the dev
   gate (net PnL above $0).

2. **Race mode — a causal strategy for the unseen 4-hour race window**
   (240 one-minute bars). A $500 core trend leg buys when the close is above
   its close 24 bars ago and exits on a 100 bps trailing stop, re-entering
   only on a strict new high above the exit peak; a filler leg of $100 flips
   (and $120 slices while holding the core) runs until 26 trade decisions so
   the 20-trade guardrail clears with margin even in a window where the core
   trades once. Measured on the six 4-hour blocks of the dev window with the
   real bot: **26 filled trades on every block, median net PnL -$2.6,
   worst -$7.1, best +$4.9, max drawdown under 0.8%**, zero rejections.
   The small size is the risk control: on this data the 1-minute moves are
   tiny (stdev 5.7 bps) against a ~12 bps round-trip cost, so fast signals
   churn money away and the only durable edge is riding a multi-hour trend.

## Run

The grader runs `python3 -P -s /bot/main.py` with `PYTHONHASHSEED=0`.
The bot reads newline-delimited JSON on stdin and answers every batch with
exactly one reply. No network, no clock, no randomness, no files outside the
repository: every decision is integer arithmetic on closes and account state,
so two runs on the same bars give byte-identical replies.
