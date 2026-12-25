# COVID-19 Cases and Deaths Forecasting – Johns Hopkins University

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-orange)
![Time Series](https://img.shields.io/badge/Time%20Series-Forecasting-green)
![Domain](https://img.shields.io/badge/Domain-Healthcare-red)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)

## Project Overview

This project focuses on analyzing global COVID-19 trends and forecasting daily confirmed cases and deaths in India using historical data from the Johns Hopkins University Center for Systems Science and Engineering (JHU CSSE).

The project combines exploratory data analysis, feature engineering, statistical time-series forecasting, and machine learning techniques to understand pandemic trends and generate seven-day forecasts.

Nine forecasting approaches are evaluated to identify suitable models for predicting confirmed cases and deaths, supporting data-driven healthcare resource planning and public health decision-making.

## Problem Statement

The rapid spread of COVID-19 created significant challenges for healthcare systems worldwide. Understanding historical infection trends and forecasting future cases can help government health departments prepare resources and improve emergency response strategies.

The objective of this project is to develop a predictive forecasting framework using historical COVID-19 data and provide actionable healthcare recommendations.

## Project Objectives

- Perform comprehensive exploratory data analysis on global COVID-19 data.
- Analyze confirmed cases, deaths, and recoveries across countries.
- Identify pandemic trends and reporting patterns in India.
- Forecast daily confirmed cases and deaths for a seven-day period.
- Build and compare statistical and machine learning models.
- Select suitable forecasting models based on validation performance.
- Provide recommendations for government healthcare departments.
- Document data challenges and preprocessing techniques.

## Dataset

**Source:** Johns Hopkins University – Center for Systems Science and Engineering (JHU CSSE)

**Domain:** Healthcare

**Historical period:** January 22, 2020 – September 21, 2020

**Target country:** India

**Forecast horizon:** 7 days

**Dataset coverage:** 188 countries/regions in the confirmed-case dataset, with 244 daily observations.

### Dataset Files

| Dataset | Dimensions |
|---|---|
| time_series_covid19_confirmed_global.csv | 266 × 248 |
| time_series_covid19_deaths_global.csv | 266 × 248 |
| time_series_covid19_recovered_global.csv | 253 × 248 |

### Dataset Attributes

- Province/State
- Country/Region
- Latitude
- Longitude
- Date-wise cumulative confirmed cases
- Date-wise cumulative deaths
- Date-wise cumulative recovered cases

[Download Project Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/covid-19.zip)

[Original Johns Hopkins COVID-19 Repository](https://github.com/CSSEGISandData/COVID-19)

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Statistical Forecasting | Statsmodels |
| Development Environment | Jupyter Notebook, Google Colab |
| Model Evaluation | MAE, RMSE, WAPE, R² |

## Project Workflow

**Data Collection → Data Cleaning → Exploratory Data Analysis → Feature Engineering → Chronological Data Splitting → Model Building → Hyperparameter Tuning → Model Evaluation → Forecasting → Healthcare Recommendations**

### 1. Data Collection and Preprocessing

- Imported global confirmed, deaths, and recovered datasets.
- Inspected dataset dimensions, data types, and descriptive statistics.
- Checked missing values and duplicate records.
- Aggregated province-level records into country-level totals.
- Converted date columns into datetime-indexed time series.
- Extracted India-specific COVID-19 records.
- Converted cumulative totals into daily reported counts.
- Identified negative revisions and potential reporting anomalies.

### 2. Exploratory Data Analysis

Performed comprehensive visual and statistical analysis to understand COVID-19 trends.

- Global confirmed cases, deaths, and recoveries.
- Top 10 affected countries.
- India-specific cumulative and daily trends.
- Seven-day moving averages.
- Monthly infection and mortality trends.
- Correlation heatmaps.
- Weekday reporting patterns.
- Reported case fatality and recovery ratios.
- Estimated active-case proxy.

### 3. Feature Engineering

Created time-series features to capture historical trends and weekly reporting patterns.

| Feature | Description |
|---|---|
| lag7 | Reported count seven days earlier |
| lag14 | Reported count fourteen days earlier |
| lag21 | Reported count twenty-one days earlier |
| mean7 | Shifted seven-day rolling average |
| weekday | Day of the week |

Lagged features and shifted rolling averages were used to prevent future information from leaking into model training.

### 4. Train, Validation and Test Split

The dataset was split chronologically instead of using random sampling.

| Dataset | Observations |
|---|---:|
| Training | 172 days |
| Validation | 42 days |
| Testing | 28 days |
| Total | 242 days |

Rolling-origin evaluation was performed using six weekly validation forecasts and four weekly test forecasts.

At each forecast origin, models were fitted using only previously observed data.

### 5. Models Implemented

**Baseline Models**

- Last Value
- Seasonal Naive
- Moving Average

**Statistical Time-Series Models**

- Holt Damped Trend
- ARIMA (2,1,1) with Drift

**Machine Learning Models**

- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor

### 6. Hyperparameter Tuning

Different historical training-window lengths were evaluated to identify suitable model configurations.

Model selection was performed using the lowest validation Weighted Absolute Percentage Error (WAPE).

## Model Evaluation Metrics

The following metrics were used to evaluate forecasting performance:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)
- R-squared (R²)
- Forecasting Score

**Forecasting Score (%) = 100 − WAPE (%)**

The forecasting score represents relative forecasting performance and should not be interpreted as classification accuracy.

## Model Performance Comparison

| Model | Confirmed Cases Score | Deaths Score |
|---|---:|---:|
| Last Value | 91.13% | 89.71% |
| Seasonal Naive | 90.62% | 92.21% |
| Moving Average | 89.13% | 92.05% |
| Holt Damped Trend | 90.33% | 92.22% |
| ARIMA (2,1,1) | 93.09% | 94.18% |
| Linear Regression | 92.59% | 93.45% |
| Ridge Regression | 93.05% | 92.70% |
| Random Forest | 92.43% | 92.32% |
| Gradient Boosting | 94.09% | 92.14% |

## Final Selected Models

| Metric | Confirmed Cases | Deaths |
|---|---:|---:|
| Selected Model | Holt Damped Trend | ARIMA (2,1,1) |
| Training Window | 28 days | 70 days |
| Validation Score | 93.00% | 91.61% |
| MAE | 8,220.83 | 63.02 |
| RMSE | 9,291.68 | 82.08 |
| WAPE | 9.67% | 5.82% |
| Forecasting Score | **90.33%** | **94.18%** |
| R² | 0.20 | 0.40 |

Holt Damped Trend and ARIMA were selected based on validation performance rather than test-set scores.

Although Gradient Boosting achieved the highest confirmed-case test score, selecting a model solely on test performance would introduce selection bias.

## Seven-Day COVID-19 Forecast

**Forecast period:** September 21–27, 2020

**Country:** India

| Date | Predicted New Cases | Predicted Deaths |
|---|---:|---:|
| September 21 | 93,662 | 1,198 |
| September 22 | 93,796 | 1,216 |
| September 23 | 93,916 | 1,226 |
| September 24 | 94,023 | 1,235 |
| September 25 | 94,118 | 1,243 |
| September 26 | 94,203 | 1,252 |
| September 27 | 94,278 | 1,260 |
| **Total** | **657,996** | **8,630** |

### Weekly Forecast Summary

| Metric | Confirmed Cases | Deaths |
|---|---:|---:|
| Previous Week | 641,153 | 8,160 |
| Forecast Week | 657,996 | 8,630 |
| Expected Change | +2.63% | +5.76% |
| Low Planning Scenario | 572,120 | 7,825 |
| High Planning Scenario | 743,872 | 9,435 |

The low and high planning scenarios were constructed using historical forecast errors. They are illustrative planning ranges, not statistically calibrated prediction intervals.

## Key Insights

- India recorded approximately 5.49 million cumulative confirmed cases as of September 20, 2020.
- The highest daily confirmed count in the analyzed period was 97,894 on September 16, 2020.
- The reported case fatality ratio was approximately 1.60%.
- The reported recovery fraction was approximately 80.12%.
- Weekly reporting patterns and fluctuations influenced forecasting performance.
- The final recorded zero significantly affected forecast stability, demonstrating the importance of data-quality validation.
- Statistical forecasting models provided competitive performance on the historical dataset.

## Challenges Faced and Solutions

| Challenge | Solution |
|---|---|
| Dates stored as columns | Transposed datasets and converted dates into datetime format |
| Inconsistent province-level records | Aggregated datasets independently by country |
| Missing province names | Retained valid country-level records |
| Cumulative case counts | Converted cumulative totals into daily differences |
| Negative reporting revisions | Preserved raw values and clipped negative training inputs |
| Potential reporting delays | Flagged anomalous observations and performed sensitivity analysis |
| Data leakage | Applied chronological splitting and lagged features |
| Limited historical data | Used simple models and restricted parameter tuning |
| ARIMA convergence warnings | Scaled input data and recorded numerical warnings |
| Model selection bias | Selected models using validation WAPE |

## Government Healthcare Recommendations

Based on the historical forecasts, the following recommendations were proposed:

- Strengthen testing and disease surveillance infrastructure.
- Review hospital staffing, ICU occupancy, oxygen supply, and PPE availability.
- Allocate healthcare resources using regional hospitalization and infection data.
- Verify reporting anomalies before updating forecasts.
- Communicate forecast uncertainty and appropriate preventive measures.
- Monitor forecasting errors and update models as verified observations become available.

## Limitations

- The dataset represents a historical snapshot from 2020.
- Forecasts do not represent current COVID-19 conditions.
- Hospital admissions, testing denominators, demographic factors, and healthcare capacity were unavailable.
- The confirmed-case model slightly underperformed the seasonal-naive baseline on historical test WAPE.
- ARIMA produced numerical convergence warnings during evaluation.
- Historical test dates were used in earlier project iterations; therefore, independent validation on genuinely unseen data is required before deployment.

## Future Enhancements

- Incorporate newer and verified epidemiological datasets.
- Explore SARIMA, Prophet, XGBoost, and LSTM forecasting models.
- Include vaccination, testing, mobility, and hospitalization data.
- Develop statistically calibrated prediction intervals.
- Build an interactive forecasting dashboard using Streamlit.
- Automate data ingestion, model retraining, and performance monitoring.

## Repository Structure

```text
COVID-19-Forecasting/
│
├── Covid_19_Prediction_JohnsHopkins.ipynb
├── PRCP-1023-JohnsHopkinsCovid19.docx
├── requirements.txt
├── README.md
│
└── data/
    ├── time_series_covid19_confirmed_global.csv
    ├── time_series_covid19_deaths_global.csv
    └── time_series_covid19_recovered_global.csv
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/COVID-19-Forecasting.git
cd COVID-19-Forecasting
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn statsmodels jupyter
```

### 3. Run the Notebook

Open the notebook using Google Colab and upload the three original CSV datasets when prompted.

Alternatively, run the notebook locally using Jupyter:

```bash
jupyter notebook
```

For local execution, skip the Google Colab upload cell and update the CSV file paths to point to the dataset directory.

Execute all cells sequentially to reproduce the analysis, model comparison, and forecasting results.

## Conclusion

This project demonstrates an end-to-end machine learning and statistical forecasting workflow for healthcare analytics.

By combining data preprocessing, exploratory data analysis, time-series feature engineering, chronological validation, and model comparison, the project achieved historical forecasting scores of **90.33% for confirmed cases** and **94.18% for deaths** using validation-selected models.

The results demonstrate the potential of forecasting techniques to support healthcare preparedness while highlighting the importance of data quality, uncertainty assessment, and continuous model evaluation.

## Skills Demonstrated

- Machine Learning
- Time-Series Forecasting
- Statistical Modeling
- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Feature Engineering
- Hyperparameter Tuning
- Model Evaluation and Selection
- Data Visualization
- Healthcare Analytics

## Author

**Venkateswarlu Vennampalli**

B.Tech – Computer Science and Engineering

## Acknowledgements

- Johns Hopkins University (JHU)
- Center for Systems Science and Engineering (CSSE)
- Open-source Python and machine learning communities.
