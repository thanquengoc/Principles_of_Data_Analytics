# MIS 315 – Principles of Data Analytics
## Group Project: Heart Disease Prediction (Group DNB)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thanquengoc/Principles_of_Data_Analytics/blob/main/MIS_315_Group_Project_DNB.ipynb)

---

## 1. Problem

The dataset contains clinical information of **270 patients** with **13 variables** and one target: **Heart Disease** (Presence / Absence).

The goal of this project is to:
- Find which clinical factors are related to heart disease.
- Build a **Logistic Regression** model to predict the probability that a patient has heart disease.
- Give recommendations based on the results.

---

## 2. Dataset

- **File:** `Heart_Disease_Prediction (Group Project).csv`
- **Size:** 270 rows × 14 columns
- **Variables:** Age, Sex, Chest pain type, BP, Cholesterol, FBS over 120, EKG results, Max HR, Exercise angina, ST depression, Slope of ST, Number of vessels fluro, Thallium
- **Target:** Heart Disease → Presence = 1, Absence = 0

**Data check:**
- No missing values and no duplicate rows.
- All values are reasonable; there are no 0 values in columns like Age, BP or Cholesterol.
- Classes are relatively balanced: **150 patients without heart disease (56%)** and **120 with heart disease (44%)**.
- Males significantly outnumber females in the dataset.

---

## 3. Analysis Approach

### Step 1 – Data Preparation & Exploratory Data Analysis
- Read data, check shape, descriptive statistics, data types, missing values and duplicates.
- Change "Presence" to 1 and "Absence" to 0.
- Correlation matrix with Heart Disease:
  - **Thallium (0.53)** and **Number of vessels fluro (0.46)** have the strongest positive correlation.
  - **Max HR (-0.42)** has the strongest negative correlation.
  - **FBS over 120 (-0.02)** has almost no correlation.
- Charts: heart disease proportion, gender distribution, heart disease by gender, age distribution, chest pain types, chest pain types by heart disease.

### Step 2 – Model Development
The target is binary, so **Logistic Regression** is used.
- **Model 1:** all 13 variables.
- **Model 2:** 6 variables – Sex, Chest pain type, Exercise angina, ST depression, Number of vessels fluro, Thallium.

### Step 3 – Model Assumptions (Model 2)
| Assumption | Method | Result |
|---|---|---|
| Linearity of Logit | Add x·log(x) terms for continuous variables | Met |
| Independence of Observations | Residuals vs. observation order | Met |
| No Multicollinearity | Correlation heatmap + VIF | Model 2 is more stable and the most parsimonious model |
| No Outliers | Standardized residuals and Cook's Distance | Violated (8.52% extreme cases), but these observations were kept because severe clinical cases are real |
| Large Sample Size | n > 10 × 6 / 44.4% = 135 | Met (n = 270) |

### Step 4 – Model Interpretation
- Confusion matrix, accuracy, precision, recall and F1-score.
- Odds ratios of the 6 variables.
- Predicted probability for each patient and risk levels: **Low (< 30%)**, **Medium (30–70%)**, **High (> 70%)**.

### Step 5 – Data Visualization & Recommendation
- **Insight 1:** Asymptomatic chest pain has the highest risk of heart disease.
- **Insight 2:** Male patients account for the majority of chest pain cases across all chest pain types.
- **Insight 3:** Blocked vessels + Thallium defects greatly increase heart disease risk.

---

## 4. Key Results

**Model 2 performance:** Accuracy = **84.4%** on the training data, F1-score ≈ **0.84**.

| Variable | Odds Ratio | Interpretation |
|---|---|---|
| Sex | 2.49 | Male patients have about 2.5× higher odds of heart disease than female patients |
| Chest pain type | 2.06 | Each unit increase → 2.06× higher odds |
| Exercise angina | 2.79 | Chest pain during exercise → 2.79× more likely to have heart disease |
| ST depression | 1.89 | Each unit increase → 89% higher odds |
| Number of vessels fluro | 2.81 | Each additional blocked vessel → odds increase by 181% |
| Thallium | 1.46 | Abnormal result → odds increase by 46% |

---

## 5. Recommendations

1. **Proactive Screening:** Implement mandatory cardiovascular screening for male patients over 50 years old who report asymptomatic chest pain.
2. **Prioritize Advanced Testing:** Patients with occlusion (Vessels > 0) should be prioritized for Thallium testing.
3. **Model Application:** Integrate the 6-variable model into hospital management software to tag "High Risk" patients automatically.
4. **Data:** Expand data collection for female patients to improve model accuracy for this group.

---

## 6. How to Run

Click the **Open in Colab** badge above and run all cells. The data is read directly from GitHub, so no manual upload is needed.

**Libraries:** pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn

---

## 7. Files

| File | Description |
|---|---|
| `Heart_Disease_Prediction (Group Project).csv` | Dataset |
| `MIS_315_Group_Project_DNB.ipynb` | Analysis notebook |
| `MIS 315_Group Project_DNB.pdf` | Project report |
