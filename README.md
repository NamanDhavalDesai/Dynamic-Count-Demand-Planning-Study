# Dynamic Count Demand Planning

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue)](https://www.python.org/)
[![Algorithms](https://img.shields.io/badge/Algorithm-Apriori%20vs%20Custom-orange)](https://en.wikipedia.org/wiki/Apriori_algorithm)

## 📌 Project Overview
In modern supply chain management, traditional demand planning often relies on historical intuition, leading to inefficient inventory levels. This project introduces a high-efficiency data mining approach to identify frequent itemsets in grocery transactions. 

The core contribution is a **customized mining algorithm** designed to outperform the standard **Apriori Algorithm** in terms of time complexity and scalability, enabling businesses to process large transactional datasets faster and more accurately.

## 🎯 Objectives
* **Optimize Demand Planning:** Utilize advanced computational power to improve forecasting accuracy.
* **Algorithm Comparison:** Benchmark a custom frequent itemset mining approach against the classical Apriori algorithm.
* **Efficiency:** Reduce execution time for large-scale transactional datasets to enhance operational responsiveness.

## 📊 Dataset Description
The project utilizes a **Groceries Dataset** representing supermarket transactions.
* **Total Records:** 38,765
* **Unique Members:** 3,898
* **Unique Dates:** 728
* **Unique Items:** 167

| Column | Description |
| :--- | :--- |
| `Member_number` | Unique identifier for the customer. |
| `Date` | The transaction date. |
| `itemDescription` | The name of the grocery item purchased. |

## 🛠️ Methodology & Steps

### 1. Data Pre-processing
* Cleaned and standardized item descriptions.
* Mapped product names to unique IDs for computational efficiency.
* Aggregated transactions by creating a unique "Key" (Member_number + Date) to group items purchased together in a single visit.

### 2. Transaction Aggregation
Individual records were transformed into transactional lists:
* **Example Key:** `1000_15-03-2015` $\rightarrow$ **Items:** `[tropical fruit, whole milk, yogurt, etc.]`

### 3. Algorithm Implementation
* **Apriori Algorithm:** Implemented as a baseline for frequent itemset mining.
* **Dynamic Count Algorithm:** Developed a custom optimized algorithm to discover association rules with lower computational overhead.

## 📈 Results & Performance
The project successfully demonstrated that the custom algorithm results in a **significantly faster time complexity** compared to the Apriori algorithm.
* **Scalability:** As the number of records increased, the execution time of the custom solution remained lower than Apriori.
* **Use Case:** This efficiency is crucial for real-time inventory management and large-scale retail analytics where data grows exponentially.

## 🚀 How to Use
1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/dynamic-count-demand-planning.git
   ```
2. **Open in Google Colab:**
   Upload the `.ipynb` file and the `Groceries.csv` dataset to your Colab environment.
3. **Run the Notebook:**
   Execute the cells to see the data preprocessing, algorithm execution, and the performance comparison graph.

## 👥 Contributors
* **Naman Desai** - Software Engineer & Data Scientist
* Team members: Anirudh Gupta, Yash Kesharwani, Taronish Foroogh, Punit Shukal, Neeraj Meka, Vinay Jain, Saiganesh Gurrapu, Devanshu Sawant, Shreedhar Joshi and Pranjal Choudhari.

---
*Date of Completion: May 23, 2023*
