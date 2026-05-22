# Predictive Analytics Using Historical Data

An end-to-end Python data science project designed to clean historical time-series datasets, handle missing values/anomalies, engineer rolling lag features, and train a predictive model to forecast future trends.

## 🚀 Key Features
* **Data Preprocessing Engine:** Automatically handles missing values using linear time-interpolation and clips extreme statistical outliers using rolling Z-scores.
* **Feature Engineering:** Builds robust model indicators by extracting cyclic components (month, day of week, day of year) and historical lookback windows (Lag 1, Lag 7, Lag 30).
* **Validation Safety:** Employs explicit chronological out-of-sample data splitting to strictly protect against lookahead data leakage vectors.
* **Accuracy Evaluation:** Computes and logs clear metrics across Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and global R-squared ($R^2$) variances.

## 🛠️ Tech Stack & Requirements
* **Language:** Python 3.8+
* **Core Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`

To set up the project locally, install the required packages using pip:
```bash
pip install pandas numpy scikit-learn matplotlib
