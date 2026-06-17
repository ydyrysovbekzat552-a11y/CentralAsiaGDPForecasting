Central Asia GDP Growth Forecasting

Project Overview

This project analyzes and forecasts GDP growth in Central Asian economies using macroeconomic indicators from the World Bank Open Data API.

The objective is to compare a traditional time-series forecasting approach (ARIMA) with a machine learning model (XGBoost) and evaluate whether additional economic indicators improve forecasting accuracy.

Countries included:

* Kyrgyz Republic
* Kazakhstan
* Uzbekistan
* Tajikistan
* Mongolia
* China
* Russian Federation

⸻

Research Question

Can machine learning models that incorporate macroeconomic indicators outperform traditional ARIMA models in forecasting GDP growth?

⸻

Data Source

World Bank Open Data API

Indicators used:

Indicator	Description
GDP Growth	Annual GDP growth (%)
Inflation	Consumer price inflation (%)
Exports (% GDP)	Exports of goods and services as a percentage of GDP
Imports (% GDP)	Imports of goods and services as a percentage of GDP
Remittances (% GDP)	Personal remittances received as a percentage of GDP

Data covers approximately 2000–2024 depending on country availability.

⸻

Data Preparation

The following preprocessing steps were performed:

* Retrieved data using the World Bank API
* Merged indicators into a single panel dataset
* Handled missing values using linear interpolation
* Removed observations with missing GDP growth
* Sorted observations by country and year
* Created lagged features (1-year and 2-year lags)
* Created rolling 3-year averages
* Created trade balance feature:

Trade Balance = Exports (% GDP) − Imports (% GDP)

⸻

Exploratory Data Analysis

Correlation analysis showed weak individual linear relationships between GDP growth and the selected macroeconomic indicators.

Key observations:

* Inflation showed near-zero correlation with GDP growth
* Remittances demonstrated limited direct correlation
* Trade balance and remittances exhibited a strong negative relationship
* GDP growth appears to depend on complex interactions between variables rather than simple one-factor relationships

These findings motivated the use of machine learning models capable of capturing nonlinear patterns.

⸻

Models

ARIMA

A traditional univariate time-series model was trained using only historical GDP growth data.

Configuration:

ARIMA(2,0,1)

XGBoost

A gradient-boosted decision tree model was trained using:

* Inflation
* Exports (% GDP)
* Imports (% GDP)
* Remittances (% GDP)
* Trade balance
* Lagged variables
* Rolling averages
* Country identifier

Time-based train/test splitting was used to avoid data leakage.

Training period:

* Up to 2018

Testing period:

* 2019–2023

⸻

Model Performance

Model	MAE	RMSE
ARIMA	4.46	6.04
XGBoost	3.02	3.95

Result

XGBoost reduced forecasting error by 32.2% relative to ARIMA.

This suggests that macroeconomic indicators provide meaningful predictive information beyond historical GDP growth alone.

⸻

Feature Importance

The most important predictors identified by XGBoost were:

Feature	Importance
GDP Growth Lag 1	0.188
GDP Growth Rolling Average	0.114
Remittances Rolling Average	0.088
Trade Balance	0.064
Remittances Lag 2	0.054

Interpretation

The results suggest that GDP growth in Central Asia is driven primarily by:

* Economic momentum (past GDP growth)
* Medium-term growth trends
* Remittance inflows
* Trade conditions

Inflation was found to be less influential than expected.

⸻

Forecast Results

Using the most recent available macroeconomic indicators, the model produced the following baseline GDP growth estimates:

Country	Forecast GDP Growth (%)
China	3.16
Kazakhstan	4.33
Kyrgyz Republic	7.15
Mongolia	5.87
Russian Federation	2.66
Tajikistan	6.07
Uzbekistan	4.78

These values should be interpreted as model-based baseline scenarios rather than definitive forecasts.

Comparison of actual and predicted GDP growth rates.

The heatmap shows weak linear relationships between GDP growth and individual macroeconomic indicators.

⸻

Figures and their Analysis

## Correlation Analysis

![Correlation Heatmap](figures/correlation_heatmap.png)

The heatmap shows weak linear relationships between GDP growth and individual macroeconomic indicators.

## Forecast Performance

![Predictions](figures/predictions.png)

Comparison of actual and predicted GDP growth rates.

## Feature Importance

![Feature Importance](figures/feature_importance.png)

GDP growth lags and remittance trends were among the most important predictors.

## Model Comparison

![Model Comparison](figures/model_comparison.png)

XGBoost outperformed ARIMA by reducing MAE by 32.2%.

⸻

Limitations

The model performs well under normal economic conditions but struggles with extraordinary external shocks.

For example, the COVID-19 recession in 2020 was not accurately predicted.

When 2020 is excluded from evaluation:

Metric	Value
MAE	2.32
RMSE	2.90

This indicates that most forecasting errors were concentrated during periods of extreme economic disruption.

⸻

Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels
* XGBoost
* World Bank API
* Jupyter Notebook

⸻

## Repository Structure

```text
CentralAsiaGDPForecasting/
│
├── data/
│
├── figures/
│   ├── correlation_heatmap.png
│   ├── feature_correlations.png
│   ├── predictions.png
│   └── feature_importance.png
│
├── notebooks/
│   └── gdp_forecasting.ipynb
│
├── README.md
└── requirements.txt
```

⸻

Conclusion

This project demonstrates how machine learning techniques can improve macroeconomic forecasting by incorporating multiple economic indicators and engineered features. The results show that XGBoost substantially outperforms a traditional ARIMA model for forecasting GDP growth across Central Asian economies.