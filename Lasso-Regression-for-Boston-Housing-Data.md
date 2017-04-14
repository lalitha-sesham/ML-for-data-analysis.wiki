## Introduction
Boston Housing dataset reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area, together with several variables which might help to explain the variation in median value across tracts.

The "Census Tract" is an area roughly equivalent to a neighborhood established by the Bureau of Census for analyzing populations. They generally encompass a population between 2,500 to 8,000 people.

**This data set has 506 rows of data with 14 attributes.** There are no missing values in the data.

Variable | Significance
---------|--------------
MDEV  |  Median value of owner-occupied homes in $1000’s

**Explanatory Variables**  

Variable | Significance
---------|--------------
NOX  |  nitric oxides concentration (parts per 10 million)
RAD  |  index of accessibility to radial highways
CHAS  |  Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
DIS  |  weighted distances to five Boston employment centres
PTRATIO  |  pupil-teacher ratio by town
LSTAT  |  % lower status of the population
RM  |  average number of rooms per dwelling
ZN  |  proportion of residential land zoned for lots over 25,000 sq.ft.
INDUS  |  proportion of non-retail business acres per town
AGE  |  proportion of owner-occupied units built prior to 1940
CRIM  |  per capita crime rate by town
TAX  |  full-value property-tax rate per $10,000
B  |  1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town

### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/LassoFor%20BostonHousing.ipynb)

## Model Building and Evaluation
On Boston housing data set, Lasso Regression model has been built using cross validation.

LASSO being regularization method which does shrinkage and selection of parameters, it penalizes the variables in such a way that coefficients for least significant variables become zero. Also, LarsCV selects regularization parameter in such a way that bias and variance are minimum.

When alpha=0, cost function is same as normal regression equation, which is nothing but mean squared error (MSE). When alpha tends to infinity, all coefficients tend to zero.

Given below is the plot showing how MSE varies with alpha, L1 Regularization parameter.

![MSE vs alpha Plot](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/mseVS%20alpha.jpeg)

Solid line shows alpha, where the cost function is optimized.


Below plot depicts how coefficients shrink with increase in alpha. ( -log(alpha) is taken for convenience). )
![Lasso coefficient path](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/LassoCoeffPath.jpeg)

Final Regression coefficients after regularization are given below. 

| Attribute | Coefficient |
|-----------|-------------|
|  LSTAT    | -0.42004    |
|  DIS      | -0.29432    |
|  PTRATIO  | -0.21258    |
|  NOX      | -0.19586    |
|  CRIM     | -0.0775     |
|  TAX      | -0.06047    |
|  RAD_6    | -0.05183    |
|  INDUS    | -0.02921    |
|  AGE      | -0.00264    |
|  RAD_4    | 0           |
|  RAD_2    | 0           |
|  RAD_5    | 0.004208    |
|  RAD_7    | 0.02274     |
|  RAD_8    | 0.051733    |
|  B        | 0.062601    |
|  RAD_3    | 0.073839    |
|  CHAS_1   | 0.078742    |
|  ZN       | 0.080749    |
|  RAD_24   | 0.131064    |
|  RM       | 0.266166    |