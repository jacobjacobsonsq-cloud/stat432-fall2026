---
id: w12-jacobjacobsonsq-cloud-clustering-stability
title: "What Does Clustering Stability Validate?"
author: "Jacob Jacobson (jacobjacobsonsq-cloud)"
---

Suppose a gene-expression study has 38 samples and thousands of genes. After unsupervised variance filtering and PCA, K-means, Ward hierarchical clustering, and spectral clustering all favor $K=3$, and the selected partition has high stability when 80% of genes are repeatedly sampled. What does that stability actually validate? How would the interpretation change if we instead bootstrapped samples, perturbed preprocessing choices, or measured co-clustering probabilities rather than adjusted Rand index? In a $p \gg n$ setting, could feature-resampling stability be artificially high because correlated genes carry redundant signals, or artificially low because many interchangeable genes encode the same biology? How should separation, stability, minimum cluster size, and sensitivity to preprocessing be combined without creating an arbitrary score? Finally, after choosing the method and $K$ without labels, how can known class labels be used to interpret—but not retroactively select or tune—the clustering?
