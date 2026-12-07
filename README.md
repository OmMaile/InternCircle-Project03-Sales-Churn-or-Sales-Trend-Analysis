# Project 03: Customer Churn & E-Commerce Sales Trend Analysis

**Internship Track:** Data Science & AI — InternCircle  
**Tools Used:** Python 3, Pandas, NumPy, Matplotlib, Seaborn, JupyterLab  
**Data Disclosure:** Simulated 2025 e-commerce order dataset (`3,500` orders, `364` customers) generated reproducibly via `numpy.random.default_rng(108)`.

---

## One-Page Executive Business Brief

### Context
We analyzed **3,500 e-commerce transactions** totaling **$599,078.57** across **364 active customers** during full-year 2025 to evaluate monthly seasonality, category revenue drivers, VIP customer concentration, and 90-day churn risk.

### Key Findings
- **Strong Q4 Seasonality & Q1 Slowdown:** Q4 generated **$213,889.56 (35.70% of annual revenue)**, peaking in **October ($77,175.60; +67.42% MoM)** and **December ($71,339.55)**. Conversely, **February ($31,308.55; -34.32% MoM)** and **March ($31,730.18)** were the slowest months.
- **Electronics Drives Revenue; Fashion Drives Order Volume:** **Electronics** led total revenue at **$282,961.80 (47.23% share; $301.99 AOV)**, while **Fashion** led transaction count (**1,083 orders**; **$131,966.35** revenue).
- **Pareto VIP Concentration:** The **top 10% of customers (37 buyers)** generated **$301,576.15 (50.34% of total revenue)**, and the **top 20% (73 buyers)** drove **$396,410.29 (66.17%)**.
- **20.60% Customer Churn Rate:** **75 out of 364 customers** placed zero orders during the final 90 days of 2025.

### Recommendations
1. **VIP Loyalty Program for Top 10% Spenders:** Protect the **37 VIP customers driving 50.34% ($301.6K)** of revenue with free expedited shipping, dedicated support, and early Q4 sale access.
2. **Q1 Cross-Category Bundle Campaign:** Offset the **-34.32% February drop ($31.3K)** by bundling high-frequency **Fashion** orders (1,083 orders) with high-margin **Electronics** accessories ($301.99 AOV).
3. **Automated 60-Day Win-Back Vouchers:** Trigger personalized discount offers at 60 days post-purchase to re-engage the **75 at-risk customers (20.60%)** before they churn at 90 days.

### Next Steps
1. Segment the 75 inactive customers by historical category preference (`Electronics` vs. `Fashion`) to optimize discount margins.
2. Monitor Q1 2026 repeat-order rates and monthly cohort retention following the VIP loyalty rollout.

---

## Visual Charts
![Monthly Revenue Trend](monthly_revenue_trend.png)
![Category Performance](category_performance_analysis.png)
![Customer Pareto Curve](customer_pareto_curve.png)
