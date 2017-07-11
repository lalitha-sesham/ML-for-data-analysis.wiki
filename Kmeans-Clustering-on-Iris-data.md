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

![ELBOW Method](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/Kmeans-ElbowCurve.JPG)

Looking at the Elbow curve, it is seen that at cluster numbers 2,3 and 4 plot is changing directions and after 4, not much change is observed in mean distance.

To check further, PCA is done on the features, with 2 components. Checking the cumulative variance, it is observed that first 2 PCA components cover 99.96% of the variance in the data. So, we are good to use PCA with 2 components.

Further, scatter plots are drawn between pca components, and the points are colored as per cluster labels.

![Scatter plot on PCA components - 2 clusters](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/pca_plot_2clusters.JPG)

![Scatter plot on PCA components - 3 clusters](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/pca_plot_3clusters.JPG)

![Scatter plot on PCA components - 4 clusters](https://github.com/lalitha-sesham/ML-for-data-analysis/blob/master/pca_plot_4clusters.JPG)

From the plots, no overlap is observed between clusters, for k = 2, 3 or 4. 
May be, in such cases, domain understanding will help us in choosing k.

