# algo-trading-for-code-revew
# 7PAM2033 Algorithmic Trading Project — Group 22

End-to-end algorithmic trading pipeline combining technical indicators and daily FinBERT news sentiment across 30 equities on a strict chronological split, paired with a transaction-cost-aware backtest and an Alpaca paper-trading runner.

> **Research & coursework prototype:** Built for MSc Data Science coursework (University of Hertfordshire). Not financial advice and not intended for live capital deployment without full risk, compliance, and execution audits.

## Overview

- **Universe:** 30 stocks (update the watchlist before running paper trading to remove any delisted tickers, e.g. `DISH` and `FCAU`).
- **Time split:** `2010–2017` train, `2018` validation, `2019–2020` test (chronological, with boundary leakage purging).
- **Sentiment:** Daily FinBERT sentiment extraction (benchmarked on Financial PhraseBank at 87.5% accuracy).
- **Models:** Baseline `M0` Logistic Regression (53.08% test accuracy) alongside validation-tuned hybrid / deep learning and boosting models.
- **Backtest & execution:** Strategy evaluated at 5 bps transaction costs (0.973 Sharpe, +4.12% return vs. -14.32% buy-and-hold in our reference run), plus an Alpaca paper-trading script with risk guardrails.

## Team & Responsibilities (Group 22)

| Member | Role |
| :--- | :--- |
| Mahesh Pingula | Team Leader |
| Mahesh Shivanna | Test Plan Manager |
| Kalyan | GitHub Manager |
| Mani Saketh | Code Review Manager |
| Nahkum | Deep Learning Lead |
| Mohammad Sikandar Bakhat | Boosting & Backtest Lead |

## Repository Structure

Exact file names may vary slightly as `week11` is finalised:

```text
.
├── data/                  # Raw/processed price & sentiment artifacts (keep large raw dumps out of git)
├── notebooks/             # Exploration, FinBERT benchmarking, and Colab runs
├── src/                   # Feature engineering, leakage-safe splits, training, backtest, Alpaca runner
├── outputs/               # Metrics tables, equity curves, and logs
└── README.md
