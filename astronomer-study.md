# Astronomer Study — Empirical Audit of @astronomer_zero's Public Posts

> Created: 2026-12-04
> Updated: 2026-12-16
> Status: v2 (audit-hardened: campaign-deduplicated, zero-lookahead follower, enforced BE ladder, pre-resolution MAE)
> Scope: every original post and quote chain archived 2021-05-08 → 2026-12-17 03:54 UTC, scored on BTC, ETH, and Hyperliquid alts

## Context & pipeline

Goal: evaluate what can and cannot be learned empirically from `@astronomer_zero`'s public X/Twitter trade posts.

1. `x_backfill.py` archived **12,832** tweets (TwitterAPI.io) to local `tweets.jsonl`.
2. `x_chains.py` grouped **2,548** original posts into **904** chains (**201** multi-post self-quote update threads and 703 singletons).
3. `x_extract.py` extracted **356** trade records (entry zone, opening stop, targets, update events, setup tags, and thesis). All call and event timestamps are synchronized directly against raw `tweets.jsonl` timestamps.
4. `x_charts.py` inspected opening chart images across **286** unique chart keys (192 kept as position tools or labelled lines), applying **32** stops, **27** target sets, and **38** entries to calls that lacked them in text. Cross-asset chart mismatches and post-entry lookahead charts (such as boxes drawn only on later TP1 updates) are excluded.
5. `x_candles.py` (OKX 15m BTC/ETH, 2021-05 → 2026-12-17 05:00 UTC) + `x_candles_hl.py` (Hyperliquid 4h/1h alt candles, preserving pre-cutoff SOL 4h history).
6. `x_score.py` (v2):
   - **Campaign deduplication:** Unquoted update/recap posts referencing an active campaign inflate both stated returns and lag tails. Primary results deduplicate **88** campaign recaps using a lag-independent rule (same asset, direction, and entry within 0.35% inside 60 days — 1.0% for repeated plans — plus verified retrospective recaps), leaving **268 unique campaigns** (**212** scored, 19 unfilled, 17 missing entry, 10 unscored assets, 9 before candle history, 1 pending Dec 40k plan). Raw all-records sensitivity (`356` records, `290` scored) is reported alongside.
   - **Zero-lookahead follower fill:** Executed follower entries use the close of the **last completed 15m candle strictly before publication** (no future candle close). Plan fills clamp inside the triggering candle's actual `[low, high]` range and begin walking on the following candle.
   - **Single-TP & enforced-BE thirds ladder:** 30-day walk, stop-first on same-candle ties. The thirds ladder takes 1/3 at TP1/TP2/TP3 (reusing the final target when fewer than three are stated) and enforces a breakeven stop on every candle strictly after TP1.
   - **Pre-resolution MFE/MAE:** Measured up to the first resolution event (TP1, stop, or 30-day horizon end), not across subsequent noise after TP1.
   - **Completed-candle exit check:** Stated exit prices are verified strictly against completed candles before each exit post (no extra future bar), reporting both exact candle-range intersection and ±0.2% cross-exchange tolerance.

## Headline findings (matched stop-bearing samples)

Every stated-vs-follower R comparison below evaluates the **exact same set of stop-bearing calls** in both modes (zero unpaired sample drift).

| Metric | Stated-entry simulation | Post-time follower simulation |
|---|---|---|
| **Primary unique campaigns:** avg single-TP R (matched n=37) | **+0.64R** (median −1.00R) | **+0.19R** (median −1.00R) |
| Primary unique campaigns: avg thirds-ladder R (n=37) | **+0.64R** | **+0.19R** |
| Primary executed calls only (matched n=34) | **+0.55R** | **+0.06R** (ladder +0.05R) |
| Median planned TP1 R:R (unique, matched n=28) | **3.50R** (IQR 1.92–5.75R) | **2.21R** (IQR 1.08–3.55R) |
| BTC long (unique scored=131, stop n=27) | +0.83R (median +0.29R) | +0.30R (median +0.12R) |
| BTC short (unique scored=57, stop n=8) | +0.04R (median −1.00R) | +0.04R (median −1.00R) |
| Pre-resolution median MAE (all 212 unique scored) | −3.80% | −4.82% |
| *Raw all-records sensitivity (matched n=53)* | *+1.82R (median +0.41R)* | *+0.28R (median +0.11R)* |

