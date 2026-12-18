# Hi, I'm Joshua Kolawole 👋

**Data analyst** — I turn messy operational data into decisions:
warehouse modelling, advanced SQL, customer analytics and predictive
models, with findings a manager can act on and methods I can defend.

- 🎓 MSc Information Systems, Pace University (Seidenberg School),
  Jan 2026 – May 2028 expected
- 🎓 BSc (Hons) Business Technology, University of the West of Scotland,
  2024 (Upper Second-Class Honours, 2:1)
- 💼 Previously: Junior Data Analyst / Technical Analyst, Neptune
  Microfinance Bank (2022) · Data Analyst Intern, Global Family Network
  (2023)
- 🛠️ SQL (PostgreSQL/MySQL/SQLite/DuckDB) · Python (pandas, NumPy,
  scikit-learn, matplotlib) · R/RStudio · Excel (PivotTables, XLOOKUP) ·
  Power BI (dashboards, DAX, star schemas)
- 🔗 LinkedIn: [linkedin.com/in/joshua2000](https://www.linkedin.com/in/joshua2000)
  · ✉️ kolajosh2000@gmail.com

## Featured projects

### ⭐ [Retail & Supply Chain Intelligence Platform](https://github.com/abayomi-joshua-creator/retail-supply-chain-intelligence)
End-to-end analytics on the **real** Olist Brazilian e-commerce dataset
(99,441 orders, 96,096 unique customers, 2016–2018; Kaggle, CC BY-NC-SA
4.0). SQLite star-schema warehouse, 10 business questions in advanced
SQL, adapted RFM/cohort analysis for a 97% one-time-buyer base, a
leakage-controlled late-delivery model (ROC-AUC 0.870, time-based test)
and a backtested demand forecast, delivered as an executive dashboard
with prioritised recommendations. Headline findings: dispatch delay
drives lateness (4.7% vs 28.3%), high-value one-time buyers drive 53.4%
of revenue, and the second-order window is 30 days.
*Python · SQL · SQLite · scikit-learn*

### ⭐ [NYC Congestion Pricing: Taxi & Rideshare Impact](https://github.com/abayomi-joshua-creator/nyc-congestion-pricing-taxi-rideshare)
DuckDB pipeline over **376M real NYC TLC taxi and Uber/Lyft trip
records** (32 monthly Parquet files, ~8.7 GB, aggregated out-of-core).
Same-month before/after comparison plus difference-in-differences
(CBD vs rest of city) for the January 2025 congestion toll, with a
38-zone CBD definition derived from the official TLC shapefile and
validated against the fee field. Headline findings: total CBD trips
flat (+0.5%) masking a provider reshuffle — Uber CBD trips −8.8%
(DiD −12.1%) as its average CBD fare rose $5.41 against a $1.50 toll,
yellow cab CBD trips +15.7%, and CBD speeds improved for all three
services. Zone choropleth map and HTML dashboard included.
*Python · DuckDB · SQL · Parquet*

### [Mobile Game Ad Monetisation A/B Test](https://github.com/abayomi-joshua-creator/mobile-game-ad-monetisation-ab-test)
Rewarded-ad placement experiment analysis: total revenue per user as the
decision metric, retention and payer-rate guardrails, Welch's t-test,
Mann–Whitney U and bootstrap confidence intervals, platform
segmentation, and a ship-with-monitoring recommendation.
*Python · SciPy · synthetic dataset, labelled as such*

### [E-Commerce RFM, Cohort & Channel Analysis](https://github.com/abayomi-joshua-creator/ecommerce-rfm-cohort-sql-analysis)
SQL-first customer analytics: RFM segmentation with NTILE quintiles,
monthly cohort retention, category profitability and channel LTV:CAC,
with the analysis logic in SQL and Python running queries and charts.
*SQL · Python · synthetic dataset, labelled as such*

## How I work

- Real data where possible, synthetic data always labelled — never
  presented as client or employer work.
- Definitions before dashboards: customer identity, late-delivery and
  revenue definitions are documented and reconciled to the cent.
- Models evaluated the way they would be used: leakage controls,
  time-based splits, backtests — and simple methods chosen when the
  evidence says they win.
