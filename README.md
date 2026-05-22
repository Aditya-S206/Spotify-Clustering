# Spotify Music Data Analysis & Clustering

## Overview

This project performs an end-to-end exploratory data analysis (EDA), feature engineering, dimensionality reduction, and clustering on a Spotify music dataset using Python.

The notebook analyzes audio features such as danceability, energy, valence, tempo, loudness, and popularity to uncover trends across songs, artists, and genres.

The project also applies:

* **Principal Component Analysis (PCA)** for dimensionality reduction
* **K-Means Clustering** for grouping similar songs
* Multiple visualizations for insights and interpretation

---

## Features

### Data Cleaning & Preprocessing

* Handling missing values
* Removing duplicate records
* Cleaning text-based columns
* Creating derived columns such as:

  * `primary_artist`
  * `duration_min`
  * `popularity_tier`

### Exploratory Data Analysis (EDA)

The notebook generates multiple visualizations including:

* Popularity distribution histogram
* Top genres bar chart
* Top artists visualization
* Energy distribution boxplots
* Energy vs Valence scatter plot
* Correlation heatmap
* Genre popularity trends

### PCA (Principal Component Analysis)

* Standardization of numerical audio features
* Variance analysis
* 2D PCA projection for visualization

### Clustering

* K-Means clustering on PCA-reduced data
* Elbow Method analysis
* Silhouette Score evaluation
* Cluster visualization

---

## Technologies Used

### Programming Language

* Python

### Libraries

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

---

## Project Structure

```text
.
├── DavProjectFinal..ipynb   # Main Jupyter notebook
├── dataset.csv              # Spotify dataset
└── README.md                # Project documentation
```

---

## Dataset Information

The dataset contains Spotify track information and audio features such as:

* Track Name
* Artist
* Genre
* Popularity
* Danceability
* Energy
* Valence
* Tempo
* Loudness
* Acousticness
* Instrumentalness
* Liveness
* Duration

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-link>
cd <repository-folder>
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
DavProjectFinal..ipynb
```

---

## How the Project Works

### Step 1: Load Dataset

The Spotify dataset is imported using pandas.

### Step 2: Data Cleaning

The notebook:

* Removes duplicates
* Handles missing values
* Cleans artist and genre names
* Converts durations to minutes

### Step 3: Exploratory Analysis

Statistical summaries and visualizations are generated to identify patterns and trends.

### Step 4: Feature Scaling

Important numerical audio features are standardized before PCA and clustering.

### Step 5: PCA

PCA reduces high-dimensional audio features into 2 principal components for visualization.

### Step 6: Clustering

K-Means groups songs into clusters based on audio characteristics.

---

## Key Insights

* Different genres show distinct audio feature patterns.
* Popular songs generally have higher energy and danceability.
* PCA effectively reduces feature dimensions while preserving variance.
* K-Means clustering groups songs with similar musical characteristics.

---

## Example Visualizations

The notebook includes:

* Histograms
* Bar Charts
* Scatter Plots
* Heatmaps
* PCA Projection Graphs
* Cluster Distribution Visualizations

---

## Future Improvements

* Add recommendation system functionality
* Deploy as a web dashboard using Streamlit or Flask
* Use advanced clustering algorithms like DBSCAN or Hierarchical Clustering
* Add real-time Spotify API integration
* Perform sentiment analysis on song lyrics

---

## Learning Outcomes

This project demonstrates:

* Data preprocessing techniques
* Exploratory data analysis
* Data visualization
* Feature engineering
* Dimensionality reduction using PCA
* Unsupervised machine learning with K-Means clustering

---

## Author

Created by Aditya S as a Data Analytics / Machine Learning project using Spotify music data.

---

## License

This project is for educational and academic purposes.
