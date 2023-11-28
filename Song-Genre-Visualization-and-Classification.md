# Unsupervised Song Genre Clustering and Visualization with Synthetic Data 

## Overview

This project focuses on using unsupervised learning techniques to cluster songs based on their audio features and visualize the resulting clusters. The primary goal is to explore patterns within the data and potentially discover implicit genres or musical styles. This was achieved by generating a synthetic dataset for Tempo, Spectral centroid, and Rhythm. In this demonstration I have used 4 classes to classify. 

## Methodology

### 1. Data Generation

Synthetic data with audio features such as Tempo, Spectral Centroid, and Rhythm was generated to represent potential characteristics of songs. The number of clusters was made variable to allow flexibility in the exploration process.

### 2. Feature Extraction and Normalization

The audio features were extracted from the synthetic data, and standardization was applied to ensure consistent scaling across different features.

### 3. Clustering (K-Means)

The K-Means clustering algorithm was employed to group songs into clusters. The number of clusters was set as a parameter, allowing for experimentation with different cluster configurations.

### 4. Visualization

Two visualization techniques, Principal Component Analysis (PCA) and t-Distributed Stochastic Neighbor Embedding (t-SNE), were utilized to visualize the clusters in a 2D space.

### 5. Evaluation

The Silhouette Score was calculated as a metric to evaluate the quality of the clustering results.

### 6. Cluster Exploration

The original data was combined with the cluster assignments, and statistics of each cluster were calculated to explore the characteristics of each group.

### 7. Feature Distribution Visualization

Boxplots were used to visualize the distribution of each audio feature within each cluster, providing insights into the variation of features across genres.

## Script

Please find the Python script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%202/song_genre_v2.ipynb"><img alt="Static Badge" src="https://img.shields.io/badge/Python_Script-blue?style=for-the-badge"></a>

## Results

### Principal Component Analysis (PCA) Visualization
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/images/acitivity_2_PCA.png" width="50%"></p>

### t-Distributed Stochastic Neighbor Embedding (t-SNE) Visualization
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/images/acitivity_2_tSNE.png" width="50%"></p>

### Silhouette Score
The silhouette score measures how well-defined and separated clusters are in a clustering analysis, with values close to +1 indicating well-matched clusters and values close to -1 suggesting poor matching.

```
Silhouette Score: 0.2739330519175774
```

### Cluster Statistics

```
Cluster Statistics:
              Tempo  SpectralCentroid    Rhythm
Cluster                                        
0        114.405476       2682.960888  0.744043
1        141.188769       6193.505219  0.611597
2        127.487440       3057.541079  0.216795
3         97.840827       6215.512980  0.437347
```

### Feature Distribution within Clusters
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/images/acitivity_2_variations.png" width="100%"></p>

## Conclusion

In conclusion, this project successfully employed unsupervised learning techniques to analyze and visualize song genres based on synthetic audio features. The dynamic clustering approach allowed for the exploration of various cluster configurations, providing insights into potential implicit musical genres. Visualization techniques such as PCA and t-SNE offered a clear representation of the clusters in 2D space, aiding in the identification of underlying patterns. The Silhouette Score served as a valuable metric for evaluating the quality of clustering. This project not only demonstrated the adaptability of unsupervised learning in uncovering latent structures within music data but also laid the groundwork for further refinement and application in real-world music analysis and recommendation systems.
