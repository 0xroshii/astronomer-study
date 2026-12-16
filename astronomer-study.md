# Astronomer Study — How @astronomer_zero Trades, Scored

> Created: 2026-12-04
> Updated: 2026-12-05
> Status: v1 (text + chart extraction, candle-scored)
> Scope: every original post and self-quote update chain he posted 2021-05 → 2026-12-04, scored on BTC, ETH and HL alts

## Context

Goal: learn how Astronomer trades from his own posts, not from vibes. Analysis pipeline:

1. `x_backfill.py` pulled 12,444 tweets (TwitterAPI.io, ~$1.9) to `data/x-archive/tweets.jsonl`.
2. `x_chains.py` → 2,436 originals grouped into 873 **self-quote chains**. He updates a trade by quoting his own earlier post, so a chain holds the trade's entry, partials, stop moves and close.
3. `x_extract.py` (headless Claude, no tools) → 338 calls: entry zone, stop, targets, events, setup tags and thesis (~$8.4).
4. `x_charts.py` (headless Claude, Read-only on downloaded charts). For the 278 calls missing a stop or target, it reads the levels drawn on the chart and keeps only position-tool boxes or labelled lines: 186 had them, adding 38 stops and 96 targets (~$4.9).
5. `x_candles.py` (OKX 15m BTC/ETH since 2021-05) + `x_candles_hl.py` (Hyperliquid 1h/4h for alts, back to 2024-08).
6. `x_score.py` scores each call: fill, then a 30-day walk. When stop and target print in the same candle, the stop counts first. Outputs: single-TP R, a thirds ladder with breakeven after TP1, MFE/MAE, and a check of his stated exits against candles. `--follower` re-scores executed calls from the **price at post time**.

Outputs: `data/x-archive/scorecard.txt`, `scorecard_follower.txt`, `scored*.jsonl`.

## Headline findings

| | From his stated entry | From post-time price (follower) |
|---|---|---|
| Avg R, calls with a stop (n≈56) | **+1.75R** | **+0.16R** |
| BTC long (n=172) | +1.33R | +0.36R |
| BTC short (n=74) | +2.01R | −0.22R |
| Median MAE before resolution | −4.8% | −6.7% |

- **The edge is in his entries, and you can't copy his posts.** He posts most trades after he's in. The median BTC post comes with price already 0.7% his way, and 40% come more than 1% in profit. Copying the post nets about +0.2R per trade.
- **He reports honestly but selectively.** 132/144 of his stated exit prices really traded. But 93% of stated outcomes are wins: he updates winners far more than losers (17 "stopped" events vs 204 partials).
- **Advance plans are weak.** 25 plans that filled averaged −0.45R (only 4 had a stop), and 26 calls never reached their entry. His value is execution at the level, not forecasting.
- **Alts:** typical adverse move −27% before working out. His alt calls are not the edge.
- **By year (follower R):** 2024 −0.59, 2025 +0.37, 2026 +0.45.

## Setup scorecard (follower view, ranked)

| Setup tag | n | TP1 first | Stop first | Avg R | Read |
|---|---|---|---|---|---|
| liquidity_sweep | 85 | 55% | 8% | +0.52 | **core edge** |
| sentiment_contrarian | 75 | 45% | 7% | +0.56 | **core edge** |
| cycle_macro | 51 | 31% | 4% | +0.45 | works, slow |
| funding_oi | 32 | 41% | 12% | +0.36 | ok |
| htf_level | 177 | 40% | 8% | +0.27 | his bread and butter |
| range_high_low | 101 | 51% | 12% | +0.23 | ok |
| range_deviation | 30 | 27% | 20% | −0.24 | weak |
| market_structure | 38 | 45% | 16% | −0.77 | **avoid** |
| divergence | 19 | 21% | 11% | −1.0 | **avoid** (n tiny) |

Only ~56 calls carry a stop and target, so R values are small samples. Use them as a ranking, not a promise. "TP1 first" counts all scored calls.

## His trade shape

- **Stop:** median 2.9% from entry (IQR 1.4–5.3%).
- **First target:** median **4.1R** (IQR 2.0–6.3R). Wide targets, tight stops.
- **Scales out early and often:** first partial median 40%, most often 50% or 30%. 204 partials vs 95 full closes.
- **Low leverage:** where he states it, median 0.9x (mostly 0.5–1.2x). This matches Flood's "leverage is the enemy."
- **Timeframe:** mostly HTF/swing, then hourly and H6.
- **Typical thesis (late 2026):** fade the trap pump into a confluence zone (round number, prior bias level, poor highs), with resting liquidity on the other side as the magnet. Hold the macro short until the liquidity target clears, then flip long and buy spot.

## Astronomer playbook (what to copy)

1. **Pre-mark the levels, don't chase the post.** Mark HTF levels, range highs and lows, and poor highs/lows where liquidity rests, before price gets there.
2. **Wait for the sweep.** Enter on a run through the level that fails back inside, ideally with crowd sentiment the other way. Use **limit orders** resting at the level.
3. **Tight stop beyond the sweep wick** (~1.5–3%), first target ≥2R at the next liquidity pool.
4. **Take 30–50% at TP1** and move the stop to breakeven. Ladder the rest to TP2 and TP3 (our standing SL + TP1/TP2/TP3 rule).
5. **Low leverage**, so the stop is a plan rather than a liquidation.
6. **Skip** market-structure-only and divergence-only setups, and alt calls.

