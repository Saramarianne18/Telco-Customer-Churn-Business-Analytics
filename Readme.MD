# 📊 Telco Customer Churn Analysis

> An end-to-end Business Analytics project using **Excel, Python, and Power BI** to identify the key drivers of customer churn and provide actionable recommendations for improving customer retention.

---

# Project Overview

Customer churn is one of the biggest challenges in the telecommunications industry. Every customer who leaves results in lost revenue and increases the cost of acquiring new customers.

In this project, customer data was analyzed to understand why customers leave, identify high-risk customer groups, and provide data-driven recommendations to improve customer retention.

The project follows a complete analytics workflow, starting with Excel for data familiarization, Python for data cleaning and exploratory analysis, and Power BI for interactive dashboard development.

---

# Business Problem

The telecommunications company is experiencing a high number of customers leaving its services.

The business wanted to answer the following questions:

- Why are customers leaving?
- Which customers are most likely to churn?
- Which products or services are associated with higher churn?
- Which customer groups should the business focus on retaining?
- How can customer churn be reduced?

---

# Solution

A complete business analytics workflow was used to answer these questions.

### Microsoft Excel
- Explored the dataset
- Reviewed data quality
- Checked column structure
- Understood customer information

### Python
- Cleaned and prepared the data
- Removed inconsistencies
- Converted data types
- Performed Exploratory Data Analysis (EDA)
- Identified churn patterns
- Generated business insights

### Power BI
- Built two interactive dashboards
- Created KPI cards
- Developed executive-level visualizations
- Designed interactive filters for business users
- Presented insights through data storytelling

---

# Business Impact

The analysis identified several key opportunities to improve customer retention.

Key findings include:

- Approximately **26.6%** of customers churned.
- Customers on **Month-to-Month contracts** had the highest churn rate.
- Customers using **Electronic Check** were more likely to leave.
- Customers using **Fiber Optic Internet** experienced higher churn.
- Customers without **Technical Support** had significantly higher churn.
- Customers without **Online Security** were more likely to leave.
- Customers with shorter tenure were at greater risk of churning.
- Customers paying higher monthly charges showed higher churn.

These insights can help the business improve retention strategies, increase customer lifetime value, and reduce revenue loss.

---

# Project Objectives

The objectives of this project were to:

- Understand customer churn behavior.
- Identify the key drivers of churn.
- Explore customer demographics and service usage.
- Build interactive dashboards for decision-making.
- Provide business recommendations based on data.

---

# Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer information including:

- Customer ID
- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Online Security
- Technical Support
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Customer Churn

---

# 🛠 Tools & Technologies

| Tool | Purpose |
|------|----------|
| Microsoft Excel | Data Familiarization |
| Python | Data Cleaning & Analysis |
| Pandas | Data Manipulation |
| NumPy | Numerical Analysis |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Python Development |
| Power BI | Interactive Dashboards |
| Git & GitHub | Version Control |

---

# Project Workflow

## 1️ Data Familiarization (Excel)

The dataset was first explored in Excel to:

- Understand the dataset
- Review column names
- Identify missing values
- Check data consistency
- Understand customer attributes

---

## 2️ Data Cleaning (Python)

The data was cleaned by:

- Removing unnecessary spaces
- Converting Total Charges to numeric
- Correcting data types
- Handling missing values
- Checking duplicate records
- Standardizing categorical values
- Exporting the cleaned dataset

---

## 3️ Exploratory Data Analysis (Python)

The following business questions were answered:

### Customer Overview
- What percentage of customers churned?

### Customer Demographics
- Does gender affect churn?
- Are senior citizens more likely to churn?
- Does having a partner influence churn?

### Customer Services
- Which internet service has the highest churn?
- Does technical support reduce churn?
- Does online security improve retention?

### Customer Contracts & Payments
- Which contract type has the highest churn?
- Which payment method has the highest churn?

### Customer Spending
- Do customers with higher monthly charges churn more?
- How does customer tenure relate to churn?

### Statistical Analysis
- What relationships exist between numerical variables?

---

# 📈 Exploratory Data Analysis

## 1. Customer Churn Distribution

![Customer Churn Distribution](Images/customer_churn_distribution.png)

**Insight**

About **26.6%** of customers left the company, meaning nearly one out of every four customers churned.

---

## 2. Customer Churn Percentage

![Customer Churn Percentage](Images/customer_churn_percentage.png)

**Insight**

The churn rate is **26.6%**, highlighting customer retention as a key business priority.

---

## 3. Customer Churn Rate by Gender

![Customer Churn by Gender](Images/Customer_churn_rate_by_gender.png)

**Insight**

Male and female customers showed nearly identical churn rates, indicating gender has little influence on churn.

