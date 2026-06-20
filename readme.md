# Titanic Survival Analysis

## Project Overview
This project analyzes the Titanic passenger dataset to uncover patterns in survival rates using Python. The goal is to practice data cleaning, exploratory data analysis (EDA), and data visualization.

## Tools Used
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **GitHub** for version control

## Data Cleaning Steps
1. Filled missing `age` values with the **mean** age of all passengers.
2. Filled missing `embark_town` values with the **most frequent** town (mode).
3. Dropped the `deck` column because it had over 70% missing data.

## Key Insights
- **Gender**: Females had a significantly higher survival rate (~74%) compared to males (~19%).
- **Class**: 1st class passengers had a higher survival rate than 3rd class passengers.
- **Age**: The average age of survivors was slightly lower than that of non-survivors.

## Visualizations
Here are the key visual outputs from the analysis:

![Titanic Analysis](titanic_analysis.png)

## How to Run the Code
1. Make sure you have Python installed.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn