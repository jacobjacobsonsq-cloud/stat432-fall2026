---
id: w11-jacobjacobsonsq-cloud-clustering-disagreement
title: "When Clustering Methods Disagree"
author: "Jacob Jacobson (jacobjacobsonsq-cloud)"
---

Suppose standardized data contain two elongated, unequal-sized groups connected by a few bridge observations. Repeated K-means starts favor $K=3$: it splits the large group into two compact pieces and merges the small group with nearby bridge points, giving a much smaller within-cluster sum of squares. Average and complete linkage instead suggest two clusters, while single linkage chains almost everything together. How should we decide which result is most credible? In particular, how do K-means' preference for roughly spherical clusters, each linkage method's geometry, outliers, and scaling explain the disagreement? What roles should silhouette width, gap statistics, resampling stability, and subject-matter interpretability play when choosing $K$ and a method? If preprocessing or tuning choices are compared, how can we avoid using the final scientific outcome—or any held-out labels—to choose the clustering?
