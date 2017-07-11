### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/Kmeans.ipynb) and Data set is available [**here**](https://github.com/lalitha-sesham/ML-for-data-analysis/tree/master/data)

## About Iris data set
I've used Iris Plant data set for this assignment.
This data set has 4 explanatory variables which are continuous in nature  and one response variable which is categorical (with 3 levels). I'm discarding response variable ('class') in this assignment. But it can give us an estimate of how kmeans algorithm has performed. (not a standard way though)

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


## KMeans implementation 

Looking at the data, its observed that there is no missing data and also, no outliers observed.
Next, all features were normalized to avoid any adverse impact on distance calculations.

Once this step is complete, KMeans algorithm is run on this data, in iterations, by changing number of clusters.
As k (number of clusters) varies from 1 to 9, Mean distance is calculated from cluster centers and Elbow plot is drawn.

![ELBOW Method](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/RF_accuracy_vs_trees.JPG)
**Relative Feature importance**

sepal_length | sepal_width | petal_length | petal_width
------------ | ----------- | ------------ | ------------
0.07152324 | 0.04414324 | 0.39225078 | 0.49208274

From above values, it can be inferred that petal length and petal width are major contributors in predicting the flower class and sepal width is having least contribution.


Also, to check minimal number of trees required to attain ~95% accuracy, random classifier is run in loop by varying the number of trees from 1 to 25 and accuracy is noted down for each case.
Using matplotlib, a plot is drawn between number of trees and accuracy  score.

![Number of Trees vs Accuracy](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/RF_accuracy_vs_trees.JPG)

From the plot it can be seen that for this data set, its sufficient to run single Decision Tree as accuracy with one tree itself is around 93%


