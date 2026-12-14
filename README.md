# Rate of Convergence of Fully Connected Deep Neural Network Regression Estimates

**MSc Reading Project | Mathematics and Statistics | IIT Tirupati | May 2026**

## Overview

This project studies the theoretical convergence rates of least-squares regression estimators based on fully connected feedforward neural networks with ReLU activation.

The study is based on the work of Kohler and Langer (2020), which investigates how deep neural networks can overcome the curse of dimensionality in nonparametric regression when the underlying regression function has a suitable hierarchical composition structure.

## Topics Covered

- Foundations of nonparametric regression and integrated squared error
- Fully connected feedforward neural networks with ReLU activation
- Empirical risk minimization and least-squares estimation
- Smoothness assumptions and classical minimax convergence rates
- Curse of dimensionality and structural regression models
- Hierarchical composition models
- Approximation and estimation errors
- Theoretical convergence-rate analysis

## Main Theoretical Result

Under the assumptions of the hierarchical composition model studied by Kohler and Langer, the expected integrated squared error of the truncated least-squares neural network estimator can be bounded, up to logarithmic factors, by

\[
\max_{(p,K)\in P} n^{-\frac{2p}{2p+K}}.
\]

Here:

- \(n\) is the sample size.
- \(p\) represents the smoothness of the component functions.
- \(K\) represents the effective input dimension of the component functions.

The key insight is that the convergence rate depends on the component dimension \(K\), rather than directly on the ambient input dimension \(d\). When \(K\) is much smaller than \(d\), this structure can help mitigate the curse of dimensionality.

An important aspect of the result is that these convergence guarantees are obtained using fully connected ReLU networks, without requiring an explicit sparsity constraint.


## Reference

Kohler, M. and Langer, S. (2020). *On the Rate of Convergence of Fully Connected Deep Neural Network Regression Estimates.*


## Academic Details

**Institution:** Indian Institute of Technology Tirupati  
**Department:** Mathematics and Statistics  
**Project Guide:** Dr. Ishapathik Das  
**Project Type:** MSc Reading Project