<p align="center">
  <img src="github-banner.png" alt="EdTech Demand Forecasting Banner" width="100%">
</p>

# EdTech Demand Forecasting

An end-to-end time-series forecasting project focused on predicting learner enrollment demand across different EdTech course categories and learner segments.

## Project Overview

This project analyzes historical enrollment patterns and evaluates multiple forecasting techniques to estimate future demand across 24 course and learner segments.

The objective is to help EdTech organizations make informed decisions about course planning, resource allocation, and enrollment management.

## Objectives

- Analyze historical enrollment trends.
- Perform data cleaning and exploratory data analysis.
- Identify seasonal enrollment patterns.
- Develop and compare multiple forecasting models.
- Evaluate model performance using forecasting metrics.
- Generate future enrollment predictions.

## Dataset

The project uses a synthetic dataset containing 400,000 enrollment records across:

- 8 course categories
- 3 learner types
- 24 unique forecasting segments
- 104 weeks of historical enrollment data

**Note:** The dataset is synthetically generated for educational and analytical purposes.

## Forecasting Models

Three forecasting approaches were implemented and evaluated:

1. **Seasonal Naive:** Uses historical seasonal patterns as a forecasting baseline.
2. **SARIMA:** Captures seasonal and non-seasonal time-series patterns.
3. **Exponential Smoothing (ETS):** Models trends and seasonal components using exponential smoothing.

## Model Evaluation

Mean Absolute Percentage Error (MAPE) was used to compare forecasting performance.

| Model | Average MAPE |
|---|---:|
| Seasonal Naive | 13.57% |
| SARIMA | 18.31% |
| ETS | 30.01% |

### Key Findings

- Seasonal Naive achieved the best overall performance.
- Seasonal Naive performed best in 15 out of 24 segments.
- SARIMA performed best in the remaining 9 segments.
- ETS did not outperform the other approaches in any segment.
- A segment-specific model selection strategy can improve forecasting decisions.

## Visualizations

The notebook includes:
- Forecasting model performance comparison.
- Distribution of forecasting errors.
- Segment-wise forecasting performance.
- Course-category comparisons.
- Learner-type comparisons.
- Actual vs. predicted enrollment demand.
- Future enrollment forecasts.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Google Colab
- Jupyter Notebook

## Future Improvements

- Incorporate external variables such as marketing campaigns and course pricing.
- Experiment with Prophet, XGBoost, and LightGBM.
- Explore LSTM and GRU architectures.
- Implement automated hyperparameter optimization.
- Develop an interactive forecasting dashboard.
- Introduce automated forecasting performance monitoring.


## Data Visualizations

The following visualizations highlight forecasting performance, model comparisons, and enrollment demand patterns across different course categories and learner segments.

### 1. Actual vs Predicted Enrollment Demand
![Actual vs Predicted](visualizations/actual_vs_predicted.png)

### 2. Model Performance Comparison
![Model Performance](visualizations/model_performance_comparison.png)

### 3. Forecasting Error Distribution
![Forecasting Error](visualizations/forecasting_error_heatmap.png)

### 4. Forecasting Performance by Course Category
![Course Category](visualizations/forecasting_by_course_category.png)

### 5. Forecasting Performance by Learner Type
![Learner Type](visualizations/forecasting_by_learner_type.png)

### 6. Best Forecasting Model Across Segments
![Best Forecasting Model](visualizations/Best_Forecasting_Model.png)

### 7. Top 10 Most Difficult Segments
![Difficult Segments](visualizations/top_10_difficult_segments.png)

### 8. Forecasting Error Map Distribution
![MAPE Distribution](visualizations/mape_distribution.png)

## Project Structure

```text
EdTech-Demand-Forecasting/
│
├── EdTech_Demand_Forecasting.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── visualizations/
    ├── actual_vs_predicted.png
    ├── forecasting_error_heatmap.png
    ├── forecasting_by_course_category.png
    ├── forecasting_by_learner_type.png
    ├── Best_Forecasting_Model.png
    ├── model_performance_comparison.png
    ├── mape_distribution.png
    └── top_10_difficult_segments.png
```

## Conclusion

This project demonstrates how time-series forecasting techniques can support data-driven enrollment planning in the EdTech industry. The findings highlight that simpler forecasting methods can outperform more complex statistical approaches when recurring seasonal patterns are present.

---

**Author:** Kiransai Gorrela

**GitHub:** [Kiransai2509](https://github.com/Kiransai2509)
