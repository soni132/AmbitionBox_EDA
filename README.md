# AmbitionBox EDA 📊

## Project Overview
This project performs Exploratory Data Analysis (EDA) on company data scraped from AmbitionBox.

The goal is to analyze company distribution, industries, locations, and employee ratings to find meaningful business insights.

## Dataset

The dataset contains:

- Company Name
- Employee Rating
- Service / Industry
- Location

Total Records: 9637 companies

## Data Cleaning

Performed:

- Handled missing values
- Removed duplicate records
- Cleaned location column by extracting main city
- Checked data types and dataset structure

## Exploratory Data Analysis

Analysis performed:

- Industry-wise company distribution
- Top locations by industry
- Rating distribution analysis
- Mean and median rating comparison
- Skewness analysis
- Sector-wise comparison


## Key Insights

### Industry Distribution
- IT Services & Consulting is the most listed sector, representing ~12.94% of all companies.

### IT Services & Consulting
Major locations:
- Bengaluru: 286 companies
- Hyderabad: 159 companies
- Pune: 132 companies
- Mumbai: 129 companies
- Noida: 119 companies
- Chennai: 114 companies

Insight:
- Bengaluru is the leading location for IT Services & Consulting companies.

### Engineering & Construction
- Average company rating is around 3.84/5.
- The rating distribution is left-skewed, so median is a better representation of typical ratings.

### Auto Components
- Major companies are concentrated in:
  - Pune
  - Chennai
  - Gurugram
  - Bengaluru
  - Faridabad
- Around 65.94% of Auto Components companies are located in these top cities.
- Rating distribution is slightly left-skewed.

### Overall Dataset
- Overall average company rating is around 3.72/5.
- Median rating is around 3.8/5.
- Overall ratings show slight negative skewness, indicating some lower-rated companies pull the average down.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- BeautifulSoup
  
## Project Structure 

AmbitionBox_EDA/
│
├── data/
│   └── companies.csv
│
├── notebooks/
│   └── AmbitionBox_EDA.ipynb
│
├── README.md
│
└── requirements.txt




├── notebooks/
 └── AmbitionBox_EDA.ipynb
│
├── README.md


