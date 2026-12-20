# Bot A: EMA 9/21 on 4-hour candles

Updated 2026-12-20 23:21 UTC. Paper money only: no real orders are ever sent. [← Both bots](../../REPORT.md)

**Rules:** EMA 9/21 crossover on 4-hour candles; market orders at the next open (0.40% fee + 0.05% slippage); ⅓ of equity per coin; entries halt at a 15% drawdown.

**Status:** Entries halted: equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z. Exits still run. Needs a human review.

Started 2026-09-28 19:36 UTC with $10,000.00 of paper money. Go-live review on **2026-10-28**.

|  | Bot | Buy & hold (⅓ each, never sells) |
|---|---:|---:|
| Equity | $8,409.48 | $5,432.06 |
| Return | -15.91% | -45.68% |
| Max drawdown | -15.9% | -53.3% |

## Go-live bar

**Does not pass the go-live bar.** Keep it on paper or change the strategy. Do not fund it.

| Check | Needed | Now | |
|---|---|---|:-:|
| Days of paper trading | 30+ | 83.2 | ✅ |
| Closed trades | 15+ | 18 | ✅ |
| Net return after fees | above 0 | -15.9% | ❌ |
| Beats buy & hold | yes | -15.9% vs -45.7% | ✅ |
| Max drawdown | under 15%, never halted | -15.9% | ❌ |
| Backtest out-of-sample beat buy & hold | yes | -58.7% vs -35.7% | ❌ |

## Open positions

None. All cash.

## Trades so far

18 closed · 0% won · profit factor 0.00 · average win $0.00 · average loss $88.36 · fees $439.55

| Time (UTC) | Coin | Action | Price | P&L | Reason |
|---|---|---|---:|---:|---|
| 2026-12-19 04:00 | BTC-USD | SKIP | $46,893.83 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 45550.62 vs EMA21 45380.66 at 2026-12-19T04:00:00Z close |
| 2026-12-18 20:00 | SOL-USD | SKIP | $57.61 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 56.23 vs EMA21 56.12 at 2026-12-18T20:00:00Z close |
| 2026-12-17 20:00 | SOL-USD | SKIP | $57.66 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 56.20 vs EMA21 56.12 at 2026-12-17T20:00:00Z close |
| 2026-12-17 20:00 | ETH-USD | SKIP | $1,487.10 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 1422.48 vs EMA21 1414.51 at 2026-12-17T20:00:00Z close |
| 2026-12-13 04:00 | BTC-USD | SKIP | $47,941.57 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 47607.85 vs EMA21 47590.72 at 2026-12-13T04:00:00Z close |
| 2026-12-12 16:00 | ETH-USD | SKIP | $1,471.31 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 1458.39 vs EMA21 1457.72 at 2026-12-12T16:00:00Z close |
| 2026-12-09 20:00 | SOL-USD | SKIP | $61.61 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 60.79 vs EMA21 60.75 at 2026-12-09T20:00:00Z close |
| 2026-12-09 16:00 | ETH-USD | SKIP | $1,526.26 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 1454.28 vs EMA21 1452.38 at 2026-12-09T16:00:00Z close |
| 2026-12-09 12:00 | BTC-USD | SKIP | $48,148.76 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 47688.40 vs EMA21 47636.23 at 2026-12-09T12:00:00Z close |
| 2026-12-01 08:00 | ETH-USD | SKIP | $1,702.33 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 1669.12 vs EMA21 1665.55 at 2026-12-01T08:00:00Z close |
| 2026-12-01 08:00 | BTC-USD | SKIP | $60,624.63 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 59749.51 vs EMA21 59745.35 at 2026-12-01T08:00:00Z close |
| 2026-12-01 00:00 | SOL-USD | SKIP | $72.48 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 71.31 vs EMA21 71.22 at 2026-12-01T00:00:00Z close |
| 2026-11-29 20:00 | SOL-USD | SKIP | $72.20 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 71.25 vs EMA21 71.13 at 2026-11-29T20:00:00Z close |
| 2026-11-27 04:00 | ETH-USD | SKIP | $1,726.36 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 1695.66 vs EMA21 1691.85 at 2026-11-27T04:00:00Z close |
| 2026-11-26 20:00 | BTC-USD | SKIP | $60,641.82 |  | Bullish crossover skipped: entries halted (equity $8422.44 fell more than 15% below its $10000.00 peak on 2026-10-29T04:00:00Z). EMA9 60262.97 vs EMA21 60214.62 at 2026-11-26T20:00:00Z close |

Full history: [`ledger.csv`](ledger.csv) · equity every tick: [`equity.csv`](equity.csv) · backtest: [BACKTEST.md](../../backtest/BACKTEST.md)
