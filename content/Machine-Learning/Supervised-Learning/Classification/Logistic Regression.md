> [!info] **Logistic regression** is a supervised machine learning algorithm used for binary classification that predicts the probability of an instance belonging to a specific class

> [!Note] Formula
> $$ \sigma(z) = \frac{1}{1 + e^{-z}} $$

#### How it works ?
It uses the sigmoid function which returns values in open interval (0, 1).
![[sigmoid-function.png|270]]

So essentially, If the value of the sigmoid function is close to 1 we can say that given data point belongs to class 1 else class 0.

Now, how to train ? Interestingly, It is very similar to linear regression.
We replace the $z$ with $wx + b$.
Now our task now again becomes finding the optimal values for our model parameters.

> [!tip]
> You can use any polynomial inplace of z just like polynomial regression.

#### Cost Function
For logistic regression, we cannot use SSE as the cost function because it gives use non convex cost function.
![[logistic-regression-non-convex-cost-function.png|205]]

Therefore we use the log-loss function which is a convex function and also penalizes correctly.
![[log-loss.png|237]]

![[logistic-regression-cost-func.png]]

Here's the simplified cost function:
![[logistic-regression-simplified-cost-func.png]]

Interestingly, We get similar derivative for gradient descent though the definition of the function is changed.
![[gradient-descent-logistic-regression.png]]