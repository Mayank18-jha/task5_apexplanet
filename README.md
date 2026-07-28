# Superstore Sales Analytics — Final Deliverables

Analysis of the Sample Superstore dataset (9,994 order lines / 5,009 orders, 2015–2018),
covering dashboarding, statistical testing, time series, customer segmentation, and a
predictive loss-classification model.

## Files in this package

| File | Description |
|---|---|
| `Superstore_Sales_Report.pdf` | 2-page executive report: key findings, dashboard screenshot, top 5 insights, and 3 business recommendations. |
| `Task4_Advanced_Analytics.ipynb` | Final analysis notebook — descriptive statistics, hypothesis testing, confidence intervals, time series decomposition, K-means customer segmentation, and a logistic regression model predicting order-level losses. |

## Headline numbers

- **Total sales:** $2.30M | **Total profit:** $286.4K | **Overall margin:** 12.5% | **Orders:** 5,009
- **Discounted orders average a loss** (−$6.66) vs. **+$66.90** for full-price orders (Welch's t-test, p < 0.001)
- **Central region loss rate: 31.9%** vs. **West: 9.9%** (chi-square, p < 0.001)
- **95% CI for true mean profit margin:** 11.1%–12.9%
- **Loss-prediction model accuracy:** 94.3% (precision 96.4%, recall 72.2%); discount depth is the dominant driver

## How to reproduce

1. Open `Task4_Advanced_Analytics.ipynb` in Jupyter.
2. Requires: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`.
3. Run all cells top to bottom — each analysis section includes inline "business implication" commentary.

## Recommendations at a glance

1. **Cap and govern discounts** — introduce an approval threshold (~15–20%) to stop discount-driven losses.
2. **Fix Furniture economics** — Tables and Bookcases are net-negative company-wide; re-price or shift promo spend to higher-margin sub-categories (Copiers, Phones, Accessories, Paper).
3. **Replicate the West region's practices in Central** — audit pricing/discount authorization and logistics where Central's loss rate is 3x West's.
