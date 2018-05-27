**Regression** models (both linear and non-linear) are used for predicting a numerical value, like salary for example. 

If the *independent variable* is *time* the model is forecasting future values, else the model is predicting present but unknown values

#### Types of Machine Learning Regression models:

1. Simple Linear Regression
2. Multiple Linear Regression
3. Polynomial Regression
4. Support Vector for Regression (SVR)
5. Decision Tree Regression
6. Random Forest Regression

---


#### Simple Linear Regression
* Find the line that best fits the equation for the training dataset
  * y = b<sub>0</sub> + b<sub>1</sub>*x
* Best fit is determined by - the (b<sub>0</sub>, b<sub>1</sub>) for which 
  * sum_of_all (y - y^)<sup>2</sup> is minimum

#### Multiple Linear Regression
* Find the line that best fits the equation for the training dataset
  * y = b<sub>0</sub> + b<sub>1</sub>*x<sub>1</sub> + b<sub>2</sub>*x<sub>2</sub> + b<sub>3</sub>*x<sub>3</sub> ... b<sub>n</sub>*x<sub>n</sub>
* Beware of Dummy variable trap - always omit one
* P-Value to to eliminate the independent variables that do not significantly predict the dependent variables

#### Polynomial Linear Regression
* Find the curve that best fits the equation for the training dataset
  * y = b<sub>0</sub> + b<sub>1</sub>*x<sub>1</sub> + b<sub>2</sub>*x<sub>1</sub><sup>2</sup> + b<sub>3</sub>*x<sub>1</sub><sup>3</sup> ... b<sub>n</sub>*x<sub>1</sub><sup>n</sup>
* The coefficients  (b<sub>0</sub>, b<sub>1</sub> ... b<sub>n</sub>) are linear - hence its still a linear regression

#### Support Vector for Regression (SVR)
* SVR performs linear regression in a higher dimensional space
* Each data point in the training set represents its own dimension
* The kernel transforms the observation data point into a vector k<sup>-></sup>
* Linear regression is performed on those vectors

#### Decision Tree Regression
* Build a decision tree to partition the observation data into various group and determine their bounds

#### Random Forest Regression
* Building multiple decision trees out of k random observation data points
* Build n decision trees
* Predicted value is the average of all values predicted by all n decision trees
* A type of ensemble learning - more tolerant to change of values in some observation points as not all trees will be affected by change in some observation data points