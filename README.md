# 102303113-Sampling
# Sampling Assignment – Credit Card Fraud Detection

##  Objective
The objective of this assignment is to understand the importance of **sampling techniques** and analyze how different **sampling strategies** affect the performance of various **machine learning models** on a credit card fraud detection dataset.

---

## Dataset Description
- Dataset Name: `Creditcard_data.csv`
- Target Variable: `Class`
  - `0` → Non-Fraud
  - `1` → Fraud
- The dataset is highly **imbalanced**, making sampling an essential preprocessing step.

---

##  Machine Learning Models Used

| Model ID | Model Name |
|--------|------------|
| M1 | Logistic Regression |
| M2 | Decision Tree |
| M3 | Random Forest |
| M4 | Naive Bayes |
| M5 | Support Vector Machine (SVM) |

---

##  Sampling Techniques Used

| Sampling ID | Sampling Technique |
|------------|-------------------|
| Sampling1 | Simple Random Sampling (SRS) |
| Sampling2 | Simple Random Sampling With Replacement (SRSWR) |
| Sampling3 | K-Fold Sampling |
| Sampling4 | Stratified Sampling |
| Sampling5 | Cluster Sampling |

---

##  Methodology
1. Load the dataset
2. Apply different sampling techniques
3. Split sampled data into training and testing sets
4. Train five machine learning models on each sample
5. Evaluate model performance using **accuracy**
6. Compare results across models and sampling techniques

---

##  Accuracy Results

| Model / Sampling | SRS | SRSWR | K-Fold | Stratified | Cluster |
|-----------------|-----|-------|--------|------------|---------|
| Logistic Regression | 100.00 | 100.00 | 100.00 | 0.00 | 50.00 |
| Decision Tree | 33.33 | 100.00 | 100.00 | 33.33 | 50.00 |
| Random Forest | 33.33 | 100.00 | 60.00 | 33.33 | 50.00 |
| Naive Bayes | 33.33 | 100.00 | 60.00 | 33.33 | 50.00 |
| SVM | 0.00 | 33.33 | 20.00 | 33.33 | 50.00 |

---

##  Graphical Analysis

###  Accuracy Comparison Across Sampling Techniques
This bar chart compares the accuracy of all five machine learning models under different sampling techniques.

![Accuracy Comparison](accuracy_comparison.png)

---

###  Best Sampling Technique per Model
This graph shows which sampling technique produced the highest accuracy for each model.

![Best Sampling Technique](best_sampling_per_model.png)

---

##  Observations
- Simple Random Sampling may result in biased samples for imbalanced data
- SRS with Replacement showed very high accuracy due to repeated samples
- K-Fold Sampling performed well for Logistic Regression and Decision Tree
- Stratified Sampling preserved class distribution but showed lower accuracy
- Cluster Sampling produced moderate and consistent results
- Tree-based models generally outperformed SVM

---

##  Conclusion
Sampling techniques significantly influence machine learning model performance.  
The experiment shows that no single sampling method is optimal for all models.  
Proper selection of sampling strategy is crucial when working with imbalanced datasets.

---

##  Learning Outcomes
- Gained understanding of sampling techniques
- Observed the effect of sampling on model accuracy
- Learned challenges of imbalanced datasets
- Practiced comparative model evaluation

---


## ✍️ Author
Charu Goyal
102303113
