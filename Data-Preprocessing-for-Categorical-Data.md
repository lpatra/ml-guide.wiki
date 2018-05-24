#### What is a Categorical Data
* Any data that can take a value from a limited number of values is known as categorical data

**Example**

Country | Age | Salary | Item Purchased
------- | --- | ------ | --------------
Ireland | 25 | 70000 | Yes
UK | 35 | 90000 | No
Germany | 32 | 60000 | Yes

In the above example :-
* Country has categorical data - 3 possible values here
* Item Purchased has categorical data - 2 possible values: Yes or No

* As part of preprocessing we covert categorical data into numerical data by assigning a fixed number to each of the valid values for a categorical variable
  * in the above example for the Country categorical variable we can substitute as follows:
    * **0** for Ireland
    * **1** for UK 
    * **2** for Germany 
  * But to compensate for numerical distortion (*2 > 1 > 0* might suggest *Germany > UK > Ireland*), we introduce dummy variables
  * So we can encode Country as follows

Ireland | UK | Germany | Age | Salary | Item Purchased
------- | -- | ------- | --- | ------ | --------------
1 | 0 | 0 | 25 | 70000 | Yes
0 | 1 | 0 | 35 | 90000 | No
0 | 0 | 1 | 32 | 60000 | Yes


---

#### Preprocessing for Categorical Data

```python
import numpy as np
import pandas as pd

data = pd.read_csv("data.csv")
x = data.iloc[:, :-1].values
y = data.iloc[:, -1].values

# fill missing values in column 1 & 2 of x
from sklearn.preprocessing import Imputer
imputer = Imputer(missing_values="NaN", strategy="mean", axis=0)
imputer = imputer.fit(x[:, 1:3])
x[:, 1:3] = imputer.transform(x[:, 1:3])

# label encode categorical data
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
label_encoder_x = LabelEncoder()
X[:, 0] = label_encoder_x.fit_transform(X[:, 0])
one_hot_encoder = OneHotEncoder(categorical_features=[0])
x = one_hot_encoder.fit_transform(x).toarray()
label_encoder_x = LabelEncoder()
X[:, 0] = label_encoder_x.fit_transform(X[:, 0])
```


