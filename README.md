# Airline Passenger Forecasting

<div align="center">

**Time Series Forecasting Mini-Project**

Forecasting monthly international airline passenger numbers using statistical time-series models, with a focus on trend, seasonality, stationarity and model evaluation.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Time_Series-4051B5?style=for-the-badge)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Forecasting Models](#forecasting-models)
- [Results and Model Comparison](#results-and-model-comparison)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Author](#author)

## Project Overview

This project analyses historical monthly international airline passenger data from **January 1949 to December 1960** and develops forecasting models to predict future passenger demand.

The dataset contains a clear upward trend and recurring yearly seasonality. The project investigates these patterns, applies statistical preprocessing techniques, builds and compares forecasting models, and produces a **12-month forecast for 1961**.

The work follows a five-day time-series forecasting workflow, from initial data exploration through model evaluation and interpretation. Data are always split in time order and never shuffled.

## Objectives

- Explore historical airline passenger trends and seasonal patterns.
- Identify the trend, seasonal and residual components of the time series.
- Examine stationarity using the Augmented Dickey-Fuller (ADF) and KPSS tests.
- Apply log transformation, first differencing and seasonal differencing where appropriate.
- Build and compare multiple statistical forecasting models.
- Evaluate model performance using time-ordered training and testing data.
- Generate and interpret a 12-month passenger forecast for 1961.

## Dataset

The project uses the classic **AirPassengers** dataset.

| Property | Description |
|---|---|
| Dataset | Monthly international airline passengers |
| Time period | January 1949 - December 1960 |
| Number of observations | 144 |
| Frequency | Monthly |
| Target variable | Passengers |
| Unit | Thousands of passengers |
| Data type | Univariate time series |
| Missing values | None in the supplied dataset |

The dataset is provided in `airline_passengers.csv`. If the CSV is not present when the notebook is run, the notebook recreates it from the 144 values embedded in the first cells.

## Project Workflow

The project is organised around five stages:

### Day 1 - Data Import and Exploration

- Load the dataset using Pandas.
- Convert the month column to a datetime index.
- Inspect the data using `head()`, `info()` and `describe()`.
- Check for missing values.
- Visualise monthly passenger numbers over time.

### Day 2 - Time-Series Components and Exploratory Analysis

- Calculate 12-month rolling mean and standard deviation.
- Decompose the series using additive and multiplicative approaches.
- Examine long-term trend and recurring seasonality.
- Compare seasonal patterns across months and years.
- Identify peak and low-demand months.

### Day 3 - Preprocessing and Stationarity

- Check for missing dates, duplicates and unusual values.
- Apply a logarithmic transformation to help stabilise variance.
- Apply first differencing and seasonal differencing with a lag of 12.
- Run ADF and KPSS stationarity tests.
- Examine ACF and PACF plots to guide model selection.

### Day 4 - Forecasting Models

- Establish simple forecasting baselines.
- Fit exponential smoothing and ARIMA-family models.
- Compare candidate model specifications.
- Use a SARIMA grid search and residual diagnostics to help select a suitable seasonal model.

### Day 5 - Evaluation and Interpretation

- Split the observations chronologically into training and testing periods.
- Compare model predictions against actual passenger numbers.
- Calculate forecast error metrics.
- Examine errors across different forecast horizons.
- Perform rolling-origin validation.
- Produce the final 12-month forecast for 1961.

## Forecasting Models

Six forecasting approaches are compared:

| Model | Description |
|---|---|
| Moving Average (12) | Uses the mean of the previous 12 months as a baseline. |
| Seasonal Naive | Uses the corresponding month from the previous year. |
| Holt-Winters Exponential Smoothing | Models trend and multiplicative seasonality. |
| ETS (M,A,M) | Exponential smoothing state-space model with multiplicative error, additive trend and multiplicative seasonality. |
| ARIMA | Non-seasonal autoregressive integrated moving-average model. |
| SARIMA | Seasonal ARIMA model that accounts for yearly seasonality. |

The selected SARIMA specification is `SARIMA(1,1,0)(0,1,1,12)`. Among the 36 candidate orders, only models that converged and left clean residuals (Ljung-Box test) were considered, and the lowest AIC was chosen.

## Results and Model Comparison

The data was split chronologically:

- **Training set:** January 1949 - December 1958 (120 observations)
- **Testing set:** January 1959 - December 1960 (24 observations)

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| **Holt-Winters** | **28.98** | **32.49** | **6.39%** |
| SARIMA(1,1,0)(0,1,1,12) | 41.97 | 45.72 | 9.07% |
| ETS (M,A,M) | 48.35 | 55.93 | 10.14% |
| Seasonal naive | 71.25 | 76.99 | 15.52% |
| Moving average (12) | 77.83 | 103.21 | 15.47% |
| ARIMA(2,1,1) | 81.87 | 107.84 | 16.26% |

*MAE and RMSE are in thousands of passengers. Lower values indicate lower forecast error.*

**Best-performing model on the test set: Holt-Winters Exponential Smoothing**, with an RMSE of 32.49 and MAPE of 6.39%.

A four-fold rolling-origin validation also favoured Holt-Winters on average (MAPE 3.7%, against 4.4% for SARIMA), although SARIMA performed better in the first two folds. This shows why model performance should be checked across more than one forecast origin.

## Key Findings

- The original passenger series is non-stationary, with a strong upward trend and increasing seasonal variation.
- A log transformation followed by first differencing and seasonal differencing (lag 12) produced a series that passed both ADF and KPSS tests.
- The multiplicative decomposition was more suitable than the additive decomposition because seasonal swings increased as passenger numbers increased.
- July had the strongest seasonal effect, followed by August. November had the weakest seasonal effect.
- SARIMA performed far better than the non-seasonal ARIMA model on the test set (MAPE 9.1% against 16.3%), demonstrating the value of modelling seasonality.
- Holt-Winters achieved the lowest test-set error among the six evaluated approaches.
- All models under-forecast on average, and forecast error grew as the forecast horizon became longer.

### 1961 Forecast

The best model (Holt-Winters) was refitted using all 144 observations to forecast the next 12 months.

The report estimates approximately **6,130 thousand passengers for 1961**, around **7.3% higher than the 1960 annual total**. The forecast includes a bootstrap-based 95% prediction interval to communicate uncertainty.

These are model-based estimates from historical data, not guaranteed future passenger counts.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Analysis and experimentation |
| Pandas | Data loading, manipulation and time-series indexing |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Statsmodels | Decomposition, stationarity tests, smoothing, ARIMA and SARIMA |
| Scikit-learn | Forecast evaluation metrics |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AmjadAzward/Airline_Passenger_Forecasting.git
cd Airline_Passenger_Forecasting
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `airline_passenger_forecasting.ipynb` and run the cells from top to bottom (Kernel > Restart & Run All). The notebook also works in Google Colab.

> **Dataset note:** Keep `airline_passengers.csv` in the same directory as the notebook. If it is missing, the notebook recreates it automatically.

## Project Structure

```text
Airline_Passenger_Forecasting/
│
├── airline_passenger_forecasting.ipynb
│   └── Complete five-stage analysis and forecasting workflow (executed, with outputs)
│
├── airline_passengers.csv
│   └── Monthly passenger dataset (1949-1960)
│
├── airline_passenger_forecasting_report.pdf
│   └── Project report: findings, charts and model evaluation
│
├── airline_passenger_forecasting_report.docx
│   └── Editable Word version of the report
│
├── figures/
│   └── Charts used in the report
│
├── results/
│   └── Metric tables and forecasts exported as CSV
│
└── README.md
    └── Project documentation
```

*The notebook creates the `figures/` and `results/` folders when it is run.*

## Future Improvements

- Evaluate additional forecasting methods such as Prophet and other seasonal models.
- Explore automated hyperparameter tuning and more extensive time-series cross-validation.
- Compare prediction intervals across different forecasting approaches.
- Test the models on more recent airline passenger datasets.
- Investigate external variables such as holidays, economic conditions and travel demand indicators.

## References

1. Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. *Time Series Analysis: Forecasting and Control*. Wiley.
2. Hyndman, R. J., & Athanasopoulos, G. *Forecasting: Principles and Practice*. https://otexts.com/fpp3/
3. Statsmodels documentation. https://www.statsmodels.org/
4. Scikit-learn documentation. https://scikit-learn.org/stable/
5. Brownlee, J. *Airline Passengers Dataset*. https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv

## Author

**Amjad Azward**

- GitHub: [@AmjadAzward](https://github.com/AmjadAzward)
- Email: amjadazward693@gmail.com

---

<div align="center">

**Airline Passenger Forecasting | Time Series Analysis | Python**

</div>
