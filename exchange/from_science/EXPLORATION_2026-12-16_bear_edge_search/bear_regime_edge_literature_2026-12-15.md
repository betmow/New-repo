# Edges for a BTC perp account in a deep bear: what the evidence supports

For an account that can trade only the BTC perpetual, published work documents no directional edge that is specific to deep bear markets. The well-documented crypto premia either need a second leg that this account cannot hold (spot, options), or are long-only and sit in cash during bears, which is what the bot already does. The one documented family that is symmetric, high-frequency and so testable on a short bear sample is intraday time-series momentum with volatility scaling.

## Directional families

### Slow trend following

Daily trend following on BTC is the best-documented edge, but its published forms are long-only. Rozario and co-authors ([Rozario et al. 2020](https://arxiv.org/abs/2009.12155)) optimise moving-average crossovers on hourly Bitstamp BTC for 2011–2019 without fees, report full-sample Sharpe ratios of 1.1–1.35, and note that recent walk-forward Sharpe ratios were mostly below 1 and sometimes negative. They do not test the short side. Zarattini, Pagani and Barbon ([Zarattini et al. 2025](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5209907)) (not read in full) report a net Sharpe above 1.5 for a Donchian ensemble with 5–360-day lookbacks, a midpoint trailing stop and 25% volatility targeting. A summary of the paper describes it as long-only, so in a bear it holds cash. Quantpedia's MAX/MIN study ([Quantpedia 2024, MAX/MIN](https://quantpedia.com/revisiting-trend-following-and-mean-reversion-strategies-in-bitcoin/)) finds that buying at 10–20-day highs survived 2022–2024, while buying at lows gave low or negative returns. Buying weakness in a bear is the family that our ledger has already rejected twelve times.

### Intraday momentum

Intraday trend models are the only documented family that trades both directions often enough to test on about 160 regime days. Concretum's intraday BTC work ([Pagani, Concretum](https://concretumgroup.com/seasonality-in-bitcoin-intraday-trend-trading/)) (not read in full) reports a gross Sharpe of about 1.6 over 2018–2025 for an ensemble of high-frequency trend models scaled to 20% volatility. The rules, costs and long/short split are not on the public page. This differs from the bot's breakouts in two ways that matter in a bear: positions close the same day, and size scales down as volatility rises.

### Short-term reversal

Daily reversal in crypto is real, but it sits in small, illiquid pairs, not in BTC. Bianchi, Babiak and Dickerson ([Bianchi et al. 2022](https://www.cerge-ei.cz/pdf/wp/Wp730.pdf)) find equal-weighted reversal of about 2.2% a day over 2017–2022. Value-weighted, high-volume reversal is about −0.2% a day and insignificant, which is the case that applies to BTC. The authors read the premium as payment for providing liquidity under adverse selection.

### Calendar and session effects

Session effects are well documented for volatility and volume but not for the sign of returns. Hansen, Kim and Kimbrough ([Hansen et al. 2021](https://arxiv.org/abs/2109.12142)) show volatility and volume peaking near 16:00 UTC and lowest near 05:00 UTC, stable across 2019–2021, and test no signed returns. Quantpedia's overnight study ([Quantpedia 2024, overnight](https://quantpedia.com/how-to-profitably-trade-bitcoins-overnight-sessions/)) reports long-only gains from holding BTC overnight at 10-day highs. That is a bull-side rule; it reports no costs and no bear-market split.

## Carry and risk premia

### Funding and basis

Carry is the largest documented crypto premium, and it needs a spot leg. He, Manela, Ross and von Wachter ([He et al. 2024](https://arxiv.org/abs/2212.06888)) find mean absolute perp–spot deviations of 60–90% a year, falling by about 11% a year. Past returns explain more than half of the variation. A BTC arbitrage strategy earns a Sharpe of 1.8 at retail costs. Schmeling, Schrimpf and Todorov ([Schmeling et al. 2023](https://www.bis.org/publ/work1087.htm)) (not read in full) find futures carry averaging above 10% a year, and high carry predicting crashes. In a bear the sign flips: funding turns negative, and shorts pay longs. That is a cost to any short strategy on this account, not a premium it can harvest without a spot short.

### Negative funding as a contrarian signal

The evidence that negative funding marks a bottom comes from broker research, not peer review. K33, as reported by The Block ([The Block 2026](https://www.theblock.co/news/markets/2026-05-06-bitcoin-longest-negative-funding-streak-this-decade-k33-flags-short-squeeze-risk-400182)) (not read in full), counted 67 straight days of negative 30-day average funding by May 2026, the longest this decade. K33 reported win rates of 83–96% for buying in negative-funding regimes over 30–360-day holds since 2018. BTC later fell from the mid-$60,000s to about $47,000 by December 2026, so the signal has at best a long and painful lag.

### Volatility risk premium

Bitcoin's variance risk premium is large but can only be harvested with options. Almeida and co-authors ([Almeida et al. 2025](https://arxiv.org/abs/2410.15195)) estimate an annualised premium of 0.14 in variance terms on Deribit for 2017–2022, against about 0.02 for the S&P 500. It turned sharply negative in the March 2020 crash, when realised variance rose towards 500%. Neither Hyperliquid nor Propr offers options.

## Open questions

No study found tests a short-side or both-sides rule separately on BTC bear regimes, and none uses post-ETF data in a bear. The gap is real, and it is why our own tests are the deciding evidence. The best candidates to fill it are intraday momentum with same-day exits, signed session returns inside the regime, and negative-funding streaks as a filter on longs. Each must be pre-registered and judged on this market's data.
