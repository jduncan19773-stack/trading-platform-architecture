# Automated Trading-Research Platform — Architecture

*A solo-built, fully automated equity strategy-research platform. 15 concurrent paper-trading strategy instances, a no-lookahead backtesting engine, factor-ablation experimentation, and hands-off daily operation via GitHub Actions. Python, SQLite, Polygon/FMP market data.*

> **Note:** paper trading only — this is a research system for validating strategy logic before any capital is at risk. The code is private; this document describes the architecture and the engineering decisions behind it.

---

## Why I built it

Off-the-shelf backtesting tools make it easy to fool yourself: lookahead leaks, survivorship bias, and overfit parameters produce beautiful equity curves that evaporate live. I wanted a system where **the exact same strategy code runs in backtest and in live (paper) execution**, so a validated result means something.

## System overview

```
                    ┌──────────────────────────────────────────┐
                    │  GitHub Actions (cron, weekday mornings)  │
                    └────────────────┬─────────────────────────┘
                                     ▼
   market data ──▶ ┌────────────────────────────────────────────┐
  (Polygon, FMP)   │  15 strategy instances (sequential, rate-  │
                   │  limited) — each an isolated config +      │
                   │  SQLite portfolio, sharing one data cache  │
                   └────────────────┬───────────────────────────┘
                                    ▼
                   ┌────────────────────────────────────────────┐
                   │  Combined HTML report (cohort head-to-head │
                   │  charts) → email delivery → results        │
                   │  committed back to the repo (full audit    │
                   │  trail of every decision, every day)       │
                   └────────────────────────────────────────────┘
```

## Key design decisions

### 1. One strategy codebase, many instances
Each instance is a **config overlay** (universe, factor weights, risk knobs) applied to the same engine before import. Instances are true A/B cohorts: a control fleet, a low-churn fleet, and a "next-gen" fleet running the backtest-validated config across four different stock universes. New hypotheses deploy as new instances — never as edits to a running experiment.

### 2. The backtester replays the live bot — it isn't a separate model
The backtest loop calls the **unchanged** production signal/risk/portfolio code, swapping only the clock and the data source. The no-lookahead guarantee is a single date-slice (`data[data.index <= as_of]`) at the data layer, so every indicator downstream is as-of correct by construction. 52-week highs are computed from point-in-time price history rather than a vendor's trailing-from-today field (a real leak I found and removed).

### 3. Honest-limitations mode
Fundamentals and news aren't point-in-time in most data feeds. Rather than silently backtest with biased data, the engine has explicit modes — `technical_only` (default), `fundamentals_approx` (loudly flagged as forward-biased) — and every report banner states which mode produced it.

### 4. Factor ablation over intuition
The scoring model had 12 factors. Instead of tuning weights by feel, I ran ablation sweeps (each factor neutralized in turn, then "keep-only" combinations). Result: a 3-factor trend subset (momentum + 52-week-zone + relative strength) beat the full 12-factor model by ~16 points over the test window — and adding a 200-day-MA market-regime filter beat the S&P benchmark with the lowest drawdown and best Sharpe of any config. That config is what the next-gen fleet now runs live.

### 5. Fail loud, degrade honest
Market-data APIs fail in quiet ways (quota exhaustion returning empty fundamentals, stale quotes on weekends). The system treats silent degradation as the top operational risk: minimum-coverage alerts when fundamentals fall below threshold, a freshness guard that refuses to trade on stale data, retry-with-backoff on every instance run, and a watchdog + daily email so a broken run is noticed the same morning.

### 6. Full reproducibility
Every run commits its databases and reports to git. Any day's decision by any instance can be reconstructed: what data it saw, what it scored, what it bought and why.

## Results discipline

The platform reports per-instance and per-cohort: return, max drawdown, Sharpe, win rate, expectancy, churn rate, and exit-reason P&L attribution (how much each stop type costs). A 10-day rollup generates data-driven improvement suggestions. Early live results are treated as noise until sample size justifies conclusions — the point of running 15 instances is to learn faster without fooling myself.

## Stack

Python · pandas · SQLite · Polygon.io + FMP market data · matplotlib (report charts) · GitHub Actions (cron orchestration, CI) · SMTP report delivery

---

*Jonathan Duncan — [LinkedIn](https://www.linkedin.com/in/jonathan-duncan-a2b2a910)*
