# Spotify Song Segmentation

Groups about 32,800 Spotify tracks by how they sound, using k-means on audio features, then suggests songs from the same group.

## Approach

1. **Clean:** drop duplicates and rows with missing values (32,833 rows down to 32,828).
2. **Scale:** standardise nine audio features (danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness, valence, tempo) so no single one dominates the distances.
3. **Cluster:** k-means with `k = 5`.
4. **Visualise:** project to two dimensions with PCA, and compare the clusters with playlist genres.
5. **Recommend:** `recommend_songs()` returns songs from the same cluster as the one you name.

```mermaid
flowchart LR
    A[Dataset] --> B[Clean] --> C[StandardScaler]
    C --> D[k-means, k=5] --> F[Recommendations]
    C --> E[PCA, 2 components] --> G[Cluster plot]
```

## Run it

```bash
git clone https://github.com/Soham-o/Spotify_Songs_Genre_Segmentation.git
cd Spotify_Songs_Genre_Segmentation
pip install -r requirements.txt
jupyter notebook spotify_song.ipynb
```

The dataset is included. After running the notebook, try:

```python
recommend_songs("Shape of You", df_final)
```

## Limitations

- The two PCA components keep about 41% of the variance, so clusters overlap more in the plot than in the full feature space.
- `k = 5` was chosen by hand. An elbow or silhouette analysis would be a better basis.
- Recommendations are the first matches in the cluster, not the closest ones. Ranking by distance is the obvious next step.
