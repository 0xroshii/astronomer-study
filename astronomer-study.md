# Astronomer Study — How @astronomer_zero Trades, Scored

> Created: 2026-12-04
> Updated: 2026-12-16
> Status: v1.1 (text + chart extraction, candle-scored through 2026-12-17 05:14 UTC)
> Scope: every original post and self-quote update chain he posted 2021-05 → 2026-12-16, scored on BTC, ETH and HL alts

## Context

Goal: learn how Astronomer trades from his own posts, not from vibes. Analysis pipeline:

1. `x_backfill.py` pulled 12,832 tweets (TwitterAPI.io, ~$1.92; +388 new posts since the Dec 4 v1 cut) to `data/x-archive/tweets.jsonl`.
2. `x_chains.py` → 2,548 originals grouped into 904 **self-quote chains** (+31 new chains and 4 updated campaigns since Dec 4). He updates a trade by quoting his own earlier post, so a chain holds the trade's entry, partials, stop moves and close.
3. `x_extract.py` (headless Claude, no tools) → 355 calls (+17 since Dec 4): entry zone, stop, targets, events, setup tags and thesis.
4. `x_charts.py` (headless Claude, Read-only on downloaded charts). For the 292 calls missing a stop or target, it reads the levels drawn on the chart and keeps only position-tool boxes or labelled lines: 197 had them, adding 40 stops and 102 target sets.
5. `x_candles.py` (OKX 15m BTC/ETH since 2021-05 through 2026-12-17 05:00 UTC) + `x_candles_hl.py` (Hyperliquid 1h/4h for alts, with OKX 4h SOL preserved back to 2024-08 so Hyperliquid's rolling 5,000-bar window does not drop historical calls).
6. `x_score.py` scores each call: fill, then a 30-day walk. When stop and target print in the same candle, the stop counts first. Outputs: single-TP R, a thirds ladder with breakeven after TP1, MFE/MAE, and a check of his stated exits against candles. `--follower` re-scores executed calls from the **price at post time**.

Outputs: `data/x-archive/scorecard.txt`, `scorecard_follower.txt`, `scored*.jsonl`.

## Headline findings

| | From his stated entry | From post-time price (follower) |
|---|---|---|
| Avg single-TP R, calls with a stop (n=58 / 60) | **+1.73R** | **+0.19R** |
| Avg thirds-ladder R, BE after TP1 | **+2.07R** | **+0.06R** |
| Median planned TP1 R:R (n=47 / 45) | **3.7R** | **1.6R** |
| BTC long (n=178) | +1.33R | +0.37R |
| BTC short (n=81) | +1.95R | −0.13R |
| Median MAE before resolution | −4.9% | −6.3% |

- **The edge is in his entries, and you can't copy his posts.** He posts most trades after he's in. Across 205 executed BTC calls with stated entries, the median post arrives with price already **0.71%** his way, and **41%** arrive more than **1%** in profit. Copying the post nets about **+0.19R** single-target (**+0.06R** on the thirds ladder) before fees, slippage, or latency.
- **He reports honestly but selectively.** 137/149 (92%) of his stated exit prices really traded. Stated outcomes are still heavily skewed toward winners (92% stated-entry win rate across 98 calls with stated exits; 207 partials vs 17 "stopped" events), though in December he explicitly logged early loss exits on his Dec 4 H2/H12 longs and Dec 6 short III.
- **Advance plans are weak.** 26 plans that filled averaged −0.45R (only 4 had a stop), and 30 calls never reached their entry (up from 26, largely his recurring 40k spot-buy plans). His value is execution at the level, not forecasting.
- **Alts:** typical adverse move −27.5% before working out (n=13). His alt calls are not the edge.
- **By year (follower R):** 2024 −0.59 (n=62, 14 with stop), 2025 +0.37 (n=72, 12 with stop), 2026 +0.48 (n=151, 32 with stop).

## December 4–16, 2026 update (what changed)

Between Dec 4 and Dec 16, he posted 388 tweets (112 originals, 31 new chains, plus 12 new posts on his Plan 2.0 chain and a 56-post live execution chain), yielding **17 new calls** (13 newly scored BTC calls: 11 executed, 1 filled plan, 1 alert; plus 4 unfilled 40k spot plans).

- **Campaign arc:** After cutting his Dec 4 longs early near 50k, he ran a short-only campaign through Dec 14 (44.8k, 44k, 46k/48k, 47.7k, and 50.8k targeting 44k), with one countertrend bounce long at 46.5k on Dec 11. Once BTC broke sub-44k on Dec 15, he closed shorts and flipped long-only (`44.3k`, `44k` VI.2, `42.7k` VI.3), leaving `40k` open as his final spot-buy plan.
- **Why R:R shifted:** Zero of the 17 new calls carried an explicit stop in text; only 2 carried drawn position-tool stops on the opening chart (Dec 7 47.7k short: **+1.02R** stated / **+0.92R** follower; Dec 11 46.5k long: **+1.53R** stated / **+0.62R** follower). Because December skewed toward faster H2 scalps with closer TP1s rather than wide HTF swing boxes, his **median planned TP1 R:R compressed from 4.1R → 3.7R** (stated) and **1.6R** (follower), while BTC short follower R improved from **−0.22R → −0.13R** and 2026 follower R ticked up from **+0.45R → +0.48R**.
- **Shorter lag, same asymmetry:** The Dec 4–16 executed BTC subset (n=11) had a smaller median post lag (**0.49%** favorable vs 0.71% overall), yet the two biggest swing shorts (50.8k / 50.4k) still posted **+3.7% to +6.3%** already in profit. Several Dec 15–17 longs have less than 48 hours of candle history elapsed inside the 30-day scoring window.

## Setup scorecard (follower view, ranked)

| Setup tag | n | TP1 first | Stop first | Avg R | Read |
|---|---|---|---|---|---|
| sentiment_contrarian | 78 | 46% | 6% | +0.56 | **core edge** |
| liquidity_sweep | 91 | 55% | 8% | +0.52 | **core edge** |
| cycle_macro | 51 | 31% | 4% | +0.45 | works, slow |
| funding_oi | 32 | 41% | 12% | +0.36 | ok |
| htf_level | 182 | 40% | 8% | +0.28 | his bread and butter |
| range_high_low | 108 | 52% | 11% | +0.25 | ok |
| range_deviation | 31 | 29% | 19% | −0.20 | weak |
| market_structure | 39 | 46% | 15% | −0.77 | **avoid** |
| divergence | 19 | 21% | 11% | −1.00 | **avoid** (n tiny) |

Only 60 calls carry a usable stop in the follower view (58 in stated-entry view), so R values are small samples. Use them as a ranking, not a promise. "TP1 first" counts all scored calls.

## His trade shape

- **Stop:** median **2.9%** from stated entry (IQR 1.4–5.1%, n=58); from follower post-time entry, median **4.4%** (IQR 2.6–8.5%, n=60).
- **First target (planned R:R):** median **3.7R** from stated entry (IQR 2.0–6.1R, mean 4.2R, n=47; down from 4.1R as December's H2 scalps used tighter TP1s). From the **follower's** post-time price, median planned TP1 R:R drops to **1.6R** (IQR 0.6–2.4R, mean 1.9R, n=45).
- **Scales out early and often:** first partial median **39%** (most often 50% or 30%; all partials median 30%). **207** partials vs **102** full closes.
- **Low leverage:** where he states it, median **1.0x** (0.95x, IQR 0.5–1.2x, n=22). This matches Flood's "leverage is the enemy."
- **Timeframe:** mostly HTF/swing, then hourly, H2, and H6.
- **Typical thesis (late 2026):** fade the trap pump into a confluence zone (round number, prior bias level, poor highs), with resting liquidity on the other side as the magnet. Hold the macro short until the liquidity target clears (e.g. 44k in Dec 2026), then flip long and scale into spot at deeper HTF levels (40k).

## Astronomer playbook (what to copy)

1. **Pre-mark the levels, don't chase the post.** Mark HTF levels, range highs and lows, and poor highs/lows where liquidity rests, before price gets there.
2. **Wait for the sweep.** Enter on a run through the level that fails back inside, ideally with crowd sentiment the other way. Use **limit orders** resting at the level.
3. **Tight stop beyond the sweep wick** (~1.5–3%), first target ≥2R at the next liquidity pool.
4. **Take 30–50% at TP1** and move the stop to breakeven. Ladder the rest to TP2 and TP3 (our standing SL + TP1/TP2/TP3 rule).
5. **Low leverage**, so the stop is a plan rather than a liquidation.
6. **Skip** market-structure-only and divergence-only setups, and alt calls.

## Agent test 1: mechanical sweep detector (refreshed 2026-12-16), failed

`sweep_bt.py` (layers 1–3 of the "trade like him" agent):
- **Levels:** previous day, week and month high/low, plus confirmed daily pivots.
- **Signal:** a 1h sweep through a level that closes back across it.
- **Trade:** close or retest entry, stop past the wick, TP ladder at thirds with breakeven after TP1, fees included.
- **Data:** BTC 15m. Train 2021-05 → 2024-12, test 2025-01 → 2026-12-16. Output in `data/x-archive/sweep/`.

**Result: no edge.**
- **Few configs win.** Of 792 configs with enough trades, 14% are positive in train (111) and 11% in test (86, down from 13% on Dec 4).
- **Mean config loses.** −0.11R in train, −0.15R in test. The train/test correlation is only 0.29.
- **Best train config fails out of sample.** +0.21R in train, −0.07R in test, vs −0.10R for random entries with the same stop and targets (only 25% of random baseline draws > 0).
- **His entries aren't on these levels more than chance.** Across 259 BTC entries, within 0.2% of a level: 31% vs 29% chance (week/month levels), 22% vs 24% (pivots), 69% vs 69% (all levels).

**Read:** Astronomer's levels are not simple previous-period highs/lows or pivots. The edge he shows lives in level *selection* plus context (sentiment, funding, his liquidity read), which this detector doesn't see. Don't build the 4h Claude planner on top of this detector.

**Next test, if any:** learn his levels from his own entries. For each of his 259 BTC entries, compare features against nearby random prices:
- round numbers
- multi-week range extremes
- prior ATH or breakout levels
- equal highs/lows ("poor highs")
- funding and OI state

Build a detector only from features that separate his entries from chance.

## Agent test 2: his entries vs liquidity heatmaps (refreshed 2026-12-16), no edge

`liq_test.py` in the dashboard (results in `data/x-archive/liqtest/results.json`, **Liquidity test** tab):
- **Data:** Hyperdash hourly liquidation + resting-stop heatmaps for Hyperliquid BTC. The Hobby plan has 90 days of history, giving 35 BTC entries from 2026-09-20 → 12-16 (up from 29 on Dec 5; same level reposted within a week counted once; far-off cycle/DCA levels >12% away skipped).
- **No hindsight:** the map is from the last hour *before* price reached his level (walked back ≤72h from the post), so a cluster he swept is still on it.
- **Fuel** = what price ran through to reach him: short liqs + buy stops for a level above price, long liqs + sell stops below.
- **Score:** his level's fuel (±0.5% "at level", and the 1% before it, "run-in") ranked against every level on that side at a similar distance. 50 = chance.

| Group | n | At level | Run-in | Top-20% hits |
|---|---|---|---|---|
| All | 35 | 49p | 46p | 6 (7.0 by chance, p=0.73) |
| Longs | 19 | 55p | 51p | 5 |
| Shorts | 16 | 43p | 42p | 1 |
| Tagged liquidity_sweep | 18 | 49p | 47p | 3 |
| Breakouts / breakdowns | 9 | 40p | 35p | 1 |

**Read:**
- His entries are not placed on Hyperliquid liquidation or stop clusters more than random levels at the same distance.
- His "liquidity sweep" calls don't sit on liquidity, at least not liquidity visible on HL.

**One thread worth watching:** his Dec 15 sub-44k flip long (44.15k) joined his late-Nov/Dec bottom longs (58.7k, 58.9k, 52k, 51.7k) on an **88p at-level / 94p run-in** long-liq cluster. Across the 35-entry sample, entries on a top-20% cluster (at-level or run-in) went **TP1-first 5/9 (56%) with 0 stops**, vs **6/23 (26%) TP1-first and 2 stops** otherwise. The sample is still small (n=9), so re-check as more calls come in.

**Caveats:**
- HL is one venue. He may read aggregated (Binance/Bybit) heatmaps that this can't see.
- 35 entries is still a small sample.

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
