# Time Series Forecasting

Course material for **Big Data & Artificial Intelligence in Operations Management**.

The course covers time series forecasting from linear regression and ARIMA to machine learning and foundation models. It has 15 sessions, hands-on labs in Jupyter notebooks, four homework assignments and a group project.

## Sessions

| Session | Title | What it is about | Assessment |
|:---:|---|---|---|
| 1 | Introduction | Course description and objectives | |
| 2 | Linear Regression | Linear regression and dependence | HW 1 |
| 3 | Measures of Dependence | Covariance, autocorrelation and stationarity | |
| 4 | Multiple Linear Regression | Models with many predictors | |
| 5 | Estimating the Error | Describing the performance of a forecast | HW 2 |
| 6 | ARIMA Models (I) | Moving average models | |
| 7 | ARIMA Models (II) | Autoregressive models | HW 3 |
| 8 | Machine Learning for Time Series | Machine learning strategies | Quiz 1 (S1–S7) |
| 9 | GARCH and ARIMAX | Understanding volatility | |
| 10 | Benchmarks and Smoothing | Creating baselines | |
| 11 | Model Selection | How to select the best model | HW 4 |
| 12 | Time Series with Foundation Models | Tabular foundation models | |
| 13–14 | Group Project | Work on the group project | Group project |
| 15 | Limits of Prediction | What cannot be predicted | Quiz 2 (S8–S12) |

## Labs

Lab folders are numbered by session. Each one holds the notebooks, together with the data it needs where applicable.

| Folder | Lab |
|---|---|
| [`session-2-lab`](session-2-lab) | Linear regression with ordinary least squares |
| [`session-3-lab`](session-3-lab) | Exploratory data analysis of time series, including autocorrelation and lagged relationships: CO₂, sunspots, Southern Oscillation Index |
| [`session-4-lab`](session-4-lab) | Multiple linear regression and feature engineering |
| [`session-5-lab`](session-5-lab) | Error metrics, validation strategies and residual diagnostics |
| [`session-6-lab`](session-6-lab) | AR and MA models, ACF and PACF |
| [`session-7-lab`](session-7-lab) | ARMA, ARIMA, SARIMA and Prophet |
| [`session-9-lab`](session-9-lab) | ARIMAX, GARCH and neural hybrids; Bitcoin volatility with GARCH; power spectral analysis |
| [`session-10-lab`](session-10-lab) | Benchmarks and exponential smoothing |
| [`session-11-lab`](session-11-lab) | Model selection and forecast combination: information criteria, rolling-origin cross-validation, Diebold-Mariano test |
| [`session-12-lab`](session-12-lab) | Tabular foundation models: TabPFN vs. LightGBM (GPU recommended; needs a free TabPFN token) |
| [`session-15-lab`](session-15-lab) | Limits of prediction: fat tails, black swans and stress testing |

### Extra material

[`session-16-lab`](session-16-lab) covers deep learning for forecasting (RNN, LSTM, GRU and a Transformer). It is not part of the course sessions.

## Homework

There are four assignments, each based on a Kaggle competition. The material is in the [`HW`](HW) folder.

| Homework | Session | Competition |
|---|:---:|---|
| HW 1 | S2 | [Bike Sharing Demand](https://www.kaggle.com/c/bike-sharing-demand) ([starter notebook](HW/HW1_starter_bike_sharing.ipynb)) |
| HW 2 | S5 | [Store Sales – Time Series Forecasting](https://www.kaggle.com/c/store-sales-time-series-forecasting) |
| HW 3 | S7 | [Walmart Store Sales Forecasting](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting) |
| HW 4 | S11 | [Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales) |

## Group project

The group project (Sessions 13–14) is the [M5 Forecasting competition](https://www.kaggle.com/c/m5-forecasting-accuracy): forecasting the daily unit sales of Walmart products.
