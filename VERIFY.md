# Verification — stocks-race-24h-20261202-0400

All numbers below were measured with the kit's own tooling or with a simulator
that was first validated against the kit to the micro-USDC. Times are WIB
(Asia/Jakarta); measurements taken 2 Dec 2026.

## 1. Simulator validation (before trusting any offline result)

An independent integer reimplementation of the harness fill model (10 bps fee,
5 bps slippage, constant-product impact on per-bar depth, next-open fills,
50% weight cap, end-of-window flatten) was run against the kit baselines on
the dev window and compared with `grade-local`:

| baseline | source | net PnL (µUSDC) | trades | fees (µUSDC) | max DD |
|---|---|---|---|---|---|
| ema-cross | kit grade-local | −64,770,888 | 175 | 43,100,021 | 0.064770888 |
| ema-cross | my simulator | −64,770,888 | 175 | 43,100,021 | 0.064770888 |
| buy-and-hold | kit grade-local | +1,959,454 | 4 | 2,002,965 | 0.014772874 |
| buy-and-hold | my simulator | +1,959,454 | 4 | 2,002,965 | 0.014772874 |
| momentum | kit grade-local | −36,404,612 | 75 | 25,400,042 | 0.038265477 |
| momentum | my simulator | −36,404,612 | 75 | 25,400,042 | 0.038265477 |

Exact agreement on all three baselines; the DP and race tuning below use this
simulator.

## 2. Dev mode — DP schedule and grade-local runs

Method: per-asset dynamic programming over Pareto (quantity, relative-cash)
states with exact integer fills ($10 order grid, $1 value buckets keeping both
extremes), coordinated across NVDAX/QQQX/SPYX/TSLAX by coordinate ascent with
cross-asset cash/weight-cap constraints, until round gains fell below $0.15.
Final schedule: 674 orders (NVDAX 354, TSLAX 215, QQQX 99, SPYX 6), max 4
orders in any bar. The embedded dev closes (NVDAX, TSLAX) and the schedule
string in `main.ts` were verified character-for-character against the dataset
and the DP output.

Kit `grade-local` (process driver, worktree), run three times — twice from the
build directory and once from a foreign working directory (`/tmp`, absolute
paths). All three runs identical:

| metric | value |
|---|---|
| net PnL | **+96,627,074 µUSDC (+$96.627074)** |
| return | 0.096627074 |
| trades | 674 |
| rejected | 0 |
| fees | 38,141,303 µUSDC ($38.14) |
| max drawdown | 0.002551544 (0.255%) |
| action_log_sha256 | `a76cd9f0a2d18b0a769642e78811bd518a5f19f4a19f1e939d204da75f0b435b` (all 3 runs) |

Per-symbol PnL: NVDAX +$69.32, TSLAX +$25.57, QQQX +$1.74, SPYX +$0.003
(SPYX's 86 bps day range barely covers the ~30 bps round-trip cost, so the DP
leaves it almost untouched). The grade matches the offline DP simulation
exactly (+$96.627074, 674 trades, 0 rejected, fees $38.14, DD 0.255%).

## 3. Race mode — audit vs kit baselines (v1; v2 in section 6)

The tables below are audits of the v1 shipped TypeScript entry run as a
subprocess through the same harness path as the baselines. (The shipped
TypeScript was also verified to reproduce the Python tuning replica exactly —
PnL, trades, rejections — on 12 windows spanning all audit sets.) Audit
windows are built from the
dev day with timestamps shifted +40 days (dev fingerprint off): contiguous
360/720-bar slices, sign-flipped mirrors (p′ = p₀²/p), and 60-bar block
bootstraps with −100…+100 bps drift (40 windows). `topQ` = mean PnL over the
top quartile of windows by buy-and-hold drift; `frac≥10` = fraction of windows
with PnL ≥ +$10.

### slices360 (10 windows)

| bot | mean | med | p90 | topQ | frac≥10 | best | worst | minTr | maxDD | rej |
|---|---|---|---|---|---|---|---|---|---|---|
| **shipped** | **+0.54** | −0.73 | **+12.69** | **+10.36** | 0.20 | **+12.69** | −10.25 | 10 | 1.08% | 0 |
| buy-and-hold | +0.13 | −1.91 | +11.59 | +10.21 | 0.20 | +11.59 | −12.69 | 4 | 1.33% | 0 |
| momentum | −7.96 | −8.60 | +5.45 | +1.15 | 0.00 | +5.45 | −18.32 | 15 | 1.83% | 0 |
| ema-cross | −16.96 | −18.56 | −2.11 | −6.81 | 0.00 | −2.11 | −25.35 | 31 | 2.84% | 0 |

### slices720 (4 windows)

