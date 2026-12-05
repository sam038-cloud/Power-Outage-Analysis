# Why Do Some Power Outages Last So Long?
By Sal Martinez
UCSD Student Webpage for my analysis on Power Outages for DSC80

## Introduction
Power outages are an issue that you tend to forget about completely when it is not happening to you but in 2025  there was an estimated 1,391,193 recorded power outage events. This is a big deal as it affects homes and businesses although a huge difference is the severity. Or the length some outages can last minutes while some others can go on for days. This project uses a dataset of major power outages in the United States with 1534 rows and 56 columns. With a simple question which is what factors are associated with how long a power outage lasts. Understanding what does factors are allow utilities and customers to plan for situations more appropriately.

The relevant columns are:

- OUTAGE.DURATION: length of the outage in min
- CAUSE.CATEGORY: The cause of the outage
- MONTH: the month the outage started
- OUTAGE.START.TIME: the time of day the outage started
- CLIMATE.REGION and NERC.REGION: the regions where the outage happened
- POPDEN_URBAN: urban population density
- ANOMALY.LEVEL: a climate anomaly index
- CUSTOMERS.AFFECTED: the number of customers affected

## Data Cleaning and Exploratory Data Analysis

I read the Excel file using row 5 as the header and dropped the units row and the empty first column. I converted OUTAGE.DURATION to a number and dropped rows where it was missing or not positive since an outage had to last more than 0 min. That left 1398 rows. I also created a start hour column from OUTAGE.START.TIME and converted several columns to numbers so they could be used in tests and models.

| YEAR | MONTH | U.S._STATE | CLIMATE.REGION | CAUSE.CATEGORY | OUTAGE.DURATION | START.HOUR |
|-----:|------:|:-----------|:-------------------|:-------------------|----------------:|-----------:|
| 2011 | 7 | Minnesota | East North Central | severe weather | 3060 | 17 |
| 2014 | 5 | Minnesota | East North Central | intentional attack | 1 | 18 |
| 2010 | 10 | Minnesota | East North Central | severe weather | 3000 | 20 |
| 2012 | 6 | Minnesota | East North Central | severe weather | 2550 | 4 |
| 2015 | 7 | Minnesota | East North Central | severe weather | 1740 | 2 |

<iframe src="assets/duration-hist.html" width="800" height="600" frameborder="0"></iframe>

Most of the outages were short but one long right tail outlier reached over 100000 minutes, also the vertical axis is on a log scale so rare super long outages are still visible.

<iframe src="assets/outages-by-cause.html" width="800" height="600" frameborder="0"></iframe>

Severe weather accounted for over half of the outages scoring a 741 out of 1398 outages and interestingly enough intentional attacks are next with 332. Other causes were the about the other third of the data. 

<iframe src="assets/duration-by-cause.html" width="800" height="600" frameborder="0"></iframe>

Duration varies a lot by cause. Severe weather and fuel supply emergencies tend to last far longer than intentional attacks and islanding events.

<iframe src="assets/duration-by-region.html" width="800" height="600" frameborder="0"></iframe>
The severity varies by the regions climate this is shown with the East North Central region having the longest median of 3200 minutes, while the Southwest and West North Central regions had the shortest at under 100 minutes. Some regions so rarely had outages that their medians were less reliable as well.


| CAUSE.CATEGORY | count | mean | median |
|:------------------------------|------:|--------:|--------:|
| equipment failure | 54 | 1850.6 | 224 |
| fuel supply emergency | 38 | 13484 | 3960 |
| intentional attack | 332 | 521.9 | 92.5 |
| islanding | 44 | 200.5 | 77.5 |
| public appeal | 69 | 1468.4 | 455 |
| severe weather | 741 | 3899.7 | 2464 |
| system operability disruption | 120 | 747.1 | 222 |

Severe weather was the most common cause having a mean near 3900 minutes, fuel supply emergencies were rare with only 38 cases but had the longest mean at about 13500 minutes. 

## Assessment of Missingness

