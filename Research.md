# Research that the Claremont team has done

## Random forests
[What is a random forest?](https://www.stat.berkeley.edu/~breiman/RandomForests/cc_home.htm)
* Collection of decision trees each constructed from a subset of the data, and each decision tree “votes” for a classification (typically by majority, although that can be adjusted, see below)
    * Bagging: subsets are chosen randomly, with replacement 
    * Out-of-bag error estimate: since training set is chosen with replacement, about ⅓ of the data is not used in training any given tree. That “out-of-bag” data can then be used to apply the tree and get an estimate of the error rate for that particular tree
    * Contrast to traditional decision trees (e.g. CART): the split at each node of a tree in a random forest is based on a randomly chosen subset of the available features (usually \sqrt{m} if there are m features). This ensures that the trees in the forest are uncorrelated

[Random forests applied to LLNL meshes](https://github.com/Alpine-DAV/hmc2017/blob/master/docs/icmla_2016.pdf)
* Mesh failures in ALE simulations
    * ALE simulations have parameters which can toggle between Eulerian and Lagrangian frames
    * When meshes fail, they can be fixed by “relaxing” from Lagrangian to Eulerian
* Classification model
    * Each sample is a pair (z, t) where z is a mesh zone at time t
    * Features: 16 mesh quality metrics which are all continuous variables
        * Most important are scaled Jacobian and maximum angle
        * Verdict -- library for computing these metrics
    * Classes: failure status (i.e. tangled or not tangled)
* Regression model
    * Motivation: classification model can distinguish between failed and not failed mesh zones, but cannot predict when an unfailed zone is about to fail
    * Designed a risk metric \phi(z, t) which projects the time history of a mesh zone onto the time interval [0, 1]. \phi = 0 implies no risk of failure, \phi = 1 implies mesh has already failed
    * Since \phi is a continuous variable, use regression rather than classification to predict its value based on the same 16 metrics
* Why random forests?
    * Mainly because they work out of the box!
    * But also, they are “robust to high-dimensional feature spaces, large training sets, and redundancy in both features and training examples”
* Model trained on one simulation does not generalize to different simulation
    * Due to overfitting
    * Can mitigate by training on data from various simulations
* Future directions:
    * What is the optimum time history to consider?
    * Is there a better transition function than \phi?
    * For negative (non-failed) samples
        * Use data from failing zones before they failed?
        * Use data from non-failing zones at the time of failure?
        * Does this mesh-correction strategy preserve correct physics?
