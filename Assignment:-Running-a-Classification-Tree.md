## Introduction
I've used Iris Plant data set for this assignment.
This data set has 4 explanatory variables which are continuous in nature  and one response variable which is categorical (with 3 levels). 
The data set has in total 150 Number of instances (50 in each of three classes).

**Attribute Information:**
1.    sepal length in cm
1.    sepal width in cm
1.    petal length in cm
1.    petal width in cm
1.    class: 
      * Iris Setosa
      * Iris Versicol
      * Iris Virginica


### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/DecisionTree.ipynb) and Data set is available [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/tree/master/data)

## Decision Tree 



![Decision Tree](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/DT.JPG)

Out of 150 instances, 90 instances are taken into training and  remaining are  taken for testing.
A decision tree has been built over this training set, using 'gini' index to determine the splitting condition. 

Root node is built on condition - "petal length <=2.45 ".  When true, information gain is maximum and data is classified as "Iris Setosa" class. This is the first leaf node with gini =0.0.

When ("petal length > 2.45 " and "petal length <=4.95") and "petal width <=1.65" , the child node is completely pure and the data  is classified as "Iris Versicol". 27 of the samples fall into this bucket.

When ("petal length > 4.95") and "petal width > 1.75" , the node is completely pure and the data falling into this leaf node is classified as "Iris Virginica". 25 of the samples fall into this bucket.

Remaining 7 samples are split in similar fashion , by the remaining 5 leaf nodes into one of the three output classes.

### Validation Results
When run on test data set, the tree had an acuracy of 0.933333333333.

Here is the confusion matrix (actual vs predicted)

`    [[20  0  0]`
     `[ 0 20  0]`
     `[ 0  4 16]]`
