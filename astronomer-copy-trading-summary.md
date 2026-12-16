# Does copying @astronomer_zero's posts have an edge?

**Bottom line:** Our historical study found a large gap between his stated entry and the price a follower could get when the post appeared. It does **not** establish a reliable, executable profit for someone reacting to his feed, especially in choppy markets. This is not a claim that he cannot trade. It is a claim about *copying after publication*.

## What we measured

We archived 12,444 posts from May 2021 through December 4, 2026. The extraction grouped originals and self-quote updates into 873 chains and identified 338 trade calls. Of those, 276 had sufficient market data to score. We compared his stated entry with an idealized follower entry at the 15-minute candle price at the time of the first post, then walked up to 30 days of OKX BTC/ETH candles (and Hyperliquid candles for some alts). The R-multiple averages below apply only to calls with usable stop and target data, not all 276 calls.

| Metric | Stated-entry simulation | Post-time follower simulation |
|---|---:|---:|
| Average single-target return, all scored calls with usable risk | +1.75R (56 with stop) | +0.16R (58 with stop) |
| BTC long | +1.33R | +0.36R |
| BTC short | +2.01R | -0.22R |
| 2024 follower subset | — | -0.59R |
| 2025 follower subset | — | +0.37R |
| 2026 follower subset | — | +0.45R |

For BTC, the median post appeared after price had already moved **0.7% in his favor**, and **40%** of posts came when it was more than **1%** favorable. That is the core problem: his good entry isn't the entry the reader gets. A series of late entries, reversals and repeat flips can churn a follower even if some of his own trades work.

**Clarification on execution drag:** We did **not** establish that every entry and exit costs a follower 1–2%, or that a 4–5% trade reliably leaves exactly 1%. The measured entry-side gap is 0.7% median for BTC; exits were not modeled as a uniform 1–2% delay. The paper's 132/144 exit-price verification means those prices traded in the candle window, **not** that a follower could have exited there.

## Why the score is not a promised return

The follower simulation assumes you see and understand the post at publication time and receive an approximate candle price. It does **not** charge real reaction latency, spread, slippage, trading fees, funding, leverage/liquidation risk, or interpretation mistakes. Many posts lacked complete risk parameters; the R sample is small and extracted from public posts, not an independently verified exchange ledger. Trade updates are selective: he posted far more partial wins than stopped trades. The historical score therefore is not a validated live copy-trading strategy.

A separate test of a mechanical BTC sweep strategy found no out-of-sample edge: its best training configuration returned **-0.06R** out of sample, versus **+0.02R** for matched random entries. His level selections were no better than chance against simple prior highs/lows and pivots. A 29-entry Hyperliquid liquidity-map test also found no placement edge; a coarser 35-entry Bybit prior-day liquidation check showed no edge after removing same-day lookahead. These tests do not prove *all* discretionary methods fail. They do warn against treating the public posts or the story about liquidity as a plug-and-play signal.

**Practical read:** Use his posts as one opinion or a way to learn what levels someone is watching. Don't enter, reverse, or size up solely because he posted. If a setup isn't independently defined with your own entry, invalidation, risk budget, and a way to test it after costs, skipping the flip-flop is a legitimate trade decision.

## Sources and audit trail

- Full study: [astronomer-study.md](./astronomer-study.md) (December 4–5, 2026).
- Raw scorecards & scripts: archived separately (`scorecard.txt`, `scorecard_follower.txt`, `x_score.py`, and the extracted post archive are not published in this repository).

*Research, not financial advice. No live trade authorization or recommendation is implied.*
