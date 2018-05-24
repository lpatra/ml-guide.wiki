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
x = dataset.iloc[:, :-1].values
y = dataset.iloc[:, -1].values

```