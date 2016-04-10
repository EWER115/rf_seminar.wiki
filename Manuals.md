## Preparing the data*

The data can be generated with the script [prepareData](https://github.com/EWER115/rf_seminar/blob/master/code/prepareData.m).
Script works only with [UCID](http://homepages.lboro.ac.uk/~cogs/datasets/ucid/ucid.html) dataset. If you want to use it on another dataset manually change the code in script [scan_directory](https://github.com/EWER115/rf_seminar/blob/master/code/scan_directory.m).

The parameters needed are:

* *directory of the dataset (dir)*
* *directory to save generated data (data)*
* *number of training images (n_train)*
* *vector of scales in percentage for seam carving (scales)*
* *range for generating random scales for the test data (scale_min_max)*

**_Pre-generated data can be found in data directory (not yet, but soon...)._*

## Description of the generated data

Dataset is divided (randomly) in:

* *train dataset (parameter: n_train)*
* *test dataset (everything else)*

Paths to the images in each group are saved in files:

* _image_train_paths.dat_
* _image_test_paths.dat_

The features are first calculated for all original images in both datasets and are saved to files:

* _train_features_original.dat_
* _test_features_original.dat_

The data is saved as a matrix (n_images x 49) where the first column represents the labels ([labels ; features]).

Next the features are calculated for both datasets for every scale (parameter: scales). The data is saved
in the following way:

* *train_\<scale\>.dat*
* *test_\<scale\>.dat*

The data is saved as a matrix (n_images x 49) where the first column represents the labels ([labels ; features]).

Features on test images are also computed for a random scales between [minScale, maxScale] and are saved to file:

* _test_features_random.dat_

The data is saved as a matrix (n_images x 50) where the first column represents the random scale selected for each image, the second column represents labels ([scales; labels ; features]).

## Loading generated data

Features calculated on original train and test data can be loaded with function [loadTrainTestOriginal](https://github.com/EWER115/rf_seminar/blob/master/code/loadTrainTestOriginal.m). The loaded matrices contains labels as the first column.

Features calculated on the training and testing dataset on different pre-defined scales can be loaded with the function [loadTrainTestScales](https://github.com/EWER115/rf_seminar/blob/master/code/loadTrainTestScales.m). The function returns two separate cell arrays containing feature matrices for each scale (labels as first column always).

Features calculated on testing dataset on randomly selected scales can be loaded with function [loadTestRandom](https://github.com/EWER115/rf_seminar/blob/master/code/loadTestRandom.m). The function returns matrix with first column coresponding to labels and second to scales selected.