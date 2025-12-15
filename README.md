# KNN Classification Assignment

This project implements a **K-Nearest Neighbors (KNN) classification workflow** on the Breast Cancer dataset. The notebook is fully automated: it downloads the dataset from GitHub, preprocesses it, trains the KNN model, performs evaluation, and generates all required visualizations.

---

## **Project Links**

- **GitHub Repository:** [https://github.com/SNbappy/knn-classification-assignment](https://github.com/SNbappy/knn-classification-assignment)  
- **Google Colab Notebook:** [https://colab.research.google.com/drive/1qzX4KPKTPULpcsUzkjbvxqTAY3D0YvwI](https://colab.research.google.com/drive/1qzX4KPKTPULpcsUzkjbvxqTAY3D0YvwI)

---

## **Dataset**

- **Name:** Breast Cancer Dataset  
- **Format:** CSV (`breast_cancer.csv`)  
- **Features:** 30 numeric features (mean, error, and worst measurements of radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, fractal dimension)  
- **Target:** Binary classification (0 = benign, 1 = malignant)  

> The dataset is included in the GitHub repository and automatically downloaded in the Colab notebook.

---

## **Project Workflow**

1. **Data Loading (Automated):**  
   The dataset is loaded directly from the GitHub raw URL, requiring no manual upload.

2. **Data Preprocessing:**  
   - Duplicate target columns are removed.  
   - Features and target are separated.  
   - Train/Test split is performed (80/20) with stratification.  
   - Features are scaled using `StandardScaler` (essential for KNN).

3. **Model Training:**  
   - Initial KNN classifier with default k.  
   - Elbow method is used to determine the optimal `k`.  
   - KNN is trained with `weights='distance'` and `metric='euclidean'`.

4. **Evaluation:**  
   - Accuracy, Precision, Recall, F1-score, AUC  
   - Confusion Matrix (heatmap)  
   - ROC Curve  
   - 2D Decision Boundary using PCA

5. **Hyperparameter Tuning (Optional / Extension):**  
   - Grid Search or Cross-Validation can be applied to find the best `k`, `weights`, and `metric`.

---

## **Visualizations Included**

- Confusion Matrix  
- Error rate vs. K (Elbow Method)  
- ROC Curve  
- 2D Decision Boundary Plot (after PCA)  

---

## **How to Run**

1. Open the notebook in Google Colab: [Open Notebook](https://colab.research.google.com/drive/1qzX4KPKTPULpcsUzkjbvxqTAY3D0YvwI)  
2. Run all cells sequentially.  
3. The dataset will be downloaded automatically, and all preprocessing, training, evaluation, and plots will be generated.

---

## **Requirements**

- Python 3.x  
- Packages: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`  

You can install missing packages in Colab with:

```python
!pip install pandas numpy scikit-learn matplotlib seaborn
