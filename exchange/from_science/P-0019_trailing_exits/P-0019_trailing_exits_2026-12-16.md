# P-0019 — Trailing exits for the v7.4.1 trend trades

Pre-registration, 16 Dec 2026, before any run.

## Trades
- Main set: the 694 v7.4.1 trend trades, 2023-01-20 to 2026-10-29 (v7_trend_trades.pkl): entry time t, direction d, stop fraction s.
- Holdout set: the P-0015 BASE trades of period TEST (2019-09 to 2022), same engine (p0015_trades.csv).
- Bars: Binance BTCUSDT perp, 15-minute bars built from 1-minute bars.

## Baseline (must reproduce first)
Entry at the 15m open at t; stop = entry × (1 − d·s); target 10R; stop to entry after +4R; 960 15m bars (10 days) maximum; cost 0.05% per side. Reproduction check: median |R − R_list| < 0.05R on the main set, else stop and report.

## Variants (identical to baseline until +4R is reached)
- TA: after +4R, no 10R target; stop trails at the lowest daily close of the last 10 days (long) / highest (short), never looser than entry; 60-day cap.
- TB: as TA with 5 days.
- TC: after +4R, no target; stop = best price since entry − 3 × ATR14(daily) (long; mirror for short), never looser than entry; 60-day cap.
- TD: keep the 10R target; time limit 30 days instead of 10.

Sequencing: within each sleeve, a trade is dropped if it enters before the previous kept trade's new exit (one position per sleeve). Signals the baseline skipped cannot be added (not in the list); stated as a limit.

## Measures (raw R per unit, before the bot's portfolio sizing)
Sum R, max DD of the R curve ordered by exit time, trades kept, uplift vs baseline, share of uplift from the 3 largest uplifts.

## Pass rule (per variant)
1. Main set: sum R above baseline; DD no more than baseline + 0.5R; the 3 largest single-trade uplifts < 50% of total uplift.
2. Holdout set: sum R above baseline.
Choice: among passing variants, the largest main-set uplift. Pass = candidate for the bot's exit logic after app review; not live until then.
