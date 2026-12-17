# Astronomer Study

An empirical audit of copying [@astronomer_zero](https://x.com/astronomer_zero)'s public X/Twitter trade posts from **May 2021 through December 16, 2026** (12,832 archived posts, 2,548 originals across 904 quote chains, 356 extracted trade records, 268 deduplicated unique campaigns, 212 scored against OKX 15m BTC/ETH and Hyperliquid alt candles).

## Live Interactive Dashboard

- **[Interactive Study Dashboard](https://0xroshii.github.io/astronomer-dashboard/)** ([repo](https://github.com/0xroshii/astronomer-dashboard)) — TradingView Lightweight Charts (Apache 2.0) candlestick explorer with every scored call, entry-to-post lag histogram, setup scorecard, and sweep/liquidity tests.

## Documents

- **[astronomer-copy-trading-summary.md](./astronomer-copy-trading-summary.md)** — Executive summary answering whether copying his posts after publication has an executable edge.
- **[astronomer-study.md](./astronomer-study.md)** — Full v2 audit-hardened study with methodology, matched-pair stated vs. follower results, setup breakdown, trade shape, December 2026 update, and mechanical sweep & Hyperliquid liquidity heatmap tests.

## Key Takeaway (Matched Stop-Bearing Campaigns, Zero-Lookahead Follower)

| Metric | Stated-entry simulation | Post-time follower simulation |
|---|---:|---:|
| Unique campaigns avg single-TP return (matched n=37) | **+0.64R** (median −1.00R) | **+0.19R** (median −1.00R) |
| Unique campaigns executed-only (matched n=34) | **+0.55R** | **+0.06R** |
| Raw all-records sensitivity incl. recaps (matched n=53) | +1.82R (median +0.41R) | +0.28R (median +0.11R) |
| Median planned TP1 risk:reward (unique, n=28) | **3.50R** | **2.21R** |
| BTC long / BTC short (unique, n=27 / n=8 with stop) | +0.83R / +0.04R | +0.30R / +0.04R |

Using the last completed 15m candle close strictly before publication (zero lookahead), the median unique executed BTC post arrived **+0.34%** in his favor (**31.4%** more than **1%** in profit; **+0.50%** median / **39.0%** >1% across all 205 raw records). Before reaction latency, fees, slippage, or funding, the available public-post evidence does not establish a reliable executable copying edge.

---

*Research from public statements, not an exchange-verified ledger and not financial advice. No live trade authorization or recommendation is implied.*
