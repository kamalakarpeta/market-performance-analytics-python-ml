# Market Performance Analytics (Python + ML)

> Market-trend and asset-performance analytics to support investment decisions · **~2016** · Python data science

**Role:** Data & AI Platform Architect (early career — Data Scientist / Analyst)
**Type:** Portfolio case study — architecture & approach are representative; production code is proprietary.

---

## Context

Portfolio managers needed a clearer, faster read on market trends and relative asset-class performance to inform allocation decisions. The raw material — historical and near-real-time market data from Morningstar, Bloomberg, FactSet, LIM and LANA — was abundant but under-exploited.

This project (**circa 2016**) built an analytics workflow that cleaned and explored that data, forecast forward trends, and surfaced signals through interactive dashboards. It marks the **data science** stage of my journey: I moved beyond pure ETL into statistics, time-series forecasting and machine learning — still firmly in the Python ecosystem, before the cloud/lakehouse era.

## Architecture

```mermaid
flowchart LR
  SRC[Market data sources<br/>Morningstar · Bloomberg · FactSet · LIM · LANA] --> ACQ[Acquisition<br/>APIs + web scraping]
  ACQ --> CLEAN[Cleaning &<br/>standardization]
  CLEAN --> EDA[Exploratory<br/>Data Analysis]
  EDA --> FE[Feature<br/>engineering]
  FE --> TS[Time-series models<br/>ARIMA · LSTM]
  FE --> ML[ML models<br/>Random Forest · XGBoost]
  TS --> DASH[Interactive<br/>dashboards]
  ML --> DASH
```

## Tech stack

- **Languages:** Python, SQL
- **Data wrangling:** pandas, NumPy
- **Statistics / forecasting:** ARIMA, hypothesis testing, correlation analysis
- **Machine learning:** scikit-learn (Random Forest), XGBoost; LSTM for sequence forecasting
- **Visualization:** Matplotlib / Seaborn, interactive dashboards
- **Ingestion:** vendor APIs, web scraping

## Data model & architecture

- **Tidy, analysis-ready frames** — heterogeneous vendor feeds conformed into consistent time-indexed panels (entity × date × metric).
- **Feature store (lightweight)** — engineered features (returns, rolling stats, momentum, macro indicators) materialized for reuse across models.
- **Train / validation / backtest split** — temporal splits to respect time ordering and avoid look-ahead leakage.

## Key design decisions

- **EDA before modeling** — deliberate exploratory analysis to understand regimes and distributions, so model choice was evidence-driven rather than reflexive.
- **Classical + ML side by side** — ARIMA for interpretable baselines, LSTM/boosted trees where non-linearity paid off; compared honestly on the same backtest.
- **Leakage-aware validation** — strictly temporal splits and backtests, because random k-fold would have flattered the forecasts.
- **Decisions, not dashboards** — every visual tied to an allocation/risk question a PM actually asks.

## Outcome & impact

- Gave portfolio managers **data-driven** trend and performance insight in place of intuition-heavy reviews.
- Surfaced **risks and opportunities** earlier through forecasting and anomaly-aware analysis.
- Informed **allocation decisions** with quantified signals and clear visual communication.
- Built the modeling and feature-engineering muscle that later underpinned ML/MLOps and GenAI work.

## Where this sits in my journey

Part of my **Data & AI Platform Architect** portfolio — the **~2016 Data Science** stage.

⏮ prev: [structured-finance-pricing-pipeline-python-sql](https://github.com/kamalakarpeta/structured-finance-pricing-pipeline-python-sql) · ⏭ next: [predictive-error-rca-ml-nlp](https://github.com/kamalakarpeta/predictive-error-rca-ml-nlp)
Full journey: https://kamalakarpeta.github.io

## Contact

LinkedIn: https://www.linkedin.com/in/kamalakarpeta/
