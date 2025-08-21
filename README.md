# 🔍 Hands-on Exploration of PCA & t-SNE for Dimensionality Reduction

This repository presents a hands-on exploration of **dimensionality reduction techniques** using the classic **8×8 handwritten digits dataset**. The focus was to understand how **PCA (Principal Component Analysis)** and **t-SNE (t-Distributed Stochastic Neighbor Embedding)** enhance feature compression and visualization while maintaining classification performance.

---

## 📌 Overview
- 📂 Loaded and visualized the dataset (64 features + labels)  
- ⚙️ Standardized features using `StandardScaler`  
- 🤖 Built a baseline **Logistic Regression** model achieving **98% accuracy**  
- 🌀 Visualized data clusters with **t-SNE (2D)** for interpretability  
- 📉 Applied **PCA (40 components)** to reduce dimensions by ~37.5%, achieving **97% accuracy**  

---

## 💡 Key Insights
- 🔹 PCA compresses features while preserving significant variance  
- 🔹 t-SNE reveals class clusters in high-dimensional data  
- 🔹 Baseline comparison ensures clear evaluation of trade-offs  

---

## 🛠 Tech Stack
Python • Pandas • scikit-learn • Matplotlib  

---

## 📊 Results
- Baseline Logistic Regression Accuracy: **98%**  
- Logistic Regression with PCA (40 Components): **97%**  
- t-SNE visualization shows clear clusters with slight overlaps  
