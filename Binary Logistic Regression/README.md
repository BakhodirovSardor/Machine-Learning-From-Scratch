# **Logistic Regression**

**Logistic Regression** is a supervised classification algorithm used to find the probability of the class using features and output.

![Logistic Regression](image1.png)

**Sigmoid function:**

$$
\Large \hat{y} = \frac{1}{1+ e^{-z}} \quad \Bigg| \quad z = \sum_{i=1}^{n} x_i \cdot w_i + b
$$

A **sigmoid function** is a mathematical function with a smooth, S-shaped curve that takes any real number and squashes it into a bounded range, most commonly between **0 and 1**. 

**Cost Function** measures how far off a model's predictions (y) from the actual values.

**Cost Function (Binary cross-entropy):**

$$
\Large J(w, b) = -\frac{1}{m} \sum_{i=1}^{m} (y_i \log(\hat{y_i}) - (1 - y_i) \log(1 - \hat{y_i}))
$$

The **gradient** calculates the slope of the cost function at a given point, indicating the direction of steepest ascent. **Gradient descent** is the optimization algorithm that uses this measurement to iteratively update parameters in the opposite direction, stepping downhill toward the minimum loss.

**Gradient:**
	
**For weights:**

$$
\Large \frac{\partial J(w,b)}{\partial w_j} = 
-\frac{1}{m} \sum_{i=1}^{m} (y_i - \hat{y_i}) \cdot x^{(i)}_j
$$

**For bias:**

$$
\Large \frac{\partial J(w,b)}{\partial b} = 
-\frac{1}{m} \sum_{i=1}^{m} (y_i - \hat{y_i})
$$

**Gradient Descent:**
	
**For weights:**

$$
\Large w = w - \alpha \frac{\partial J}{\partial b}
$$

**For bias:**

$$
\Large b = b - \alpha \frac{\partial J}{\partial w}
$$