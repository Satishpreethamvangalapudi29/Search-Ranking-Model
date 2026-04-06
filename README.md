# Learning to Rank with LightGBM (LambdaMART)

## 📌 Project Overview

This project implements a **Learning-to-Rank system using LightGBM (LambdaMART)** on the **MSLR-WEB10K dataset**.
The goal is to rank documents (web pages) based on their relevance to a given query, similar to how search engines rank results.

The model is optimized using the **NDCG (Normalized Discounted Cumulative Gain)** metric, which is widely used in information retrieval systems.

---

## 🧠 Objective

To build a ranking model that:

* Learns from query-document pairs
* Predicts relevance scores
* Produces better ranking results compared to a baseline feature

---

## 📊 Dataset

**MSLR-WEB10K (Microsoft Learning to Rank dataset)**

* Contains query-document pairs with relevance labels (0–4)
* Each query is associated with multiple documents
* Data is stored in **LIBSVM format**
* Features represent various ranking signals (e.g., BM25, TF-IDF, etc.)

Dataset is automatically downloaded using **KaggleHub**.

---

## ⚙️ Workflow

### 1. Data Download

* Dataset is automatically downloaded from Kaggle
* Uses **Fold1** for training and testing

### 2. Data Loading

* Loaded using `load_svmlight_file`
* Extracted:

  * Features (X)
  * Labels (y)
  * Query IDs (qid)

### 3. Data Preprocessing

* Converted sparse data to dense format
* Limited number of rows for faster execution
* Grouped data by Query IDs for ranking

### 4. Grouping Logic

* Documents are grouped per query
* Required for ranking models like LambdaMART

### 5. Model Training

* Model: **LightGBM Ranker (LambdaMART)**
* Objective: `lambdarank`
* Evaluation Metric: `NDCG`

Key Parameters:

* n_estimators = 500
* learning_rate = 0.1
* num_leaves = 63
* max_depth = 10
* label_gain = [0, 1, 3, 7, 15]

---

## 📈 Evaluation

The model is evaluated using **NDCG@10**, which measures ranking quality.

### Comparison:

* **ML Model (LambdaMART)** → Learns optimal ranking
* **Baseline (Feature 108)** → Simple feature-based ranking

The trained model outperforms the baseline, demonstrating the effectiveness of learning-to-rank techniques.

---

## 🚀 Key Features

* Automatic dataset download and setup
* Efficient handling of query-based ranking data
* Implementation of LambdaMART using LightGBM
* Performance comparison with baseline
* Beginner-friendly and scalable code

---

## 🛠 Technologies Used

* Python
* LightGBM
* Scikit-learn
* NumPy
* Pandas
* KaggleHub

---

## ▶️ How to Run

1. Install dependencies:

```bash
pip install lightgbm scikit-learn pandas numpy kagglehub
```

2. Run the script:

```bash
python your_script_name.py
```

3. The program will:

* Download dataset
* Train model
* Evaluate ranking performance

---

## 🎯 Results

The LambdaMART model successfully learns ranking patterns and achieves **higher NDCG scores** compared to a simple baseline feature.

---

## 📌 Conclusion

This project demonstrates how **Learning-to-Rank models** can significantly improve search result ranking.
Using **LightGBM’s LambdaMART algorithm**, the system effectively ranks documents based on relevance, making it applicable to real-world search engines and recommendation systems.

---

## 💼 Resume Highlight

**Implemented a LambdaMART ranking model using LightGBM, optimizing for NDCG to outperform traditional baseline ranking approaches on the Microsoft WEB10K dataset.**