I believe that CUSTOMER.AFFECTED is like NMAR. Utilities was probably left blank when the number was unknown or the outage was too small to count so the missingness can depend on the value. Data on utility reporting criteria would probably help explain the missingness and make it MAR.

About 28 percent of CUSTOMERS.AFFECTED values are missing. I ran permutation tests to see what the missingness depends on, for CAUSE.CATEGORY I used the total variation distance and got a p value near 0 so the missingness depends on cause. Only about 6 percent of severe weather outages are missing against about 87 percent of fuel supply emergencies. For START.HOUR I used the absolute difference in mean start hour and got a p value of about 0.1 which is above 0.05 so I fail to reject that the missingness is independent of start hour.

<iframe src="assets/missingness.html" width="800" height="600" frameborder="0"></iframe>

## Hypothesis Testing

Hypothesis 1 was meant to test whether severe weather outages were lasting longer than other outages. While the null was that they would have the same mean duration and its alternative is that severe weather outages were lasting longer. I used a permutation test with 5000 shuffles at a .05 level significance and it gave the observed difference of about 2400 minutes, at a p value close to 0 so I reject the null. 

<iframe src="assets/hypothesis.html" width="800" height="600" frameborder="0"></iframe>

Hypothesis 2 was testing whether summer outages from June to August were lasting longer than the outages in other months. The null was that they had equal mean duration and the alternative were that summer outages were lasting longer on average. The observed difference was about negative 727 minutes with a p value of .987 so I failed to reject the null and the data did not support this second hypothesis.

## Framing a Prediction Problem

I predict OUTAGE.DURATION which makes this a regression problem. I model the log of duration since the raw values are heavily right skewed. I evaluate with RMSE on the log scale because it penalizes large misses and is in the same units as the target. I also report R squared. I only use features known when an outage begins such as cause and month and region and start hour. CUSTOMERS.AFFECTED is excluded since it is not known at the start of an outage.

## Baseline Model

The baseline is a linear regression pipeline that predicts the log of outage duration. It uses two features and both are nominal. CAUSE.CATEGORY and MONTH are one hot encoded with OneHotEncoder inside a ColumnTransformer. There are 0 quantitative and 0 ordinal features. On the held out test set the RMSE is about 2.08 and R squared is about 0.33 against 0.42 on the training data. I do not consider this model good since it explains only about a third of the variation and shows some overfitting.

## Final Model

The final model is a random forest regressor in a single sklearn Pipeline. I added CLIMATE.REGION and NERC.REGION as one hot features and start hour and urban population density and the climate anomaly level as numeric features with median imputation. I engineered two new features. The first is an is_summer flag for June to August since summer brings more storms and heat stress. The second is an is_night flag for outages starting between 10PM and 6AM since nighttime outages may take longer to notice and repair. I chose a random forest because duration likely depends on cause and region in nonlinear ways that a linear model cannot capture.

I tuned n_estimators over 100 and 200 and max_depth over 5 and 10 and 20 and None and min_samples_leaf over 1 and 5 and 10 using 5 fold GridSearchCV. The best settings were 200 trees and max depth 10 and min samples leaf 1. On the same test set as the baseline the RMSE improved from about 2.08 to 1.95 and R squared improved from about 0.33 to 0.41.

## Fairness Analysis

Group X is severe weather outages and group Y is all other outages. The metric is RMSE of the final model on the test set. Null: the model is fair and its RMSE is the same for both groups and any difference is due to chance. Alternative: the RMSE is higher for severe weather outages. The test statistic is RMSE for severe weather minus RMSE for other outages. I used a permutation test with 5000 shuffles at a 0.05 significance level. The observed gap was about negative 0.71 and the p value was near 1 so I fail to reject the null. There is no evidence that the model performs worse for severe weather outages and it appears to predict them better. The test set had 174 severe weather outages and 176 others.

<iframe src="assets/fairness.html" width="800" height="600" frameborder="0"></iframe># Why Do Some Power Outages Last So Long?
Sal Martinez

## Introduction