- **Entry-to-post lag:** Across **137** unique executed BTC calls with stated entries, the last completed 15m close before publication was a median **+0.34%** in his favor (**84.7%** >0%, **31.4%** >1% in profit; mean **+1.48%**). Across all **205** raw records (including campaign recaps), median lag is **+0.50%** (**39.0%** >1%).
- **Exit-price verification & stated outcomes:** On unique campaigns, **76/105** stated exit prices fell inside exact completed candle ranges prior to the exit post (**85/105** within ±0.2%; raw: **107/148** exact / **121/148** ±0.2%). Across 212 unique scored campaigns, extracted `outcome_stated` labels are **73 wins, 18 losses, 16 breakeven, 81 open, and 24 unknown**. Update events skew heavily toward partial profits (**161** partials vs. **13** stopped events), so we do not infer a win rate from partial exit text.
- **Advance plans:** **23** unique plans filled (only **3** carried a usable opening stop: avg +1.74R, median +0.29R — far too small to draw strong conclusions), while **19** expired unfilled and **1** recent December 40k spot plan remains pending inside its 14-day window.
- **Alts:** 12 unique scored alt longs had a median pre-resolution MAE of **−8.8%** (stated) / **−10.0%** (follower), with only **1** stop-bearing call (−1.00R).
- **By year (unique follower single-TP R):** 2024 **−0.51R** (scored 55, stop n=10), 2025 **+0.28R** (scored 52, stop n=9), 2026 **+0.58R** (scored 101, stop n=17).

## December 4–16, 2026 update

Between December 4 and December 16, 388 additional tweets were archived (112 originals, 31 new chains, plus updates to 4 existing chains), adding **18** new extracted records (including the Dec 6 losing Short III at `$43,867`, exited early at `$44,542` on `2129515618848416141`). After deduplicating the Dec 10 Plan 2.0 update (which referenced the Dec 9 short opened the day before) and repeated `$40k` spot-buy mentions, **10** unique executed BTC calls entered the Dec 4–16 lag sample (median **+0.16%** prior-close lag).

- **Campaign arc:** After exiting his Dec 4 longs early near `$50k`, he ran a short sequence from Dec 4–14 (`$44.8k`, `$44k`, `$43.87k` Short III early loss, `$46k`/`$48k`, `$47.7k`, and `$48.7k` starter short with `$50.8k` higher limit into `$45k`/`$44k`), alongside a Dec 11 `$46.5k` countertrend bounce long. Once BTC broke sub-`$44k` on Dec 15, he closed remaining shorts and flipped long (`$44.3k`, `$44k` VI.2, `$42.7k` VI.3), leaving `$40k` pending as a spot-buy plan.
- **Opening stop visibility:** None of the new December calls stated a numeric stop in the opening post text (a follow-up on Dec 16 23:45 noted a 1–2% hard SL on the `$42.7k` long), and visual inspection confirmed that the two chart position boxes from Dec 7 and Dec 11 belonged respectively to an earlier Short B (`$48.3k`) and a post-TP1 update (`00:10 UTC`), so neither is credited as an opening stop. Several Dec 15–17 longs are still inside their 30-day scoring window.

## Setup breakdown (unique campaigns, follower view)

Sample sizes in the **R sample (with stop)** column are very small (2–23 trades) and tags overlap across calls. Treat these figures as descriptive summaries rather than validated setup edges.

| Setup tag | Scored | With stop (R n) | TP1 first | Stop first | Avg single-TP R | Median R | Pre-res MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| sentiment_contrarian | 62 | 11 | 42% | 6% | +0.93R | +0.29R | −3.95% |
| funding_oi | 30 | 8 | 40% | 10% | +0.48R | +0.54R | −4.79% |
| cycle_macro | 34 | 8 | 26% | 6% | +0.43R | +0.20R | −5.53% |
| htf_level | 122 | 23 | 39% | 9% | +0.38R | −0.29R | −4.87% |
| range_high_low | 82 | 16 | 48% | 11% | +0.30R | −1.00R | −4.09% |
| liquidity_sweep | 71 | 13 | 52% | 10% | +0.18R | −1.00R | −3.08% |
| range_deviation | 23 | 6 | 26% | 22% | −0.34R | −1.00R | −7.65% |
| market_structure | 32 | 6 | 41% | 16% | −0.72R | −1.00R | −4.84% |
| divergence | 16 | 2 | 19% | 12% | −1.00R | −1.00R | −13.12% |

## Observed trade shape (unique campaigns)

