# Model Overview

![](https://github.com/jimthompson5802/kaggle-BNP-Paribas/blob/master/model_results/figures/LogicalArchitecture.png)

# Level 0 Models
|Level 0 Model | Feature Set|
|--------------|------------|
|gbm21 |Features selected from expanded Boruta analysis,character attributes set as factor level numbers  |
|gbm41|Features selected from expanded Boruta analysis, numeric attributes set to raw values, NA set to -999,character attributes set one-hot encoding  |
|xtc11 |All Features in raw format including synthetic features, Categorical represented as integers,numeric NA set to -999  |
|xtc21|All Features in raw format including synthetic features, Categorical represented as integers,numeric NA set to -999    |
|xtc31|Feature set based on Rscipt w/ one synthetic feature, Categorical represented as integers,numeric NA set to -999 |
|xtc51|Numeric features with low correlation, number attributes set to raw values, NA set to -999,Boruta selected character attributes set as one-hot encoding |
|xgb21|All Features in raw format including synthetic features, Categorical represented as integers,numeric NA set to -999   |
|xbg31|Features selected from expanded Boruta analysis, character attributes set as factor level numbers, set numeric NA to -999  |

