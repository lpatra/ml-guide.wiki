This is the 1st step in the process of machine learning

This process transforms the data to be analyzed from various data sources into a format so that the given machine learning algorithm can be applied on it

---

The data in the machine learning process can be divided into 2 groups :-
* **independent** variable(s) - **X**
* **dependent** variable(s) - **Y**

The basic objective of all machine learning model is to predict the **dependent** variable(s) for the given **independent** variable(s)

**Example**

Country | Age | Salary | Item Purchased
------- | --- | ------ | --------------
Ireland | 25 | 70000 | Yes
UK | 35 | 90000 | No
Germany | 32 | 60000 | Yes

In the above example :-
* Country, Age, Salary are independent variables
* Item Purchased is dependent variable

---

This step might transform data in the following ways :-
* [Missing Data](https://github.com/lpatra/ml-guide/wiki/Data-Preprocessing-for-Missing-Data)
* [Categorical Data](https://github.com/lpatra/ml-guide/wiki/Data-Preprocessing-for-Categorical-Data)
* Spitting data into [Training and Test Set](https://github.com/lpatra/ml-guide/wiki/Data-Preprocessing-for-Training-and-Test-Set)
* [Feature Scaling](https://github.com/lpatra/ml-guide/wiki/Data-Preprocessing-for-Feature-Scaling)

---

### Data Preprocessing

```python

import numpy as np
import pandas as pd

# Read Data
#------------------------------------------
data = pd.read_csv("data.csv")
x = data.iloc[:, :-1].values
y = data.iloc[:, -1].values
#------------------------------------------


# fill missing values in column 1 & 2 of x
#------------------------------------------
from sklearn.preprocessing import Imputer

imputer = Imputer(missing_values="NaN", strategy="mean", axis=0)
imputer = imputer.fit(x[:, 1:3])
x[:, 1:3] = imputer.transform(x[:, 1:3])
#------------------------------------------


# encode categorical data
#------------------------------------------
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

label_encoder_x = LabelEncoder()
x[:, 0] = label_encoder_x.fit_transform(x[:, 0])

one_hot_encoder = OneHotEncoder(categorical_features=[0])
x = one_hot_encoder.fit_transform(x).toarray()

label_encoder_x = LabelEncoder()
x[:, 0] = label_encoder_x.fit_transform(x[:, 0])
#------------------------------------------


# split data into training and test set
#------------------------------------------
from sklearn.cross_validation import train_test_split

x_train, x_test, y_train, y_test = 
test_train_split(x, y, test_size=0.2, random_state=0)
#------------------------------------------


# Feature scaling x_train & x_test data sets
#------------------------------------------
from sklearn.cross_validation import train_test_split

sc_x = StandardScaler()
x_train = sc_x.fit_transform(x_train)
x_test = sc_x.transform(x_test)
#------------------------------------------
```