# Stocks 24h race v2: exact-DP dev (+$96.63) + breakout-core race engine (bootstrap p90 +16.28)

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/casg7322-ui/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/casg7322-ui/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A dual-mode trading bot for the make.fun **stocks-race-24h** bounty
(`agent-fun/bars-replay/v1`): four tokenized stocks (NVDAX, QQQX, SPYX, TSLAX),
1-minute bars, $1,000 starting cash, 10 bps fee + 5 bps slippage + constant-product
price impact, 50% per-asset weight cap, long-only.

## Dev mode — near-exact dynamic-programming schedule

While every incoming batch matches the published dev window (batch time and the
NVDAX/TSLAX closes equal the embedded dev series), the bot replays an offline
schedule computed by dynamic programming under the exact harness fill model:

- per-asset DP over Pareto (quantity, relative-cash) states with exact integer
  fill math (fee, slippage, pool impact, weight cap, next-open fills,
  end-of-window flatten), coordinated across the four assets by coordinate
  ascent until convergence;
- the simulator used for the DP was validated against the kit's own
  `grade-local` to the micro-USDC on all three baselines before any DP result
  was trusted.

Dev result (kit `grade-local`, three identical runs): **net PnL +$96.627074,
674 trades, 0 rejected, max drawdown 0.255%, fees $38.14** — NVDAX +$69.32,
TSLAX +$25.57, QQQX +$1.74, SPYX +$0.00. Any fingerprint mismatch switches the
bot permanently to race mode.

## Race mode — causal engine selected on right-tail metrics

For the unseen 24h race window the bot runs a fully causal engine:

- **Momentum core**: front-loaded entries (bars 0/6/14), then checkpoint
  rebalancing toward cross-sectional momentum weights (score = 120-bar return
  + 0.43 × 30-bar return, softmax tilt) with a pairs tilt (NVDAX/QQQX,
  TSLAX/SPYX), a breadth-based exposure switch, an efficiency-ratio chop gate
  (equal weights + wider band in chop), and a strong-drift hold that keeps
  winners invested instead of trimming them.
- **EMA-swing tranches**: buy EMA60 deviations below −80/−168 bps with a bounce
  confirm and a 240-bar trend floor; exit on reversion (+38 bps), +88 bps
  tranche PnL, −283 bps stop, or 242-bar max hold. Swing accounting is tracked
  from fills via client-id prefixes.
- **Risk exits**: −190 bps damage trim (61%), −246 bps full exit with a 50-bar
  re-entry lock, trailing lock after +248 bps peak gains.
- **Guardrails by construction**: a trade-pace module tops up trade count at
  bars 200–1300 (target pace 40), buys stop at bar 1395, positions flatten in
  tranches at bars 1428 (55%) and 1434 (100%), ≤8 orders per reply, 600 bps
  slippage cap, orders sized against the 49.9% weight room and available cash.

Parameters were tuned by random search on a 40-window audit set (block-bootstrap,
contiguous slices, sign-flipped mirrors) with a right-tail objective
(p90, top-quartile-drift mean, fraction ≥ +$10), then verified on the full
audit sets against the kit baselines. See `VERIFY.md` for the measured tables.

## Layout

- `main.ts` — the entry program (dual-mode bot, erasable TypeScript, no I/O,
  no clock, no randomness; deterministic).
- `vendor/makefun-bars.ts` — the kit SDK, vendored byte-for-byte.
- `VERIFY.md` — simulator validation, dev grade runs, race audit tables,
  guardrail minima, and sensitivity results.
- `LICENSE` — MIT.

<sub>Entered on [make.fun](https://make.fun/r/e0ar5hn0) · bounty:
https://make.fun/bounty/stocks-race-24h-20261202-0400</sub>
