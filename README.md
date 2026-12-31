# Netflix Movies and TV Shows Clustering

This project groups similar Netflix titles using unsupervised machine learning.

## What I did
- Data cleaning, outlier check and EDA with 15 charts and a correlation heatmap
- Hypothesis testing
- Text preprocessing, TF-IDF and Truncated SVD
- K-Means, Agglomerative and DBSCAN clustering
- A small content based recommender
- Saved the final model using joblib

## Result
K-Means with 12 clusters was chosen as the final model (silhouette score about 0.155).

## How to run
Open the notebook in Google Colab, upload the CSV file and run all cells.

Keep the dataset file name as `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`.
