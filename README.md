# Global Terrorism Data Analysis (1970 - 2017)

## Project Content
This project performs an extensive **Exploratory Data Analysis (EDA)** on the United Nations Global Terrorism Database (GTD). The analysis covers over 180,000 terrorist incidents globally across nearly five decades. 

The goal is to transform raw, complex data into actionable security insights for stakeholders like government agencies, NGOs, and security firms.

## Key Features of Project
- **20+ Interactive Visualizations:** Covers Temporal, Geographic, Tactical, and Target-based analysis.
- **Production-Grade Code:** Includes robust Exception Handling (`try-except` blocks) to ensure the notebook is "Deployment Ready."
- **Clean Wrangling:** Logic for handling massive missing values (135+ columns) and feature engineering for casualty impact.
- **Business Driven:** Every visualization is accompanied by a professional insight and its potential impact on business growth.

## Tech Stack
- **Language:** Python 
- **Libraries:** - `Pandas`: Data manipulation and aggregation.
    - `NumPy`: High-performance numerical operations.
    - `Matplotlib` & `Seaborn`: Advanced data visualization and storytelling.
    - `Missingno`: Visualization of data completeness.

## Analysis of Categories used for charts
The project is divided into four strategic analytical pillars:
1. **Temporal Analysis:** Trends over years, months, and days to identify cycles of violence.
2. **Geographic Analysis:** Mapping "Hot Zones" and identifying the most vulnerable countries and cities.
3. **Weaponry & Tactics:** Comparing the lethality and success rates of different attack methods (Bombings, Hijacking, etc.).
4. **Target & Group Analysis:** Identifying which societal sectors are most at risk and tracking the most active perpetrator groups.

## Insights
- **The 2014 Spike:** A massive exponential rise in global incidents was identified post-2012, peaking in 2014.
- **Vulnerability Gap:** Private Citizens are the most targeted group but have the lowest protection levels, suggesting a major market for civilian security technology.
- **Regional Concentration:** Nearly 50% of global incidents are concentrated in South Asia and the MENA region.

## Project Structure
```text
├── Global_Terrorism_Analysis.ipynb   # Main Google Colab/Jupyter Notebook
├── /content/Global Terrorism Data.csv    # Dataset (ensure path is correct)
└── README.md                         # Project documentation
