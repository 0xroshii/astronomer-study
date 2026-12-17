# Does copying @astronomer_zero's posts have an edge?

**Bottom line:** Our historical study found a large gap between his stated entry and the price a follower could get when the post appeared. It does **not** establish a reliable, executable profit for someone reacting to his feed, especially in choppy markets. This is not a claim that he cannot trade. It is a claim about *copying after publication*.

## What we measured

We archived 12,832 posts from May 2021 through December 16, 2026 (through 2026-12-17 05:14 UTC). The extraction grouped 2,548 originals and self-quote updates into 904 chains and identified 355 trade calls. Of those, 289 had sufficient market data to score (30 plans never filled, 17 lacked an entry, 9 predated candle history, and 10 were on unscored assets). We compared his stated entry with an idealized follower entry at the 15-minute candle price at the time of the first post, then walked up to 30 days of OKX BTC/ETH candles (and Hyperliquid/OKX candles for alts). The R-multiple averages below apply only to calls with usable stop and target data, not all 289 calls.

| Metric | Stated-entry simulation | Post-time follower simulation |
|---|---:|---:|
| Average single-target return, all scored calls with usable risk | +1.73R (58 with stop) | +0.19R (60 with stop) |
| Average thirds-ladder return (BE after TP1) | +2.07R | +0.06R |
| Median planned TP1 risk:reward | 3.7R (IQR 2.0–6.1R, n=47) | 1.6R (IQR 0.6–2.4R, n=45) |
| BTC long (n=178) | +1.33R | +0.37R |
| BTC short (n=81) | +1.95R | -0.13R |
| 2024 follower subset (n=62) | — | -0.59R |
| 2025 follower subset (n=72) | — | +0.37R |
| 2026 follower subset (n=151) | — | +0.48R |

For BTC, the median post appeared after price had already moved **0.71% in his favor**, and **41%** of posts came when it was more than **1%** favorable. That is the core problem: his good entry isn't the entry the reader gets. That entry delay alone compresses the median planned first-target risk:reward from **3.7R** at his stated level down to **1.6R** at post time (while widening the median stop distance from **2.9%** to **4.4%**). A series of late entries, reversals and repeat flips can churn a follower even if some of his own trades work.

**Clarification on execution drag:** We did **not** establish that every entry and exit costs a follower 1–2%, or that a 4–5% trade reliably leaves exactly 1%. The measured entry-side gap is 0.71% median for BTC; exits were not modeled as a uniform 1–2% delay. The paper's 137/149 exit-price verification means those prices traded in the candle window, **not** that a follower could have exited there.

## Why the score is not a promised return

The follower simulation assumes you see and understand the post at publication time and receive an approximate candle price. It does **not** charge real reaction latency, spread, slippage, trading fees, funding, leverage/liquidation risk, or interpretation mistakes. Many posts lacked complete risk parameters — notably, **0 of 17** new calls posted December 4–16 stated a stop in text (only 2 carried a drawn position-tool stop on the opening chart) — so the R sample remains small and extracted from public posts, not an independently verified exchange ledger. Trade updates are selective: he posted far more partial wins than stopped trades (207 partials vs 17 stopped events; 92% stated-win rate across 98 calls with stated exits). The historical score therefore is not a validated live copy-trading strategy.

A separate test of a mechanical BTC sweep strategy (refreshed through December 16, 2026) found no out-of-sample edge: its best training configuration returned **-0.07R** out of sample, versus **-0.10R** for matched random entries, and his level selections were no better than chance against simple prior highs/lows and pivots. An expanded 35-entry Hyperliquid liquidity-map test (September 20 – December 16, 2026) also found no overall placement edge (49th percentile at-level, 46th percentile run-in); a coarser 35-entry Bybit prior-day liquidation check (December 5, 2026) showed no edge after removing same-day lookahead. These tests do not prove *all* discretionary methods fail. They do warn against treating the public posts or the story about liquidity as a plug-and-play signal.

**Practical read:** Use his posts as one opinion or a way to learn what levels someone is watching. Don't enter, reverse, or size up solely because he posted. If a setup isn't independently defined with your own entry, invalidation, risk budget, and a way to test it after costs, skipping the flip-flop is a legitimate trade decision.

## Sources and audit trail

- Full study: [astronomer-study.md](./astronomer-study.md) (originally December 4–5, 2026; updated December 16, 2026).
- Raw scorecards & scripts: archived separately (`scorecard.txt`, `scorecard_follower.txt`, `x_score.py`, and the extracted post archive are not published in this repository).

*Research, not financial advice. No live trade authorization or recommendation is implied.*
