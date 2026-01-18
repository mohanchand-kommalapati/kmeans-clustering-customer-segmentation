
# Customer Segmentation using K-Means Clustering

## Project Overview

Customer segmentation is a key application of unsupervised learning that helps businesses understand customer behavior and design targeted strategies.
This project applies K-Means clustering on retail transaction data to identify distinct customer segments based on purchasing behavior.

The project also uses the Hopkins Statistic to validate whether the data is suitable for clustering before applying K-Means.

---

## Problem Statement

Given retail transaction data, segment customers into meaningful groups based on their purchasing behavior to support targeted marketing and business decision-making.

* Problem Type: Unsupervised Learning
* Technique Used: K-Means Clustering
* Business Objective: Identify distinct customer groups for personalized marketing strategies

---

## Dataset Description

The dataset contains retail transaction–level information used to analyze customer purchasing patterns.

Typical features include:

* Purchase frequency
* Monetary value
* Transaction behavior metrics

> Note: The dataset is used for educational and analytical purposes.

---

## Tools & Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib & Seaborn
* Scikit-learn
* SciPy
* Jupyter Notebook

---

## Approach & Methodology

### 1. Data Understanding

* Reviewed transaction-level features
* Identified variables relevant for customer behavior analysis

### 2. Data Preprocessing

* Handled missing values
* Scaled numerical features
* Prepared data for distance-based clustering

### 3. Clustering Tendency Check

* Applied Hopkins Statistic to assess clusterability
* Confirmed data suitability for clustering

### 4. Exploratory Data Analysis (EDA)

* Analyzed feature distributions
* Identified initial patterns in customer behavior

### 5. K-Means Clustering

* Determined optimal number of clusters using:

  * Elbow Method
  * Silhouette Analysis
* Built K-Means clustering model

### 6. Cluster Evaluation & Interpretation

* Analyzed cluster centroids
* Profiled customer segments
* Interpreted clusters from a business perspective

---

## Key Insights

* Customers can be grouped into distinct segments based on purchasing behavior
* High-value and frequent buyers form clearly separable clusters
* Different segments exhibit unique spending and frequency patterns
* Clustering results can directly support targeted marketing strategies

---

## Business Value

This project demonstrates how unsupervised learning can be used to:

* Understand customer purchasing behavior
* Identify high-value customer segments
* Enable personalized marketing and retention strategies
* Support data-driven business decisions

---

Author

Mohan Chand Kommalapati

Aspiring Data Scientist | Machine Learning Enthusiast
