# Local Search Dual Perceptron

An implementation of a dual perceptron classifier enhanced with local search strategies. This project explores how combining local search heuristics with perceptron-style learning can improve classification performance, margin or generalization.

# Overview

The Local Search Dual Perceptron and Kernel Density Estimation (KDE) function implemented from scratch, with RBF (gaussian) and dot product kernel. Tested using spam dataset, using KDE function as baseline to compare Local Search Dual Perceptron results to.

The Local Search Dual Perceptron is a hybrid classification algorithm that merges a dual formulation of the perceptron with local search / heuristic optimization methods. It aims to explore whether local adjustments around the decision boundary can refine the learned weights (or support vectors) to better separate classes.

Use cases include binary classification tasks where standard perceptron methods might be trapped in suboptimal boundaries, and where a local search can help escape plateaus.

For implementation and results see: local_search_dual_perceptron.ipynb