Power outages disrupt homes and businesses and some last minutes while others last days. This project uses a dataset of major power outages in the United States with 1534 rows and 56 columns. The question I investigate is what factors are associated with how long a power outage lasts. Understanding this matters because utilities and customers can plan better when they know which kinds of outages tend to take longest to fix.

The relevant columns are:

- OUTAGE.DURATION: how long the outage lasted in minutes
- CAUSE.CATEGORY: the broad cause such as severe weather or intentional attack
- MONTH: the month the outage started
- OUTAGE.START.TIME: the time of day the outage started
- CLIMATE.REGION and NERC.REGION: the regions where the outage happened
- POPDEN_URBAN: urban population density
- ANOMALY.LEVEL: a climate anomaly index
- CUSTOMERS.AFFECTED: the number of customers affected

## Data Cleaning and Exploratory Data Analysis

I read the Excel file using row 5 as the header and dropped the units row and the empty first column. I converted OUTAGE.DURATION to a number and dropped rows where it was missing or not positive since an outage must last more than zero minutes. That left 1398 rows. I also created a start hour column from OUTAGE.START.TIME and converted several columns to numbers so they could be used in tests and models.

| YEAR | MONTH | U.S._STATE | CLIMATE.REGION | CAUSE.CATEGORY | OUTAGE.DURATION | START.HOUR |
|-----:|------:|:-----------|:-------------------|:-------------------|----------------:|-----------:|
| 2011 | 7 | Minnesota | East North Central | severe weather | 3060 | 17 |
| 2014 | 5 | Minnesota | East North Central | intentional attack | 1 | 18 |
| 2010 | 10 | Minnesota | East North Central | severe weather | 3000 | 20 |
| 2012 | 6 | Minnesota | East North Central | severe weather | 2550 | 4 |
| 2015 | 7 | Minnesota | East North Central | severe weather | 1740 | 2 |

<iframe src="assets/duration-hist.html" width="800" height="600" frameborder="0"></iframe>

Most outages are short but a long right tail reaches over 100000 minutes. The vertical axis is on a log scale so the rare very long outages stay visible.

<iframe src="assets/outages-by-cause.html" width="800" height="600" frameborder="0"></iframe>

Severe weather accounts for 741 of the 1398 outages and intentional attacks are next with 332. All other causes together are under a third of the data.

<iframe src="assets/duration-by-cause.html" width="800" height="600" frameborder="0"></iframe>

Duration varies a lot by cause. Severe weather and fuel supply emergencies tend to last far longer than intentional attacks and islanding events.

<iframe src="assets/duration-by-region.html" width="800" height="600" frameborder="0"></iframe>

Duration also varies by climate region. The East North Central region has the longest median at about 3200 minutes and the Southwest and West North Central regions have the shortest at under 100 minutes. Some regions have few outages so their medians are less reliable.

| CAUSE.CATEGORY | count | mean | median |
|:------------------------------|------:|--------:|--------:|
| equipment failure | 54 | 1850.6 | 224 |
| fuel supply emergency | 38 | 13484 | 3960 |
| intentional attack | 332 | 521.9 | 92.5 |
| islanding | 44 | 200.5 | 77.5 |
| public appeal | 69 | 1468.4 | 455 |
| severe weather | 741 | 3899.7 | 2464 |
| system operability disruption | 120 | 747.1 | 222 |

Severe weather is the most common cause with a mean near 3900 minutes. Fuel supply emergencies are rare with 38 outages but have the longest mean at about 13500 minutes.

## Assessment of Missingness

I believe CUSTOMERS.AFFECTED is likely NMAR. Utilities may leave it blank when the number is unknown or the outage was too small to count so the missingness may depend on the value itself. Data on utility reporting rules would help explain the missingness and could make it MAR.

About 28 percent of CUSTOMERS.AFFECTED values are missing. I ran permutation tests to see what the missingness depends on. For CAUSE.CATEGORY I used the total variation distance and got a p value near 0 so the missingness depends on cause. Only about 6 percent of severe weather outages are missing against about 87 percent of fuel supply emergencies. For START.HOUR I used the absolute difference in mean start hour and got a p value of about 0.1 which is above 0.05 so I fail to reject that the missingness is independent of start hour.

