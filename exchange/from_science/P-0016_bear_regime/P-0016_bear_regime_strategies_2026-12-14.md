# P-0016 — Strategies for when the trend gate is closed far below the 200-day EMA

Pre-registration, written 14 Dec 2026, before any result of these rules was computed.
Owner decisions this rests on (chat 14 Dec 2026): sample = post-spot-ETF market; verify also on the previous bear (2022).

## 1. Question

When the bot's trend book is off because the prior daily close is more than 14% below the 200-day EMA, is there a rule that earns after costs, in today's market and also in the 2022 bear?

## 2. Regime (the only time any rule may open a trade)

- Daily close and EMA200 (span 200, adjust=False) on BTCUSDT perpetual daily bars, UTC days.
- A day is a regime day when the PRIOR daily close is < 0.86 × that day's prior EMA200 (the bot's own gate, short side closed).
- Depth = prior close / prior EMA200 − 1. "Deep" = depth ≤ −0.22.
- Sensitivity only (never used to choose): the same rules with the regime at −10%.

## 3. Periods

| Role | Period | Use |
|---|---|---|
| Fit (choose a cell) | 2024-01-11 to 2026-07-13 | Its regime days fall in four episodes: E1 19–26 Nov 2025, E2 14–18 Dec 2025, E3 30 Jan–12 Apr 2026, E4 2 Jun–16 Jul 2026 |
| Holdout | 2026-11-14 to 2026-12-13 | Scored once, with the chosen cell only |
| Verification bear | 2022-01-01 to 2023-01-11 | Scored once, with the chosen cell only (owner request) |
| Forward | from the commit of this file | Paper sleeve, if a cell passes |

Bars: Binance BTCUSDT perpetual, 1h and 4h, the same source as the engine. Hyperliquid daily bars were used only to count regime days for this file.

## 4. Rule families

All entries at the next bar's open, costs 0.10% of notional per round trip (the engine's) plus 0.05% extra in a second reported column. One position per family at a time. Size 1R. No entry on a non-regime day; a trade opened on a regime day runs to its own exit.

### Family A — short the relief rally into a fast average

- Bar timeframe TF ∈ {1h, 4h}; fast average EMA(L), L ∈ {20, 50} on TF.
- Setup: a TF bar's high touches or crosses EMA(L), and the bar closes below EMA(L) and below its open (rejection).
- Entry: short at next bar's open.
- Stop: highest high of the last 3 bars + 0.25 × ATR(14, TF).
- Exit: target at k × R, k ∈ {1.5, 3}; or time exit after 24 bars; whichever comes first.
- Grid: 2 × 2 × 2 = 8 cells.

### Family B — R1 fade with the sideways filter relaxed

- The engine's R1 rule (fade of a failed 24h breakout), unchanged except the ER20 threshold, set to ER ∈ {0.35, 0.45, no filter}, applied on regime days only. Both directions, as R1 trades now.
- Grid: 3 cells.

### Family C — slow daily trend short (forward-only, never decides here)

- Short at the next daily open when the daily close is below the lowest close of the prior 20 days; stop 2 × ATR(14, 1d); trailing exit at the highest close of the last 10 days.
- Reported on every period, but it cannot pass: at a 10-day hold the fit period holds at most about 16 independent trades. If its fit and 2022 results are both positive it goes to forward paper only.

Total cells that can be chosen: 11 (A 8, B 3).

## 5. Choosing a cell (fit period only)

1. For each cell: trades, mean R after costs, sum R, DD in R, R per episode E1–E4.
2. Candidate cells: ≥ 150 trades, ≥ 30 trades on deep days, mean R > 0 in at least 3 of E1–E4.
3. Among candidates per family, choose the cell with the highest mean R of itself and its grid neighbours (plateau rule; neighbours = cells differing in one parameter).
4. Significance of the choice: null = the same number of entries per regime day at random 1h bar opens, same stop and exit logic as the chosen cell, 2,000 draws, with the whole grid's best cell taken each draw (selection included). p = share of draws whose best mean R ≥ the chosen cell's.

## 6. Pass rule (per family, all must hold)

1. Fit: conditions of section 5 step 2, and p < 0.01 from step 4.
2. Holdout: mean R ≥ 0 after costs.
3. Verification bear 2022: mean R > 0 after costs, on at least 30 trades.
4. 2024-01-11 to 2026-12-13 merged with the bot's own trades (v7.5.3.2, 1/3 R per sleeve as in P-0015): DD rises by no more than 0.5R.

Outcomes:
- All four: candidate for a forward paper sleeve at small size. Not adoption.
- 1, 2, 4 hold but 3 fails: "post-ETF only"; forward paper allowed, flagged; no real money until forward results.
- 1 fails: rejected.

## 7. Reported regardless of outcome

Every cell's fit table; the chosen cells' holdout and 2022 results; Family C on all periods; −10% sensitivity; costs at both levels; trades by depth bucket (−14/−22/−30); example charts of real trades (a winner and a loser per family).

## 8. Known limits, stated before the run

- All fit regime days belong to one bear market (below the EMA almost continuously since Nov 2025); a pass shows the rule works in this bear, not a general edge.
- Only 11 regime days so far lie deeper than −30%, where price is now.
- 2022 had different participants (pre-ETF); its role is verification, not choice.
- No rule here changes the bot until the forward paper sleeve has its own result and the owner decides.
