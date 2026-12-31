# Unemployment Analysis in India

A Data Science project focused on analyzing unemployment trends in India, identifying regional patterns, and understanding changes in unemployment rates using Python.

## Project Overview

This project explores unemployment data in India using two datasets. It analyzes unemployment trends over time, compares unemployment rates across different regions, studies employment and labour participation patterns, and examines changes during the COVID-19 period.

The project uses Python libraries for data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization.

## Objectives

- Analyze unemployment trends over time.
- Compare unemployment rates across different regions of India.
- Identify regions with the highest and lowest average unemployment rates.
- Study employment and labour participation patterns.
- Examine correlations between numerical variables.
- Compare unemployment before and during the COVID-19 period.
- Generate meaningful insights through data visualization.

## Datasets

The project uses two datasets:

1. **Unemployment in India**
2. **Unemployment Rate up to November 2020**

**Dataset Source:** [Kaggle – Unemployment in India](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
CodeAlpha_UnemploymentAnalysis/
│
├── data/
│   ├── Unemployment in India.csv
│   └── Unemployment_Rate_upto_11_2020.csv
│
├── notebooks/
│   └── 01_data_understanding.ipynb
│
├── visualization/
│   ├── unemployment_distribution.png
│   ├── state_wise_unemployment.png
│   ├── unemployment_distribution_dataset2.png
│   ├── monthly_unemployment_trend_dataset1.png
│   ├── covid_unemployment_comparison_dataset1.png
│   ├── average_unemployment_by_month_dataset1.png
│   ├── yearly_unemployment_trend_dataset1.png
│   ├── state_wise_unemployment_dataset2.png
│   ├── average_employment_by_state.png
│   ├── labour_participation_by_state.png
│   ├── correlation_heatmap_dataset2.png
│   ├── top_10_unemployment_regions_dataset2.png
│   ├── top_10_lowest_unemployment_regions_dataset2.png
│   ├── monthly_unemployment_trend_dataset2.png
│   ├── covid_unemployment_comparison_dataset2.png
│   └── average_unemployment_by_region_dataset2.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Project Workflow

1. Data Collection
2. Data Loading and Understanding
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Statistical Analysis
6. Regional Unemployment Analysis
7. Monthly and Yearly Trend Analysis
8. Employment and Labour Participation Analysis
9. Correlation Analysis
10. COVID-19 Period Comparison
11. Data Visualization
12. Insights and Conclusions

## Key Analysis Performed

- Examined the distribution of unemployment rates.
- Calculated average unemployment rates across regions.
- Identified the 10 regions with the highest and lowest average unemployment rates.
- Analyzed monthly and yearly unemployment trends.
- Compared average employment across Indian states.
- Studied labour participation patterns across regions.
- Created correlation heatmaps to examine relationships between numerical variables.
- Compared unemployment rates before and during COVID-19.
- Generated 16 visualizations to communicate the findings.

## Visualizations

### Dataset 1 – Unemployment in India

**1. Unemployment Distribution**

![Unemployment Distribution](visualization/unemployment_distribution.png)

**2. State-wise Average Unemployment**

![State-wise Unemployment](visualization/state_wise_unemployment.png)

**3. Monthly Unemployment Trend**

![Monthly Trend](visualization/monthly_unemployment_trend_dataset1.png)

**4. Unemployment Before and During COVID-19**

![COVID Comparison](visualization/covid_unemployment_comparison_dataset1.png)

**5. Average Unemployment Rate by Month**

![Monthly Average](visualization/average_unemployment_by_month_dataset1.png)

**6. Year-wise Average Unemployment Rate**

![Yearly Trend](visualization/yearly_unemployment_trend_dataset1.png)

### Dataset 2 – Unemployment Rate up to November 2020

**7. Unemployment Distribution**

![Unemployment Distribution Dataset 2](visualization/unemployment_distribution_dataset2.png)

**8. State-wise Average Unemployment Rate**

![State-wise Unemployment Dataset 2](visualization/state_wise_unemployment_dataset2.png)

**9. Average Employment Across Indian States**

![Average Employment](visualization/average_employment_by_state.png)

**10. Labour Participation Rate Across Indian States**

![Labour Participation](visualization/labour_participation_by_state.png)

**11. Correlation Heatmap**

![Correlation Heatmap](visualization/correlation_heatmap_dataset2.png)

**12. Top 10 Regions with Highest Unemployment**

![Highest Unemployment](visualization/top_10_unemployment_regions_dataset2.png)

**13. Top 10 Regions with Lowest Unemployment**

![Lowest Unemployment](visualization/top_10_lowest_unemployment_regions_dataset2.png)

**14. Monthly Unemployment Trend**

![Monthly Unemployment Trend Dataset 2](visualization/monthly_unemployment_trend_dataset2.png)

**15. Unemployment Before and During COVID-19**

![COVID Comparison Dataset 2](visualization/covid_unemployment_comparison_dataset2.png)

**16. Average Unemployment Rate by Region**

![Average Unemployment by Region](visualization/average_unemployment_by_region_dataset2.png)

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/MahiGupta1207/CodeAlpha_UnemploymentAnalysis.git
```

Navigate to the project directory:

```bash
cd CodeAlpha_UnemploymentAnalysis
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `01_data_understanding.ipynb` inside the `notebooks` folder to explore the analysis.

## Conclusion

This project provides an exploratory analysis of unemployment trends in India using two datasets. Through data cleaning, statistical analysis, and 16 visualizations, it highlights regional differences, monthly and yearly patterns, employment trends, and changes in unemployment during the COVID-19 period.

The project demonstrates practical skills in Python, data preprocessing, exploratory data analysis, and data visualization.

## Project Status

**Completed** – Data cleaning, exploratory data analysis, statistical analysis, and all 16 visualizations have been completed.

## Author

**Mahi Gupta**

GitHub: [MahiGupta1207](https://github.com/MahiGupta1207)