# Retail Sales Forecasting using XGBoost

# Problem Statement
Forecast daily store sales to improve inventory planning and promotional strategies.

# Business Impact
Reduced forecasting error by ~70% compared to baseline, improving demand planning accuracy.

# Dataset
Rossmann Sales dataset with historical sales, promotions

# Approach
1. Hypothesis-driven EDA  
2. Feature engineering (lag, rolling, seasonal)  
3. Baseline model (naive forecast)  
4. XGBoost model  
5. Error analysis & improvement  
6. Time-series cross-validation  

# Results
- Baseline MAE: ~3000  
- XGBoost MAE: ~860  
- Improvement: ~70%

# Key Insights
- Weekly seasonality strongly impacts sales  
- Promotions significantly boost demand  
- Rolling features outperform simple lag features  

# Deployment
- Model saved using joblib  
- Predictions stored for dashboard use  
- Designed a Streamlit dashboard for visualization  

