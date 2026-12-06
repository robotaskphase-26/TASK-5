# Task 5 more machine learning


<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*J82NuhOBp0yCOkU3J5Q_Jw.png" alt="Machine Learning Logo" width="500"/>
</p>

---

# 📄 Task Description  

- [First_years_Task Pdf](Task5.pdf) → Contains questions regarding Logistic Regression, k-means,SVM and PCA.

For this task, you will practice implementing Machine Learning algorithms from scratch using **NumPy**,
loading and preprocessing data using **Pandas**, and visualizing results using **Matplotlib**.

You are required to complete two sub-tasks — **Logistic Regression** and **K-Means clustering with PCA**.



## 🧠 Task 1: Logistic Regression  

### 🎯 Objective  

Predict whether a customer will subscribe to a term deposit using Logistic Regression.

You are given the **Bank Marketing** dataset, which contains customer information including age, occupation, marital status, education, account balance, and previous marketing campaign outcomes.  
Your task is to build a binary Logistic Regression model from scratch to predict whether a customer will subscribe to a term deposit.

---

---
## 🧠 Task 2: Unsupervised Learning (K-Means & PCA)  

### 🎯 Objective  

Segment credit card customers based on their spending habits, repayment behavior, cash advance usage, and credit utilization using K-Means Clustering and Principal Component Analysis (PCA).

You are given the **CC GENERAL.csv** dataset, which contains financial and transaction activity for approximately 9,000 customers—including balance, purchase frequencies, cash advances, credit limits, payments, and tenure.  
Your task is to implement both PCA and K-Means clustering completely from scratch to reduce dimensionality, determine the optimal number of clusters, and profile distinct customer segments.

---

### 📋 Tasks & Requirements

1. Load the dataset and perform exploratory data analysis.
2. Identify and handle missing values, and remove irrelevant attributes such as `CUST_ID`.
3. Implement PCA from scratch for dimensionality reduction and apply K-Means on the PCA-transformed dataset.
4. Implement K-Means clustering entirely from scratch using financial and transaction-related attributes.
5. Determine the optimal number of clusters using the Elbow Method.
6. Interpret each cluster by identifying customer types based on their financial and transaction behavior (e.g., high spenders, low-activity customers, cash-advance-dependent customers, frequent purchasers, and customers with consistent full repayments).

> **Restriction:** Do not use built-in clustering or dimensionality reduction libraries (such as `sklearn.cluster.KMeans` or `sklearn.decomposition.PCA`) for the core implementation[cite: 2, 3].

---

---
## Datasets

- [logistic regression](datasets/bank-full.csv) → Bank Marketing dataset
- [K-means Clustering and PCA](datasets/CC%20GENERAL.csv) → CC GENERAL.csv


## 🛠️ Folder Structure  

```
YourRepoName/
├── Task_5/
│ ├── Logistic_Regression/
│ │ ├── Loggistic_regression.ipynb
│ │
│ ├── K-Means/
│ │ ├── K-Means.ipynb

```
---

- Make sure all code is written and executed in **Jupyter Notebooks (.ipynb)**.
- Name your scripts meaningfully (e.g., `linear_regression.ipynb`, `logistic_regression.ipynb`).  

---

## 📚 Learning Resources  

* [Machine Learning Playlist](https://www.youtube.com/watch?v=vStJoetOxJg&list=PLkDaE6sCZn6FNC6YRfRQc_FbeQrF8BwGI) 
* [Logistic Regression](https://www.youtube.com/watch?v=S6iuhdYsGC8&t)
* [K-Means Clustering implementation](https://www.youtube.com/watch?v=5w5iUbTlpMQ&)
* [PCA implementation](https://www.youtube.com/watch?v=Rjr62b_h7S4)
* [NumPy Documentation](https://numpy.org/doc/)  
* [Matplotlib Documentation](https://matplotlib.org/stable/users/index.html)
* [Pandas Documentation](https://pandas.pydata.org/docs/) 

---

📌 **Deadline:** **[16th December]**

