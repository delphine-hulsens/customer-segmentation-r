# Customer Segmentation for Marketing Activation

### Customer Analytics & Marketing Campaign Analysis with R

**Author:** Delphine Hulsens  
**Tools:** R | dplyr | ggplot2 | tidyr | lubridate  
**Dataset:** Customer Personality Analysis (Kaggle)

## View the Full Analysis

📊 [View Interactive HTML Report](https://delphine-hulsens.github.io/customer-segmentation-r/customer_analysis.html)

💻 [View R Markdown Source Code](customer_analysis.Rmd)

---

## Project Overview

How can a company identify its most valuable customers
and improve marketing campaign targeting?

This project explores customer purchasing behaviour,
spending patterns and marketing campaign responses using R.

The objective is to identify valuable customer groups
and provide actionable marketing recommendations.

## Business Questions

1. Who are our most valuable customers?
2. How does customer spending vary across the customer base?
3. Which customer profiles respond best to marketing campaigns?
4. Can previous campaign engagement help improve future targeting?

## Dataset

The original dataset contains 2,240 customers and 29 variables.

After data cleaning, 2,212 customers were retained.

The dataset includes:
- Customer demographics
- Income and household information
- Product spending
- Purchase channels
- Marketing campaign responses

## Methodology

1. Data exploration and quality assessment
2. Data cleaning and feature engineering
3. Customer profiling
4. Marketing campaign response analysis
5. Spending-based customer segmentation
6. Business recommendations

Customers were divided into two groups based on
their median recorded spending: High Spenders and Low Spenders.

## Key Findings

### 1. Customer Spending Is Highly Concentrated

High Spenders represent approximately 50% of customers
but account for around 91% of total recorded spending.

### 2. Previous Campaign Engagement Matters

Customers who previously accepted a marketing campaign
showed a response rate of 40.8%, compared with 8.3%
among customers who had never accepted a campaign.

**Response Lift: 4.9x**

### 3. High Spenders Respond More Frequently

| Customer Segment | Customers | Response Rate |
|------------------|-----------|---------------|
| High Spenders | 1,104 | 21.1% |
| Low Spenders | 1,108 | 9.0% |

High Spenders showed a response rate approximately
2.3 times higher than Low Spenders.

## Marketing Recommendations

**1. Prioritize Previously Engaged Customers**

Use previous campaign engagement as a potential
targeting criterion for future campaigns.

**2. Strengthen High-Value Customer Retention**

Develop targeted loyalty initiatives for
high-spending customers.

**3. Test Spending-Based Campaign Segmentation**

Test differentiated marketing messages for
high- and low-spending customer groups.

## Limitations

The results show associations rather than causal relationships.

Customer value was measured using recorded spending,
not actual profitability.

Additional data on campaign costs, margins and purchase
history would be required to assess financial impact.

## About This Project

This project is part of my professional transition
from a commercial background into Marketing Data Analytics.

It demonstrates my developing skills in R,
customer analysis, data visualization and
business-oriented marketing insights.

It demonstrates my developing skills in R, customer analysis, data visualization and business-oriented marketing insights.
