> [!info] Linear Regression that models the straight line relationship between a single input feature and a continuous output variable.

> [!note] Notation
> $\Large{\hat{y} = wx + b}$

Here,
$x$: Value of input feature $x$
$w$: Weight of $x$. It determines how much $x$ changes the predicted output
$b$: Bias of model. It gives the starting value or default guess. (y-intercept)
$\hat{y}$: Predicted output on input x.

Obviously, In order to predict output. We need to find the values of $w$ and $b$.
Here, we introduce the [[Cost Function]]
We aim to find $w$ and $b$ *(often called as parameters of model)* such that **Cost Function** is minimized.

Now to find the parameters we use [[Optimization Algorithm]] such as [[Gradient Descent]].

#### Derivation
Let's do math.
We'll use SSE (Sum of Squared Errors) as cost function and gradient descent for determining model parameters.

$$
J = \frac{1}{2n} \sum_{i = 1}^n (\hat{y_i} - y_i)^2 \\ \\
\implies J = \frac{1}{2n} \sum_{i = 1}^n ((wx_i + b) - y_i)^2 \\ \\

\textit{Differentiating w.r.t. w} \\ \\ 

\implies \frac{\partial J}{\partial w} = \frac{1}{2n} \sum_{i = 1}^n 2(wx_i + b - y_i)(x_i)  \\ \\

 \implies \frac{\partial J}{\partial w} = \frac{1}{n} \sum_{i = 1}^n (wx_i + b - y_i)(x) 
 \\ \\
 
 \boxed{\implies \frac{\partial J}{\partial w} = \frac{1}{n} \sum_{i = 1}^n (\hat{y} - y_i)(x)} \\ \\
\textit{Differentiating w.r.t. b} \\ \\

\implies \frac{\partial J}{\partial b} = \frac{1}{2n}\sum_{i = 1}^n 2(wx_i + b - y_i) \\ \\

\boxed{ \implies \frac{\partial J}{\partial b} = \frac{1}{n} \sum_{i = 1}^n ( \hat{y}  - y_i)}
$$


Now, Using these gradients we can execute gradient descent to determine the values of *w* and *b* that minimizes the cost function.

> [!tip] Convex Functions
> Convex Functions are the functions which have single minima. Therefore for SSE, Gradient Descent will always reach the global minima.

