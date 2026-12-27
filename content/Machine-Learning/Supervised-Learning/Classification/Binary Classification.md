> [!info] Classification problem that includes two mutually exclusive classes such as spam and not spam.

So, first of all why linear regression doesn't work well for classification ?
Here's why

![[classification-linear-regression-1.png|352]]
Here when we used linear regression we got this green line and then we can say if we get output <= 0.5 then we'll classify it as 0.
But when we add another point then the predictions go wrong.
![[classification-linear-regression-2.png|444]]

So, just one point shift changed the model's accuracy too much. Therefore linear regression doesn't work well for classification problems.

Now, Let's look at better algorithm i.e. [[Logistic Regression]].