# Model Building Process

## Pre-requisites
The Kaggle training and test data sets have been downloaded into the **data** sub-directory.

Create training, calibration and test data sets with this script:
**./munge/create_train_calib_test.R** 
which will create this R data set
**./data/train_calib_test.RData**

Data derived in these scripts are required for building models

| Script | Generated Data|
|--------|---------------|
| ./eda/determine_data_types.R|./data/attr_data_types.RData  |
| ./eda/extract_data_for_profiling.R|./data/sample_data_for_eda.RData|
| ./eda/boruta_feature_analysis2.Rmd|./data/boruta_feature_analysis2.RData|
| ./eda/extract_center_scale_values.R|./data/center_scale_parms.RData |
| ./eda/extract_factor_levels.R|./data/factor_levels.RData |
|./edaextract_low_correlated_variables.R|./data/low_correlated_vars.RData |
|./munge/create_folds.R|./data/fold_specification.RData |

Note: Data created by these scripts have been added to the GitHub repository and can be found in the **data** sub-directory.

Modify the variable **PYTHON_COMMAND** in **./src/CommonFunctions.R** to point to the location of your Anaconda Python installation.

Note: **./src/CommonFunctions.R** contains R functions that transform the raw training or test data sets into the feature sets required in training or making predictions.  Functions named **prepL0\<unique identifier\>** generate features for Level 0 models.  Functions with the name **prepL1\<unique identifier\>** take predictions from the Level 0 models and formats these as features for Level 1 models.

Some key required R packages:
* [Boruta](https://cran.r-project.org/web/packages/Boruta/index.html)
* [caret](https://cran.r-project.org/web/packages/caret/index.html)
* [data.table](https://cran.r-project.org/web/packages/data.table/index.html)
* [xgboost](https://cran.r-project.org/web/packages/xgboost/index.html)
* [gbm](https://cran.r-project.org/web/packages/gbm/index.html)
* [nnet](https://cran.r-project.org/web/packages/nnet/index.html)

## Run-time Environment Consideration
The models contained in this repo were developed and test on Mac OS 10.10.  To reduce processing time for training and generating predictions, R's parallel processing capabilities, as implemented in the [doMC](https://cran.r-project.org/web/packages/doMC/index.html) package, were used.  doMC is supported only on a UNIX/Linux operating system.  For Windows the processes documented below should run but only in single-thread mode.  It is possible to get parallel processing on Windows with the [doSNOW](https://cran.r-project.org/web/packages/doSNOW/index.html) package and minor source code changes.

## Process for Building Level 0 Models
* Each module in this directory is dependent on a variable called WORK.DIR. Ensure this variable is set to the directory that the module is contained in. For example, if module **train_model.R** is in the L0_gbm21 directory, then `WORK.DIR <- ./src/L0_gbm21`.
* Specify model specific hyper-parameters in file **model_parameters.R**. Hyper-paraemters are determined by a separate procedure. Note: for Python model ("xtc") the hyper-parameters are specified in the module **train_model.py**.
* Run create_level1_features.R and train_model.R This will create model specific files of the form: **model_\<model type\>_\<datetime\>.RData** and **\<model type\>_\<datetime\>.PyData**. These model specific files will be pointed to by a file called **this_model**. Level 1 model building procedures will reference **this_model** to determine the Level 0 model specific files required for generating features for training Level 1 models.
* (Optional) Run **create_submission.R** to generate predictions from the Kaggle test data set.  These predictions can be submitted to Kaggle to baseline the specific model performance contained in the directory.  **create_submission.R** will reference **this_model** file to find the correct model specific files to make predictions.

## Process for Building Level 1 Models
* Each module in this directory is dependent on a variable called WORK.DIR. Ensure this variable is set to the directory that the module is contained in. For example, if module **train_model.R** is in the L1_nnet11 directory, then `WORK.DIR <- ./src/L1_nnet11`.
* Run **train_model.R**. This will create model specific files of the form: **model_\<model type\>_\<datetime\>.RData**. These model specific files will be pointed to by a file called **this_model**.
* Run **create_level2_features.R**. This will create data used for use in the Level 2 blending of Level 1 predictions to derive the overall prediction.
* (Optional) Run **create_submission.R** to generate predictions from the Kaggle test data set.  These predictions can be submitted to Kaggle to baseline the specific model performance contained in the directory.  **create_submission.R** will reference **this_model** file to find the correct model specific files to make predictions.


## Sequence for Building the Overall Model
These instructions assumes the current working directory is set to the root directory of this project, i.e., the directory that contains the **src**, **data**, **eda** sub-directories.  

## Sequence To Train Level 0 and Level 1 Models and Create Predictions to be Submitted to Kaggle
### Level 0 Models
1. ./src/L0_gbm21/create_level1_features.R
2. ./src/L0_gbm21/train_model.R
3. ./src/L0_gbm41/create_level1_features.R
4. ./src/L0_gbm41/train_model.R
5. ./src/L0_xtc11/create_level1_features.R
6. ./src/L0_xtc11/train_model.R
7. ./src/L0_xtc21/create_level1_features.R
8. ./src/L0_xtc21/train_model.R
9. ./src/L0_xtc31/create_level1_features.R
10. ./src/L0_xtc31/train_model.R
11. ./src/L0_xtc51/create_level1_features.R
12. ./src/L0_xtc51/train_model.R
13. ./src/L0_xgb21/create_level1_features.R
14. ./src/L0_xgb21/train_model.R
15. ./src/L0_xgb31/create_level1_features.R
16. ./src/L0_xgb31/train_model.R

### Level 1 Models
1. ./src/L1_nnet11/train_model.R
2. ./src/L1_nnet11/create_submission.R
1. ./src/L1_xgb11/train_model.R
2. ./src/L1_xgb11/create_submission.R

### Create Predictions to be Submitted to Kaggle
1. ./src/L2_geom/create_submission.R
2. Submit the ./src/L2_geom/submission.csv to Kaggle for scoring