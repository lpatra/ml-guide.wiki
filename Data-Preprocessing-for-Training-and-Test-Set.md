### Why split the data into training and test set ?
* We need to split the model into training and test set so that we can build and test our model
* The model is developed by using the training set and we use the test set to validate the accuracy of our model
* Generally a **`80:20 :: training:test`** split is considered ideal

---

#### Splitting available data into training and test set

```python

import numpy as np
import pandas as pd

data = pd.read_csv("data.csv")
x = data.iloc[:, :-1].values
y = data.iloc[:, -1].values

# split data into training and test set
from sklearn.cross_validation import train_test_split

x_train, x_test, y_train, y_test = 
test_train_split(x, y, test_size=0.2, random_state=0)

```