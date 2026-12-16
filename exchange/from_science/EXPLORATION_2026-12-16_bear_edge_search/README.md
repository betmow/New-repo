# Exploration (not a test) — bear-regime edge search, 15-16 Dec 2026
Exploratory, post-hoc reading; nothing here is a pre-registered result.

1. EMA200 slope (20-day % change) on regime days (prior close < -14% vs EMA200), refused trend shorts (P-0015 S-OPEN, 2019-2026):
   - slope < -3%: 319 trades, +64.59R (mean +0.20); slope >= -3%: 177 trades, -92.50R (mean -0.52).
   - By year, steep slope: 2020 -9.84R (10), 2021 -17.86R (19), 2022 +65.07R (185), 2026 +28.46R (104). Flat slope negative in 2021, 2022, 2025, 2026; positive only in 2019 (13 trades).
   - Today (13 Dec): depth -32.9%, EMA200 slope -5.39% / 20 days (2026 trades in the < -5% bucket: 22 trades, -23.82R).
   - Reading: flat-slope deep regimes are consistently bad for shorts (supports the gate); steep slope is not reliably good.
2. ETH/BTC: ETH underperforms BTC when BTC is below its EMA200 but less than 14% (median -2.1% per 10 days, -5.8% per 30 days); in the deep regime ETH slightly outperforms.
3. Hyperliquid winner cohort (hl_cohort_btc_profile_2026-12-15.csv): profits mostly from shorts held > 10 days; our rule versions failed in P-0017/P-0018.
4. Practitioners: StrategyArena GPU search found shorting a BTC bear did not transfer to an ETH bear (about 2% of short strategies beat holding, consistent with luck); defensive long/cash rules transferred.
