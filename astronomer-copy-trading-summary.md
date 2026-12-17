# Does copying @astronomer_zero's posts have an edge?

**Bottom line:** Across May 2021 through December 16, 2026, the archived public posts show a measurable gap between retrospectively stated entry levels and market prices at publication, and a large share of posts lack explicit opening risk parameters. Even under an idealized zero-lookahead simulation that charges no fees, slippage, funding, or reaction delay, copying his public posts after publication does **not** establish a reliable, executable profit. This is not a claim about his private trading returns — it is a claim about *reacting to public posts*.

## What we measured (v2, audit-hardened)

We archived 12,832 public posts from May 2021 through December 16, 2026 (through `2026-12-17 03:54 UTC`), grouping 2,548 original posts into 904 quote chains (201 multi-post update threads) and extracting 356 trade records. Because standalone update/recap posts referencing an older campaign inflate both stated returns and lag tails when scored as new trades, our primary headline deduplicates 88 campaign recaps using a lag-independent rule (same asset, direction, and entry within 0.35% inside 60 days, plus verified retrospective recaps), leaving **268 unique campaigns** (**212** scored on OKX 15m BTC/ETH and Hyperliquid alt candles).

Follower entries use the **last completed 15-minute candle close strictly before publication** (zero lookahead). Thirds-ladder scoring enforces a breakeven stop on every candle after TP1 and reuses the final target when fewer than three targets are stated. Both simulations are evaluated on the **exact same matched stop-bearing samples**.

| Metric | Stated-entry simulation | Post-time follower simulation |
|---|---:|---:|
| **Primary unique campaigns:** avg single-TP return (matched n=37) | **+0.64R** (median −1.00R) | **+0.19R** (median −1.00R) |
| Primary unique campaigns: avg thirds-ladder return (n=37) | +0.64R | +0.19R |
| Primary executed calls only (matched n=34) | +0.55R | +0.06R (ladder +0.05R) |
| Median planned TP1 risk:reward (unique, n=28) | 3.50R (IQR 1.92–5.75R) | 2.21R (IQR 1.08–3.55R) |
| BTC long (unique scored=131, matched stop n=27) | +0.83R | +0.30R |
| BTC short (unique scored=57, matched stop n=8) | +0.04R | +0.04R |
| 2024 / 2025 / 2026 follower subset (stop n=10 / 9 / 17) | — | −0.51R / +0.28R / +0.58R |
| *Sensitivity — all 356 raw records incl. recaps (matched n=53)* | *+1.82R (median +0.41R)* | *+0.28R (median +0.11R)* |

Across **137** unique executed BTC calls with stated entries, the median post arrived after price had already moved **+0.34%** in his favor (**84.7%** >0%, **31.4%** >1% favorable; **+0.50%** median and **39.0%** >1% across all 205 raw records). That gap widens the median stop distance from **2.86%** to **3.77%** and compresses the median planned TP1 R:R from **3.50R** to **2.21R**.

**Clarification on execution drag & exit checks:** We did **not** establish that every entry and exit costs a follower 1–2%. Exits were not modeled as a uniform delay. Checking stated exit prices against strictly completed candles prior to each exit post (no future candle) matched **76/105** exact candle ranges (**85/105** within ±0.2% cross-exchange tolerance) on unique campaigns (**107/148** exact / **121/148** ±0.2% raw). Price intersection confirms a level traded in the window, not that a follower received that fill.

## Why the score is not a promised return

1. **Zero trading costs modeled:** The follower simulation charges no reaction latency beyond the prior 15m close, no spread, slippage, exchange fees, funding, or liquidation risk. On unique executed calls (`n=34`), average follower return is **+0.06R** (median **−1.00R**) *before* costs.
2. **Incomplete risk disclosure & small R samples:** Only **37** unique campaigns carry a usable opening stop (and **28** carry both stop and target; 32 stops across all records had to be recovered from opening charts). Results are sensitive to small samples and cannot validate a live strategy.
3. **Update skew without an inferred win rate:** Extracted updates skew heavily toward partial take-profits (**161** partials vs. **13** stopped events on unique campaigns). Among 212 unique scored campaigns, extracted `outcome_stated` classifications are **73 wins, 18 losses, 16 breakeven, 81 open, and 24 unknown** — we do not infer a win rate from incomplete exit text.
4. **No mechanical proxy edge:** A leak-free holdout test of a mechanical BTC liquidity-sweep detector (792 configs; train exits before 2025, holdout 2025–Dec 2026) showed **−0.07R** out of sample for the best training config (vs. **−0.10R** random baseline), and unique BTC entries sat on unconsumed prior highs/lows/pivots less often than random offsets (6% vs. 14% within 0.2%). A strict pre-arrival (`k ≥ 1h`) 25-entry Hyperliquid liquidation/stop heatmap test also found no placement edge (**47p** at-level, **43p** run-in, 4/25 top-20% hits vs. 5.0 expected, p=0.77).

**Practical read:** Use public trade posts as market commentary or ideas to test independently, not as a live execution feed. Without your own pre-defined entry, invalidation, risk budget, and post-cost verification, reacting to social-media updates is not a validated strategy.

## Sources and audit trail

- Full v2 study: [astronomer-study.md](./astronomer-study.md) (originally December 4–5, 2026; audit-hardened and refreshed through December 16, 2026).
- Interactive public dashboard & reconstruction scripts: **[Live Dashboard](https://0xroshii.github.io/astronomer-dashboard/)** · [0xroshii/astronomer-dashboard](https://github.com/0xroshii/astronomer-dashboard) (TradingView Lightweight Charts, Apache 2.0; raw tweet archives and private logs are not published).

*Research from public statements, not financial advice. No live trade authorization or recommendation is implied.*
