# P-0018 — Tuned breakdown-continuation short (rule 4) for deep bears

Pre-registration, 16 Dec 2026, before any run of this grid. Rule 4 is from P-0017 (commit a765be6). Rule 4 has never been run on 2018-2020 data.

## Rule (parameters in braces)
1h bars. Regime day: prior daily close < (1 + {depth}) × prior EMA200 (daily, span 200).
Signal bar i: low_i < lowest low of prior 24 bars, and (close_i - L24)/(H24 - L24) <= {q} (H24, L24 over bars i-23..i).
Entry: short at bar i+1 open, on a regime day. Stop = min(H24, entry + {k} × ATR14(1h)), checked on the 1h high (fill at max(stop, open) after the entry bar).
Exit: first 1h close > EMA{L}(1h) → next open; or {maxh} hours after entry. One position at a time. Costs 0.10% round trip (0.15% reported).

## Grid (216 cells)
depth ∈ {-0.14, -0.18, -0.22, -0.26}; q ∈ {0.15, 0.25, 0.35}; k ∈ {1.0, 1.5, 2.5}; L ∈ {20, 50, 100}; maxh ∈ {72, 168}.

## Tuning set (already seen data; Binance perp)
T1 2021-01-01..2021-12-31; T2 2022-01-01..2023-01-11; T3 2024-01-11..2026-12-13.
Cell score = sum R / max DD over T1+T2+T3 together (R per trade at 1R). Eligible cells: sum R > 0 in each of T1, T2, T3 and >= 60 trades in total.
Choice: the eligible cell with the highest plateau score = median score of the cell and its grid neighbours (cells differing in one parameter by one step). If no cell is eligible, P-0018 stops: REJECTED.

## Test set (unseen; Binance spot, EMA from Aug 2017)
V1 2018-06-01..2019-12-31; V2 2020-01-01..2020-12-31.

## Pass rule (chosen cell only, scored once)
1. Mean R after 0.10% costs > 0 in V1 and in V2.
2. At least 30 trades in V1+V2.
3. Max DD in V1+V2 at 0.25R per trade < 5R (i.e. < 20R at 1R).
4. Share of V1+V2 sum R from the best single trade < 50%.
Pass = candidate for the forward paper log (P-0017 plan), at 0.25R. Not live money.

## Reported regardless
Whole grid on the tuning set; the P-0017 default cell (depth -0.14, q 0.25, k 1.5, L 50, maxh 72) and the default with depth -0.22, on V1 and V2 too.
