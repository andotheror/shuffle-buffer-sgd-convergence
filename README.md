# How Large Should a Shuffle Buffer Be? Convergence Rates of SGD

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/how-large-should-a-shuffle-buffer-be-convergence-rates-of-sgd.html) | [DOI](https://doi.org/10.5281/zenodo.25838512)

Large training sets are read as a stream of shards and shuffled through a buffer that holds B of the n examples. How large must the buffer be? We determine the convergence rate of SGD for every buffer size, up to constants for smooth nonconvex problems and up to logarithmic factors for strongly convex ones. For data sorted by class, a buffer attains the rate of a full shuffle only if it misses at most about n^(3/4) examples. For homogeneous shards of m examples in random order it may miss about n/m^(1/3). In the worst case a buffer of at most half the data leaves the squared error m times larger than a full shuffle does, whatever its size, and reading a moderate number of shards at once does not change this. For a stationary stream and a quadratic of curvature λ we compute the error of SGD with step size η. It behaves as if the shards had (m + Bηλ)/(1 + Bηλ) examples. So the buffer must be compared with m/(ηλ) and not with m. There are two remedies. One shuffle before the data are stored gives the full rate for every buffer size. If the labels explain the differences between shards, a buffer that emits labels in random order needs only about √(nm) examples, and no online rule can balance the labels with fewer. Experiments with logistic regression and a neural network are in line with the theory.

Keywords: shuffle buffer, buffer size, data shuffling, stochastic gradient descent, random reshuffling, convergence rate, sharded datasets, streaming datasets, tf.data shuffle, Hugging Face datasets, WebDataset, CorgiPile, data loading

[Programs](supplement.zip)

The [first release](main_old_2026-12-31.pdf) of December 31, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25832280)).
