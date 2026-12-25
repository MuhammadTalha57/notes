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










