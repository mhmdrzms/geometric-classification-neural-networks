# Geometric Classification Using Threshold Neural Networks

## Overview

This project explores the design and optimization of threshold neural networks for solving a two-dimensional geometric classification problem involving non-convex and disconnected regions.

The main objective is to investigate how neural network architectures can represent complex geometric decision boundaries that cannot be effectively modeled by a single Perceptron.

## Problem Description

The classification task involves identifying points belonging to specific geometric regions, including:

- A square region with a diamond-shaped hole.
- A separate diamond-shaped region.
- Points outside the target regions.

The network uses analytically designed threshold neurons to represent and combine geometric decision boundaries.

## Experiments

### Experiment 1 – Geometric Neuron Design

- Designing threshold neurons to represent geometric boundaries.
- Constructing a neural network using linear decision boundaries.
- Combining neuron outputs to represent complex geometric regions.

### Experiment 2 – Network Architecture

- Combining multiple threshold neurons to classify non-convex regions.
- Designing multilayer network structures.
- Evaluating the network's ability to represent disconnected regions.

### Experiment 3 – Perceptron vs. Geometric Neural Network

Comparing a single Perceptron with a custom geometric neural network.

### Experiment 4 – Activation Function Comparison

Investigating the differences between Threshold and Sigmoid activation functions in geometric classification.

### Experiment 5 – Network Optimization

Reducing network complexity while preserving classification performance.

## Key Results

- The geometric neural network achieved 100% accuracy on the generated 3,185-point grid.
- A single Perceptron achieved 60.15% accuracy on the held-out test set.
- The optimized architecture reduced computational neurons from 16 to 13.
- Non-zero connections were reduced from 35 to 32.
- Computational depth was reduced from 3 to 2.
- The optimized architecture preserved exact classification results on the tested grid and 16 specified boundary points.

## Technologies

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Implementation

The network weights and biases were analytically designed using geometric representations and threshold functions.

No gradient-based training or backpropagation was used.

## Author

Mohammadreza Mosayebi
