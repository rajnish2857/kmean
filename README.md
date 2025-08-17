# K-Means Clustering on Mall Customers Dataset

This Jupyter Notebook (`kmean.ipynb`) demonstrates customer segmentation using K-Means clustering on the Mall Customers dataset. It covers preprocessing, dimensionality reduction, optimal cluster selection, clustering, evaluation, and visualization.

## Contents

- **Data Loading & Preprocessing:**  
  Loads `Mall_Customers.csv`, encodes categorical features (Gender), and selects relevant columns.

- **Feature Scaling & Dimensionality Reduction:**  
  Standardizes features and applies PCA to reduce data to 2 dimensions for visualization.

- **Optimal Cluster Selection:**  
  Uses the Elbow Method to determine the best number of clusters by plotting inertia for K=1 to 10.

- **K-Means Clustering:**  
  - Fits K-Means with the chosen number of clusters (e.g., K=5).
  - Assigns cluster labels to each customer.

- **Evaluation:**  
  Calculates the Silhouette Score to assess clustering quality.

- **Visualization:**  
  - Plots clusters using Annual Income and Spending Score.
  - Highlights cluster centroids.

## Requirements

- Python 3.x
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- scikit-learn

Install dependencies:
```sh
pip install pandas numpy matplotlib scikit-learn
```

## Usage

1. Place `Mall_Customers.csv` in the project directory.
2. Open `kmean.ipynb` in Jupyter Notebook or VS Code.
3. Run each cell step by step to preprocess data, perform clustering, and visualize results.

## Notes

- PCA is used for 2D visualization; clustering is performed on the reduced data.
- The Elbow Method and Silhouette Score help select and evaluate the optimal number of clusters.
- Cluster visualization helps interpret customer segments for business