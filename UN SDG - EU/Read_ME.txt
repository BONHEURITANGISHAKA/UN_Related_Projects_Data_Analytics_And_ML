#Project Summary

Goal: Analyze and predict carbon intensity (KG_PER_CON_USD) across countries to support UN SDG 9 (Industry, Innovation, Infrastructure).

Data & Preprocessing:

-3800 rows, 6 columns; only Value had missing data (~5%).

-Constant columns (Goal, SeriesCode, Units) removed for modeling.

-Created time-series features: previous year’s value (Value_lag_1) and yearly change (Value_change).

#EDA Highlights:

-Carbon intensity generally decreases over time.

-Regional differences exist; some areas reduce faster than others.

-Outliers with high carbon intensity identified for targeted policy actions.

#Modeling:

-Random Forest Regressor trained on 3434 rows.

-Features: TimePeriod, GeoAreaCode_encoded, Value_lag_1, Value_change.

-Performance: R² = 0.9964, MAE = 0.0032, RMSE = 0.0126.

-Key predictors: Value_lag_1 (dominant) and Value_change. Time and region had minimal effect.

#Insights:

-Past values strongly predict future carbon intensity.

-Immediate reductions in carbon intensity can have lasting effects.

-Model helps policymakers track progress and plan SDG 9 strategies.