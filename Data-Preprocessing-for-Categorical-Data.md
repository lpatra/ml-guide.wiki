#### What is Categorical Data ?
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

* As part of preprocessing we convert categorical data into numerical data by assigning a fixed number to each of the valid values for a categorical variable
  * In the above example for the Country categorical variable we can substitute as follows:
    * **0** for Ireland
    * **1** for UK 
    * **2** for Germany
  * This is also called as label encoding as we are encoding the labels
  * But to compensate for numerical distortion (*2 > 1 > 0* might suggest *Germany > UK > Ireland*), we introduce dummy variables
  * So we can encode Country as follows

Ireland | UK | Germany | Age | Salary | Item Purchased
------- | -- | ------- | --- | ------ | --------------
1 | 0 | 0 | 25 | 70000 | Yes
0 | 1 | 0 | 35 | 90000 | No
0 | 0 | 1 | 32 | 60000 | Yes

* Some libraries in some cases take care of introducing dummy variable. In such cases just label encoding should be enough
---

#### Preprocessing for Categorical Data

```python
import numpy as np
import pandas as pd

data = pd.read_csv("data.csv")
x = data.iloc[:, :-1].values
y = data.iloc[:, -1].values

# encode categorical data
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

label_encoder_x = LabelEncoder()
x[:, 0] = label_encoder_x.fit_transform(x[:, 0])

one_hot_encoder = OneHotEncoder(categorical_features=[0])
x = one_hot_encoder.fit_transform(x).toarray()

label_encoder_x = LabelEncoder()
x[:, 0] = label_encoder_x.fit_transform(x[:, 0])
```


