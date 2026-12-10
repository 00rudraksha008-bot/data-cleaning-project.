# Data Cleaning Project (Python + pandas)

A Python script that turns a messy customer CSV file into a clean, analysis-ready dataset.

## Problem
The original file (`messy_data.csv`) had common real-world problems:
- Duplicate rows
- Inconsistent city and name spelling ("hyderabad", "HYDERABAD ", "Vizag")
- Phone numbers in many formats
- Dates in many formats ("15/02/2024", "March 3 2024", "not available")
- Missing names, emails and amounts
- Invalid emails and a negative amount

## What the script does
1. Removes extra spaces and standardizes name and city text
2. Merges city name variants (Vizag becomes Visakhapatnam)
3. Cleans phone numbers to 10 digits and marks invalid ones as blank
4. Converts all dates to one format (YYYY-MM-DD)
5. Marks invalid emails and negative amounts as blank instead of guessing
6. Removes duplicate rows (after cleaning, so hidden duplicates are caught)
7. Saves the result and prints a cleaning report

## Results
| Item | Count |
|---|---|
| Rows before | 20 |
| Rows after | 18 |
| Duplicates removed | 2 |
| Missing emails | 3 |
| Missing amounts | 4 |
| Invalid dates | 1 |

## Files
- `messy_data.csv`: original data
- `clean_data.csv`: cleaned output
- Notebook (`.ipynb`): the full code

## Tools
Python, pandas, Google Colab

## Note
Missing values are left blank, not filled with made-up numbers, so no false data enters the results.

## Need data cleaning done?
Contact me for Excel and CSV cleaning using Python.
