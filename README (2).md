# Task 6 - K-Nearest Neighbors (KNN) Classification

This project implements **K-Nearest Neighbors (KNN)** classification using the Iris dataset.

## Objectives
- Understand and implement KNN for classification problems.
- Experiment with different values of **k**.
- Evaluate model performance using **accuracy** and **confusion matrix**.
- Visualize decision boundaries.

## Tools Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Steps Followed
1. **Load Dataset** - Iris dataset is used (`Iris.csv`).
2. **Preprocessing** - Dropped unnecessary columns, encoded target labels, and normalized features.
3. **Model Training** - Used `KNeighborsClassifier` from `sklearn` with different `k` values.
4. **Evaluation** - Chose the best `k` based on accuracy and plotted a confusion matrix.
5. **Visualization** - Plotted decision boundaries using first two features and PCA-reduced 2D space.

## Files in this Project
- `KNN_Classification.ipynb` - Jupyter Notebook with code and outputs.
- `Iris.csv` - Dataset.
- `README.md` - This file.
- Plots generated during the process:
  - Accuracy vs K
  - Confusion Matrix
  - Decision Boundary (2 features)
  - Decision Boundary (PCA)

## How to Run
1. Clone or download this repository.
2. Open `KNN_Classification.ipynb` in Jupyter Notebook or Google Colab.
3. Ensure `Iris.csv` is in the same directory.
4. Run all cells to reproduce the results.

## Results
- Best k: **1**
- Accuracy: **~97.37%**

