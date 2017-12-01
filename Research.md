# Research that the Claremont team has done

## Naive Bayes
[What is it?](https://www.coursera.org/learn/big-data-machine-learning/lecture/RxaqT/naive-bayes)
* Probabilistic approach &mdash; estimates probability that a sample has each class
* Assumes input features are independent
* Use frequency counts to estimate prior probability of a sample having a given class C (`P(C)`) and probability of seeing a feature vector X given that the sample has class C (`P(X|C)`)
* Uses Bayes' Theorem and the estimated quantities to compute `P(C|X)` (probability that a sample with feature vector `X` has class `C`
* Advantages
    * Simple
    * Scales well with number of features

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

## The class imbalance problem

[Description of the problem](http://pages.stern.nyu.edu/~fprovost/Papers/skew.PDF)
* Assumptions made by most ML algorithms:
    * Maximizing accuracy is the goal (i.e. false negatives are just as bad as false positives)
    * The classifier will be applied to data with the same distribution as the training set (does not hold for our use case)
* Possible solution: use a threshold other than 50%. E.g., our model is biased towards predicting good meshes, so call a mesh bad if, say, 10% of the trees vote bad
    * Suggests combining threshold tuning with other approaches (e.g. sampling and cost-sensitive learning)

[Proposed method for using random trees with imbalanced data](http://statistics.berkeley.edu/sites/default/files/tech-reports/666.pdf)
* Two typical approaches to class imbalance problem
    * Cost-sensitive learning: assess a higher cost to misclassifying a member of the minority class into the majority class than vice versa. E.g. calling a bad mesh good is worse than calling a good mesh bad
    * Sampling techniques
        * Downsampling: take less samples from the majority class in the training set
        * Upsampling: duplicate samples of the minority class in the training set
        * SHRINK: arbitrarily label some samples as being in the minority class (called the “positive region”) then search for the best positive region
        * SMOTE: generate synthetic examples of the minority class
* Methodologies for applying these two approaches to random forests
    * Balanced random forest (BRF)
        * Train a random forest using a training set with a downsampled majority class
        * Computationally more efficient than WRF due to the smaller training set
    * Weighted random forest (WRF)
        * Assign a higher weight to the minority class than the majority
        * Use weights to skew GINI and votes
        * More sensitive to noise due to the weights

## The ordering problem / online forests

[Online random forests](http://www.vision.cs.chubu.ac.jp/CV-R/pdf/AmirICCVW2009.pdf)
* Two problems: online bagging, and growing online decision trees
* Growing a decision tree: 
    * Each decision node randomly creates some tests and picks the best one based on a quality measurement (entropy, Gini index, etc.)
        * A test is a pair `(g, theta)` where `g` is a function from samples to scalars (e.g. a feature selector) and `theta` is a threshold for partitioning samples into left and right subtrees based on the value of `g`
    * Online nodes need to decide when to split. This algorithm uses hyperparameters to decide how many samples a node needs before splitting, and the minimum gain 
        * Similar to evolving trees and Hoeffding trees 
* Temporal knowledge weighting: if distribution of data changes over time, this allows unlearning old information
    * This algorithm discards entire trees, based on their out-of-bag error and age

[Mondrian forests &mdash; most efficient online ML model](https://arxiv.org/pdf/1406.2673.pdf)
* Train a forest full of Mondrian trees
    * Offers the same classification efficiency of a batch algorithm as N->infinity.
    * In practice it classified equivalent to the batch algorithm.
    * Essentially finds the most probable result querying trees for probabilities and summing them. Each one votes on the probability.
    * Finding the probability occurs by boxing in elements based on dimensionality and location of split to a distribution
* Mondrian trees - split to form balanced trees
    * Each node denotes the splitting plane & dimensionality of the split
* Mondrian Forest Implementation: https://github.com/balajiln/mondrianforest
* Needs ‘mostly’ relevant features to work properly, can handle some irrelevant
* Scales with the dimensionality of data

[Classification Using Streaming Random Forests](http://ieeexplore.ieee.org/document/5416722/)
* What are Streaming Decision Trees?
    * Have internal, leaf, and frontier nodes, which are nodes that haven't yet been split or turned into leaves
    * New data moves down the tree until it gets to a frontier node, where it becomes part of the data used to decide on the best attribute and split point for that node
* What are Streaming Random Forests?
    * Instead of extracting subsets of data, it selects a block from the stream of size _tree window_
    * Once a frontier node has seen a block of records of some threshold size, we apply the Hoeffding and Gini tests to decide a split.
* This paper improves on Streaming Random Forests by allowing them to handle _concept drift_ and allows them to decide when the amount of labeled data is sufficient to build/update the model

## Support Vector Machines

[Introduction](https://docs.opencv.org/2.4/doc/tutorials/ml/introduction_to_svm/introduction_to_svm.html)
* Separates classes with a hyperplane
    - Tries to maximize the margin (distance from separating hyperplane to any point)
* Support vectors: the training points closest to the separating plane on either side

[Scikit Learn Documentation](http://scikit-learn.org/stable/modules/svm.html)
* Supports non-linear class separators and multi-class classifiction
* Supports classification and regression
* Classifiation implementation supports weighted classes for unbalanced data

Online SVMs (Sengupta et al)
* Improves on an algorithm proposed by Cauwenberghs and Poggio which
    - Is difficult to parallelize efficiently
    - Sometimes doesn't terminate
* Batch algorithm:
    - Solve an optimization problem that attempts to partition the data while minimizing error and maximizing margin
    - Optimal solution satisfies 3 condititions (KKT conditions)
    - Solution parittions training data into 3 categories:
        + `S`: on-margin support vectors (samples)
        + `E`: error support vectors
        + `R`: within-margin vectors
* Online algorithm:
    - Basic idea is to iteratively update coefficient of new sample while maintaining KKT conditions
    - Attempts to update coefficient in largest steps that do not violate KKT
    - Actual method for updating coefficient is just a lot of math
    - Requires `S` to be non-empty:
        + If `S` is empty, tweak the model until a sample from `E` or `R` moves into `S`
        + (I think) memory requirements are thus linear in the number of samples
    - Immediate cycling
        + Edge case where samples cycle back and for between sets without making progress
        + One case can be fixed by deduping training data
        + In general, cycling is cased by the update to a coefficient being 0 in a particular iteration. This can be avoided by adding a small perturbation to the coefficient to ensure it is nonzero.
* Runs efficiently on Intel Xeon Phi Processors
    - _Shared_ memory parallel (NUMA)
    - 68 cores with 4 hardware threads each
