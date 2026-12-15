# 🧠 Machine Learning — Practical Labs

**Name:** Saad Baseer  
**Roll No:** 24F-AI-021  
**Course:** Machine Learning (Practical) — AI-3202  
**Batch:** 2024, BS Artificial Intelligence  
**Department:** Dawood University of Engineering & Technology, Karachi  
**Instructor:** Engr. Hamza Farooqui

---

## 📌 About

This repository contains all practical lab work completed for the Machine Learning course. Each notebook includes the implementation, dataset details, preprocessing steps, and evaluation results for that experiment.

## 🛠️ Tech Stack

- Python 3
- Jupyter Notebook
- scikit-learn, pandas, numpy, matplotlib, seaborn
- OpenCV, Ultralytics YOLO, MediaPipe (for AR/CV labs)

## 📂 Table of Contents

| Lab # | Title | Key Concepts |
|:-----:|-------|---------------|
| 01 | Data Preprocessing: Cleaning, Encoding, and Feature Scaling | Missing values, Label/One-Hot Encoding, StandardScaler, train-test split |
| 02 | Simple and Multiple Linear Regression | Regression, coefficients, R² score |
| 03 | Logistic Regression: Binary and Multiclass Classification | Sigmoid function, classification metrics |
| 04 | Decision Tree Classifier | Entropy, Gini index, tree visualization |
| 05 | Random Forest Classifier | Ensemble learning, bagging |
| 06 | Support Vector Machine (SVM) Classifier | Hyperplanes, kernels, margin maximization |
| 07 | Open Ended Lab — Disease Prediction (Diabetes Classification) | Integration of Logistic Regression + Random Forest, full ML pipeline |
| 08 | K-Nearest Neighbors (KNN) Classifier | Distance metrics, k selection |
| 09 | Naïve Bayes Classifier | Bayes' Theorem, Gaussian Naïve Bayes |
| 10 | K-Means Clustering | Unsupervised learning, Elbow Method, Silhouette Score |
| 11 | Hierarchical Agglomerative Clustering | Dendrograms, linkage methods, Adjusted Rand Index |
| 12 | ML × AR — Real-Time Object Classification Overlay | YOLOv8, OpenCV, real-time webcam object detection |
| 13 | ML × AR — Gesture Recognition | MediaPipe Hand Landmarker, custom gesture classification (Fist, Open Palm, Peace Sign) |
| 14 | Complex Computing Activity (CCA) | Integrated multi-model ML application |

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-link>
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn opencv-python ultralytics mediapipe
   ```

3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```

4. Run cells in order from top to bottom.

## 📝 Notes

- Labs 12 and 13 require a working webcam.
- Datasets used (Titanic, Pima Indians Diabetes, Iris, Mall Customer Segmentation) are either loaded via scikit-learn or fetched directly from public dataset URLs within the notebooks.
- Lab 07 (Open Ended Lab) integrates two ML models — Logistic Regression and Random Forest — on the Diabetes dataset, including preprocessing, visualization, and evaluation (accuracy, confusion matrix, classification report).

---

⭐ If you found this helpful, feel free to star the repo!
