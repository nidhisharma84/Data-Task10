# Task 10: Exploratory Data Analysis (EDA) – House Price India Dataset

## 📌 Objective
The objective of this task is to perform Exploratory Data Analysis (EDA) on the House Price India dataset to understand the data, identify patterns, detect outliers, and prepare a cleaned dataset for further analysis.

---

## 🛠 Tools & Libraries Used
- Python
- Google Colab
- pandas
- numpy
- matplotlib

---

## 📂 Dataset
**House Price India Dataset**

The dataset contains information related to house characteristics such as living area, number of bedrooms, house grade, nearby facilities, and house price.

---

## 🔍 Steps Performed

1. Loaded the dataset and checked its shape, structure, and basic information.
2. Viewed sample rows to understand column meanings.
3. Generated descriptive statistics to understand data distribution.
4. Calculated missing value percentages for each column.
5. Visualized data using histograms and boxplots.
6. Detected outliers in the `Price` column using the IQR (Interquartile Range) method.
7. Created an outlier flag column for price.
8. Handled outliers by capping extreme values instead of removing them.
9. Performed correlation analysis to understand relationships between variables.
10. Exported the cleaned dataset for future use.

---

## 📊 Key Findings
- House prices show a right-skewed distribution.
- Outliers were present in the `Price` column.
- Living area and house grade have strong positive correlation with price.
- Some features show weak correlation with house price.
- Capping outliers helped preserve valuable data.

---

## 📁 Files in This Repository
- `task10_eda.ipynb` → Python notebook containing EDA code
- `cleaned_dataset.csv` → Cleaned dataset after outlier handling
- `eda_findings.txt` → Summary of EDA findings
- `README.md` → Project overview and explanation

---

## ✅ Conclusion
This task helped in understanding the importance of EDA, handling missing values and outliers, and interpreting correlations. The cleaned dataset is now ready for further analysis or modeling.
