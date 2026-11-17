---
name: clustering-method-selection
description: Compare unsupervised clustering approaches and produce a compact selected-clustering report. Use only when explicitly invoked with data and variable roles.
---

# Clustering Method Selection

Explore a supplied dataset, select a defensible clustering, and explain it without using external labels to fit or choose the solution. Treat identifiers and any known outcomes as non-features. Ask for missing variable roles only when they cannot be inferred safely.

## Analysis

- Check sample size, feature types, missingness, constant features, duplicates, and whether distances will be dominated by scale or high dimensionality. Record a reproducible seed.
- Choose preprocessing appropriate to the data. Consider transformations, robust or ordinary scaling, unsupervised feature filtering, and PCA when dimensions are high. Refit preprocessing inside each resampling analysis used for stability assessment.
- Try at least three genuinely different clustering algorithms. Include representatives with different geometry, such as K-means or PAM, agglomerative hierarchical clustering with a justified linkage, and spectral or model-based clustering. An embedding is not a clustering algorithm.
- Tune a reasonable range of cluster counts and any consequential method parameters. Detect degenerate solutions, tiny clusters, sensitivity to initialization, and numerical failures instead of silently accepting them.
- Compare candidates on the same processed information using complementary label-free evidence. Use an internal separation measure such as silhouette width and a resampling stability measure suited to the sampling unit; also consider cluster balance, sensitivity, and interpretability. Do not select solely by an in-sample objective that necessarily improves with more clusters.
- Select one method and cluster count before examining any known classes or scientific outcomes. State the selection rule and retain enough reproducible results to audit it. Use external labels, if supplied, only afterward to interpret the selected clustering, never to revise preprocessing, tuning, the method, or the number of clusters.

## Deliverable

Produce a clearly readable analysis report of at most **one printed page total**, including all text, figures, and tables. Keep code outside the report unless requested.

The report must:

1. name the algorithms considered, preprocessing, candidate cluster counts, seed, and label-free selection criteria;
2. briefly justify the selected method using compact comparison evidence;
3. present clustering results from **only the one selected method**; do not show assignments, cluster-specific summaries, confusion matrices, or clustering plots for rejected methods;
4. include one meaningful visual of the selected clustering, using a clearly identified projection when dimensions exceed two;
5. interpret the selected groups with a small number of informative summaries and, only after selection, any supplied external labels; and
6. discuss limitations, especially stability, projection loss, preprocessing dependence, and the fact that clusters need not equal known classes.

Make the selection comparison distinguish methods without exposing rejected cluster results. Favor a compact score table or aggregate comparison graphic, readable typography, direct captions, and concise prose. Verify the print layout before delivery.
