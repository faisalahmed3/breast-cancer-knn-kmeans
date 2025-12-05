# Breast Cancer Diagnosis Prediction using KNN and K-Means

A Machine Learning project to classify breast cancer tumors as **Malignant (1)** or **Benign (0)** using:

- K-Nearest Neighbors (KNN)
- K-Means Clustering
- Min-Max Normalization
- Train/Test Split

Dataset: Provided via Google Classroom (similar to Wisconsin Breast Cancer dataset)

---

## 📌 Objectives

- Convert diagnosis: `M → 1`, `B → 0`
- Remove unnecessary columns: `id`, `Unnamed: 32`
- Normalize feature set using Min-Max scaling
- Apply **K-Means (k = 2)** to observe clustering patterns
- Train **KNN classifier (k = 5)**
- Evaluate using **Accuracy, Precision, Recall, F1-Score**

---

## 🧪 Tools & Libraries

- Python
- Pandas, NumPy
- Scikit-Learn
- Matplotlib / Seaborn

---

## 🔧 Steps Performed

### 1️⃣ Data Preprocessing

- Encoded target variable
- Removed non-features
- Scaled features into 0–1 range

### 2️⃣ K-Means Clustering

- Used to explore how malignant/benign samples naturally form clusters
- Visualized using PCA (2D reduction)

### 3️⃣ KNN Classification

- Train-test split: 80% training, 20% testing
- KNN (k=5) fitted on normalized data

---

## 📊 Evaluation Results

| Metric    | Score                |
| --------- | -------------------- |
| Accuracy  | _0.9649122807017544_ |
| Precision | _1.0_                |
| Recall    | _0.9047619047619048_ |
| F1-Score  | _0.95_               |

---

## 📈 Visualizations

- PCA plot showing K-Means clusters
- Confusion matrix (optional if added)

---

## ✅ Conclusion

KNN performed strongly on detecting malignant tumors after applying normalization.  
K-Means clustering showed how data naturally forms two groups, supporting classification behavior.

---

## Author

- Submitted by **Md. Faisal Ahmed**
- Student Id : 223001612
- Section : 08
- Course Code : CSE-301
- Course Title : Data Warehousing and Mining

- Submitted To : Ashrafur Rahman Chowdhury
