# Overview
This project implements a machine learning script to predict California housing prices using the [I'm an inline-style link](https://www.kaggle.com/datasets/camnugent/california-housing-prices) dataset. It combines data preprocessing, feature engineering, visualization, and model training to provide insights into housing market patterns and build predictive models.

# Data Exploration
The script begins with exploratory data analysis (EDA) to better understand the dataset. Our goal is to look for features that stand out in trying to best predict our target feature which is `median_house_value`.

![alt text](https://github.com/benkwan26/house-prices/blob/main/figures/hist.png "histogram of columns")

Figure 1: Distributions of housing attributes such as median house value, total rooms, and population. Many distributions are right-skewed.

![alt text](https://github.com/benkwan26/house-prices/blob/main/figures/corr.png "correlation of columns")

Figure 2: Visualization of correlations between features, highlighting relationships such as income vs. house value.

![alt text](https://github.com/benkwan26/house-prices/blob/main/figures/map.png "map of location and house value")

Figure 3: Map latitude and longitude with colour-coded house values to show geographic pricing trends. If you can imagine overlaying a map of California overtop of this plot you can see the highest house prices are along the coast.

# Feature Engineering
To improve model performance, several preprocessing steps are applied:
* Log transformations of skewed variables

   ![alt text](https://github.com/benkwan26/house-prices/blob/main/figures/hist-log.png "logarithmic histogram of columns")

   Figure 4: Visualization of logarithmic correlations between features allowing for more Gaussian curves.

* One-hot encoding of categorical features

   ![alt text](https://github.com/benkwan26/house-prices/blob/main/figures/corr2.png "correlation of columns")

   Figure 5: Visualization of correlations between features, highlighting new relationships.

* Creation of new ratio features

# Model Training and Evaluation
Two machine learning models are trained:
1. Linear Regression
   * StandardScaler applied to features
   * Produces accuracy score on the test set
2. Random Forest Regressor
   * Default model training for baseline
   * GridSearchCV for hyperparameter tuning
   * Best model selected and evaluated on the test set

Output: Console displays accuracy scores for both models.