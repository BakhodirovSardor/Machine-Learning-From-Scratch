# KNN Classifier

**KNN** is a supervised machine learning algorithm which can be used for both classification and regression. 

**For Classification:**
	predicts a data point's category by looking at the **k** closest examples around it and choosing the most common category among them.

![Logistic Regression](image1.png)

To calculate the distance between the data points, We can use, for example, **Manhattan or Euclidean distance** for each test sample:

$$
    Euclidean \space Distance: \quad \Large d_i = \sqrt{\sum_{i=1}^{n} (p_j - q_j)^2}
$$

$$
	Manhattan \space Distance: \quad \Large d_i = \sum_{i=1}^{n} |p_j - q_j|
$$

**Weighted KNN** gives closer neighbors more influence on the prediction than farther neighbors.

**Distance weight formula:**

$$ \Large w_i = \frac{1}{d_i + \epsilon} $$

**Where:**
- $ \Large w_i $ – neighbor's weight.
- $ \Large d_i $ – distance to the neighbor.
- $ \Large \epsilon $ – small value to avoid division by zero.
**Prediction:**
1. Find the K nearest neighbors.
2. Calculate each neighbor's weight.
3. Sum the weights for each class.
4. Predict the class with the highest total weight.

**For Classification:**

$$ \Large \hat{y} = \arg (\max_c \sum_{i:y_i=c} w_i) $$