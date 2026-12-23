# commute-delay-analysis
Exploratory data analysis and baseline modeling on urban commute delays using Python.
# Urban Commute Delay Analysis

A reproducible exploratory data analysis and baseline modeling project evaluating how time of day, weather, and trip distance affect urban commute delays.

## Objective
Test whether simple operational features (peak hours, rain/fog, distance) significantly improve delay prediction over a naive average-delay baseline.

## Tech Stack
- Python, Jupyter Notebook (Google Colab)
- Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Key Findings
- **Peak hours drive the largest delays:** Evening Peak trips averaged significantly higher delays than Late Night trips.
- **Weather impact:** Rainy conditions consistently increased both median delay and variance compared to clear days.
- **Model vs. Baseline:** A simple Linear Regression model reduced Mean Absolute Error (MAE) compared to predicting the global average delay.

## How to Reproduce
Open `commute_delay_analysis.ipynb` in Google Colab or Jupyter and click **Run All**. A fixed random seed (`42`) ensures exact reproducibility.
