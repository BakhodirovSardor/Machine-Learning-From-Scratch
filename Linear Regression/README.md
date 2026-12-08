Linear Regression is a supervised classification algorithm used to find the best fit line using features and output.

![[image1.png]]

**Best fit line model: **
$$ \Large \hat{y} = \sum_{i=1}^{n} x_i \cdot w_i + b $$
**Cost Function** measures how far off a model's predictions (y) from the actual values.

**Cost Function (Mean-Squared Error):**
$$ \Large J(w, b) = \frac{1}{2m} \sum_{i=1}^{m} (y_i - \hat{y_i})^2$$

The **gradient** calculates the slope of the cost function at a given point, indicating the direction of steepest ascent. **Gradient descent** is the optimization algorithm that uses this measurement to iteratively update parameters in the opposite direction, stepping downhill toward the minimum loss.

**Gradient:**
	**For weights:**
	$$ \Large \frac{\partial J}{\partial w} = - \frac{1}{m} \sum_{i=1}^{m} (y_i - \hat{y_i}) \cdot x_i$$
		**For bias:**
	$$ \Large \frac{\partial J}{\partial b} = - \frac{1}{m} \sum_{i=1}^{m} (y_i - \hat{y_i})$$
**Gradient Descent:**
	**For weights:**
	$$\Large w = w - \alpha \frac{\partial J}{\partial b}$$
	**For bias:**
	$$\Large b = b - \alpha \frac{\partial J}{\partial b}$$