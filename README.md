# 🌍 Global Air Pollution Analysis

An end-to-end data analysis project exploring air quality indicators across cities and countries worldwide using the Global Air Pollution dataset.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Results & Insights](#results--insights)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)

---

## Overview

This project performs a comprehensive analysis of global air pollution data, covering data cleaning, exploratory data analysis (EDA), KPI computation, descriptive statistics, and dashboarding. The goal is to uncover patterns in air quality across regions and support data-driven environmental policy decisions.

---

## Dataset

**File:** `global_air_pollution.xlsx`

The dataset contains city-level air pollution measurements across multiple countries, with the following key columns:

| Column | Description |
|---|---|
| `Country` | Country name |
| `City` | City name |
| `AQI Value` | Overall Air Quality Index score |
| `AQI Category` | AQI classification (Good, Moderate, Unhealthy, etc.) |
| `CO AQI Value` | Carbon Monoxide AQI score |
| `Ozone AQI Value` | Ozone AQI score |
| `NO2 AQI Value` | Nitrogen Dioxide AQI score |
| `PM2.5 AQI Value` | Fine particulate matter AQI score |

**AQI Categories:**
- 🟢 Good (0–50)
- 🟡 Moderate (51–100)
- 🟠 Unhealthy for Sensitive Groups (101–150)
- 🔴 Unhealthy (151–200)
- 🟣 Very Unhealthy (201–300)
- ⚫ Hazardous (301+)

---

## Project Workflow

### 1. 🔍 Data Understanding & Exploration
- Reviewed dataset structure, shape, and data types
- Identified pollution indicators and their distributions
- Performed initial statistical summaries

### 2. 🧹 Data Cleaning & Preparation
- Handled missing values in pollution indicators
- Removed duplicate city/country records
- Standardized column names using underscores
- Corrected data types for numeric fields
- Created derived columns:
  - **Pollution Level Category** — categorical grouping of AQI values
  - **Pollution Index** — composite pollution metric
- Detected and analyzed outliers using boxplots

### 3. 📊 KPI & Indicator-Based Analysis
- Average Pollution Level globally and by region
- Maximum and Minimum Pollution by Country
- Countries with High Pollution Levels
- Regional Average Pollution comparison
- Global Pollution Index computation

### 4. 📈 Descriptive Statistics
Computed the following for all major pollution indicators:
`count` · `mean` · `median` · `min` · `max` · `variance` · `standard deviation` · `skewness`

### 5. 📉 Charts & Dashboarding
- Country-wise pollution level bar charts
- Regional pollution comparison
- Top polluted countries ranking
- Pollution category distribution (pie/donut chart)

---

## Key Features

- Multi-pollutant analysis covering CO, Ozone, NO2, and PM2.5
- Derived metrics and custom categorization
- Outlier detection with visualizations
- Regional and country-level aggregations
- Clean, dashboard-ready charts

---

## Technologies Used

- **Python** — core programming language
- **Pandas** — data manipulation and cleaning
- **NumPy** — numerical computations
- **Matplotlib / Seaborn** — data visualization
- **openpyxl** — Excel file handling
- **Jupyter Notebook** — interactive analysis environment

---

## Results & Insights

- Cities in **South Asia** (India, Pakistan) and **North Africa** (Egypt) consistently rank among the most polluted, with AQI values frequently in the Unhealthy to Very Unhealthy range.
- Cities in **Northern Europe** (Finland, Netherlands, Poland) and **parts of the Americas** show predominantly Good to Moderate AQI levels.
- **PM2.5** is the dominant contributor to high overall AQI scores across most cities.
- The analysis supports targeted, region-specific environmental policy interventions.

---

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### Run the Analysis

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/global-air-pollution-analysis.git
   cd global-air-pollution-analysis
   ```

2. Place the dataset in the project root:
   ```
   global_air_pollution.xlsx
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open and run the analysis notebook.

---

## Project Structure

```
global-air-pollution-analysis/
│
├── global_air_pollution.xlsx          # Raw dataset
├── Global_Air_Pollution_Analysis.ipynb  # Main analysis notebook
├── Global_Air_Pollution_Project_Documentation.docx  # Project documentation
├── README.md                          # Project overview (this file)
└── outputs/
    └── charts/                        # Exported visualizations
```

---

## 📄 License

This project is for educational and analytical purposes.

---

## 🙋 Author

Feel free to open an issue or submit a pull request if you have suggestions or improvements!
