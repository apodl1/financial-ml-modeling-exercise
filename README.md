# Financial ML modeling exercise

This project was developed in February 2024 as a technical pre-assignment for a Quantitative Analyst position. It explores the application of machine learning regressors to predict one-month stock returns based on industry classification and 20 anonymized factors. While I ended up at an another internship that summer, this excercise provided a curious look into data-wrangling and rigorous validation processes required in quantitative finance.

The ![pdf version of the report](<Podlozny - Modeling Exercise 2024.pdf?raw=true>) is linked here and can also be found in the repo along with the original Jupyter notebook and raw data.

<img src="screenshot.png" width="700" alt="Example graph">
<img src="screenshot2.png" width="700" alt="Example graph"> 

### Technical Methodology
- Walk-Forward Backtest with time segmentation
- Expanding Window Training
- Feature Engineering
- Model Evaluation and Selection:
    - Baseline: Linear Regression
    - Ensemble: Random Forest Regressor
    - Final Choice: Histogram-based Gradient Boosting Regressor, chosen for its predictive performance, speed and ability to incorporate missing data into the model
- Benchmarking: All models successfully outperformed a "naive" predictor (mean of past returns), though margins remained thin, reflecting the high noise-to-signal ratio in financial data

### Tools & Libraries
- Language: Python
- Data Processing: pandas, NumPy
- Machine Learning: scikit-learn (HistGradientBoostingRegressor, RandomForestRegressor, LinearRegression)
- Visualization: Matplotlib, Seaborn