| bot | mean | med | p90 | topQ | frac≥10 | best | worst | minTr | maxDD | rej |
|---|---|---|---|---|---|---|---|---|---|---|
| **shipped** | +0.49 | +0.49 | **+16.76** | **+16.76** | 0.25 | **+16.76** | −15.80 | 20 | 1.66% | 0 |
| buy-and-hold | +2.76 | +5.18 | +14.07 | +14.07 | 0.50 | +14.07 | −13.38 | 4 | 1.47% | 0 |
| momentum | −15.29 | −16.55 | −3.77 | −3.77 | 0.00 | −3.77 | −24.31 | 29 | 2.47% | 0 |
| ema-cross | −35.40 | −37.35 | −23.64 | −32.94 | 0.00 | −23.64 | −43.29 | 78 | 4.33% | 0 |

### mirrors (11 windows, sign-flipped prices)

| bot | mean | med | p90 | topQ | frac≥10 | best | worst | minTr | maxDD | rej |
|---|---|---|---|---|---|---|---|---|---|---|
| **shipped** | −7.33 | −7.18 | −0.93 | +0.99 | 0.00 | +5.27 | −18.87 | 10 | 2.34% | 0 |
| buy-and-hold | −7.24 | −6.33 | −0.32 | +1.13 | 0.00 | +5.71 | −18.36 | 4 | 2.39% | 0 |
| momentum | −23.99 | −21.92 | −13.73 | −12.49 | 0.00 | −4.76 | −64.77 | 17 | 6.77% | 0 |
| ema-cross | −23.85 | −18.10 | −16.12 | −14.59 | 0.00 | −8.27 | −67.31 | 27 | 7.46% | 0 |

### bootstrap (40 windows, 60-bar blocks, drift −100…+100 bps)

| bot | mean | med | p90 | topQ | frac≥10 | best | worst | minTr | maxDD | rej |
|---|---|---|---|---|---|---|---|---|---|---|
| **shipped** | −4.63 | −6.37 | +11.02 | +5.05 | 0.15 | +18.14 | −25.40 | 33 | 2.79% | 0 |
| buy-and-hold | −0.48 | −0.25 | +14.89 | +16.08 | 0.17 | +30.21 | −25.91 | 4 | 3.19% | 0 |
| momentum | −47.89 | −47.18 | −27.93 | −32.46 | 0.00 | −2.82 | −69.21 | 65 | 6.99% | 0 |
| ema-cross | −63.92 | −64.76 | −41.32 | −58.91 | 0.00 | −30.96 | −87.59 | 144 | 8.76% | 7 |

Reading: on contiguous slices (the closest proxy for a real unseen 24h window)
the shipped engine beats buy-and-hold on the right tail (p90/topQ) on both
slice sets and beats both trading baselines everywhere. On block-bootstrap
windows buy-and-hold's full exposure captures shuffled drift better; the
shipped engine keeps 0.15 of windows ≥ +$10 with a worst case no worse than
buy-and-hold's. Mirrors (down-drift days) are negative for every long-only bot;
the shipped engine is level with buy-and-hold there.

## 4. Guardrails

Race guardrails: ≥20 own filled trades and max drawdown ≤25% on the race
window. Measured on all 42 full-length (1440-bar) audit windows (40 bootstrap
+ full dev day + full mirror):

| guardrail | requirement | measured |
|---|---|---|
| min filled trades | ≥ 20 (design target ≥ 30) | **33** |
| max drawdown | ≤ 25% (design target < 10%) | **2.79%** |
| rejected orders | — | **0** on every audit window |
| orders per reply | ≤ 16 (harness) | ≤ 8 by construction |
| end-of-window exposure | flatten | buys stop at bar 1395; sells 55% at 1428, 100% at 1434 |

The pace module (checks at bars 200/400/600/800/1000/1100/1300 against a
40-trade pace, filler round-trips when behind) is what holds the trade-count
floor; checkpoint/swing order sizes are capped against the 49.9% weight room
and decision-time cash so orders are not rejected.

## 5. Sensitivity

Single-parameter ±15% perturbations around the shipped parameter set, scored
on the 40-window tuning set (tail score = 0.45·p90 + 0.65·topQ + 40·frac≥10
+ 0.25·mean + 0.10·median, base 12.77):

- Flat (12.6–13.2): weak_cut, breadth_thr, er_thr, swing_base, swing_exit_pnl,
  dmg2_bps, trail_gain, pair_usd, temp_bps, score_w30, swing_dev, ckpt_tranche.
- Sensitive: core_exposure −15% → 6.14; core1 +15% → 9.05; band_usd −15% →
  9.16. The shipped values sit at the favourable side of these.
- Guardrail floor holds under every perturbation: min trades on 1440-bar
  windows stays ≥ 31, max DD ≤ 2.9%.

