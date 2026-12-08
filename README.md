# Sephora Skincare Customer Behaviour Analysis

## Project Overview
This project focuses on **Customer Behaviour Analysis and Personalized Skincare Product Recommendations in the Beauty & Wellness Industry** using the Sephora product catalogue and customer review datasets.

The aim is to analyse customer reviews, ratings, skin types, product categories, and pricing patterns to understand customer preferences and explore how data analytics can support personalized skincare product discovery.

## Problem Statement
Customers have different skin types, preferences, and budgets. With a wide variety of skincare products available, identifying suitable products can be challenging.

This project analyses customer review and product data to identify useful patterns and explore a data-driven approach to personalized skincare recommendations.

## Objectives
- Analyse customer ratings and product reviews.
- Understand customer distribution across different skin types.
- Identify popular skincare products and categories.
- Analyse product pricing and rating patterns.
- Perform sentiment analysis on customer reviews.
- Explore the relationship between customer skin types and product preferences.
- Propose a personalized skincare recommendation approach.

## Dataset
The project uses Sephora product and customer review datasets.

**Data includes:**
- Product details, brands, categories, and prices.
- Customer ratings and review text.
- Customer skin types and other available profile attributes.
- Product recommendation indicators.

**Note:** The original and processed CSV files are not included in this repository because of their large file sizes. Refer to the dataset source listed in `References.md`.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob
- Jupyter Notebook

## Project Workflow
1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Customer Behaviour Analysis
5. Product and Rating Analysis
6. Sentiment Analysis
7. Key Findings and Insights
8. Proposed Personalized Recommendation Approach

## Key Findings
- The combined customer review dataset contains **1,094,187 records** after duplicate removal.
- The product catalogue contains **8,494 products**.
- The skincare analysis dataset contains **2,420 products**.
- Combination skin type has the highest number of recorded customer reviews.
- The average customer rating is approximately **4.3 out of 5**.
- Moisturizers, treatments, and cleansers are among the most reviewed product categories.
- Sentiment analysis was performed on a sample of 20,000 customer reviews.

## Repository Structure
```text
Sephora-Skincare-Data-Science-Project/
│
├── README.md
├── References.md
├── Sephora_Skincare_Customer_Analysis.ipynb
└── Sephora_Skincare_Customer_Behaviour_Analysis.docx
```

## Project Report
The detailed project report is available in the repository as a Word document.

## Limitations
- Sentiment analysis was performed on a sample of 20,000 reviews.
- Some customer profile fields contain missing values.
- The dataset does not contain complete purchase transaction information.
- The personalized recommendation approach is proposed and has not been validated as a deployed recommendation model.
- The analysis is for academic and educational purposes, not medical or clinical skincare advice.

## Conclusion
This project demonstrates how Python-based data analysis and sentiment analysis can help understand customer behaviour and skincare product preferences. The insights can support better product discovery and provide a foundation for future personalized recommendation systems.

## Author
**Gauri Shedge**  
B.E. Information Technology