---

## 4. Customer Churn Rate by Contract Type

![Contract Type](Images/Customer_churn_rate_by_contract_type.png)

**Insight**

Month-to-Month contracts recorded the highest churn, while one-year and two-year contracts retained significantly more customers.

---

## 5. Customer Churn Rate by Payment Method

![Payment Method](Images/Customer_churn_rate_by_payment_method.png)

**Insight**

Customers paying by Electronic Check experienced the highest churn rate.

---

## 6. Customer Churn by Internet Service

![Internet Service](Images/Customer_churn_by_internet_service.png)

**Insight**

Fiber Optic customers were considerably more likely to leave than DSL or customers without internet service.

---

## 7. Customer Churn by Technical Support

![Technical Support](Images/Customer_churn_by_technical_support.png)

**Insight**

Customers without technical support were much more likely to churn.

---

## 8. Customer Churn by Online Security

![Online Security](Images/Customer_churn_by_online_security.png)

**Insight**

Customers with online security services had much higher retention rates.

---

## 9. Customer Churn by Partner Status

![Partner Status](Images/Customer_churn_by_partner_status.png)

**Insight**

Customers with partners were generally more likely to remain with the company.

---

## 10. Customer Churn by Senior Citizen Status

![Senior Citizen](Images/Customer_churn_by_senior_citizen_status.png)

**Insight**

Senior citizens showed a relatively higher likelihood of churning than non-senior customers.

---

## 11. Customer Tenure by Churn Status

![Customer Tenure](images/Customer_churn_tenure_by_churn_status.png)

**Insight**

Customers who churned typically had much shorter tenures than those who stayed.

---

## 12. Monthly Charges by Churn Status

![Monthly Charges](Images/Monthly_charges_by_churn_status.png)

**Insight**

Customers who churned generally paid higher monthly charges.

---

## 13. Correlation Between Numerical Variables

![Correlation Heatmap](Images/Correlation_btwn_Key_Numerical_variables.png)

**Insight**

Customer tenure has a strong positive relationship with total charges, showing that retaining customers increases their lifetime value.

---

# Power BI Dashboards

## Dashboard 1 – Executive Overview

This dashboard provides a high-level overview of customer churn.

### KPIs

- Total Customers
- Customers Churned
- Customers Retained
- Churn Rate
- Average Monthly Charges
- Average Customer Tenure

### Visualizations

- Customer Churn by Contract Type
- Customer Churn by Payment Method
- Customer Churn by Internet Service
- Customer Churn Distribution
- Interactive Filters

---

## Dashboard 2 – Key Drivers of Churn

This dashboard focuses on identifying the main factors influencing customer churn.

### KPIs

- Average Total Charges
- Average Monthly Charges
- Average Customer Tenure

### Visualizations

- Average Customer Tenure by Churn Status
- Average Monthly Charges by Churn Status
- Customer Churn by Technical Support
- Customer Churn by Online Security
- Executive Business Insights
- Interactive Filters

---

# Business Recommendations

Based on the analysis, the following recommendations are suggested:

- Encourage customers to move from Month-to-Month to longer-term contracts.
- Improve customer engagement during the first year of service.
- Review pricing strategies for customers with high monthly charges.
- Promote Technical Support and Online Security services.
- Investigate customer experience among Fiber Optic users.
- Encourage customers to use more reliable payment methods than Electronic Check.

---

# Dashboard Preview

## Dashboard 1

![Dashboard 1](Dashboard/Dashboard.png)

---

## Dashboard 2

![Dashboard 2](Dashboard/Dashboard_2.png)

---

# Repository Structure

```
Telco-Customer-Churn-Analysis
│
├── Data
│   ├── Telco-Customer-Churn.csv
│   └── Telco_Customer_Churn_Cleaned.csv
│
├── notebooks
│   └── Telco_Customer_Churn_Analysis.ipynb
│
├── powerbi
│   └── Telco_Customer_Churn.pbix
│
├── images
│   ├── dashboard1.png
│   └── dashboard2.png
│
├── presentation
│   └── Telco_Customer_Churn_Presentation.pptx
│
├── report
│   └── Telco_Customer_Churn_Report.pdf
│
└── README.md
```

---

# Skills Demonstrated

- Business Analytics
- Data Cleaning
- Exploratory Data Analysis
- Business Intelligence
- Data Visualization
- Dashboard Design
- Data Storytelling
- Customer Analytics
- Power BI
- Python
- Excel
- Git & GitHub

---

# Author

**Marianne Sarange Ongondi**

---

# 📄 License

This project was developed for educational, portfolio, and learning purposes as part of the AnalystLab Africa Business Analytics Program.