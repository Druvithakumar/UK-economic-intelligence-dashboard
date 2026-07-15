# UK Economic Intelligence Dashboard

A live, end-to-end dashboard that tracks key UK macroeconomic indicators and predicts recession probability using machine learning — built and deployed solo, from raw data collection through to a hosted, interactive app.

**Live demo:**  https://lnkd.in/e__A5xp6

## Overview

This project covers the full data science pipeline for monitoring and forecasting UK economic conditions:

1. **Data Collection & Cleaning** — Sourced UK macroeconomic indicators including GDP growth, CPI inflation, Bank of England interest rates, and unemployment figures. Handled missing values and merged multiple data sources into a single clean dataset spanning 124 months.
2. **Feature Engineering** — Built lag variables, rolling averages, percentage-change indicators, and unemployment trend signals to capture economic cycles and improve model performance (10 engineered features in total).
3. **Machine Learning** — Trained and compared Logistic Regression, Random Forest, and XGBoost to predict UK recession probability. Evaluated using accuracy, precision, recall, and F1 score with an 80/20 train-test split.
   - Random Forest: **92.3% accuracy**
   - XGBoost: 90.8% accuracy
   - Unemployment and inflation emerged as the top recession predictors.
4. **Dashboard** — A multi-page Streamlit app featuring:
   - Real-time recession probability
   - Live FTSE 100 and GBP/USD data feeds
   - City-level unemployment comparisons across 25 UK cities (interactive Plotly geographic visualizations)
   - Model evaluation metrics and feature importance charts
   - News sentiment analysis
   - Dark/light theme toggle
5. **Deployment** — Containerised with Docker and deployed live on Hugging Face Spaces.

## Tech Stack

- **Language:** Python
- **Data & ML:** Pandas, NumPy, Scikit-learn
- **Visualization/App:** Streamlit, Plotly
- **Deployment:** Docker, Hugging Face Spaces

## Project Structure

```
├── app.py              # Streamlit app entry point
├── dashboard.py         # Dashboard components and visualizations
├── data/                 # Data collection and processed datasets
└── requirements.txt      # Python dependencies
```

## Running Locally

```bash
git clone https://github.com/Druvithakumar/UK-economic-intelligence-dashboard.git
cd UK-economic-intelligence-dashboard
pip install -r requirements.txt
streamlit run app.py
```

## Author

**Druvitha Handrangi Kumaraswamy**
MSc Data Science and Analytics, University of Leeds
[LinkedIn](https://www.linkedin.com/in/druvitha-hk/) · [GitHub](https://github.com/Druvithakumar)