All quartiles use inclusive linear interpolation.

- **Stop distance (n=37):** median **2.86%** from stated entry (IQR 1.66–6.15%); **3.77%** from prior-close follower entry (IQR 2.14–7.80%).
- **First target (planned R:R, n=28):** median **3.50R** from stated entry (IQR 1.92–5.75R); **2.21R** from prior-close follower entry (IQR 1.08–3.55R).
- **Scaling out:** where the first partial size is stated (`n=66`), median **40%** (IQR 30–50%). Overall update events: **161** partials, **83** closes, **13** stopped events.
- **Leverage:** where explicitly stated (`n=13` unique campaigns; `n=22` raw), median **1.00x** (IQR 0.54–1.20x; raw median **0.95x**).
- **Important distinction:** Moving stops to breakeven after TP1 is a *modeled* management rule used for our standardized ladder simulation, not a universal rule claimed by Astronomer (in fact, he has explicitly criticized moving stops to breakeven prematurely in public posts).

## Agent test 1: mechanical liquidity-sweep holdout backtest (refreshed 2026-12-16)

`sweep_bt.py` tests a mechanical 1h sweep-and-reclaim detector on OKX BTC 15m candles (previous day/week/month highs/lows and confirmed daily pivots, stop past wick + buffer, thirds ladder with BE after TP1, 0.06% round-trip fees). To prevent boundary leakage, training trades are strictly restricted to trades whose **exit** occurred before `2025-01-01`; holdout covers `2025-01-01 → 2026-12-16`.

**Result: no out-of-sample edge.**
- Of **792** configs with ≥40 completed training trades, **109** (14%) were positive in training and **86** (11%) in holdout.
- Mean config lost in both periods: **−0.12R** train, **−0.15R** holdout (train/test correlation **r = 0.31**).
- Best training config (`wm`, d=0.0005, rec=3, close, buf=0.001, tp1=3.0R, maxrisk=0.03): **+0.206R** train (`n=159`), **−0.068R** holdout (`n=97`), versus **−0.101R** across 1,940 matched random-entry trades (26% of individual random trades > 0).
- **Level proximity across 188 unique BTC entries (0.2% band):**
  - Against **unconsumed live detector levels** (retiring levels once crossed by completed 15m bars): **2%** vs **3%** chance (week/month), **1%** vs **3%** (pivots), **6%** vs **14%** (all levels).
  - Against **all historical 180-day levels** (including already-crossed levels): **31%** vs **27%** (week/month), **22%** vs **21%** (pivots), **69%** vs **68%** (all levels).

**Read:** A simple prior-high/low/pivot sweep rule does not replicate his level selection or produce a positive holdout return.

## Agent test 2: Hyperliquid liquidation & stop heatmap check (refreshed 2026-12-16)

Evaluates **25** deduplicated executed BTC entries (2026-09-20 → 2026-12-16, within 12% of market price) against hourly Hyperliquid liquidation + resting-stop heatmaps from strictly completed hours **before** the post hour (`k ≥ 1h`, eliminating post-hour lookahead). Fuel is ranked as a percentile against all same-side levels in range (50p = random chance).

| Group | n | At level (±0.5%) | Run-in (1% prior) | Top-20% hits |
|---|---:|---:|---:|---:|
| All executed entries | 25 | 47p | 43p | 4 (5.0 by chance, p=0.77) |
| Longs | 13 | 56p | 48p | 3 |
| Shorts | 12 | 37p | 39p | 1 |
| Tagged `liquidity_sweep` | 14 | 42p | 42p | 1 |
| Fades (reversals) | 17 | 51p | 47p | 3 |
| Breakouts / breakdowns | 8 | 38p | 35p | 1 |

**Caveats:**
- Hyperliquid is a single venue; aggregated Binance/Bybit liquidation maps are not visible here, and `n=25` is a small sample.
- Conditional outcome comparisons between top-20% cluster entries and other entries are intentionally omitted because most top-cluster calls lacked stops, making stop-out rates non-comparable.
- A separate coarser check on daily Bybit exchange-wide liquidation totals (2026-12-05, n=35) found no statistically significant signal when restricted to prior-day liquidations without same-day lookahead (4/35 in the top 20%, p=0.94). Note that historical September short examples from that check were manually exited by Astronomer before their simulated stops were reached and are not cited as actual stop-outs.

---

Summary: [astronomer-copy-trading-summary.md](./astronomer-copy-trading-summary.md)