<iframe src="assets/missingness.html" width="800" height="600" frameborder="0"></iframe>

## Hypothesis Testing

Hypothesis 1. Null: severe weather outages and all other outages have the same mean duration and any difference is due to chance. Alternative: severe weather outages last longer on average. Test statistic: mean duration of severe weather outages minus mean duration of other outages. I chose a difference in means because the question is about average duration. I used a permutation test with 5000 shuffles at a 0.05 significance level. The observed difference was about 2400 minutes and the p value was near 0 so I reject the null. The data are consistent with severe weather outages lasting longer than other outages.

<iframe src="assets/hypothesis.html" width="800" height="600" frameborder="0"></iframe>

Hypothesis 2. Null: summer outages from June to August and outages in other months have the same mean duration. Alternative: summer outages last longer on average. I used the same test statistic and method. The observed difference was about negative 727 minutes and the p value was about 0.99 so I fail to reject the null. The data do not support summer outages lasting longer.

## Framing a Prediction Problem

Since I am predicting on OUTAGE.DURATION this is a regression problem. I model the log of duration since the raw values were heavily right skewed, then evaluate with RMSE on the log scale to penalize large misses and its in the same units as the targe. I also report R squared, and only use features known when an outage begins so things like cause, month, region and start hour. Naturally CUSTOMERS.AFFECTED is excluded since it is not known at the start.

## Baseline Model
My baseline is a linear regression pipeline that predicts the log of outage duration using two nominal features. CAUSE.CATEGORY and MONTH are hot encoded inside a ColumnTransformer, there are no quantitative or ordinal features as well. On the held out test set the RMSE is about 2.08 and R squared is about .33 but .42 on the training data. I do not consider this model good since it only explain about a third of the variation and shows signs of overfitting.

## Final Model

My baseline is a linear regression pipeline predicting the log of outage duration from two nominal features. CAUSE.CATEGORY and MONTH are both one hot encoded. Using the test set the RMSE was about 2.08 in log minutes and the R squares was about .33 compared to .42 when using training data. This meant the model was weak and slightly overfitting. To improve it I added features known when an outage starts such as a climate region and start hour and a summer indicator. As well as a night indicator, NERC region, urban population density and climate anomaly level. Since summer has more storms and heat stress that is capable of damaging  the grid and nighttime outages may take longer to notice and repair. I switched to a random forest tuned with GridSearchCV, which lowered the test RMSE to about 1.95 and raised the R squared to about 0.41 which made my test fit much better than before. I plan to tune n_estimators and max_depth and min_samples_leaf with a 5 fold GridSearchCV. The max depth and min samples leaf are what affect how much the trees overfit while n_estimators controls how stable the predictions are. The hyperparameters that gave the best results ended up being 200 trees and max depth 10 and min samples leaf 1.

## Fairness Analysis

In this case Group X was severe weather outages and Group Y was all other outages, and the metric is RMSE of the final model on the test set. Our null would be that the model is fair and its RMSE is the same for both groups any difference can be attributed to chance. While the alternative is that the RMSE is higher for severe weather outages. The test statistic is RMSE for severe weather minus RMSE for other outages. Using a permutation test with 5000 shuffles and at a .05 significance level. The observed gap was about -.71 and the p value was near 1 so I fail to reject the null. There was no evidence that the model was performing worse for severe weather outages instead it seemed to predict them better. 

Group X is severe weather outages and group Y is all other outages. The metric is RMSE of the final model on the test set. Null: the model is fair and its RMSE is the same for both groups and any difference is due to chance. Alternative: the RMSE is higher for severe weather outages. The test statistic is RMSE for severe weather minus RMSE for other outages. I used a permutation test with 5000 shuffles at a 0.05 significance level. The observed gap was about negative 0.71 and the p value was near 1 so I fail to reject the null. There is no evidence that the model performs worse for severe weather outages and it appears to predict them better. The test sets were very simlar in size as well having 174 weather outages and 176 other.

<iframe src="assets/fairness.html" width="800" height="600" frameborder="0"></iframe>
