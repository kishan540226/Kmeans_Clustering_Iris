# 🌸 K-Means Clustering on Iris Dataset

This project applies **K-Means Clustering**, an unsupervised machine learning algorithm, to the classic **Iris flower dataset** to identify natural groupings (clusters) in the data.

---

## 📊 Dataset Overview

- **Source**: `sklearn.datasets.load_iris()`
- **Samples**: 150
- **Features**:
  - Sepal length (cm)
  - Sepal width (cm)
  - Petal length (cm)
  - Petal width (cm)
- **Target classes**:
  - Setosa
  - Versicolor
  - Virginica

---

## 🧠 What is K-Means Clustering?

K-Means is an **unsupervised learning algorithm** that partitions the data into *K distinct clusters* based on feature similarity. It is widely used for:
- Customer segmentation
- Pattern recognition
- Image compression
- Market basket analysis

---

## 📈 Project Workflow

### ✅ 1. Load and Prepare Data
- Used `sklearn.datasets.load_iris()` to load the data
- Standardized features using `StandardScaler`

### ✅ 2. Find Optimal Number of Clusters (K)
- Used **Elbow Method** to plot inertia vs. k
- Chose **K = 3** based on the elbow point

### ✅ 3. Apply KMeans Clustering
- Ran `KMeans(n_clusters=3)`
- Added predicted cluster labels to the dataset

### ✅ 4. Visualize Clusters
- Used **PCA** to reduce data to 2D
- Visualized clusters using `seaborn` scatter plots

### ✅ 5. Evaluate Clustering
- Calculated **Silhouette Score** to measure clustering performance
- Compared predicted clusters with actual species labels

---

## 📊 Visuals Included

- 📌 Elbow Method plot for optimal K
- 📌 2D PCA scatter plot of clusters
- 📌 Side-by-side comparison of actual labels and predicted clusters

---

## 📈 Results

- **Optimal Clusters (K)**: 3
- **Silhouette Score**: ~0.55 (moderate separation)
- **Setosa** cluster is clearly separable, Versicolor and Virginica overlap slightly.

---

## 🧾 Files in this Repository

| File                          | Description                                  |
|-------------------------------|----------------------------------------------|
| `iris_kmeans_clustering.ipynb`| Jupyter/Colab notebook with full project     |
| `README.md`                   | Project overview and documentation           |

---

## 💡 How to Run

1. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1YHb-Q9etSENbRGlpfgjFLWtHmnO8RRdn?usp=sharing)
2. Run all cells in order
3. Review the visualizations and results

---

## 📦 Requirements

Install dependencies (for local use):


---

## 🚀 Future Work

- Try different clustering algorithms: DBSCAN, Agglomerative Clustering
- Apply to other datasets (e.g., Mall Customer Segmentation)
- Build a simple UI using Streamlit or Gradio

---

## 👨‍💻 Author

**Harikishan S.P**  
GitHub: [@kishan540226](https://github.com/kishan540226)

---

## 📜 License

This project is licensed under the MIT License.


