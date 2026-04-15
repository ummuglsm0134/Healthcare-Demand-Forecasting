# 🏥 Healthcare Demand Forecasting

Time series forecasting of **monthly patient visit volumes** across five care settings using SARIMA and Prophet. Accurate demand forecasts enable hospitals to optimize staffing, bed capacity, and resource allocation — reducing costs while improving patient outcomes.

📓 **[View Interactive Notebook →](https://ummuglsm0134.github.io/Healthcare-Demand-Forecasting/healthcare_forecasting_notebook.html)**

---

## Business Problem

Healthcare systems face unpredictable demand driven by seasonality (flu season, summer injuries), demographic shifts, and external shocks like pandemics. Without reliable forecasts, hospitals either overstaff (wasting budget) or understaff (hurting patient care).

This project answers:
- How many ED visits should we expect next January vs. next July?
- Is behavioral health demand growing fast enough to require capacity expansion?
- What's the uncertainty range around each forecast — and how should that affect staffing decisions?

---

## Care Settings Modeled

| Setting | Pattern | Model Used |
|---------|---------|------------|
| Emergency Department | Strong winter peak (flu season) | SARIMA |
| Primary Care | Stable with mild seasonality | SARIMA |
| Behavioral Health | Rising trend + semi-annual peaks | Prophet |
| Surgical Services | Summer & holiday dips | SARIMA |
| Urgent Care | Weather and flu correlated | Prophet |

---

## Approach

### 1 · Exploratory Analysis & Decomposition
- Augmented Dickey-Fuller test to check stationarity
- Seasonal decomposition (trend, seasonality, residual) to guide model selection
- Identified d=1 differencing needed for ED series; strong non-linear trend in behavioral health

### 2 · SARIMA — Emergency Department
- Model selected: `SARIMA(1,1,1)(1,1,0)[12]` via AIC minimization
- Captures annual flu cycle with 12-month seasonal period
- **Test MAPE: 7.4%** on 2023 holdout

### 3 · Prophet — Behavioral Health
- Handles non-linear upward trend (post-pandemic mental health demand surge)
- COVID impact modeled as external regressor (Apr–Jun 2020 visit drop)
- Automatic changepoint detection for trend shifts
- **Test MAPE: 9.2%** on 2023 holdout

### 4 · 12-Month Forward Forecast
- Retrained on full 2019–2023 dataset
- Generated 2024 forecasts with **95% confidence intervals**
- Translated forecast outputs into staffing and capacity recommendations

---

## Results

| Model | MAPE | RMSE | Best For |
|-------|------|------|---------|
| Naive seasonal baseline | 14.2% | 621 | Sanity check |
| SARIMA(1,1,1)(1,1,0)[12] | 7.4% | 318 | Stable seasonal series |
| Prophet | 9.2% | 401 | Trending series with changepoints |
| **Hybrid ensemble** | **8.3%** | **347** | **All care settings** |

**Key findings:**
- January ED forecast: 4,891 visits (+10% above summer trough) → signals need for ~18% more Q1 nursing staff
- Behavioral health growing +124 visits/month YoY → capacity expansion needed by 2026
- Confidence intervals are critical — point estimates alone are insufficient for capacity planning

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| Time series modeling | statsmodels (SARIMA), Prophet |
| Data processing | Python, pandas, numpy |
| Evaluation | scikit-learn (MAPE, RMSE) |
| Stationarity testing | Augmented Dickey-Fuller (ADF) |
| Decomposition | Additive seasonal decomposition |

---

## Repository Structure

```
├── healthcare_forecasting_notebook.html   # Interactive showcase notebook
└── README.md
```

---

## Relevance

This project directly applies to roles in:
- **Public health analytics** (state/county health departments, CDC-adjacent work)
- **Healthcare operations** (hospital systems, health tech)
- **Revenue cycle & utilization management** (AKASA, payer analytics)

---

## Author

**Lia Arslan** — Data Scientist  
[github.com/ummuglsm0134](https://github.com/ummuglsm0134) · [linkedin.com/in/uarslan](https://linkedin.com/in/uarslan)
