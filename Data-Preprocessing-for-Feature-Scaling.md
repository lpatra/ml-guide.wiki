#### What is Feature Scaling ?
* It is a process of normalizing two different types of numerical data which changes at different rate in the given dataset

**Example**

Age | Salary 
--- | ------ 
25 | 70000 
35 | 90000 
32 | 60000 

In the above example :-
* Age of people has to be between `1 - 150` while Salary can be anywhere betweeen `0 - few millions`
* Such disparity in range of values introduces errors in mathematical models as the euclidean distance between the observations will be dominated by one of the variables
* Hence we have to bring them to same scale to minimize the disparity

Although all models do not depend on euclidean distance, yet some of those models converge/run much better on feature scaled data. eg. decision trees

---

## Feature Scaling of Data

```python

import numpy as np
import pandas as pd

data = pd.read_csv("data.csv")
x = data.iloc[:, :-1].values
y = data.iloc[:, -1].values

# splitting data into training and test set
from sklearn.preprocessing import StandardScaler

x_train, x_test, y_train, y_test = 
test_train_split(x, y, test_size=0.2, random_state=0)


# Feature scaling x_train & x_test data sets
from sklearn.cross_validation import train_test_split

sc_x = StandardScaler()
x_train = sc_x.fit_transform(x_train)
x_test = sc_x.transform(x_test)
```
 