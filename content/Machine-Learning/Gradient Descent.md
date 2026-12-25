> [!info] Gradient Descent is an iterative optimization algorithm used to find the minimum of a function commonly applied to train machine learning models and neural networks.

### Outline
1. Set initial values of parameters (usually $0$)
2. Keep changing parameters to reduce cost
3. Repeat until we settle at or near a minimum.

> [!Note] General Formula
$$\Large{\theta_{next} = \theta_{current} - \alpha \nabla J(\theta)}$$

Here,
$\theta$: The parameter
$J(\theta)$: Cost Function
$\nabla J(\theta)$: Partial Derivative of Cost Function
$\alpha$: Learning Rate

- Some cost functions can have multiple minimums. It depends on the initial choice which minimum we'll land on.

## Learning Rate
> [!info] The learning rate is a configurable hyperparameter that determines the size of the steps a machine learning model takes during each iteration of its optimization algorithm

- If it's too small then gradient descent may be slow
- If it's too large the gradient descent may overshoot and even diverge.

* Convex Functions are the functions with single minima.
* Gradient descent will always find optimal parameters when run on convex functions.

Plot graph between num of iterations and cost function.
If cost is going up and down then it usually means learning rate is too high
Or if cost is increasing then it may also mean that learning rate is too high.

Start with small value then visualize the plot
and keep adjusting like x 10 or x 3 ...


## Check For Convergence
Plot a graph against num of iterations and cost functions to visualize whether gradient descent is converging or not.
Also we can set an epsilon value for automatic convergence test as well. If in any iteration the change in cost is $\le \epsilon$ then we can end early.

> [!tip]- Code
> ```python
> def gradient_descent(x, y, w_in, alpha, num_iters, eps, cost_function, gradient_function):
>     """
>     Performs gradient descent to fit parameters. Updates model parameters
>     by taking num_iters gradient steps with learning rate alpha
>   
>     Args:
>         x (ndarray (m,))    : Data, m examples
>         y (ndarray (m,))    : Target values
>         w_in (ndarray)      : Initial values of model parameters
>         alpha (float)       : Learning Rate
>         num_iters (int)     : Number of iterations to run gradient descent
>         cost_function       : Function to call to produce cost
>         gradient_function   : Function to call to produce gradient
>
>     Returns:
>         w: Updated value of model parameters
>     """
>   
>     w = w_in
>     for _ in range(num_iters):
>         # Calculate the gradient and update the parameters
>         dj_dw = gradient_function(x, y, w)
>   
>         # Update Parameters
>         for j in range(len(w)):
>             w[j] = w[j] - alpha * dj_dw[j]
>   
>     return w
> ``` 

