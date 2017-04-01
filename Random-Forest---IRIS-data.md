### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/RandomForest.ipynb) and Data set is available [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/tree/master/data)

## About Iris data set
I've used Iris Plant data set for this assignment.
This data set has 4 explanatory variables which are continuous in nature  and one response variable which is categorical (with 3 levels). 

**Attribute Information:**
1.    sepal length in cm
1.    sepal width in cm
1.    petal length in cm
1.    petal width in cm
1.    class: 
      * Iris Setosa
      * Iris Versicol
      * Iris Virginica


The data set has in total 150 Number of instances (50 in each of three classes).


## Random Forest implementation 

Out of 150 instances, 90 instances are taken into training and  remaining are  taken for testing.
Random Forest classifier is trained with 25 trees on the training data set and when tested against the validation set, accuracy is reported as **95%**

Here is the confusion matrix (actual vs predicted)

`    [[20  0  0]`

`     [ 0 20  0]`

`     [ 0  3 17]]`


Further ExtraTreeClassifier is run to extract relative importance of the features.

**Relative Feature importance**

sepal_length | sepal_width | petal_length | petal_width
------------ | ----------- | ------------ | ------------
0.07152324 | 0.04414324 | 0.39225078 | 0.49208274

From above values, it can be inferred that petal length and petal width are major contributors in predicting the flower class and sepal width is having least contribution.


Also, to check minimal number of trees required to attain ~95% accuracy, random classifier is run in loop by varying the number of trees from 1 to 25 and accuracy is noted down for each case.
Using matplotlib, a plot is drawn between number of trees and accuracy  score.

![Number of Trees vs Accuracy](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/RF_accuracy_vs_trees.JPG)

From the plot it can be seen that for this data set, its sufficient to run single Decision Tree as accuracy with one tree itself is around 93%


