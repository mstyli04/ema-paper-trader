# Paper trading: two bots

Updated 2026-12-27 15:15 UTC. Paper money only. Each bot started with $10,000 and is compared with simply buying the same three coins and holding.

| Bot | Started | Equity | Return | Buy & hold | Max drawdown | Closed trades | Status | Go-live bar |
|---|---|---:|---:|---:|---:|---:|---|---|
| [Bot A: EMA 9/21 on 4-hour candles](bots/ema-4h/REPORT.md) | 2026-09-28 | $8,409.48 | **-15.91%** | -43.20% | -15.9% | 18 | halted | ❌ fails (review 2026-10-28) |
| [Bot B: EMA 9/21 on daily candles, limit orders](bots/ema-daily/REPORT.md) | 2026-09-28 | $10,005.14 | **+0.05%** | -43.19% | -0.3% | 0 | running | ⏳ too early (review 2026-12-27) |

Why there are two: Bot A copies the strategy from the guide. Its backtest lost money after realistic fees ([backtest](backtest/BACKTEST.md)). Bot B is the winner of three improvements that were [written down before testing](CANDIDATES.md) ([results](backtest/CANDIDATES.md)).
