Clustering is similar to classification, but the basis is different. In Clustering you don’t know what you are looking for, and you are trying to identify some segments or clusters in your data. When you use clustering algorithms on your dataset, unexpected things can suddenly pop up like structures, clusters and groupings you would have never thought of otherwise.

#### Types of Machine Learning Clustering models:

1. K-Means Clustering
2. Hierarchical Clustering

---

1. #### K-Means Clustering
   * Identify clusters of data
   * Algorithm to choose number K of clusters
     * Select at random K points, the centroids
     * Assign each datapoint to the closest(euclidean or something else based on business use case) centroid => that forms K clusters
     * Computer and place the new centroid of each cluster
     * Reassign each data point to the new closest centroid and keep doing all the steps again as long as no further reassignment can happen
    * Beware of *random initialization trap* - use K-Means ++ algorithim
      * Most libraries do take care of this phenomenon
    * How to choose right number of clusters ?
       * minimum WCSS
       * WCSS = sum of square of distances of all points from their cluster centroid
       * After a certain number of cluster size the law of diminishing returns kicks in

2. #### Hierarchical Clustering
