> [!info] Feature scaling is a data preprocessing step that resamples or adjusts the range of independent variables so that all data features contribute equally to a machine learning model

![[Pasted image 20261226232146.png|286]]

For example, let's say One feature has relatively very large values as compared to other feature then this can skew the data set. Consequently, model's speed or accuracy will be affected.

For example, Gradient Descent would work slow due to skewed contour plot.
![[Pasted image 20261226232403.png|420]]

#### Techniques
>1. [[Normalization]]
   It scales the feature between 0 and 1.
   
   $\Large{x'_i = \frac{x_i - x_{min}}{x_{max} - x_{min}}}$

> 2. [[Mean Normalization]]
> It centers the data around 0. Typically covers the range -1, to -1

$\Large{x'_i = \frac{x_i - \mu}{x_{max} - x_{min}}}$

> 3. [[Z-score Normalization]]
> It rescales the data such the mean becomes 0 while std. deviation becomes 1.

$\Large{x'_i = \frac{x_i - \mu}{\sigma}}$

   
   