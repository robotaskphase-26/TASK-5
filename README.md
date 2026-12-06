# Task 5: Machine Learning & Behaviour Trees


<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*J82NuhOBp0yCOkU3J5Q_Jw.png" alt="Machine Learning Logo" width="500"/>
</p>

---

# 📄 Task Description  

- [First_years_Task Pdf](Task5.pdf) → Contains questions regarding Logistic Regression, k-means, Behaviour Trees and PCA.

For this task, you will practice implementing Machine Learning algorithms from scratch using **NumPy**, loading and preprocessing data using **Pandas**, visualizing results using **Matplotlib**, and writing a technical report on **Behaviour Trees**.

You are required to complete three sub-tasks — **Logistic Regression**, **K-Means clustering with PCA**, and a **Behaviour Trees Report**.

---

## 🧠 Task 1: Logistic Regression  

### 🎯 Objective  

Predict whether a customer will subscribe to a term deposit using Logistic Regression.

You are given the **Bank Marketing** dataset, which contains customer information including age, occupation, marital status, education, account balance, and previous marketing campaign outcomes.  
Your task is to build a binary Logistic Regression model from scratch to predict whether a customer will subscribe to a term deposit.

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

> **Restriction:** Do not use built-in clustering or dimensionality reduction libraries (such as `sklearn.cluster.KMeans` or `sklearn.decomposition.PCA`) for the core implementation.

---

## 🌳 Task 3: Behaviour Trees (Report)

### 🎯 Objective

Research and prepare a structured technical report on **Behaviour Trees (BTs)** and their role in autonomous robotics and AI decision-making.

> **Note:** Only a written report is required for this sub-task—no code implementation is needed.

---

### 📋 Report Requirements

1. **Core Concepts:** Explain how a Behaviour Tree executes using the `tick()` mechanism, the three node return statuses (`SUCCESS`, `FAILURE`, `RUNNING`), and the role of a shared **Blackboard**.
2. **Node Types:** Describe the function and use cases of:
   - **Control Flow (Composite) Nodes:** `Sequence`, `Fallback` (`Selector`), and `Parallel`
   - **Decorator Nodes:** e.g., `Inverter`, `Repeater`, `Retry`
   - **Execution (Leaf) Nodes:** `Condition` and `Action` nodes
3. **Formatting:** Submit the report as a cleanly structured **PDF** or **Markdown** file with headings, diagrams, and references.

---

## Datasets

- [Logistic Regression](datasets/bank-full.csv) → Bank Marketing dataset
- [K-Means Clustering and PCA](datasets/CC%20GENERAL.csv) → CC GENERAL.csv
- **Behaviour Trees** → No dataset required (report only)

---

## 🛠️ Folder Structure  

```
YourRepoName/
├── Task_5/
│   ├── Logistic_Regression/
│   │   └── logistic_regression.ipynb
│   ├── K-Means/
│   │   └── K-Means.ipynb
│   └── Behaviour_Trees/
│       └── behaviour_trees_report.pdf   # (or .md)
```

---

- Make sure all code for Tasks 1 and 2 is written and executed in **Jupyter Notebooks (.ipynb)**.
- Submit the Task 3 report as a **PDF** or **Markdown (.md)** file.
- Name your files meaningfully (e.g., `logistic_regression.ipynb`, `K-Means.ipynb`, `behaviour_trees_report.pdf`).  

---

## 📚 Learning Resources  

- [Machine Learning Playlist](https://www.youtube.com/watch?v=vStJoetOxJg&list=PLkDaE6sCZn6FNC6YRfRQc_FbeQrF8BwGI) 
- [Logistic Regression](https://www.youtube.com/watch?v=S6iuhdYsGC8&t)
- [K-Means Clustering implementation](https://www.youtube.com/watch?v=5w5iUbTlpMQ&)
- [PCA implementation](https://www.youtube.com/watch?v=Rjr62b_h7S4)
- [BehaviorTree.CPP – Learn the Basics](https://www.behaviortree.dev/docs/learn-the-basics/BT_basics)
- [Behavior Trees in Robotics and AI: An Introduction (arXiv)](https://arxiv.org/abs/1709.00084)
- [NumPy Documentation](https://numpy.org/doc/)  
- [Matplotlib Documentation](https://matplotlib.org/stable/users/index.html)
- [Pandas Documentation](https://pandas.pydata.org/docs/) 

---

📌 **Deadline:** **[16th December]**