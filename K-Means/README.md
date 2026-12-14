# K-Means Clustering

**K-Means** is an unsupervised machine learning algorithm used to partition a dataset into $K$ clusters based on the similarity of data points. Its primary objective is to minimize the within-cluster sum of squared distances between data points and their corresponding centroids.

![K-Means](image1.png)
## 1. Initialization

The algorithm begins by initializing $K$ centroids, which represent the centers of the clusters. These centroids can be initialized randomly by selecting $K$ samples from the training dataset without replacement.

## 2. Cluster Assignment

After initialization, the algorithm calculates the distance between each training sample and every centroid. Each sample is assigned to the cluster whose centroid is closest to it.

For standard K-Means, Euclidean distance is commonly used:

**Euclidean Distance:**

$$  
\Large d(x_i,\mu_k)=\sqrt{\sum_{j=1}^{n}(x_{ij}-\mu_{kj})^2}  
$$

Where:

- $x_i$ represents the $i$-th training sample.
- $\mu_k$ represents the centroid of cluster $k$.
- $n$ represents the number of features.
- $x_{ij}$ represents feature $j$ of sample $i$.
- $\mu_{kj}$ represents feature $j$ of centroid $k$.

The cluster assignment is determined by:

$$  
\Large c_i=\underset{k\in{1,\ldots,K}}{\arg\min}\ d(x_i,\mu_k)  
$$

Here, $c_i$ represents the cluster assigned to sample $i$.

## 3. Centroid Update

After assigning all samples to their nearest clusters, the algorithm updates each centroid by calculating the arithmetic mean of all samples belonging to its corresponding cluster.

The updated centroid is calculated using:

$$  
\Large \mu_k=\frac{1}{N_k}\sum_{x_i\in C_k}x_i  
$$

Where:

- $N_k$ is the number of samples assigned to cluster $k$.
- $C_k$ is the set of samples belonging to cluster $k$.
- $\mu_k$ is the updated centroid of cluster $k$.

This calculation is performed independently for every feature, producing a new centroid vector for each cluster.

## 4. Convergence

The cluster assignment and centroid update steps are repeated iteratively until one of the following stopping conditions is satisfied:

- The maximum number of iterations is reached.
- The maximum change in centroid coordinates becomes smaller than the specified tolerance.

The maximum centroid change can be calculated as:

$$  
\Large diff=\max_{k,j}\left|\mu_{kj}^{(t+1)}-\mu_{kj}^{(t)}\right|  
$$

The algorithm converges when:

$$  
\Large diff<\epsilon  
$$

Where:

- $t$ represents the current iteration.
- $\epsilon$ represents the convergence tolerance.
## 5. Multiple Initializations

Since K-Means is sensitive to its initial centroid positions, different initializations can produce different clustering results and local minima.

To reduce this sensitivity, the algorithm can be executed multiple times using different initial centroid positions. This parameter is commonly referred to as `n_init`.

For each initialization, the algorithm calculates the inertia and retains the clustering solution with the lowest value.

**Inertia (Within-Cluster Sum of Squares):**

$$  
\Large J=\sum_{k=1}^{K}\sum_{x_i\in C_k}  
|x_i-\mu_k|_2^2  
$$

Inertia measures the sum of squared Euclidean distances between each sample and its assigned centroid. Lower inertia indicates more compact clusters, although it does not necessarily imply better separation between clusters.

## 6. Final Output

After completing all initializations, the algorithm returns the clustering solution with the lowest inertia. The final output consists of:

- $K$ optimized centroids.
- A cluster assignment for each training sample.
- The final inertia value.

Each new sample can subsequently be assigned to its nearest centroid using the `predict()` method.