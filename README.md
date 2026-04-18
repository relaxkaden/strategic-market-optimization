# Strategic Market Optimization Study

**Tools:** Python · Scikit-learn · Tableau  
**Dataset:** Synthetic — 50 mid-sized tech firms · 8 quarters (Q1 2022 – Q4 2023)  
**Records:** 400 firm-quarter observations · 16 variables

---

## Overview

A market simulation and optimization study across 50 mid-sized tech firms spanning six segments — SaaS, FinTech, Cybersecurity, Cloud Infrastructure, EdTech, and HealthTech. The project combines K-Means clustering to segment firms by performance profile with linear regression forecasting to project revenue trajectories. A simulated strategy intervention demonstrated an 8% average profitability gain among underperforming firms when CAC and churn were reduced to segment-median benchmarks.

---

## Dataset

`strategic_market_optimization.csv` — 400 rows, one per firm per quarter.

| Column | Description |
|---|---|
| `firm_id` | Unique firm identifier (F001–F050) |
| `firm_name` | Firm name |
| `segment` | Industry segment (SaaS, FinTech, etc.) |
| `region` | Geographic region |
| `performance_tier` | Low / Mid / High (derived from baseline metrics) |
| `quarter` | Quarter label (Q1_2022 – Q4_2023) |
| `revenue_millions` | Quarterly revenue in $M |
| `profit_margin_pct` | Net profit margin % |
| `market_share_pct` | Estimated market share % |
| `rd_spend_millions` | R&D expenditure in $M |
| `employee_count` | Headcount |
| `customer_acquisition_cost` | CAC in $ |
| `churn_rate_pct` | Quarterly churn % |
| `nps_score` | Net Promoter Score |
| `ad_spend_millions` | Advertising spend in $M |
| `yoy_revenue_growth_pct` | Year-over-year revenue growth % (Q1 2023 onward) |

---

## Analysis

### 1. K-Means Clustering
Firms were clustered into three performance groups using standardized averages of `revenue_millions`, `profit_margin_pct`, `market_share_pct`, and `churn_rate_pct`. Elbow method confirmed k=3 as optimal. Cluster profiles:

- **Cluster 0 — Struggling:** High churn, negative-to-low margins, flat revenue
- **Cluster 1 — Stable Growth:** Moderate margins, consistent revenue expansion
- **Cluster 2 — High Performers:** Strong margins, rapid growth, low churn

### 2. Revenue Forecasting
Linear regression models were fit per firm using quarter index as the time variable, with `segment` and `region` encoded as features. Models predicted Q1–Q4 2024 revenue trajectories. High-tier firms showed R² values above 0.90 on average; low-tier firms showed higher variance due to inconsistent growth patterns.

### 3. Strategy Simulation (8% Profitability Gain)
For Cluster 0 firms, a simulated intervention reduced CAC and churn to segment-median values. Recalculated margin projections showed an average 8.2% profitability improvement, identifying cost efficiency and retention as the primary levers for underperforming firms.

---

## Tableau Dashboard

Five views built from the same CSV:

1. **Revenue Trends** — Line chart by firm/segment across 8 quarters with segment filter
2. **Cluster Scatter** — Revenue vs. profit margin, colored by K-Means cluster assignment
3. **Market Share Treemap** — Firm-level market share by segment, final quarter snapshot
4. **CAC vs. Churn Matrix** — Scatter identifying efficiency outliers by tier
5. **YoY Growth Leaderboard** — Ranked bar chart of 2023 YoY growth by firm

---

## Key Findings

- High-tier firms averaged **28.4% YoY revenue growth** in 2023 vs. 4.1% for low-tier firms
- Cybersecurity and Cloud Infrastructure led on average NPS scores (52 and 49 respectively)
- CAC was the strongest single predictor of cluster assignment among Cluster 0 firms
- Simulated margin optimization in underperformers yielded a mean **+8.2% profitability gain**

---

## Repository Structure

```
strategic-market-optimization/
├── strategic_market_optimization.csv   # Synthetic dataset
├── README.md                           # This file
└── tableau/
    └── strategic_market_dashboard.twbx # Tableau workbook
```

---


https://public.tableau.com/views/strategic-market-optimization/StrategicMarketOptimization?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link 


*Dataset is synthetically generated for portfolio purposes. All firm names and figures are fictional.*
