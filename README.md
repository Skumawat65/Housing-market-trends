# Housing Market Trends - King Country, USA

## Project Overview
This project analyzes house sales in King Country, USA (which includes Seattle) to understand how prices change over time and which factors affect them.

## Dataset
- **Source:** House Sales in King Country, USA (Kaggle)
- **Period:** May 2014 - May 2015
- **Size:** 21,613 records (21,612 after cleaning)
- **Main columns:** price, date, bedrooms, bathrooms, sqft_living, sqft_lot, floors, waterfront, view, condition, grade, yr_built, zipcode

## Tools Used
- Python
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## Data Cleaning
- Dropped the extra index column (Unnamed: 0)
- Filled 13 missing bedrooms and 10 missing bathrooms with the median
- Converted `date` to datetime and created year, month and year_month columns
- Removed one outlier (a house with 33 bedrooms)
- No duplicate rows found

## Analysis
1. **Median price by month** (line chart)
2. **Top 10 zipcodes by median price** (bar chart)
3. **House size vs price** (scatter plot)
4. **Correlation heatmap** of key features

## Key Findings
- **Seasonal pattern:** Prices were lowest in winter (about $425k in Feb 2015) and highest in spring (about $476k in Apr 2015).
- **Location matters:** Zipcode 98039 has the highest median price (about $1.9M).
- **Size matters:** Living area has a strong positive correlation with price (0.70).
- **Quality matters:** Construction grade (0.67) and bathrooms (0.53) are also strongly related to price, while lot size, year built and condition have almost no relationship.

## Limitations
- The data covers only one year, so long-term trends cannot be confirmed.
- Correlation shows a relationship, not a cause.

## Future Work
- Build a machine learning model to predict house prices
- Use data from more years to study long-term trends

## Project Files
```
├── housing_market_trends.ipynb   # Main analysis notebook
├── kc_house_data.csv             # Dataset
└── README.md                     # Project description
```

## How to Run
1. Clone this repository
2. Install the libraries: `pip install pandas numpy matplotlib seaborn`
3. Open the notebook in Jupyter and run all cells


**Intern ID:** CIS921
**Name:** Shalini Kumawat 
**Project:** 2 - Housing Market Trends
