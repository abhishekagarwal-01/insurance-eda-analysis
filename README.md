# Insurance Data Analysis – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on health insurance data to identify the major factors associated with annual insurance costs.

The analysis explores how age, gender, BMI, smoking habits, number of children, and geographical region are related to insurance charges.

The main objective is to understand insurance cost patterns, identify high-cost groups, and generate meaningful business insights through data analysis and visualization.

## Tools & Technologies

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical data visualization
- Jupyter Notebook

## Dataset Information

- Dataset: Medical Cost Personal Dataset (`insurance.csv`)
- Initial Records: 1,338
- Final Records: 1,337 (after removing one duplicate)
- Total Columns: 7
- Missing Values: None

### Dataset Columns

| Column | Description |
|---|---|
| age | Age of the individual |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of dependents |
| smoker | Smoking status |
| region | Residential region |
| charges | Annual insurance charges |

## Project Workflow

1. Imported required Python libraries.
2. Loaded and explored the dataset.
3. Checked dataset structure, data types, and statistical summaries.
4. Identified and handled duplicate records.
5. Checked for missing values.
6. Analyzed the impact of smoking on insurance charges.
7. Created BMI categories to compare insurance expenses.
8. Explored the relationship between age, smoking status, and insurance charges.
9. Compared total insurance expenses across different regions.
10. Generated visualizations and business insights.

## Key Findings

### 1. Smoking Impact
- Median insurance charges for smokers: 34,456.35
- Median insurance charges for non-smokers: 7,345.73
- Smokers have approximately 4.69 times higher median insurance charges.

### 2. BMI Analysis
- The Obese BMI category has the highest average insurance charges (approximately 15,572).
- The Underweight category has the lowest average charges (approximately 8,852).
- Average insurance expenses generally increase across BMI categories.

### 3. Age and Smoking Analysis
- Insurance charges generally increase with age.
- Smokers have considerably higher insurance charges than non-smokers.
- Older smokers appear among the highest-cost groups.

### 4. Regional Analysis
- Southeast: Highest total insurance charges (approximately 5.36 million).
- Northeast: Approximately 4.34 million.
- Northwest: Approximately 4.03 million.
- Southwest: Lowest total charges (approximately 4.01 million).

## Business Recommendations

- Introduce smoking cessation and awareness programs.
- Encourage fitness activities and healthy lifestyle habits.
- Promote regular preventive health checkups.
- Monitor healthcare expenses across different regions.
- Use data-driven insights to identify groups associated with higher insurance costs.

## Conclusion

This project highlights the relationship between lifestyle factors, age, BMI, and geographical region with annual health insurance expenses.

Smoking status shows the most noticeable difference in median insurance charges. BMI and age also show meaningful patterns in insurance expenses.

The analysis demonstrates how Python-based EDA and data visualization can help identify cost patterns and generate useful business insights.

## How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Keep `insurance.csv` in the same folder as the notebook.
4. Open `Insurance_EDA_Assignment.ipynb` in Jupyter Notebook.
5. Run the cells sequentially to reproduce the analysis.

## Author

**Abhishek Agarwal**

Aspiring Data Analyst | Python | SQL | Excel | Power BI


**Abhishek Agarwal**

Aspiring Data Analyst | Python | SQL | Excel | Power BI
