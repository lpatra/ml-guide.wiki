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
* Such disparity in range of values and introduce errors in mathematical models as the euclidean distance between the observations will be dominated by one of the variables
* Hence we have to bring them to same scale to minimize the disparity

 