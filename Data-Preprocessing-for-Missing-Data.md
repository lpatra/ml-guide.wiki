#### Different ways to deal with Missing Data
* Remove rows with missing data
* Fill missing data with some value using some strategy based on the nature of data like
  * fill with mean value for the column
  * fill with the next available value in the same column

---

#### Fill with mean value for the column

```python
import numpy as np
import pandas as pd

data_set = pd.read_csv("data.csv")
x = data_set.iloc[:, :-1].values
y = data_set.iloc[:, -1].values

# fill missing values in column 1 & 2 of x
from sklearn.preprocessing import Imputer
imputer = Imputer(missing_values="NaN", strategy="mean", axis=0)
imputer = imputer.fit(x[:, 1:3])
x[:, 1:3] = imputer.transform(x[:, 1:3])
```

