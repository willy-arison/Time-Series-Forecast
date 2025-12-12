### Time Series Forecast Using XGBoost Regressor

This notebook demonstrates how to use XGBoost Regressor for time series forecasting.

#### Overview

XGBoost is a powerful gradient boosting framework based on decision trees. It can be adapted for time series forecasting by converting the temporal structure of the data into features that the model can use.

#### Feature Engineering

For time series forecasting, XGBoost requires feature engineering to capture temporal dependencies. In this notebook, we use:

* Lag Features:
   Historical values of the target variable are used as explanatory features.
   For example, if the target is sales on `2024-01-01`, the features could include sales from previous months (e.g., `2023-12-01`, `2023-11-01`, etc.).

* Time-Based Features:
   Additional features derived from the date, such as month, year, or season, are included to capture seasonal patterns and trends.

#### Handling Multiple IDs

The dataset contains time series data for multiple IDs (e.g., stores, products, or clients). To avoid training a separate model for each ID, we:

* Create lag and time-based features for each ID separately.
* Concatenate all IDs into a single training dataset.
* Train a single XGBoost model that leverages the ID encoding as a feature, allowing the model to learn ID-specific patterns without requiring multiple models.

#### Prediction

The model predicts future values in an auto-regressive:

* Predictions for future months are generated iteratively.
* Each predicted value is fed back as a feature for predicting the next month.


#### Baseline Models

To evaluate the performance of the XGBoost model, we compare it against *baseline models*:

* `baseline_1`: Uses the value from 24 months ago as the forecast.
* `baseline_2`: Uses the value from 18 months ago as the forecast.

These baselines help to assess whether the XGBoost model provides meaningful improvements beyond simple lag-based predictions.

#### Model Evaluation

The performance of the XGBoost model and the baseline models is evaluated using:

* RMSE (Root Mean Squared Error): Measures the average magnitude of forecast errors.
* MAE (Mean Absolute Error): Measures the average absolute deviation of predictions.
* Hit Rate: Percentage of predictions within an acceptable threshold, defined as `max(20% of true value, 2000)`.

The evaluation is conducted per ID, and aggregated statistics (mean and standard deviation) are reported to capture variability across all time series.

Visualizations include:

* Bar plots: Compare average RMSE and MAE for XGBoost versus the baseline models.

