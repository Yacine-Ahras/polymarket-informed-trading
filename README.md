# Informed Trading on Polymarket

Detection, validation and the limits of copy-trading, using the complete on-chain trade history of Polymarket (November 2022 to October 2026, 1.27 billion trades).

**Full write-up:** [docs/Polymarket_Informed_Trading_AHRAS.pdf](docs/Polymarket_Informed_Trading_AHRAS.pdf)

## Questions

1. Do wallets with an insider-like profile earn abnormal returns before secret information becomes public?
2. Can a trader exploit them by copying such wallets in real time?

## Key results

**Part I: informed trading exists.** On 37 events with a secret decision and an identifiable announcement time (military strikes, the capture of Maduro, the 2025 Nobel Peace Prize, nominations, awards), the top 1% of wallets ranked by a behavioural suspicion score beat their entry prices by 8.5 percentage points more than other wallets on the same events (one-sided p = 0.06). The same score selects losing wallets on central bank decisions and sports matches. The effect is concentrated in geopolitical events.

![Excess of suspect wallets by cohort](docs/figures/excess_by_cohort.png)

**Part II: it cannot be exploited with simple rules.**

The strategy is copy-trading: when a bet looks informed, a follower places the same bet. A **rule** is a filter that decides which bets to copy, using only information available when the bet is placed: the age of the wallet, how many markets it has traded before, the stake, the price paid and the bet's share of 24 h volume. For example, "copy any bet of at least $10,000 made by a wallet with no prior market, at a price of 0.25 or less". In every backtest the follower enters 60 seconds after the signal at the next market price, stakes $100, takes one position per market and holds it until resolution.

| Backtest | What is tested | Out-of-sample result |
|---|---|---|
| 1. Simple split | 243 rules (3 values for each of the 5 filters). The best rule on 2024-2025 is frozen and applied to 2026. | +208% on only 7 positions, driven by two events |
| 2. Walk-forward | 324 rules. The best rule is chosen on past data only, then tested on the next year: train 2024, test 2025, then train 2024-2025, test 2026. | -34.9% per position, p = 0.93. No rule profitable in 2025 |
| 3. Large bets only | Stake fixed at $10,000 or more, any wallet age. Only 2 filters vary (prior markets, price paid), so 9 rules and little room for overfitting. | +0.6%, p = 0.51. 0 of 9 rules profitable in 2025, 9 of 9 in 2026 |
| 4. Pre-specified | One rule fixed in advance, nothing calibrated: copy any bet of $10,000 or more placed within 48 h of the market's scheduled end date. | Excess -0.006. The +20.5% return comes from a single bet |

The figure below details backtest 3. Each pair of bars is one of the 9 rules (maximum prior markets of the wallet / maximum entry price) and shows its return per position when tested on 2025 (grey) and on 2026 (black). Every rule loses in 2025 and wins in 2026: the result depends on the year, not on the rule.

![Test returns of the nine rules](docs/figures/rules_2025_vs_2026.png)

**Why:** strategy returns are driven by a common factor. Bets on unlikely outcomes beat their prices for every type of wallet in 2024 and 2026, and lose for every type in 2025. Early 2026 concentrated a wave of geopolitical surprises (capture of Maduro, war with Iran). The strategy has beta to surprises, but no demonstrated alpha.

![Excess of bets on unlikely outcomes by year and wallet age](docs/figures/longshots_by_year.png)

## Data

The raw data are **not included** in this repository (about 60 GB). They come from the open dataset [SII-WANGZJ/Polymarket_data](https://huggingface.co/datasets/SII-WANGZJ/Polymarket_data) on Hugging Face (Wang et al., 2026), which reconstructs every Polymarket trade from `OrderFilled` events on the Polygon blockchain. Three files are used:

| File | Rows | Content |
|---|---|---|
| `markets.parquet` | 4.0 million | market metadata, outcomes and resolution prices |
| `trades.parquet` | 1.27 billion | every fill, with maker and taker |
| `users.parquet` | 2.03 billion | one row per side of each trade, from the wallet's point of view |

`src/00_download_data.py` downloads them. All processing is done with DuckDB directly on the Parquet files, so nothing has to fit in memory.

**Event annotation.** Part I relies on a manually annotated list of events (status, announcement time, source), stored as `data/events_annotated.xlsx`. It is built from the candidates exported by step 05, then completed by hand and with step 06b. Part II does not need it.

## Method

**Part I: ex post event study (steps 06 to 09b).** Events are split into three cohorts: treatment (secret decisions), control (central bank decisions, public information) and placebo (sports). For each wallet and event, trades placed in the 30 days before the announcement are scored on six criteria known at the time of the bet: wallet age, prior markets, timing, stake, price paid and taker share, each ranked within the event. Outcomes are used only for evaluation, through the excess of each bet (1 minus the price if it wins, minus the price if it loses), with an event-level bootstrap.

**Part II: real-time backtests (steps 10 to 12).** The universe contains every resolved market in the selected categories, whatever its outcome, to avoid selection bias. Each trade is described only with information available at its timestamp. A follower enters at the first trade at least 60 seconds after the signal, stakes $100, takes one position per market and holds it until resolution.

## Repository structure

| Step | Script | Purpose |
|---|---|---|
| Data | `00_download_data.py` | Download the Parquet files |
| | `01_setup_database.py` | Create DuckDB views |
| | `02_explore_data.py`, `03_check_gaps.py`, `04_check_join.py` | Coverage and quality checks |
| | `05_select_markets.py` | Keyword selection of candidate events |
| Part I | `06_extract_event_trades.py` | Trades around each announcement |
| | `06b_detect_price_jumps.py` | Date information from price jumps |
| | `07_wallet_features.py` | Wallet profiles |
| | `08_suspicion_score.py`, `08b_suspicion_score_v2.py` | Suspicion score, versions 1 and 2 |
| | `09_validation.py`, `09b_excess_returns.py` | Bootstrap, excess and calibration |
| Part II | `10_build_universe.py` | Real-time universe and signal candidates |
| | `11_backtest_simple.py` | Single train/test split |
| | `11b_backtest_walk_forward.py` | Walk-forward backtest |
| | `11c_backtest_large_bets.py` | Simplified rule on large bets |
| | `11d_backtest_late_large_bets.py` | Pre-specified rule, no calibration |
| | `12_diagnostic_2025_2026.py` | Platform growth vs common factor |
| Shared | `config.py`, `backtest_utils.py`, `run_pipeline.py` | Paths, helpers, runner |
| Tools | `tools/search_markets.py`, `tools/convert_event_file.py` | Market search, event file conversion |

## How to reproduce

Python 3.11 or later. About 60 GB of free disk space. Paths are set in `src/config.py` (data stored outside the repository by default).

```bash
pip install -r requirements.txt
python src/00_download_data.py           # once, about 55 GB
python src/01_setup_database.py
python src/05_select_markets.py          # candidate events to annotate
python src/run_pipeline.py part1         # event study (needs data/events_annotated.xlsx)
python src/run_pipeline.py part2         # real-time backtests
```

Part I takes about 1.5 hours and Part II a few minutes on a laptop.

## Limitations

- Event selection and part of the announcement times are manual or inferred from prices; Part I has 37 events.
- Several backtests were run on the same period; the pre-specified rule (11d) carries the most weight.
- Wallet age is measured from the first Polymarket trade, not from the creation of the address; fees and the follower's price impact are ignored.

## Author

Yacine AHRAS, Magistère Banque Finance Assurance, Université Paris-Dauphine-PSL.

This project is for research purposes only and does not constitute investment advice.