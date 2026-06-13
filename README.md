# ml-projects-heart-disease-customer-segmentation
Machine Learning projects featuring Heart Disease Prediction using SVM and Random Forest, and Customer Segmentation using K-Means and DBSCAN.


# 🩺 Heart Disease Prediction (SVM vs. Random Forest)

I recently worked on a machine learning project focused on predicting heart disease using the UCI Heart Disease dataset. The goal was to compare the predictive performance of Support Vector Machines (SVM) and Random Forest classifiers.

---

## 📊 Key Highlights
* **Top Model:** **Linear SVM** achieved the highest accuracy of **90.67%**.
* **Alternative Models:** RBF Kernel SVM (**85.33%**) and Random Forest Classifier (**82.67%**).
* **Feature Importance:** Random Forest analysis identified *maximum heart rate (`thalch`)* and *cholesterol* as the strongest clinical predictors.

---

## 🛠️ Tech Stack & Workflow
* **Tech:** Python, Scikit-Learn, Pandas, NumPy, Seaborn, Matplotlib.
* **Data Cleaning:** Removed sparse/irrelevant columns (`id`, `dataset`, `ca`) and handled missing data.
* **Feature Engineering:** Implemented `StandardScaler` to normalize continuous variables, ensuring optimal performance for the distance-based SVM.
* **Hyperparameter Tuning:** Fine-tuned the SVM regularization parameter (C) to prevent overfitting and optimize the decision boundary margin.

---

## 📈 Performance Summary

| Model | Accuracy |
| :--- | :---: |
| **Linear SVM** | **90.67%** |
| **RBF Kernel SVM** | **85.33%** |
| **Random Forest** | **82.67%** |

# Customer Segmentation (K-Means & DBSCAN)

This project applies unsupervised learning techniques to segment customers based on purchasing behavior.

## Key Highlights
- K-Means Clustering
- Elbow Method for optimal cluster selection
- DBSCAN for density-based clustering
- Customer group analysis and visualization