## Agent test 1: mechanical sweep detector (2026-12-04), failed

`sweep_bt.py` (layers 1–3 of the "trade like him" agent):
- **Levels:** previous day, week and month high/low, plus confirmed daily pivots.
- **Signal:** a 1h sweep through a level that closes back across it.
- **Trade:** close or retest entry, stop past the wick, TP ladder at thirds with breakeven after TP1, fees included.
- **Data:** BTC 15m. Train 2021-05 → 2024-12, test 2025-01 → now. Output in `data/x-archive/sweep/`.

**Result: no edge.**
- **Few configs win.** Of 792 configs with enough trades, 14% are positive in train and 13% in test.
- **Mean config loses.** −0.10R in train, −0.13R in test. The train/test correlation is only 0.26.
- **Best train config fails out of sample.** +0.21R in train, −0.06R in test, vs +0.02R for random entries with the same stop and targets.
- **His entries aren't on these levels more than chance.** Within 0.2% of a level: 33% vs 30% chance (week/month levels), 24% vs 25% (pivots), 73% vs 72% (all levels).

**Read:** Astronomer's levels are not simple previous-period highs/lows or pivots. The edge he shows lives in level *selection* plus context (sentiment, funding, his liquidity read), which this detector doesn't see. Don't build the 4h Claude planner on top of this detector.

**Next test, if any:** learn his levels from his own entries. For each of his 246 BTC entries, compare features against nearby random prices:
- round numbers
- multi-week range extremes
- prior ATH or breakout levels
- equal highs/lows ("poor highs")
- funding and OI state

Build a detector only from features that separate his entries from chance.

## Agent test 2: his entries vs liquidity heatmaps (2026-12-05), no edge

`liq_test.py` in the dashboard (results in `data/x-archive/liqtest/results.json`, **Liquidity test** tab):
- **Data:** Hyperdash hourly liquidation + resting-stop heatmaps for Hyperliquid BTC. The Hobby plan has 90 days of history, so 29 BTC entries from 2026-09-09 → 12-04 (same level reposted within a week counted once; 3 cycle/DCA levels >12% away skipped).
- **No hindsight:** the map is from the last hour *before* price reached his level (walked back ≤72h from the post), so a cluster he swept is still on it.
- **Fuel** = what price ran through to reach him: short liqs + buy stops for a level above price, long liqs + sell stops below.
- **Score:** his level's fuel (±0.5% "at level", and the 1% before it, "run-in") ranked against every level on that side at a similar distance. 50 = chance.

| Group | n | At level | Run-in | Top-20% hits |
|---|---|---|---|---|
| All | 29 | 52p | 41p | 4 (5.8 by chance) |
| Longs | 17 | 57p | 47p | 4 |
| Shorts | 12 | 43p | 32p | 0 |
| Tagged liquidity_sweep | 14 | 51p | 42p | 2 |
| Breakouts / breakdowns | 7 | 37p | 27p | 0 |

**Read:**
- His entries are not placed on Hyperliquid liquidation or stop clusters more than random levels at the same distance.
- His "liquidity sweep" calls don't sit on liquidity, at least not liquidity visible on HL.

**One thread worth watching:** his late-Nov/Dec bottom longs (58.7k, 58.9k, 52k, 51.7k) sat on 88–100p long-liq clusters. Entries on a top-20% cluster went TP1-first 2/5 with no stops, vs 3/21 TP1 and 3 stops otherwise. The sample is tiny; re-check as more calls come in.

**Caveats:**
- HL is one venue. He may read aggregated (Binance/Bybit) heatmaps that this can't see.
- 29 entries is a small sample.

Together with test 1, his level selection isn't captured by simple levels *or* by HL liquidity. Copying his entries mechanically still has no basis.

## Agent test 2b: Bybit check (2026-12-05)

He trades on Bybit, so the Hyperliquid heatmap test could miss what he reads. Bybit's API is geo-blocked here, and CoinGlass via MCP only gives daily per-exchange liquidation totals (no heatmap). So this test asks a coarser question: does he take longs after big Bybit long flushes, and shorts after big short squeezes?

- Counting the same day plus the day before: mean 64p, 11/35 in the top 20% (7 expected), p=0.07. This looks like a hint, but the same day includes liquidations that happened after his post.
- Counting only the prior day, with no lookahead: mean 55p, 4/35 in the top 20% (7 expected), p=0.94. **No edge.**
- Read: he posts during big flush days (12-03/12-04 longs, 09-18/09-21 shorts), but he isn't positioned ahead of them. His 09-18 and 09-21 shorts went into Bybit short squeezes and both got stopped.
- A real Bybit heatmap test would need CoinGlass's liquidation heatmap. That is a model estimate on a paid tier, with no tool for it yet.

## Next

- Live feed: watch his new posts and alert through hl-watcher when a new call matches a strong setup, tagged with that setup's record. Alerts are for awareness only, since the edge is the level, not the post.
- Re-run monthly: `x_backfill.py` → `x_chains.py` → `x_extract.py` → `x_charts.py` → `x_score.py` (all resumable).

Summary: [astronomer-copy-trading-summary.md](./astronomer-copy-trading-summary.md)
