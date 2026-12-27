> [!info] Overfitting happens when the model learns too much from the training data, including noise and outliers. It performs very well on training data but poorly on test data.

We say that the model has **low bias** and **high variance**.
> [!Note] Note
> - Low bias means model is flexible enough to fit the training data almost perfectly.
> - High variance means model is oversensitive to small changes and its predictions swing wildly on new data.

![[overfitting.png]]

#### How to Avoid ?
1. Collect more training examples.
2. Adjust selected features.
3. [[Regularization]]
