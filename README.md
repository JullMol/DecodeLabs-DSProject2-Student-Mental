# 🧠 Student Mental Health - Prevalence Analysis & Depression Risk Classification
**A Data Science Project developed during the DecodeLabs Virtual Internship (Task 1 to Task 5)**

---

### 📊 Project Overview
Student mental health is an increasingly critical issue in higher education. This project analyzes academic, demographic, and mental health variables collected from university students to identify key drivers of anxiety, depression, and panic attacks. We developed a machine learning classification model to proactively identify students at risk of depression based on their profiles, facilitating timely institutional outreach and counseling support.

---

### 📂 File Structure
| File Name | Format | Description | Size |
|---|---|---|---|
| `Decodelabs_DSProject2.ipynb` | Jupyter Notebook (`.ipynb`) | End-to-end notebook for data loading, preprocessing, co-occurrence analysis, visualization, and classification. | ~627 KB |
| `Student Mental health.csv` | Comma-Separated Values (`.csv`) | Survey dataset containing academic profile, demographic info, and mental health self-reports. | ~7.3 KB |
| `README.md` | Markdown (`.md`) | Comprehensive project documentation, model evaluation, and strategic institutional recommendations. | - |
| `.gitignore` | Config file | Tells git to ignore common temporary and auto-generated python/jupyter files. | - |

---

### ⚙️ Preprocessing & Feature Engineering
1. **Schema Standardization**: Cleaned and simplified survey questions into intuitive, standardized column names (e.g., `Gender`, `Age`, `CGPA`, `Study_Year`, `Marital_Status`, `Depression`, `Anxiety`, `Panic_Attacks`, `Treatment`).
2. **Text Normalization & Parsing**: Standardized academic fields, normalized gender values, and converted string responses (Yes/No) into binary indicators (1/0).
3. **Categorical Encoding**: Used Label Encoding for non-numeric fields like `Gender` and academic year.

---

### 📈 Key Clinical & Behavioral Findings
- **Prevalence Rates**: Anxiety is highly prevalent (~51%), followed by Depression (~35%) and Panic Attacks (~33%).
- **Academic Pressure**: Students in the **2.50 – 2.99 CGPA** band reported the highest average mental health scores, reflecting the high stress of academic performance.
- **The Middle-Year Slump**: **Year 2 and Year 3** students carried the highest mental health burden, while Year 1 and Year 4 reported relatively lower rates.
- **Gender Disparity**: Female students reported significantly higher rates of anxiety and depression than male students.
- **Severe Treatment Gap**: **Only ~6%** of students suffering from these conditions sought professional treatment or counseling, highlighting a massive barrier to mental health support.
- **Co-occurrence**: Depression and Anxiety show extremely high co-occurrence rates, creating compounding risks for students.

---

### 🤖 Predictive Modeling: Depression Risk Classification
We trained binary classifiers to predict depression risk (`Depression` = 1) using academic profile and other psychological markers (`Anxiety`, `Panic_Attacks`, `Gender_enc`, `Age`, etc.):

| Model | Accuracy | ROC-AUC |
|---|---|---|
| **Logistic Regression (Best Model)** | **85.71%** | **0.7959** |
| **K-Nearest Neighbors (KNN)** | 80.95% | 0.7653 |
| **Gradient Boosting** | 76.19% | 0.7347 |
| **Random Forest** | 76.19% | 0.7245 |

*Note: Logistic Regression achieved the highest accuracy (85.71%) and ROC-AUC (0.7959), offering an interpretable baseline for identifying at-risk students based on clinical indicators like Anxiety and Panic Attacks.*

---

### 💡 Strategic Institutional Recommendations
1. **Targeted Counseling Outreach**: Proactively engage Year 2 and Year 3 students during high-stress periods (e.g. midterm and finals weeks).
2. **De-stigmatize & Promote Services**: Address the 94% treatment gap by launching awareness campaigns, digital counseling resources, and anonymous mental health platforms.
3. **Academic Advising Support**: Train academic advisors to recognize signs of mental health distress, particularly among students showing academic struggles (specifically in the 2.50–2.99 CGPA band).
