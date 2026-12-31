# Bot B: EMA 9/21 on daily candles, limit orders

Updated 2026-12-31 06:00 UTC. Paper money only: no real orders are ever sent. [← Both bots](../../REPORT.md)

**Rules:** Pre-registered candidate B1 (see CANDIDATES.md): EMA 9/21 crossover on daily candles; limit order 0.10% better than the next open (0.25% maker fee), or chase at that day's close (0.40% + 0.05%) if it doesn't fill; ⅓ of equity per coin; entries halt at a 25% drawdown.

**Status:** Running. Checks the market every 4 hours.

Started 2026-09-28 19:59 UTC with $10,000.00 of paper money. Go-live review on **2026-12-27**.

|  | Bot | Buy & hold (⅓ each, never sells) |
|---|---:|---:|
| Equity | $10,129.68 | $5,839.54 |
| Return | +1.30% | -41.60% |
| Max drawdown | -1.5% | -52.3% |

## Go-live bar

**Does not pass the go-live bar.** Keep it on paper or change the strategy. Do not fund it.

| Check | Needed | Now | |
|---|---|---|:-:|
| Days of paper trading | 90+ | 93.4 | ✅ |
| Closed trades | 4+ | 0 | ❌ |
| Net return after fees | above 0 | +1.3% | ✅ |
| Max drawdown | under 50% of buy & hold's (-52.3%) | -1.5% | ✅ |
| Backtest out-of-sample return ÷ drawdown beat buy & hold | yes | 0.82 vs 0.09 | ✅ |

## Open positions

| Coin | Quantity | Entry | Now | Value | Unrealised P&L | Opened (UTC) |
|---|---:|---:|---:|---:|---:|---|
| ETH-USD | 2.095925 | $1,586.42 | $1,652.26 | $3,463.01 | $129.68 | 2026-12-26 00:00 |

## Trades so far

0 closed · 0% won · profit factor 0.00 · average win $0.00 · average loss $0.00 · fees $8.31

| Time (UTC) | Coin | Action | Price | P&L | Reason |
|---|---|---|---:|---:|---|
| 2026-12-26 00:00 | ETH-USD | BUY | $1,586.42 |  | Bullish crossover: EMA9 crossed above EMA21; limit order filled (maker fee). EMA9 1528.02 vs EMA21 1527.69 at 2026-12-26T00:00:00Z close |

Full history: [`ledger.csv`](ledger.csv) · equity every tick: [`equity.csv`](equity.csv) · backtest: [CANDIDATES.md](../../backtest/CANDIDATES.md)
