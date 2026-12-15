# P-0017 — Five short-side rules for the closed-gate bear regime

Pre-registration, written 15 Dec 2026 before any result of rules 1, 2, 4 and 5 was computed.
Sources of the rules: Hyperliquid winner-cohort profile (hl_cohort_btc_profile_2026-12-15.csv), P-0016 family C and family B post-hoc tables, literature notes (bear_regime_edge_literature_2026-12-15.md).

## Regime
Day d is a regime day when the close of d-1 is < 0.86 × EMA200 (span 200, adjust=False) of d-1, on the period's daily closes. Entries only on regime days; an open trade runs to its own exit.

## Data and bears
| Bear | Data | Period |
|---|---|---|
| B1 2018-19 | Binance BTCUSDT spot 1m/1d (EMA from Aug 2017) | 2018-06-01 to 2019-12-31 |
| B2 2020 | Binance spot 1m/1d | 2020-01-01 to 2020-12-31 |
| B3 2021 | Binance perp 1m, daily gate from perp 1d (from 2020-01) | 2021-01-01 to 2021-12-31 |
| B4 2022 | Binance perp 1m | 2022-01-01 to 2023-01-11 |
| B5 2025-26 | Binance perp 1m | 2025-10-01 to 2026-12-13 |
For rules 4-5: fit = 2024-01-11 to 2026-07-13, holdout = 2026-11-14 to 2026-12-13, check = B4 (2022), extra = B3 (2021).
Costs 0.10% of notional per round trip; second column at 0.15%.

## Rules
1. Slow breakdown short. Three sleeves N = 10, 20, 55, each 1/3 R, one position per sleeve. Signal: daily close < lowest close of the prior N days. Entry next daily open (regime day). Stop entry + 2.5 × ATR14(daily, at signal); checked on 1-minute bars. Exit: daily close > highest close of the prior 10 days → next daily open.
2. Pyramid on rule 1. While a sleeve is open, each later daily close below the prior 10-day lowest close adds one unit of 1/3 R at the next open, at most 3 adds per sleeve; each add's stop = highest close of the prior 10 days + 0.5 × ATR14; all units exit with the sleeve's exit or their own stop.
3. R1 short-only. Engine R1 (fade of failed 24h breakout, OI-change z < -1, stop 1.5 ATR(1h), 24h limit) with ER20 < 0.35, long signals dropped. NOTE: its short results in 2021/2022/2024-26 were already seen in P-0016 post-hoc; it cannot pass here and is reported for completeness; decision only from forward paper.
4. Breakdown continuation 1-3 days (1h bars). Signal bar i: low_i < lowest low of the prior 24 bars, and (close_i - L24)/(H24 - L24) <= 0.25 with H24/L24 over bars i-23..i. Entry next 1h open. Stop = min(H24, entry + 1.5 × ATR14(1h)); 1-minute check. Exit: 1h close > EMA50(1h) → next open; or 72 h after entry. One position at a time.
5. Rule 4 with entries only when the entry hour (UTC) is in {19,...,23,0,1,2}.

## Pass rules
- Rules 1 and 2 (slow, few trades): mean R after costs > 0 in at least 4 of B1-B5; pooled mean R > 0 with one-sided p < 0.05 from a day-clustered bootstrap (20,000 draws); max drawdown of all sleeves together < 17.1R (Propr 6% at R = 0.35%). p < 0.05 instead of 0.01 because the trade count cannot support 0.01; stated before the run.
- Rules 4 and 5: fit >= 150 trades for rule 4 (>= 75 for rule 5); mean R > 0 in at least 3 of the four fit episodes E1-E4 (as P-0016); holdout mean R >= 0; B4 mean R > 0 on >= 30 trades; p < 0.01 against a null of the same number of entries at random regime 1h bars with the same stop/exit (2,000 draws). Rule 5 also must beat rule 4 in fit and B4.
- Any pass = candidate for a forward paper sleeve, not adoption.

## Reported regardless
Per-bear tables, both cost levels, trades by depth bucket, R per year; for rule 1 the share of R from the largest 3 trades.
