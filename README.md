# 🏙️ Census Data Analysis & Urban Planning Decision Project
## 📌 Project Overview

Governments and local councils rely on census data to understand population trends, plan infrastructure, allocate funding, and design policies that support sustainable growth. However, raw census datasets are often messy, inconsistent, and not immediately ready for analysis.

This project simulates a real-world local government analytics scenario using a mock UK census dataset from a fictional town located between two major cities. The objective is to clean, analyse, and interpret population data to support evidence-based urban planning and investment decisions.

The analysis focuses on:

- Cleaning and validating census data
- Understanding demographic and socio-economic trends
- Identifying infrastructure needs
- Recommending land development priorities
- Determining key public investment areas

---

## 🎯 Project Objectives

This project aims to transform raw census data into actionable insights that can guide local government planning decisions.

Key objectives:

- Clean and standardise census data
- Analyse population structure and trends
- Identify housing and infrastructure needs
- Evaluate commuter patterns and economic indicators
- Recommend development for an unoccupied land plot
- Recommend priority investment for the town

---

## 🗂️ Dataset Description

The dataset represents a mock census of a fictional UK town with 10,592 residents, generated to resemble realistic demographic patterns.

**Variables Included:**

- Street number and street name
- First name and surname
- Age
- Relationship to head of household
- Marital status
- Gender
- Occupation
- Infirmity
- Religion

Although inspired by historical census formats (1881), the demographic structure reflects modern population characteristics.

---

## 🧹 Data Cleaning & Preparation

Extensive preprocessing was performed to ensure data accuracy and reliability:
- Handling missing and null values
- Correcting inconsistent categorical values
- Standardising gender and marital status entries
- Reclassifying minors incorrectly labelled as married or head of household
- Converting incorrect data types (e.g., text-based numbers, float ages)
- Handling invalid or joke entries (e.g Housekeeper in religion column)
- Filling missing religion and infirmity values logically
- Ensuring compliance with UK legal standards

These steps ensured a clean and consistent dataset for reliable analysis.

---

## 📊 Exploratory Data Analysis

Comprehensive analysis was conducted to understand demographic, economic, and social patterns within the town.

**Key Areas Analysed**
- Population age distribution and age pyramid
- Marriage and divorce rates
- Religious distribution
- Household occupancy levels
- Employment and unemployment trends
- Student and commuter patterns
- Birth and death rate indicators
- Immigration and emigration trends
- Health and infirmity distribution

All analysis and visualisations were performed using Python in Jupyter Notebook.

---

## 📈 Key Results & Insights
### 👥 Population Structure

- Total population: **10,592 residents**
- Largest age group: **15–19 years (8.51%)**
- Second largest: **35–39 years (8.34%)**
- Children aged 0–4: **5.6%** of population
- Population pyramid indicates a youthful and growing population
- Slightly higher birth rate than death rate → modest population growth

There is a strong indication that the town’s population will continue growing, particularly among school-aged groups.

### 🚆 Commuter & Employment Trends

- Employed population: 53.07%
- Unemployed population: 6.24% (relatively low)
- University students: 7.06%
- Likely commuters: 60.13% of population

Because the town has no university and sits between two major cities:

- Many students commute for education
- Many professionals commute for work
- Heavy reliance on motorway transport

This indicates significant transport pressure and strong demand for improved public transport.

### 🏠 Housing & Household Insights

- Average household size: ~3 people
- Underused housing: 45.75%
- Overcrowded housing: 5.08%

Findings show:

- No urgent demand for high-density housing
- No strong need for low-density luxury housing
- Housing supply currently stable

### 🛐 Religious Distribution

- No religion: 41.13% (largest group)
- Christian: 31.30%
- Catholic: 15.92%
- Methodist: 8.23%
- Muslim and others: small minority

Conclusion:

- No strong demand for additional religious buildings
- Existing facilities are sufficient

### 💍 Marriage & Family Trends

- Married adults: 37.42%
- Divorced adults: 12.49%
- Marriage rate significantly higher than divorce rate
- Indicates relatively stable family structures

### 👶 Birth, Death & Growth Indicators

- Birth rate slightly higher than death rate
- Evolving birth rate increasing
- Growing population of school-aged children expected
- Only ~10% aged 65+ → ageing population not yet critical

---

## 🏗️ Final Recommendations
### 🏢 Land Development Recommendation: Train Station

A train station is the most suitable development for the unoccupied land.

**Justification:**

- Over 60% of residents are likely commuters
- Heavy dependence on motorways
- No local university → high student travel
- Large working-age population commuting to nearby cities
- Will reduce congestion and improve connectivity
- Supports long-term economic growth

Alternative options (housing, medical centre, religious building) showed less urgent demand based on data.

### 🎓 Investment Priority: Increase Spending on Schooling

Education investment is the top priority.

**Justification:**

- Large youth population (especially ages 0–19)
- Increasing birth rate
- Growing future school enrolment
- Low unemployment reduces urgency for job training
- Elderly population still relatively small

Investing in schooling ensures preparation for future population growth and workforce development.

---

## 🛠️ Tech Stack

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 💡 Skills Demonstrated

- Data cleaning & preprocessing
- Exploratory data analysis
- Demographic and socio-economic analysis
- Data visualisation
- Insight generation
- Evidence-based decision making
- Policy and planning analytics
- Data storytelling

---

## 🚀 How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/gabbyomekz/town-planning-census-analysis.git
cd town-planning-census-analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook census_analysis.ipynb
```
---

## 🔮 Future Improvements

- Build interactive dashboard (Power BI or Streamlit)
- Add predictive population modelling
- Integrate geospatial mapping
- Build automated reporting pipeline
- Extend analysis with time-series census data

---

## 👨<200d>💻 Author

Developed by [Gabriel Omeke]

📧 Contact: [gabrielomeke92@gmail.com](mailto:gabrielomeke92@gmail.com)

🔗 GitHub: [github.com/gabbyomekz](https://github.com/gabbyomekz)
