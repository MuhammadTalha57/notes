> [!info] Optimization algorithms in machine learning iteratively adjust a model's parameters to minimize a loss function, finding the weights that yield the most accurate predictions

#### 1. First Order Optimization Algorithm
> These methods use only the first derivative (gradient) of the loss function to find the direction of steepest descent.

> [!example]
> - [[Gradient Descent]]





#### 2. Second Order Optimization Algorithm
> Second-order methods incorporate the second derivative (the Hessian matrix) to capture the local curvature of the loss landscape, allowing for faster, more direct convergence in fewer steps.


#### 3. Zero Order Optimization Algorithm
> Zero-order methods evaluate the objective function directly without calculating gradients. They are used when the loss function is non-differentiable, noisy, or expensive to evaluate (such as hyperparameter tuning).

