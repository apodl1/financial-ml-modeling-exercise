# Financial ML modeling exercise

This project was developed in February 2024 as a technical pre-assignment for a Quantitative Analyst position. It explores the application of machine learning regressors to predict one-month stock returns based on industry classification and 20 anonymized factors. While I ended up at an another internship that summer, this excercise provided a curious look into data-wrangling and rigorous validation processes required in quantitative finance.

The ![pdf version of the report](<Podlozny - Modeling Exercise 2024.pdf?raw=true>) is linked here and can also be found in the repo along with the original Jupyter notebook and raw data.

### Technical Methodology
The core of this project is a Walk-Forward Backtest, designed to simulate real-world trading conditions and prevent data leakage:
- Time Segmentation: The 14-year dataset was divided into 38 discrete "steps", each spanning 4 months.
- Expanding Window Training: At each step, the model was trained exclusively on all preceding data to predict the next out-of-sample period.
- Feature Engineering: Implemented one-hot encoding for categorical industry data and MinMaxScaler for factor normalization.
- Model Selection: Evaluated three distinct approaches to find the optimal balance between complexity and generalization:
    - Baseline: Linear Regression.
    - Ensemble: Random Forest Regressor.
    - Final Choice: Histogram-based Gradient Boosting Regressor, chosen for its predictive performance, speed and ability to incorporate missing data into the model.

### Performance & Key Insights
- Benchmarking: All models successfully outperformed a "naive" predictor (mean of past returns), though margins remained thin, reflecting the high noise-to-signal ratio in financial data.
- Volatility Analysis: Model error was found to correlate strongly with market volatility; the largest error spike occurred during the COVID-19 market crash (Step 30), highlighting the challenges of predicting returns during "black swan" events.
- Predictive Accuracy: In stable market conditions, the Gradient Boosting model achieved a Mean Absolute Error (MAE) of approximately 5 units.

### Tools & Libraries
- Language: Python
- Data Processing: pandas, NumPy
- Machine Learning: scikit-learn (HistGradientBoostingRegressor, RandomForestRegressor, LinearRegression)
- Visualization: Matplotlib, Seaborn
