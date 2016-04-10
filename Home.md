## Description of generated data

Dataset is divided (randomly) in:

* train dataset (parameter: n_train)
* test dataset (everything else)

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