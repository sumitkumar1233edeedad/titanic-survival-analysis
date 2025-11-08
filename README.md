# 🚢 Titanic Survival Analysis

This project explores the **Titanic dataset** to understand the key factors that influenced passenger survival during the tragic voyage of 1912.  
Using **Python**, **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**, it performs **data cleaning**, **exploratory data analysis (EDA)**, and **visualization** to uncover hidden insights.

---

## 🧠 Project Objective

The goal of this project is to:
- Clean and preprocess raw Titanic data.
- Analyze relationships between survival and other passenger attributes.
- Visualize data patterns using charts and plots.
- Draw meaningful insights through data storytelling.

---

## 📂 Dataset Information

**Source:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)

### Columns Overview

| Column Name | Description |
|--------------|--------------|
| `PassengerId` | Unique ID for each passenger |
| `Survived` | Survival (0 = No, 1 = Yes) |
| `Pclass` | Passenger class (1 = Upper, 2 = Middle, 3 = Lower) |
| `Name` | Passenger name |
| `Sex` | Gender |
| `Age` | Age in years |
| `SibSp` | Number of siblings/spouses aboard |
| `Parch` | Number of parents/children aboard |
| `Ticket` | Ticket number |
| `Fare` | Fare paid |
| `Cabin` | Cabin number |
| `Embarked` | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

---

## 🧩 Project Workflow

### 1️⃣ Data Preprocessing
- Loaded dataset using Pandas.  
- Checked and handled missing values (`Age`, `Cabin`, `Embarked`).  
- Cleaned duplicates and formatted data types.  
- Created new derived columns like `FamilySize` and `IsAlone` (optional).  

### 2️⃣ Exploratory Data Analysis (EDA)
Performed detailed analysis to find patterns:
- Distribution of survivors and non-survivors.  
- Survival by **gender**, **class**, **age**, and **embarkation port**.  
- Family influence on survival.  
- Correlation between numerical variables.  

### 3️⃣ Data Visualization
Used **Matplotlib** and **Seaborn** to create:
- Bar plots  
- Histograms  
- Box plots  
- Count plots  
- Correlation heatmaps  

**Example:**
```python
sns.barplot(x='Sex', y='Survived', data=df)
plt.title('Survival Rate by Gender')
plt.show()
