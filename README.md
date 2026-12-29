
# COVID-19 Healthcare Analytics Dashboard

An interactive data analytics and visualisation dashboard designed to explore COVID-19 epidemiological trends, healthcare capacity, and ICU pressure across selected countries.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Project Overview

This academic project transforms COVID-19 data into meaningful insights through data preprocessing, exploratory data analysis, statistical analysis, and interactive visualisation.

The dashboard enables users to explore epidemiological patterns and compare healthcare indicators across four countries:

- Malaysia
- Japan
- South Korea
- Israel

## Project Highlights

| Component | Details |
|---|---|
| Original Dataset | 350,000+ records |
| Countries Analysed | 4 |
| Interactive Visualisations | 6 |
| Interactive Filters | 3 |
| KPI Summary Cards | 4 |
| Dashboard Framework | Streamlit |

## Project Objectives

- Analyse COVID-19 epidemiological trends.
- Compare healthcare indicators across selected countries.
- Explore relationships between COVID-19 cases and healthcare pressure.
- Transform complex datasets into understandable visual insights.
- Develop an interactive dashboard to support data-driven exploration.

## Technical Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Missing Value Imputation
- Outlier Analysis
- Feature Engineering
- Statistical and Correlation Analysis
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

## Dashboard Features

- Interactive country and data filtering
- KPI summary cards
- Comparative analysis across four countries
- Epidemiological trend visualisation
- Healthcare and ICU indicator analysis
- Interactive charts for data exploration

## Visualisation Results

### Visualisation 1

![Visualisation 1](assets/newplot.png)

### Visualisation 2

![Visualisation 2](assets/newplot2.png)

### Visualisation 3

![Visualisation 3](assets/newplot3.png)

### Visualisation 4

![Visualisation 4](assets/newplot4.png)

### Visualisation 5

![Visualisation 5](assets/newplot5.png)

### Visualisation 6

![Visualisation 6](assets/newplot6.png)

## Dataset

The project uses COVID-19 data from Our World in Data (OWID).

Source: https://ourworldindata.org/coronavirus

- Original dataset: `Files/owid-covid-data.csv.zip`
- Processed dataset: `covid_cleaned.csv`

The original dataset was processed to prepare relevant indicators for the selected countries.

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

The dashboard uses the included cleaned dataset.

To reproduce the data preprocessing and exploratory analysis, extract the original dataset from the ZIP archive and ensure its location matches the dataset path in `owdc19.ipynb`.

## Project Limitations

- The analysis focuses on four selected countries.
- Data availability and missing values may affect comparisons.
- The analysis is based on historical data.
- ICU stress categories are project-defined analytical indicators, not clinically validated capacity thresholds.
- The dashboard is intended for educational and exploratory purposes, not clinical decision-making.

## Academic Information

- University: Albukhary International University
- Programme: Bachelor of Computer Science
- Course: Information Visualisation
- Project Type: Academic Group Project

## Project Contributors

- Htet Htet Nweni Kyaw
- Abdulkarem Abubakar Ajogal

## Acknowledgements

Special thanks to Our World in Data and the original data providers for making COVID-19 data available for research and educational analysis.
