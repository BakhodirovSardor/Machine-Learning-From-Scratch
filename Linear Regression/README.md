# **Linear Regression**

**Linear Regression** is a supervised regression algorithm used to find the best-fit line using input features and their corresponding output values.

![Linear Regression](image1.png)

**Best-fit line model:**

$$
\Large \hat{y} = \sum_{i=1}^{n} x_i \cdot w_i + b
$$

**Cost Function** measures how far the model's predictions are from the actual values.

**Cost Function (Mean Squared Error):**

$$
\Large J(w,b) = \frac{1}{2m}\sum_{i=1}^{m}(y_i-\hat{y}_i)^2
$$

The **gradient** calculates the slope of the cost function at a given point, indicating the direction of steepest ascent. **Gradient descent** uses this measurement to iteratively update parameters in the opposite direction, moving toward the minimum loss.

**Gradient:**

**For weights:**

$$
\Large \frac{\partial J}{\partial w} =
-\frac{1}{m}\sum_{i=1}^{m}(y_i-\hat{y}_i)x_i
$$

**For bias:**

$$
\Large \frac{\partial J}{\partial b} =
-\frac{1}{m}\sum_{i=1}^{m}(y_i-\hat{y}_i)
$$

**Gradient Descent:**

**For weights:**

$$
\Large w = w - \alpha\frac{\partial J}{\partial w}
$$

**For bias:**

$$
\Large b = b - \alpha\frac{\partial J}{\partial b}
$$