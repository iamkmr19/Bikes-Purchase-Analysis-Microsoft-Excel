# 🚲 Bikes Purchase Analysis


> **An Excel-based data analytics project analysing 1,000 customers to uncover bike purchase patterns, customer segments and purchase propensity using data cleaning, Pivot Tables, KPI analysis and an interactive dashboard.**

---
## 📑 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🎯 Business Problem](#-business-problem)
- [🎯 Project Objectives](#-project-objectives)
- [📊 Dataset Overview](#-dataset-overview)
- [🗂️ Dataset Variables](#️-dataset-variables)
- [🧹 Data Cleaning & Preparation](#-data-cleaning--preparation)
- [📸 Dashboard Preview](#-dashboard-preview)
- [📈 KPI Analysis](#-kpi-analysis)
- [📊 Customer Analysis](#-customer-analysis)
- [🔍 Key Insights](#-key-insights)
- [💡 Business Recommendations](#-business-recommendations)
- [🛠️ Tools & Skills Demonstrated](#️-tools--skills-demonstrated)
- [🔄 Project Workflow](#-project-workflow)
- [📁 Repository Structure](#-repository-structure)
- [⚠️ Project Limitations](#️-project-limitations)
- [🚀 Future Scope](#-future-scope)
- [👨‍💻 Author](#-author)

## 📌 Project Overview

This project analyses customer demographic, financial, lifestyle, geographic and commuting characteristics to understand **bike purchase behaviour**.

The project was developed entirely in **Microsoft Excel** and follows a complete data analytics workflow:

**Raw Data → Data Cleaning → Feature Engineering → Pivot Table Analysis → KPI Calculation → Dashboard → Insights → Recommendations**

The primary objective was to identify the characteristics and customer segments associated with higher bike purchase rates and convert the analysis into actionable business recommendations.

---

## 🎯 Business Problem

A bike retailer wants to better understand its customer base and identify the characteristics associated with customers who are more likely to purchase a bike.

The available dataset contains customer-level demographic and lifestyle information. However, the raw data needs to be cleaned, structured and analysed before it can be used for effective business decision-making.

This project addresses questions such as:

- Who are the customers most likely to purchase a bike?
- Which demographic groups have the highest purchase rates?
- Does income influence bike purchasing behaviour?
- Which occupations have the strongest purchase propensity?
- Does commute distance influence purchasing?
- Which regions have stronger bike demand?
- Does marital status affect purchase behaviour?
- Does education level influence purchasing?
- Is vehicle ownership associated with bike purchases?
- Which customer segments should receive stronger marketing attention?

---

# 🎯 Project Objectives

The project objectives were to:

- Clean and prepare the raw customer dataset.
- Identify and remove duplicate records.
- Standardise categorical variables.
- Create meaningful analytical categories.
- Create **Income Band** and **Age Group** fields.
- Analyse customer purchasing behaviour across multiple dimensions.
- Calculate key performance indicators.
- Build Pivot Tables for multidimensional analysis.
- Develop an Excel dashboard.
- Identify high-performing customer segments.
- Generate actionable business recommendations.

---

# 📊 Dataset Overview

The original dataset contained **1,026 records and 13 variables**.

During data preparation, **26 duplicate customer records** were identified and removed.

The final analytical dataset therefore contains **1,000 unique customers**.

| Metric | Value |
|---|---:|
| Original Records | 1,026 |
| Duplicate Records Removed | 26 |
| Final Unique Customers | 1,000 |
| Customers Who Purchased | 481 |
| Customers Who Did Not Purchase | 519 |
| Purchase Rate | **48.1%** |
| Average Customer Income | 56,360 |
| Median Customer Income | 60,000 |
| Average Customer Age | 44.2 years |

---

# 🗂️ Dataset Variables

The dataset contains the following customer attributes:

| Variable | Description |
|---|---|
| ID | Unique customer identifier |
| Marital Status | Customer marital status |
| Gender | Customer gender |
| Income | Customer income |
| Children | Number of children |
| Education | Customer education level |
| Occupation | Customer occupation |
| Home Owner | Whether the customer owns a home |
| Cars | Number of cars owned |
| Commute Distance | Distance between home and workplace |
| Region | Customer geographic region |
| Age | Customer age |
| Purchased Bike | Whether the customer purchased a bike |

---

# 🧹 Data Cleaning & Preparation

Data cleaning was an important part of the project.

## 1. Duplicate Identification

The raw dataset contained:

```text
1,026 records
```

After identifying duplicate customer records:

```text
26 duplicate records
```

were removed.

Final dataset:

```text
1,026 → 1,000 unique customers
```

This ensured that each customer was represented only once in the final analysis.

---

## 2. Categorical Standardisation

Categorical values were standardised to make the analysis easier to interpret.

Examples included:

```text
M → Married
S → Single

F → Female
M → Male

Yes / No → Standardised categorical values
```

---

## 3. Derived Variables

Two additional analytical dimensions were created.

### Income Band

Customers were segmented into:

- Low
- Medium
- High

### Age Group

Customers were segmented into:

- Adolescent
- Adult
- Senior Citizen

These derived fields made the dashboard easier to interpret and enabled customer segmentation.

---
## 📸 Dashboard Preview

### Customer Bike Purchase Analysis Dashboard

![Customer Bike Purchase Analysis Dashboard](images/Dashboard.png)

The interactive dashboard provides a consolidated view of:

- 👥 Total Customers
- 🛒 Total Purchases
- 📊 Conversion Rate
- 💰 Average Customer Income
- 👤 Gender-wise purchase behaviour
- 🎂 Age-group analysis
- 💼 Occupation analysis
- 💰 Income-band analysis
- 🛣️ Commute-distance analysis
- 🚗 Car-ownership analysis
- 🌎 Regional analysis
- 🎓 Education analysis
- 💍 Marital-status analysis

# 📈 KPI Analysis

The dashboard contains three major KPIs.

## Total Customers

**1,000**

This represents the number of unique customers included in the final analysis.

---

## Total Bike Purchases

**481**

Out of 1,000 customers, 481 purchased a bike.

---

## Purchase Rate

**48.1%**

### Formula

```text
Purchase Rate =
(Customers Who Purchased a Bike / Total Customers) × 100
```

### Calculation

```text
(481 / 1,000) × 100 = 48.1%
```

This means approximately **48 out of every 100 customers purchased a bike**.

---

# 📊 Customer Analysis

The project analyses purchasing behaviour across multiple dimensions.

### Analysis Areas

- Gender
- Age Group
- Income Band
- Marital Status
- Education
- Occupation
- Commute Distance
- Region
- Cars Owned

The analysis primarily focuses on **purchase rate**, rather than only looking at the number of purchases.

---

# 🔍 Key Insights

## 👥 Gender

| Gender | Customers | Purchases | Purchase Rate |
|---|---:|---:|---:|
| Female | 489 | 239 | **48.9%** |
| Male | 511 | 242 | **47.4%** |

Female customers have a slightly higher purchase rate than male customers.

However, the difference is relatively small, suggesting that gender alone is not a major differentiating factor.

### Business Insight

Marketing strategy should not be heavily gender-exclusive. Other variables such as commute distance, age, region, occupation and marital status appear more useful for segmentation.

---

# 🎂 Age Group Analysis

| Age Group | Not Purchased | Purchased | Purchase Rate |
|---|---:|---:|---:|
| Adolescent | 48 | 35 | 35.5% |
| Adult | 401 | 416 | **54.1%** |
| Senior Citizen | 70 | 30 | 39.9% |

### Key Insight

**Adults** are the strongest age segment with a purchase rate of approximately **54.1%**.

The adult segment also represents the largest portion of the customer base.

---

# 💰 Income Analysis

The analysis indicates that higher-income customers generally show stronger bike purchase behaviour.

The overall analysis reports:

- Average Income: **56,360**
- Median Income: **60,000**

The project also created Income Bands:

- Low
- Medium
- High

### Key Insight

Higher-income customers show stronger purchase propensity, making income a useful supporting segmentation variable.

---

# 💍 Marital Status Analysis

| Marital Status | Purchase Rate |
|---|---:|
| Single | **54.1%** |
| Married | 42.9% |

### Key Insight

Single customers show a noticeably higher purchase rate than married customers.

This suggests marital status may be useful when creating targeted customer segments.

---

# 🎓 Education Analysis

| Education | Purchase Rate |
|---|---:|
| Bachelor's | **55.2%** |
| Graduate Degree | 54.0% |
| Partial College | 44.9% |
| High School | 44.1% |
| Partial High School | 26.3% |

### Key Insight

Customers with Bachelor's and Graduate degrees demonstrate relatively high purchase rates.

---

# 💼 Occupation Analysis

Professional workers had the strongest purchase rate among the occupation groups.

### Professional Purchase Rate

**54.3%**

### Key Insight

Professional customers represent a strong potential target segment.

Marketing messaging can focus on:

- Daily commuting
- Convenience
- Fitness
- Lifestyle
- Premium mobility

---

# 🚗 Cars Owned Analysis

Customers with **zero cars** showed a particularly high bike purchase rate:

### Purchase Rate

**61.1%**

The analysis also indicates that bike purchase propensity generally declines as car ownership increases.

### Business Interpretation

Customers with fewer cars may view bicycles as an important transportation alternative.

This creates a strong opportunity for campaigns positioning bikes as:

- Affordable transportation
- Alternative mobility
- Convenient commuting
- Cost-saving transportation

---

# 🛣️ Commute Distance Analysis

Commute distance is one of the strongest behavioural dimensions identified in the analysis.

| Commute Distance | Purchase Rate |
|---|---:|
| 0–1 Miles | 54.6% |
| 1–2 Miles | 45.6% |
| 2–5 Miles | **58.6%** |
| 5–10 Miles | 39.6% |
| 10+ Miles | **29.7%** |

### Key Insight

The **2–5 mile segment** has the highest purchase rate at approximately **58.6%**.

The **10+ mile segment** has the lowest purchase rate at approximately **29.7%**.

### Business Interpretation

The analysis suggests a strong relationship between commute distance and purchase behaviour.

Customers with shorter commutes appear more receptive to bicycles as a practical mobility option.

---

# 🌎 Regional Analysis

The dataset covers:

- North America
- Europe
- Pacific

### Regional Purchase Rates

| Region | Purchase Rate |
|---|---:|
| Pacific | **58.9%** |
| Europe | 49.3% |
| North America | 43.3% |

### Key Insight

The **Pacific region** has the strongest purchase rate at approximately **58.9%**.

North America has the largest customer base, but its lower purchase rate represents an opportunity for improvement.

---

# 👤 High-Potential Customer Profile

Based on the strongest segments identified in the analysis, a typical high-potential customer profile is approximately:

```text
Adult
Single
Professional occupation
Bachelor's or Graduate Degree
Medium-to-high income
Pacific region
2–5 mile commute
0–1 cars
```

This profile is intended as a **descriptive segmentation profile**, not as a predictive machine-learning model.

---

# 💡 Business Recommendations

## 1. Target 2–5 Mile Commuters

The 2–5 mile commute group has one of the strongest purchase rates.

Marketing campaigns can focus on:

- Daily commuting
- Convenience
- Fitness
- Short-distance mobility

---

## 2. Prioritise the Pacific Region

The Pacific region demonstrates the highest purchase rate.

Additional marketing attention can therefore be directed toward this region.

---

## 3. Target Low-Car Households

Customers with zero cars have a purchase rate of approximately **61.1%**.

Potential positioning:

> "A practical alternative for everyday transportation."

---

## 4. Focus on Adult Customers

Adults represent the strongest age segment.

Campaigns can focus on:

- Fitness
- Commuting
- Convenience
- Lifestyle
- Cost savings

---

## 5. Target Professional Customers

Professional customers have a purchase rate of approximately **54.3%**.

Potential messaging can focus on workplace commuting and lifestyle benefits.

---

## 6. Improve Conversion in North America

North America has the largest customer base but a lower purchase rate than the Pacific region.

This creates an opportunity to investigate:

- Customer preferences
- Product positioning
- Pricing
- Marketing messaging
- Local commuting patterns

---

# 📊 Dashboard

The project includes an Excel dashboard designed for management-level reporting.

### Dashboard Components

- Total Customers KPI
- Total Bike Purchases KPI
- Purchase Rate KPI
- Gender Analysis
- Age Group Analysis
- Income Analysis
- Marital Status Analysis
- Education Analysis
- Occupation Analysis
- Commute Distance Analysis
- Regional Analysis
- Car Ownership Analysis

The dashboard transforms the underlying Pivot Table analysis into a concise visual representation of customer purchasing behaviour.

---

# 🛠️ Tools & Skills Demonstrated

### Primary Tool

**Microsoft Excel**

### Data Analytics Skills

- Data Cleaning
- Data Validation
- Duplicate Removal
- Data Standardisation
- Feature Engineering
- Customer Segmentation
- Pivot Tables
- KPI Development
- Purchase Rate Analysis
- Data Visualisation
- Dashboard Development
- Business Analysis
- Insight Generation
- Business Recommendations

---

# 🔄 Project Workflow

```text
Raw Dataset
     ↓
Data Quality Check
     ↓
Duplicate Identification
     ↓
Duplicate Removal
     ↓
Data Standardisation
     ↓
Feature Engineering
     ↓
Pivot Table Analysis
     ↓
KPI Calculation
     ↓
Dashboard Development
     ↓
Customer Segmentation
     ↓
Insights
     ↓
Business Recommendations
```

---

# 📁 Repository Structure

```text
Customer-Bike-Purchase-Analysis/
Project-9-Bikes-Purchase-Analysis/
│
├── 📁 dataset/
│   └── bikes_purchase_data.xlsx
│
├── 📁 icons/
│   ├── Customers.png
│   ├── marriage.png
│   ├── pie-chart.png
│   ├── profit.png
│   ├── trolley-cart.png
│   └── user.png
│
├── 📁 images/
│   └── Dashboard.png
│
├── 📁 Report/
│   ├── Bikes Purchase Analysis.docx
│   └── Bikes Purchase Analysis.pdf
│
├── 📊 Bike Purchase Dashboard.xlsx
│
└── 📄 README.md
```

> Update the filenames according to the files actually uploaded to the repository.

---

# ⚠️ Project Limitations

This project is primarily a **descriptive analytics project**.

The analysis identifies relationships and patterns in the available data, but it does not establish causal relationships.

The dataset does not contain variables such as:

- Product price
- Sales revenue
- Marketing channel
- Campaign exposure
- Customer acquisition cost
- Website behaviour
- Previous purchase history
- Profit
- Product category

Including these variables would allow more advanced business and predictive analytics.

---

# 🚀 Future Scope

The project could be extended beyond descriptive Excel analytics.

## Predictive Analytics

A machine-learning model could be developed to predict:

```text
Probability of Bike Purchase
```

Potential models:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

---

## Customer Propensity Scoring

Each customer could be assigned a:

```text
Bike Purchase Propensity Score
```

This could help marketing teams prioritise high-probability customers.

---

## Marketing Analytics

Future versions could analyse:

- Campaign conversion
- Marketing ROI
- Customer acquisition cost
- Channel performance
- Campaign effectiveness

---

## Revenue Analytics

If transaction-level financial data becomes available, the project could be extended to:

- Revenue
- Profit
- Average Order Value
- Discount Analysis
- Product Performance
- Customer Lifetime Value



---

## 👨‍💻 Author

### Rishav Kumar Mishra

**Aspiring Data Analyst**

### Connect with me

📧 **Email:** [iamkmr1999@gmail.com](mailto:iamkmr1999@gmail.com)

🔗 **GitHub:** [github.com/iamkmr19](https://github.com/iamkmr19)

💼 **LinkedIn:** [linkedin.com/in/kmrishav19](https://www.linkedin.com/in/kmrishav19)