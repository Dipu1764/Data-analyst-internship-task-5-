# Data-analyst-internship-task-5-
Exploratory Data Analysis on Titanic dataset


# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project explores the **Titanic dataset** to uncover patterns, relationships, and survival trends.  
It focuses on **data exploration** and **visual analysis** using Python libraries like Pandas, Matplotlib, and Seaborn.

---

## 📂 Dataset Information
- **Source:** Kaggle Titanic Dataset
- **Records:** 891
- **Features:** 12
- **Feature Types:**
  - **Categorical:** `Survived`, `Sex`, `Embarked`, `Pclass`
  - **Numerical:** `Age`, `Fare`, `SibSp`, `Parch`
  - **Text:** `Name`, `Ticket`, `Cabin`

---

## 🛠️ Steps in Analysis
1. **Data Loading & Inspection**  
   - `.info()`, `.describe()`, `.value_counts()` to understand structure and summary statistics.
   
2. **Data Cleaning**  
   - Handling missing values in `Age`, `Embarked`, and `Cabin`.
   - Removing duplicates and adjusting data types.

3. **Univariate Analysis**  
   - Histograms & boxplots for Age, Fare, SibSp, and Parch.

4. **Bivariate/Multivariate Analysis**  
   - Scatterplots, heatmaps, and pairplots to identify relationships.
   - Survival analysis by gender, class, and fare.

5. **Observations**  
   - Insights written for each visualization.

---

## 📊 Key Findings
- **Gender:** Females had a much higher survival rate than males.
- **Class:** 1st-class passengers had the highest survival rates; 3rd-class the lowest.
- **Fare:** Higher fares were linked to higher survival chances.
- **Age:** Younger passengers, especially children, survived at higher rates.
- **Travel Companions:** Slightly higher survival for those traveling with family.

---

## 📸 Example Visualizations
| Visualization | Insight |
|---------------|---------|
| **Survival by Gender (Countplot)** | Females survived more often than males. |
| **Fare vs Survival (Boxplot)** | Higher fares linked to higher survival probability. |
| **Correlation Heatmap** | Fare positively correlated with survival; Pclass negatively correlated with fare. |

---

## 📦 Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**


