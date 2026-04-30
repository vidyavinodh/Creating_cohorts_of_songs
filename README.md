# 🎵 Creating Cohorts of Songs using Clustering

## 📌 Overview
This project applies unsupervised machine learning techniques to group Spotify songs based on their audio features. The goal is to identify meaningful clusters of songs with similar acoustic characteristics, which can be used for music recommendation, playlist generation, and user preference analysis.

---

## 📂 Dataset
The project uses Spotify audio feature data containing attributes such as tempo, energy, danceability, loudness, and more.

---

## ⚙️ Techniques Used

### 🔹 Clustering Algorithms
- K-Means Clustering
- Hierarchical Clustering
- DBSCAN

### 🔹 Evaluation Metrics
- Silhouette Score
- Elbow Method (for optimal K selection)
- Dendrogram analysis (for hierarchical clustering)

---

## 📊 Results

- **K-Means Clustering** performed best with a Silhouette Score of **0.417**, indicating reasonable cluster separation.
- **Hierarchical Clustering** showed weak performance with a Silhouette Score of **0.17**.
- **DBSCAN** identified outliers but produced one dominant cluster, indicating poor density separation in the dataset.

---

## 📈 Key Insights

- K-Means is the most suitable clustering method for this dataset.
- Spotify audio features form moderately separable clusters.
- Clustering can effectively support music recommendation systems and playlist grouping.

---

## 🚀 Conclusion
This project demonstrates how clustering techniques can be used to analyze music data and uncover patterns in song characteristics. Among all tested models, K-Means provided the most meaningful segmentation of songs.

---

## 🛠️ Future Improvements
- Experiment with feature engineering and dimensionality reduction (PCA)
- Use advanced clustering techniques (Gaussian Mixture Models)
- Integrate results into a recommendation system or web app

---

## 🧰 Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
