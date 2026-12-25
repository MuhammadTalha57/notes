> [!info] A cost function in machine learning is a mathematical formula that measures how wrong a model's predictions are compared to the actual target values.

> [!tip] Cost function depends on model parameters rather than input


Sum of Squared Errors is the most popular cost function.
- When calculating SSE we often take average rather than whole sum as the sum can be very large for big datasets.
- Also we usually divide SSE by 2 as well because it helps in getting simplified expression when taking its derivative for gradient descent

We can use 3d plots and contour plots to visualize the cost function

We usually use [[Optimization Algorithm]] to find model parameters that minimizes the cost function.