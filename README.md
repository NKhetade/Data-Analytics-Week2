# Titanic Dataset Analysis – Week 2

## Project Overview
This project analyses the Titanic passenger dataset using spreadsheet formulas and Pivot Table-style summaries. It was prepared for **Week 2: Analyse with Formulas** of a Data Analytics Internship.

## Dataset
- File: `Titanic_Dataset.csv`
- Records: 891
- Original columns: 12
- Additional analysis columns: `Survival_Status`, `Class_Name`, and `Age_Group`
- Dataset source: [Titanic training data on GitHub](https://github.com/AchilleasDeli/titanic-dataset/blob/main/train.csv)

## Objectives
1. Use at least eight spreadsheet formulas to calculate key metrics.
2. Create two grouped summaries to answer analysis questions.
3. Write findings in simple sentences.
4. Prepare a 2–3 page project report.

## Formulas Used
- `COUNTA` – count passenger records
- `SUM` – total ticket fares
- `AVERAGE` – average passenger age
- `COUNTIF` – count survivors, non-survivors and female passengers
- `SUMIF` – sum fares for First Class
- `MAX` / `MIN` – highest and lowest recorded age
- `IF` – create a survival label
- `VLOOKUP` – map passenger class to its name

## Pivot-Style Summaries
1. Survival outcome by gender (counts and survival rate).
2. Survival rate and passenger count by passenger class.

## Key Findings
- Total passenger records: 891
- Survivors: 342 (38.4%)
- Non-survivors: 549 (61.6%)
- Average recorded age: 29.70 years
- Female survival rate: 74.2%
- Male survival rate: 18.9%
- Highest class survival rate: First Class (63.0%)

## Files
- `Titanic_Week2_Analysis.xlsx` – workbook with data, formulas, summaries and findings
- `Titanic_Dataset.csv` – dataset with analysis helper columns
- `Titanic_Week2_Project_Report.docx` – 2–3 page report
- `pivot_gender_preview.png` and `pivot_class_preview.png` – summary table images for reference

## How to Use
1. Open the Excel workbook in Microsoft Excel or upload it to Google Sheets.
2. Check the `Formula_Analysis` worksheet. Formula cells recalculate when opened in Excel.
3. Review `Pivot_Analysis` and `Findings`.
4. If native PivotTables are required, follow the instructions above to insert them.
5. Upload the workbook to Google Drive/OneDrive and add its share link to the report.

## Note
The `Age` column contains missing values. Average age calculations exclude blank cells. Findings are descriptive and should not be interpreted as proof of causation.