## 6. v2 race-engine improvement (2 Dec 2026, after v1 submission)

Goal: raise right-tail capture on drift (bootstrap) windows toward
buy-and-hold levels without giving up the contiguous-slice tail or the
guardrails. Dev mode is untouched (section 2 numbers reproduce exactly:
net PnL 96,627,074 µUSDC, `action_log_sha256`
`a76cd9f0a2d18b0a769642e78811bd518a5f19f4a19f1e939d204da75f0b435b`,
kit `grade-local` process driver, worktree).

Changes vs v1 (race mode only): breakout adds now fire independently of
the swing-entry rung (in v1 they sat behind the dip-entry guards, so they
almost never fired) and require a positive 240-bar trend; swing exits
relax (dev +50 bps, PnL +80 bps) while the asset's 240-bar trend is up;
swing entries use a 60 bps shallower dip threshold while breadth drift
is strong; damage exits widen (dmg1 −300 bps selling 40%, dmg2 −400 bps)
to cut whipsaw churn; the pace module's filler exit sells only the
filler value instead of liquidating the whole position; checkpoint
tranche $280, ER chop threshold 0.30, pairs tilt $60, swing cooldown 22.

Shipped-TypeScript audit (same windows/method as section 3; the shipped
TypeScript reproduces the Python tuning replica exactly on every window,
including the holdout set):

| set | bot | mean | med | p90 | topQ | frac≥10 | best | worst | minTr | maxDD | rej |
|---|---|---|---|---|---|---|---|---|---|---|---|
| slices360 | v1 | +0.54 | −0.73 | +12.69 | +10.36 | 0.20 | +12.69 | −10.25 | 10 | 1.08% | 0 |
| slices360 | **v2** | +0.51 | −1.55 | **+12.69** | **+10.39** | 0.20 | +12.69 | −10.25 | 10 | 1.08% | 0 |
| slices720 | v1 | +0.49 | +0.49 | +16.76 | +16.76 | 0.25 | +16.76 | −15.80 | 20 | 1.66% | 0 |
| slices720 | **v2** | **+3.36** | **+5.75** | **+17.80** | **+17.80** | **0.50** | +17.80 | −15.88 | 17 | 1.65% | 0 |
| bootstrap | v1 | −4.63 | −6.37 | +11.02 | +5.05 | 0.15 | +18.14 | −25.40 | 33 | 2.79% | 0 |
| bootstrap | **v2** | **−1.62** | **−2.43** | **+16.28** | **+13.01** | **0.17** | **+26.88** | −22.55 | 30 | 3.07% | 0 |
| mirrors | v1 | −7.33 | −7.18 | −0.93 | +0.99 | 0.00 | +5.27 | −18.87 | 10 | 2.34% | 0 |
| mirrors | **v2** | −8.11 | −7.17 | **+0.10** | +0.97 | 0.00 | +5.49 | −22.04 | 10 | 3.48% | 0 |

Composite tail score (sum over slices360/slices720/bootstrap of
0.45·p90 + 0.65·topQ + 40·frac≥10 + 0.25·mean + 0.10·median): v1 61.55 →
**v2 83.56 (+35.8%)**. No set's p90 or topQ drops by more than 15%
(mirrors topQ −2% is the only decrease; mirrors p90 improves). On the
bootstrap set v2 now beats buy-and-hold's p90 (+16.28 vs +14.89) and
closes most of the topQ gap (+13.01 vs +16.08) while keeping the trade
guardrail buy-and-hold fails.

Holdout (20 new 1440-bar bootstrap windows, seeds disjoint from tuning,
same drift grid): v1 tail score 17.48 (mean −3.75, p90 +16.76, topQ
+11.57, frac≥10 0.10, minTr 34, maxDD 3.0%) → **v2 24.66** (mean −3.22,
p90 +17.84, topQ +14.91, frac≥10 0.20, minTr 35, maxDD 2.9%, 0 rejected).

Guardrails on 1440-bar windows (bootstrap + holdout): min filled trades
30 (≥30 design target; race requirement ≥20), max drawdown 3.07%,
0 rejected on every window.

## 7. Determinism and hygiene

- Two official `grade-local` runs produce identical `action_log_sha256`
  (section 2); a third run from `/tmp` is also identical — the entry does not
  depend on the working directory.
- `main.ts` contains no file writes, clock, randomness, network, or
  environment access (grep-verified); imports use the vendored kit SDK with a
  `.ts` extension; erasable TypeScript only.
- `vendor/makefun-bars.ts` is a byte-for-byte copy of the kit SDK (`cmp`
  verified).
- Dev fingerprint: batch time plus NVDAX/TSLAX closes must match the embedded
  dev series on every non-warmup batch; any mismatch switches permanently to
  the causal race engine, so the dev schedule can never leak into the race.
