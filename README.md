Building automated trading systems is not just a programming problem. I am a Quantitative Developer with 8 years of active market experience, focused on turning trading logic into systematic, validated, and executable systems from research to live execution.

I work at the intersection of trading and software engineering: translating market ideas into explicit rules, developing research and backtesting workflows, testing strategies against data they were not developed on, and engineering the execution layer needed to operate them in live markets.

My approach is deliberately practical. A strategy is not considered robust simply because it produces an attractive backtest.

I focus on understanding how performance behaves when the assumptions change: out-of-sample testing, walk-forward validation, sensitivity analysis, realistic transaction costs, slippage, execution constraints, and risk management.

## Selected projects

| Project | What it shows |
|---|---|
| [quant-block](https://github.com/thedatawithjose/quant-block) | Guardrails for AI agents that write trading strategies: a causality check that catches look-ahead bias, a one-shot holdout and a fail-closed gate. In the demo, one leaky line turns a random walk into a fake +1,723% return; the harness rejects it. |
| [Mean_Reversion_OU](https://github.com/thedatawithjose/Mean_Reversion_OU) | Walk-forward Ornstein-Uhlenbeck mean-reversion backtest with no look-ahead, next-day fills and costs. Validated on simulated data: it finds the edge when mean reversion exists and does not invent one on random walks. |
| [inver-insular](https://github.com/thedatawithjose/inver-insular) | Portfolio risk analytics engine for a USD 10M long-only portfolio, built to a client brief with CI and hand-checked tests. Work in progress: data pipeline and quality reports done, risk engine next. |
| [edgar-sec-parser](https://github.com/thedatawithjose/edgar-sec-parser) | Ingestion of SEC fund filings (N-CSR): SGML and inline XBRL parsing, size-based processing tiers, table extraction and a retry queue, tested on SQLite and PostgreSQL. |
| [Financial-Data-Pipeline](https://github.com/thedatawithjose/Financial-Data-Pipeline) | ETL for crypto market data: download from Bybit, cleaning and validation, chronological train/test splits, Parquet with metadata, optional TimescaleDB. |
| [chartpy](https://github.com/thedatawithjose/chartpy) | Real-time charting platform with a Python scripting engine and Level 2 order book data. In active development. |

## What I work on

- **Systematic strategy development**: turning discretionary trading logic and research hypotheses into explicit, testable rules and automated strategies.
- **Quantitative research and backtesting**: research workflows that evaluate strategy behavior under realistic market and execution assumptions.
- **Validation and robustness**: out-of-sample testing, walk-forward analysis and sensitivity testing to separate potentially persistent behavior from results that depend on one sample or one set of assumptions.
- **Automated execution**: trading systems that translate validated strategy logic into reliable live execution.
- **Risk and capital protection**: position sizing, drawdown controls, execution safeguards and failure conditions built into the system.

My experience spans futures, FX, crypto, and equities, with a particular focus on the practical problems that appear when a trading idea has to move beyond a chart or spreadsheet and become a functioning system.

I am interested in working with proprietary trading firms, systematic trading teams, algorithmic trading groups, trading technology companies, and other market-focused teams where practical market knowledge and software engineering can create value.

The goal is straightforward: build trading systems that can be researched rigorously, tested honestly, and engineered to operate in the real world.

**[ajtradingsystems.com](https://ajtradingsystems.com)** · **[LinkedIn](https://www.linkedin.com/in/jacosta-ve/)**
