# COVID-19 Healthcare Analytics Dashboard

An interactive data analytics and visualisation dashboard designed to explore COVID-19 epidemiological trends, healthcare capacity, and ICU pressure across selected countries.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Live Demo

[![Open Dashboard](https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://covid19-healthcare-dashboard.streamlit.app)

Explore the interactive COVID-19 Healthcare Analytics Dashboard online.

## Project Overview

This academic project transforms COVID-19 data into meaningful insights through data preprocessing, exploratory data analysis, statistical analysis, and interactive visualisation.

The dashboard enables users to explore epidemiological patterns and compare healthcare indicators across four countries:

- Malaysia
- Japan
- South Korea
- Israel

![Dashboard Overview](Screenshots/01_dashboard_overview.png)

## Project Highlights

| Component | Details |
|---|---|
| Original Dataset | 350,000+ records |
| Processed Dataset | 3,660 country-days |
| Countries Analysed | 4 |
| Analysis Period | September 2020 – March 2023 |
| Interactive Visualisations | 6 |
| Interactive Filters | 3 |
| KPI Summary Cards | 4 |
| Dashboard Tabs | 4 |
| Dashboard Framework | Streamlit |

## Project Objectives

- Analyse COVID-19 epidemiological trends.
- Compare healthcare indicators across selected countries.
- Explore relationships between ICU pressure and mortality.
- Identify periods of elevated healthcare pressure.
- Transform complex datasets into understandable visual insights.
- Develop an interactive dashboard to support data-driven exploration.

## Technical Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Missing Value Imputation
- Outlier Analysis
- Feature Engineering
- Statistical and Correlation Analysis
- Population-Adjusted Data Analysis
- Interactive Data Visualisation
- Dashboard Development

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and application development |
| Pandas | Data manipulation and cleaning |
| Plotly | Interactive data visualisation |
| Streamlit | Dashboard development |
| Jupyter Notebook | Exploratory data analysis |
| Git and GitHub | Version control and documentation |

## Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering
5. Statistical Analysis
6. Data Visualisation
7. Interactive Dashboard Development
8. Local Application Testing

## Dashboard Features

- Interactive country selection
- Customisable surveillance timeline
- Population-adjusted and raw measurement scales
- Four dynamic KPI summary cards
- Comparative analysis across four countries
- Epidemiological trend visualisation
- ICU pressure and mortality analysis
- Statistical distribution and outlier analysis
- ICU stress classification
- Descriptive statistics and filtered dataset preview

## Dashboard Screenshots

### 1. Dashboard Header and Key Performance Indicators

Displays selected countries, surveillance country-days, peak ICU load, and country-days exceeding the project-defined ICU pressure threshold.

![Dashboard Header](Screenshots/00_dashboard_header.png)

### 2. Longitudinal Trends and ICU Analysis

Interactive line chart showing ICU patient trends across selected countries over time.

![Dashboard Overview](Screenshots/01_dashboard_overview.png)

### 3. ICU Capacity and Mortality Relationship

Scatter plot exploring the relationship between ICU patients per million and daily deaths per million.

![ICU Mortality Relationship](Screenshots/02_icu_mortality_relationship.png)

### 4. Statistical Distribution and Outlier Analysis

Histogram and box plot comparing ICU patient distributions, medians, quartiles, and outliers across countries.

![Distribution and Outlier Analysis](Screenshots/03_distribution_outlier_analysis.png)

### 5. ICU Stress Regimes

Bar chart and donut chart displaying the distribution of project-defined ICU stress categories.

![ICU Stress Regimes](Screenshots/04_icu_stress_regimes.png)

### 6. Summary Statistics and Dataset Preview

Country-level descriptive statistics and an interactive preview of the filtered dataset.

![Summary Statistics](Screenshots/05_summary_statistics.png)

## Visualisation Results

### Visualisation 1 – Histogram

Frequency distribution of ICU patients per million.

![Histogram](assets/newplot.png)

### Visualisation 2 – Box Plot

Comparison of ICU patient distributions, medians, quartiles, and outliers.

![Box Plot](assets/newplot2.png)

### Visualisation 3 – Line Chart

Longitudinal trends in ICU patients per million across selected countries.

![Line Chart](assets/newplot3.png)

### Visualisation 4 – Scatter Plot

Relationship between ICU patients per million and daily deaths per million.

![Scatter Plot](assets/newplot4.png)

### Visualisation 5 – Bar Chart

Comparison of country-days across different ICU stress categories.

![Bar Chart](assets/newplot5.png)

### Visualisation 6 – Donut Chart

Overall proportion of country-days within each ICU stress category.

![Donut Chart](assets/newplot6.png)

## Dataset

The project uses COVID-19 data from Our World in Data (OWID).

**Data Source:** [Our World in Data – Coronavirus Pandemic](https://ourworldindata.org/coronavirus)

- Original dataset: `Files/owid-covid-data.csv.zip`
- Processed dataset: `covid_cleaned.csv`
- Analysis period: 1 September 2020 – 4 March 2023
- Selected countries: Malaysia, Japan, South Korea, and Israel

The original dataset was processed to prepare relevant epidemiological and healthcare indicators for the selected countries.

### Key Data Variables

| Variable | Description |
|---|---|
| location | Country name |
| date | Observation date |
| total_cases | Cumulative COVID-19 cases |
| total_deaths | Cumulative COVID-19 deaths |
| new_cases | Daily reported cases |
| new_deaths | Daily reported deaths |
| icu_patients | Number of ICU patients |
| hosp_patients | Number of hospitalised patients |
| population | Country population |
| total_vaccinations | Cumulative vaccine doses administered |
| cases_per_million | Population-adjusted case indicator |
| icu_per_million | ICU patients per million population |
| deaths_per_million | Population-adjusted mortality indicator |
| vax_per_hundred | Vaccination doses per hundred people |
| icu_stress_level | Project-defined ICU stress category |

## Repository Structure

```text
covid19-healthcare-dashboard/
├── assets/
│   ├── newplot.png
│   ├── newplot2.png
│   ├── newplot3.png
│   ├── newplot4.png
│   ├── newplot5.png
│   └── newplot6.png
├── Files/
│   └── owid-covid-data.csv.zip
├── Screenshots/
│   ├── 00_dashboard_header.png
│   ├── 01_dashboard_overview.png
│   ├── 02_icu_mortality_relationship.png
│   ├── 03_distribution_outlier_analysis.png
│   ├── 04_icu_stress_regimes.png
│   └── 05_summary_statistics.png
├── app.py
├── covid_cleaned.csv
├── owdc19.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/htet-htet-nweni-kyaw/covid19-healthcare-dashboard.git
```

### 2. Navigate to the project directory

```bash
cd covid19-healthcare-dashboard
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the dashboard

```bash
streamlit run app.py
```

### 5. Open the dashboard

The application should automatically open in your browser.

If it does not, navigate to:

```text
http://localhost:8501
```

The dashboard uses the included cleaned dataset.

To reproduce the data preprocessing and exploratory analysis, extract the original dataset from the ZIP archive and ensure its location matches the dataset path in `owdc19.ipynb`.

## Project Status

- Data preprocessing completed
- Exploratory data analysis completed
- Statistical visualisations completed
- Interactive dashboard developed
- Local dashboard successfully launched
- GitHub repository and documentation prepared

## Project Limitations

- The analysis focuses on four selected countries.
- Data availability and missing values may affect comparisons.
- The analysis is based on historical data rather than real-time surveillance.
- Population-adjusted indicators do not directly measure available hospital or ICU bed capacity.
- ICU stress categories are project-defined analytical indicators, not clinically validated capacity thresholds.
- Observed statistical relationships do not establish causation.
- The dashboard is intended for educational and exploratory purposes, not clinical decision-making.

## Future Improvements

- Expand the analysis to additional countries.
- Integrate updated epidemiological datasets.
- Incorporate additional healthcare capacity indicators.
- Explore time-series forecasting techniques.
- Deploy the dashboard online for remote access.

## Academic Information

- **University:** Albukhary International University
- **Programme:** Bachelor of Computer Science
- **Course:** CCS3133 Information Visualisation
- **Project Type:** Academic Group Project

## Project Contributors

- [Htet Htet Nweni Kyaw](https://github.com/htet-htet-nweni-kyaw)
- Abdulkarem Abubakar Ajogal

## Acknowledgements

Special thanks to Our World in Data and the original data providers for making COVID-19 data available for research and educational analysis.
