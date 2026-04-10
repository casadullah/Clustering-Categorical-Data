Clustering Categorical Data
Project Overview
This repository contains a clustering analysis performed on a dataset of countries and their respective continents. The primary goal is to demonstrate how categorical features can be encoded and utilized within the K-Means clustering algorithm to group data points.

Dataset
The project uses a dataset named Categorical.csv, which includes the following features:

name: The name of the country.

Longitude: The longitudinal coordinate.

Latitude: The latitudinal coordinate.

continent: The categorical continent to which the country belongs.

Key Steps
1. Data Preprocessing & Mapping
K-Means requires numerical input. To include the 'continent' feature, the categorical names were mapped to numerical values:

North America: 0

Europe: 1

Asia: 2

Africa: 3

South America: 4

Oceania: 5

Seven seas (open ocean): 6

Antarctica: 7

2. Feature Selection
For this specific analysis, the 'continent' column was selected as the primary feature for clustering.

3. Clustering Logic
Algorithm: K-Means.

Library: sklearn.cluster.

Cluster Experimentation: The project initialy explores grouping the data into different numbers of clusters (e.g., 2, 4, or 3) to observe how the model partitions the continental data.

Technologies Used
Python

Pandas: Data manipulation and analysis.

NumPy: Numerical computing.

Matplotlib & Seaborn: Data visualization.

Scikit-learn: Machine learning model implementation.

How to Run
Ensure you have the Categorical.csv file in the same directory as the notebook.

Install dependencies: pip install numpy pandas matplotlib seaborn scikit-learn.

Open cluster-analysis.ipynb in a Jupyter environment and run the cells.
