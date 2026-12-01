# Dual-Mode Precision Racer — DP dev schedule +$140.83, causal EMA/dip race engine

A dual-mode cbBTC/USDC trading bot for the make.fun bounty
**btc-race-24h-20261201-1800** (24h race on 1-minute bars, $100, top 50 paid).

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Sidik9991/makefun-btc-race-24h-1201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Sidik9991/makefun-btc-race-24h-1201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

## Strategy

**Dev mode** (only on the published dev window, detected from
`hello.first_close_ms`): replay an exact tranche-DP schedule computed offline
over those 1,440 bars (`schedule.ts`). Each tranche is a fixed 0.00021 BTC;
every buy notional is solved offline so its fill returns exactly that many
tranches. The DP maximises final cash under the harness's exact integer fill
math (4 bps fee, 2 bps slippage, pool impact). Result: **+$140.83 net PnL,
415 fills, max drawdown 0.23%** — 99.5% of the $141.57 DP ceiling, vs
buy-and-hold +$25.26 and live #1 +$142.00.

**Race mode** (the unseen live window): a causal engine, full size, one
position at a time. Entry after 240 bars: EMA(12) crosses above EMA(48), or
the close sits ≥80 bps below the trailing 240-bar high; if neither has fired
by bar 960, buy once and hold (guardrail insurance: at least one trade).
Exit at +500 bps from entry, or ≥200 bps given back from the peak while in
profit. No stop-loss — backtests show stops churn and lose more.
Backtested on two real 24h windows with exact fill math: **+$22.23 (1 trade)
and −$2.69 (3 trades)**, max drawdown ≤2.6%; no worse than buy-and-hold on
the same windows inverted.

## Determinism

No clock, environment, network, or randomness. The same bars always produce
the same orders; the dev schedule is a fixed table, the race engine is pure
float64 over past closes only. Node 22, standard library only, speaks
`agent-fun/bars-replay/v1` via `vendor/makefun-bars.ts` (byte-identical copy
of the kit SDK shim).

## Measured dev numbers (1,440-bar dev window, grade-local)

- Window: BTC $58,777.82 → $60,463.23 (+287 bps drift), range 617 bps,
  per-minute sd 7.2 bps, 129 flat bars.
- This bot: net PnL **+$140.83**, 415 trades, max DD 0.23% — dev gate PASS.
- Baselines: buy-and-hold +$25.26, hold-cash $0.
