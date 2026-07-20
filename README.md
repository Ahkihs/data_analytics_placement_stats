<div align="center">

# 🚀 PlacementIQ
### Transforming Student Data into Placement Intelligence

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white"/>
<img src="https://img.shields.io/badge/Tableau-Ready-blue?style=for-the-badge"/>

### *Every student has a story. Every dataset has a pattern. PlacementIQ connects both.*

</div>

---

# 🌟 Why I Built This

Placement statistics usually stop at one number:

> **"Placement Rate = 82%"**

But that number doesn't answer the important questions.

- Why are some students getting placed?
- Which skills matter the most?
- Does CGPA really dominate placement?
- Are internships more valuable than certifications?
- Which student profiles need intervention before placement season?

PlacementIQ was built to answer these questions using data instead of assumptions.

---

# 🎯 Project Goals

This project performs an end-to-end analytical workflow on a student placement dataset.

✔ Data Cleaning

✔ Missing Value Treatment

✔ Duplicate Removal

✔ Outlier Detection

✔ Feature Engineering

✔ Candidate Segmentation

✔ Placement Analytics

✔ Skill Impact Analysis

✔ Tableau Ready Dataset Generation

---

# 🧩 Project Pipeline

```text
Raw Dataset
     │
     ▼
Data Exploration
     │
     ▼
Missing Value Analysis
     │
     ▼
Duplicate Detection
     │
     ▼
Outlier Handling
     │
     ▼
Feature Engineering
     │
     ▼
Correlation Analysis
     │
     ▼
Placement Analytics
     │
     ▼
Candidate Segmentation
     │
     ▼
Tableau Ready Dataset
```

---

# 📊 Dataset Snapshot

The dataset contains student information including

🎓 Academic Performance

- 10th Percentage
- 12th Percentage
- CGPA

💻 Technical Skills

- Python
- Java
- C++
- Machine Learning
- Web Development

🤝 Soft Skills

- Communication
- Teamwork
- Leadership
- Problem Solving
- Time Management

🏆 Experience

- Internships
- Projects
- Certifications
- Hackathons
- GitHub Projects

🎯 Placement Status

- Placed
- Not Placed

---

# 🔬 Data Cleaning Process

Instead of immediately jumping into visualization, the dataset first undergoes a complete preprocessing pipeline.

### ✔ Missing Values

- Numerical columns → Median Imputation
- Categorical columns → Mode Imputation

---

### ✔ Duplicate Records

Duplicate student entries are detected and removed.

---

### ✔ Outlier Treatment

Outliers are detected using the **Interquartile Range (IQR)** method.

Instead of deleting valuable observations, values are capped within acceptable bounds.

---

# 🧠 Feature Engineering

One of the highlights of this project is creating meaningful features from raw student attributes.

## 🎓 Academic Score

A weighted combination of

- 10th Percentage
- 12th Percentage
- CGPA

---

## 💻 Technical Score

Average proficiency across technical skills.

---

## 🤝 Soft Skills Score

Measures communication and workplace readiness.

---

## 🏆 Experience Score

Built using

- Internships
- Projects
- Certifications
- Hackathons
- GitHub Projects

---

## ⭐ Overall Candidate Score

Instead of judging students by CGPA alone,

PlacementIQ creates a comprehensive candidate score combining

Academic +
Technical +
Soft Skills +
Experience

---

# 📈 Exploratory Analytics

The notebook generates rich visualizations including

📊 Dataset Overview

📉 Missing Value Dashboard

📦 Outlier Analysis

🔥 Correlation Heatmaps

📈 Placement Success Trends

🎯 Skill Impact Charts

🏫 College Tier Analysis

🏙 City Tier Analysis

🎓 Branch-wise Placement Analysis

---

# 🧩 Candidate Segmentation

Students are grouped into meaningful categories instead of treating everyone equally.

| Segment | Meaning |
|---------|----------|
| 🔴 Low Potential | Needs strong intervention |
| 🟠 Medium-Low | Developing candidate |
| 🔵 Medium-High | Placement ready |
| 🟢 High Potential | Recruiter-ready profile |

Each segment includes

- Placement Rate
- Academic Performance
- Technical Strength
- Soft Skills
- Experience Level

---

# 📌 Key Insights

After analyzing the data, several interesting observations emerge.

📚 Academic performance alone does not guarantee placement.

💻 Technical skills consistently show strong influence.

🏆 Practical experience significantly boosts placement probability.

🤝 Communication and teamwork improve placement outcomes.

🎯 Students with balanced profiles outperform academically strong students lacking practical exposure.

---

# 💡 Recommendations

For Students

- Focus on projects rather than only CGPA.
- Improve communication skills.
- Participate in internships and hackathons.

For Training & Placement Cells

- Identify Low Potential students early.
- Offer targeted skill development.
- Conduct mock interviews based on candidate segment.

For Recruiters

- Evaluate overall candidate score rather than a single academic metric.

---

# 📁 Outputs

The project automatically generates

```
Placed_dataset_cleaned_final.csv
```

Cleaned dataset

---

```
Placed_Tableau_Ready.csv
```

Optimized dataset for Tableau dashboards

---

# 🛠 Tech Stack

| Category | Tools |
|-----------|--------|
| Programming | Python |
| Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Machine Learning Utilities | Scikit-learn |
| Missing Data Analysis | Missingno |
| Dashboard | Tableau |

---

# 📂 Repository Structure

```
PlacementIQ
│
├── 📁 Dataset
│
├── 📓 PlacementIQ.ipynb
│
├── 📄 Placed_dataset_cleaned_final.csv
│
├── 📄 Placed_Tableau_Ready.csv
│
├── 📄 README.md
│
└── 📄 requirements.txt
```

---

# 🚀 Future Improvements

- Placement Prediction using Machine Learning

- Resume Score Analyzer

- Company Recommendation Engine

- Streamlit Web Application

- AI Career Advisor

- Interactive Recruiter Dashboard

---

# 👩‍💻 About Me

**Shikha Yadav**

Electrical Engineering Undergraduate

National Institute of Technology Raipur

Passionate about

📊 Data Analytics

📈 Business Intelligence

🤖 Machine Learning

💡 Solving real-world problems using data

---

<div align="center">

## ⭐ If this project helped you, consider giving it a star.

### *"Data doesn't change the future. Better decisions do."*

## Live Google Colab Link: https://colab.research.google.com/drive/1vWIXcDucMBHy-nAOUDB-UoymXpDC349-?usp=sharing 

</div>
