> [!info] **Feature engineering** is the process of using domain knowledge, math, and statistics to transform raw data into meaningful inputs (features) that improve a machine learning model's predictive accuracy

#### Techniques
##### 1. Feature Creation
> Building entirely new variables by combining or extracting signals from existing ones.

> [!example] Example
> calculating a customer's `age` from a birth date, extracting the `day of the week` from a timestamp, or creating a `price_per_sqft` ratio for housing data.

##### 2. Feature Modification
> Modifying existing columns so models can process them properly.

> [!example] Example
> encoding text categories into numbers (like One-Hot Encoding), scaling numeric ranges (Standardization or Min-Max scaling), and applying log transforms to fix skewed distributions

##### 3. Feature Extraction
> Condensing complex or high-dimensional raw data into compact, usable formats.

> [!example] Example
> Common methods include Principal Component Analysis (PCA) for tabular data, TF-IDF or embeddings for text, and edge detection for images

##### 4. Feature Selection
> Filtering out irrelevant, redundant, or noisy columns to prevent overfitting and speed up training.

> [!Example] Example
> Techniques include correlation matrices, mutual information scores, and recursive feature elimination.


