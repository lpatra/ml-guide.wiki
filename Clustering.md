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
       * minimum WCSS (within-cluster sum of squares)
       * After a certain number of cluster size the law of diminishing returns kicks in

```python
import numpy as np
import pandas as pd

import matplotlib.pyplot as plt


data = pd.read_csv("data-file.csv")
x = data.iloc[:, [3,4]].values

# using elbow method to find the optimal number of clusters
from sklearn.cluster import KMeans
wcss = []
for i in range(1, 11):
    kmeans = KMeans(n_clusters=i, init="k-means++", 
                    max_iter=300, n_init=10, random_state=0)
    kmeans.fit(x)
    wcss.append(kemans.inertia_)

# apply kmeans to cluster
kmeans = KMeans(n_clusters=5, init="k-means++", 
                max_iter=300, n_init=10, random_state=0)
y_kmeans = kmeans.fit_predict(x)


```

2. #### Hierarchical Clustering
   * Aglomerative - bottom up approach
     * Algorithm
       * Make each datapoint a single-point cluster
       * take the two and make them  one cluster - that forms N-1 clusters
       * Take the two closest cluster and make them one cluster - that form N-2 clusters
       * Continue above step until there is 1 cluster
     * Dendograms to store intermediate data
     
```python
import numpy as np
import pandas as pd

import matplotlib.pyplot as plt


data = pd.read_csv("data-file.csv")
x = data.iloc[:, [3,4]].values

...


```

   * Divisive - top down approach