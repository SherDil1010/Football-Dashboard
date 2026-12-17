# International Men's Football Dashboard
EDA Course Project | Rana Sher Dil Humyaun | SAP ID: 70177699

## Install
    python -m pip install -r requirements.txt

## Run
Open a terminal in this folder, then:

    python -m streamlit run app.py

## Dataset
- File: data/results.csv
- Source: https://github.com/martj42/international_results (maintained by martj42)
- License: CC0 1.0 (public domain)
- Downloaded: 17 December 2026. 50,093 matches, 30 November 1872 to 17 November 2026.
- Columns: 9 in the original file. Cleaning adds year, decade, total_goals, goal_difference, outcome and venue.

## Cleaning
Text is trimmed, types are converted, and rows without a date or score and duplicate results are removed.
This download had no missing values and no exact duplicates, so no rows were removed.

## Main insights
1. Home advantage: the home side won 50.8% of matches on home ground. At neutral venues the first-listed side won 44.1%.
2. Scoring fell from 4.00 goals per match in the 1950s to 2.53 in the 1980s, and is 2.74 in the 2020s.
3. Brazil has the most wins (676), ahead of England (636) and Germany (604).
4. Friendlies are the largest category, at 36% of all matches.
