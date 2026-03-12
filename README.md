# Task 4 - Data Storytelling & Statistical Validation

## Project Overview
This task focuses on combining data analysis results into a clear business story and validating insights using basic statistical methods.

The goal is to transform analytical findings into meaningful insights that can support data-driven business decisions.

---

## Objectives
- Analyze customer purchasing data
- Identify key performance indicators (KPIs)
- Perform exploratory data analysis (EDA)
- Build insights using visualizations
- Validate findings using hypothesis testing

---

## Dataset Description
The dataset contains customer purchasing information including:

- Customer ID
- Age
- Gender
- Country
- Signup Date
- Last Purchase Date
- Total Purchase Amount

This dataset helps analyze customer demographics and purchasing behavior.

---

## Data Story Insights

Key findings from the analysis include:

- The **USA generates the highest revenue** among all countries.
- Most customers fall under the **medium-value spending segment**.
- High-value customers contribute significantly to total revenue.
- Customer purchasing behavior varies across different regions.

These insights help businesses understand their customers better and improve decision-making.

---

## Hypothesis Testing

### Hypothesis

**Null Hypothesis (H0):**  
Age does not affect purchase amount.

**Alternative Hypothesis (H1):**  
Age affects purchase amount.

### Test Used
Pearson Correlation Test

### Results

- Correlation: **1.0**
- P-value: **1.0**

### Conclusion

Since the **p-value > 0.05**, we fail to reject the null hypothesis.

This suggests that **age does not significantly influence purchase amount in this dataset**.

---

## Tools Used

- Python (Pandas, SciPy)
- Power BI
- VS Code
- GitHub

---

## Project Files
