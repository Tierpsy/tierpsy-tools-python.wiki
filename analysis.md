This module contains all the core functions/classes that can help in the analysis of data that come from quantitative phenotyping experiments. This includes exploratory analysis of the data, statistical comparisons and inference tasks such as classification and clustering.

# Contents
## significant_features
Functions that return a number of features of interest based on a specific comparison between groups or based on the variance of the data along different phenotypic directions. 

These functions are meant to be used for an initial quick inspection of the data and not for thourough statistical analysis. Because they are used for quick data inspection, some of these functions offer the option of plotting a number of features automatically (as an exception to the general rule that plotting functions should not be included in the _analysis_ module). Because they are not meant to be used for statistical analysis, any statistics produced from these functions are not corrected for multiple comparisons.

Functions available to the user:
* k_significant_feat
* mRMR_feature_selection
* top_feat_in_PCs
* top_feat_in_LDA
* k_significant_from_classifier

## statistical_tests
Functions to perform statistical tests with multidimensional data. Contains functions that compare between groups using univariate tests per feature. Also contains a wrapper function to estimate confidence intervals for statistical measures using bootstrapping.

Functions available to the user:
* univariate_tests
* get_effect_sizes
* bootstrapped_ci

## fingerprints

## clustering_tools

## classification_tools

## cv_splitters

## model_and_feature_selection

## scorers