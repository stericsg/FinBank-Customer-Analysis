# FinBank Customer Analysis

## Project Overview

This project analyzes FinBank customer dataset to gain insights into customer demographics, credit behavior, churn patterns, and loan eligibility. The objective is to help the bank understand customer behavior, their financial standing, improve retention through the engagement pattern, and highlight potential areas of improvement.
________________________________________

## Dataset Description

The dataset contains customer information with the following key features:

•	CustomerId – Unique customer identifier

•	Surname – Customer surname (non-analytical use)

•	CreditScore – Customer’s credit score

•	Geography – Customer location (France, Germany, Spain)

•	Gender – Male or Female

•	Age – Customer’s age

•	Tenure – Years with the bank

•	Balance – Account balance

•	NumOfProducts – Number of products owned with the bank

•	HasCrCard – Whether the customer owns a credit card (1 = Yes, 0 = No)

•	IsActiveMember – Whether the customer is active (1 = Yes, 0 = No)

•	EstimatedSalary – Estimated yearly salary

•	Exited – Churn status (1 = Customer left, 0 = Retained)
________________________________________

## Analysis Conducted

#### 1. Customer Demographics

•	Distribution by Geography – Number of customers in France, Germany, and Spain.

•	Distribution by Gender – Male vs Female distribution across locations.

•	Age Analysis – Segmentation of customers into age groups (Youth, Adult, Senior).

#### 2. Credit Score Analysis

•	Categorized customers into Poor, Fair, Good, Very Good, Excellent credit groups.

•	Compared credit scores across locations and genders.

•	Analyzed how credit score distribution influences churn.

#### 3. Churn Analysis

•	Explored churn rate across:

o	Geography (Germany had the highest churn)

o	Age groups (older customers more likely to churn)

o	Credit score categories (low scores linked to churn)

o	Activity status (inactive customers churn more)

#### 4. Loan Eligibility & Risk Assessment

•	Designed a loan eligibility framework based on:
o	Age groups (young customers = lower risk tolerance)

o	Estimated salary brackets (higher income = lower risk)

o	Credit score category (direct influence on approval & risk level)

•	Created a loan status indicator (Eligible / Not Eligible).

•	Assigned risk levels (Low, Medium, High).

#### 5. Bank Products & Customer Retention

•	Analyzed the relationship between number of products owned and churn.

•	Compared credit card ownership vs churn.

•	Examined activity status impact on retention.
________________________________________

## Key Findings

•	Geography Impact: German customers had the highest churn rate.

•	Age Factor: Customers above 40 years are more likely to churn.

•	Credit Score Effect: Customers with Poor/Fair credit scores show higher churn.

•	Activity Level: Inactive members churn significantly more than active members.

•	Loan Risk: Low credit scores + low salaries + higher age groups = high loan risk.

•	Product Ownership: Customers with more than 2 products churn less frequently.
________________________________________

## Conclusion

### Overall Churn Rate

A significant portion of customers have exited, highlighting retention as a key issue for the bank.

### Demographics

- Gender: Females have a slightly higher churn rate than males, though the effect size is weak (Cramér’s V ≈ 0.11).

- Age: Older age groups show higher churn propensity, suggesting life-stage and financial needs play a role.

### Products & Services

#### Number of Products:

- Customers with 2 products are the most stable (“sweet spot”).

- Churn risk increases sharply for customers with 3+ products, possibly due to dissatisfaction or product complexity.

#### Has Credit Card: 

- Customers without a credit card churn more than those who have one.

#### IsActiveMember: 

- Active members are far less likely to churn; inactivity is a major churn driver.

### Financial Factors

#### Estimated Salary & Balance: 

- Weak or no strong direct correlation with churn — meaning churn is more behavioral/experience-driven than purely financial.

#### Credit Score: 

- Customers with poor or fair scores are slightly more likely to churn, though not the strongest driver.

### Geography

- Geography has a moderate impact on churn

- Germany has the highest churn rate (~32%), compared to France (~20%) and Spain (~12%).

### Tenure

- No significant relationship between tenure category (short, mid, long) and churn → churn happens across all tenure levels.

## Recommendations

#### 1.	Targeted Retention Campaigns

o	Focus on German customers, especially seniors with low credit scores.

o	Provide incentives for inactive members to increase engagement.

#### 2.	Credit Score Improvement Programs

o	Offer financial advisory services to help customers improve their scores.

o	Provide secured credit products for poor-score customers.

#### 3.	Loan Strategy Optimization

o	Approve loans primarily for customers in the Good–Excellent score range.

o	For Fair/Poor categories, apply stricter conditions or smaller loan limits.

#### 4.	Product Diversification

o	Encourage customers to own multiple products (savings, loans, cards) as retention strategy.

#### 5.	Churn Prediction Model (Future Work)

o	Build a machine learning model to predict churn probability.

o	Use insights to proactively retain at-risk customers.
________________________________________

## Tools & Libraries Used

•	Python

o	pandas – Data manipulation

o	numpy – Numerical operations

o	matplotlib & seaborn – Data visualization

•	Jupyter Notebook – Analysis environment
________________________________________

### How to Use

1.	Clone the repository:

2.	git clone https://github.com/stericsg/bank-customer-analysis.git

3.	Navigate into the project folder:

4.	cd bank-customer-analysis

5.	Open the Jupyter Notebook:

6.	jupyter notebook

7.	Run the analysis step by step.
________________________________________

### Author

Ekwo Eric Ginikachukwu

Contact: stericsg@gmail.com

LinkedIn: linkedin.com/in/eric-ekwo-5916a393
