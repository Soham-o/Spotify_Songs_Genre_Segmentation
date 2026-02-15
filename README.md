<div align="center">

  <img src="https://storage.googleapis.com/pr-newsroom-wp/1/2018/11/Spotify_Logo_RGB_Green.png" alt="logo" width="200" height="auto" />
  <h1>Spotify Genre Segmentation & Recommendation</h1>
  
  <p>
    An Unsupervised Machine Learning project that clusters songs based on audio features and builds a recommendation engine.
  </p>
  
  
<p>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.8+-blue.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  </a>
  <a href="https://scikit-learn.org/">
    <img src="https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit Learn">
  </a>
  <a href="https://seaborn.pydata.org/">
    <img src="https://img.shields.io/badge/Seaborn-Stats-blue?style=for-the-badge&logo=pandas&logoColor=white" alt="Seaborn">
  </a>
</p>

<h4>
    <a href="#-system-architecture">View Architecture</a>
  <span> · </span>
    <a href="#-installation">Installation</a>
  <span> · </span>
    <a href="#-results">View Results</a>
</h4>

</div>

<br />

# 📖 Table of Contents

- [📍 Overview](#-overview)
- [🧠 Methodology](#-methodology)
- [📐 System Architecture](#-system-architecture)
- [📂 Project Structure](#-project-structure)
- [🚀 Installation & Usage](#-installation--usage)
- [📊 Visualizations](#-visualizations)

---

# 📍 Overview

This project analyzes a dataset of Spotify tracks to identify distinct clusters of songs based on their audio characteristics (e.g., danceability, energy, acousticness). 

By applying **Principal Component Analysis (PCA)** for dimensionality reduction and **K-Means Clustering**, we segment songs into groups. These clusters are then used to power a **Content-Based Recommendation System** that suggests songs mathematically similar to a user's input.

### Key Features
| 🔍 Exploratory Analysis | 🤖 Machine Learning | 🎵 Recommendation |
| :--- | :--- | :--- |
| **Correlation Heatmaps:** <br>Identify relationships between audio features. | **PCA:** <br>Reduces high-dimensional data for visualization. | **Cluster Matching:** <br>Finds songs within the same geometric cluster. |
| **Distribution Plots:** <br>Analyze the spread of genres and audio attributes. | **K-Means:** <br>Segments songs into 5 distinct genre/style clusters. | **Similarity Check:** <br>Filters recommendations based on feature proximity. |

---

# 🧠 Methodology

The project follows a standard Data Science pipeline:

1.  **Data Preprocessing:** * Removal of duplicates and missing values.
    * Dropping non-numeric identifiers (`track_id`, `track_uri`, etc.).
2.  **Feature Standardization:** * Uses `StandardScaler` to normalize features (Mean=0, Std=1) so that high-magnitude features (like Loudness) don't dominate the distance calculations.
3.  **Dimensionality Reduction:**
    * **PCA (Principal Component Analysis)** is applied to compress the 9 audio features into 2 primary components for visualization purposes.
4.  **Clustering:**
    * **K-Means Algorithm** groups the data into 5 clusters (`k=5`).
    * $$\text{Minimize } \sum_{i=1}^{k} \sum_{x \in S_i} || x - \mu_i ||^2$$

---

# 📐 System Architecture

```mermaid
flowchart LR
    subgraph Input
    A[Raw Dataset] --> B(Data Cleaning)
    end

    subgraph Feature Engineering
    B --> C[Feature Selection]
    C -->|Danceability, Energy, etc.| D[StandardScaler]
    end

    subgraph Modeling
    D --> E[PCA Reduction]
    D --> F[K-Means Clustering]
    E --> G[2D Visualization]
    F --> H[Cluster Labels]
    end

    subgraph Output
    H --> I{Recommendation Engine}
    I -->|Input Song| J[Output Top 5 Similar Songs]
    end
