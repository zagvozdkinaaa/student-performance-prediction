# Student Performance Prediction (Regression Study)

## Project Overview

---

## 🛠 Tech Stack
- **Language:** Python 3.x
- **Libraries:** Pandas, NumPy, Scikit-learn
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Lab (Anaconda)

---

## Dataset Selection
- **Dataset Name:** Student Performance
- **Source URL:** archive.ics.uci.edu/dataset/320
- **Size:** 649 rows, 33 columns

---

## Problem Type
- **Problem Type:** Regression
- **Target Variable:** G3

---

## Hypothesis
We predict that G1 and G2 are the strongest predictors of G3 (final grade), with higher values leading to a higher final grade.

---

## Planned Feature Approach
- **Features from the dataset that are identified as likely important inputs:**
G2 — second period grade, closely related to G3 (final grade)
studytime — more study time may improve grades
failures — past failures may negatively affect performance
- **Examples of categorical features that will need encoding:** sex, Mjob, Fjob, schoolsup, activities.

---

## 🔍 Key Insights from EDA
- **The "Academic Signal":** G1 and G2 grades have a massive correlation with the final grade (r > 0.8).
- **Outliers:** A spike at `G3 = 0` indicates students who missed the final exam or failed significantly.
- **Socio-economics:** Students whose parents have higher education (Level 4) tend to perform better.
- **Lifestyle Impact:** Increased alcohol consumption on weekends correlates with a decrease in high-achieving student density.

---

## 🏗 Feature Engineering
To improve model stability and reduce noise, we implemented:
1. **Alcohol Index (`alc_total`):** Combined workday and weekend alcohol consumption.
2. **Parental Education Average (`parent_edu_avg`):** Merged Mother's and Father's education levels.
3. **Encoding:** - Label Encoding for binary features (e.g., Sex, Address).
   - One-Hot Encoding for nominal features (e.g., Mother's/Father's job, Reason for choosing school).
4. **Feature Selection:** Focused on the **Top 10 features** to prevent overfitting on a small dataset (649 rows).

---

## 📈 Model Performance
We compared three models using RMSE, MAE, and $R^2$ metrics.

| Model | RMSE | MAE | $R^2$ (Test) |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | **1.1810** | **0.7422** | **0.8570** |
| Decision Tree (depth=5) | 1.4079 | 0.8515 | 0.7967 |
| KNN (k=5) | 1.5769 | 1.1092 | 0.7450 |

### Cross-Validation Results
Linear Regression proved to be the most stable model with a **CV Mean $R^2$ of 0.8465** and the lowest overfit gap. This confirms that the relationship between prior academic performance and final grades is predominantly linear.

---

## 💡 Lessons Learned
- **Simplicity Wins:** For small datasets, complex models like KNN or deep Trees can "cram" (overfit) data. Linear Regression provided the best generalization.
- **Academic Context:** Socio-demographic factors alone provide an $R^2$ of only ~0.20. Real predictive power lies in the combination of lifestyle and prior academic results (G1/G2).
- **Data Integrity:** Keeping "Zero" grades was essential for a realistic model, even though it made the RMSE higher.

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/student-performance-prediction.git](https://github.com/your-username/student-performance-prediction.git)