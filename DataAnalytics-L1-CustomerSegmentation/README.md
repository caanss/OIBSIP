# Customer Segmentation Analysis

**Oasis Infobyte | Data Analytics Internship – Level 1, Task 2**

This project uses RFM analysis and K-Means clustering to group retail customers based on their purchasing behavior.

The Online Retail dataset contains transactions from December 2010 to December 2011. After data cleaning, 4,338 customers were included in the analysis.

### Analysis

- Data cleaning and exploration
- Recency, Frequency, and Monetary (RFM) analysis
- Log transformation and feature scaling
- K-Means clustering
- Elbow Method and Silhouette Score
- Customer segment visualizations
- Marketing recommendations

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Google Colab

### Key Findings

Four customer segments were identified:

- **High-Value Loyal:** 16.51% of customers, contributing 64.87% of sales.
- **Occasional Customers:** 27.04% of customers.
- **Recent Low-Spenders:** 19.29% of customers.
- **Inactive Low-Spenders:** 37.16% of customers.

The results suggest focusing on retaining high-value customers and testing reactivation campaigns for inactive customers.

### How to Run

Open `Customer_Segmentation_Analysis.ipynb` in Google Colab and run all cells. The dataset is loaded from the UCI Machine Learning Repository using `ucimlrepo`.

### Dataset

[Online Retail – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
