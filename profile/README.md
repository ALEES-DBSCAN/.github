# Adaptive Local Elbow Epsilon Selection DBSCAN

## Overview

Density-based clustering algorithms, such as Density-Based Spatial Clustering of Applications with Noise (DBSCAN), are widely used because they can identify clusters of arbitrary shapes and distinguish noise from meaningful data patterns.

However, DBSCAN relies on a single global neighborhood radius, $\varepsilon$, which can make it challenging to cluster datasets containing regions with different densities. A radius suitable for dense clusters may cause points in sparser regions to be classified as noise. On the other hand, increasing the radius to capture these sparse regions may lead to the merging of nearby dense clusters.

To address this limitation, we introduce **ALEES-DBSCAN (Adaptive Local Elbow Epsilon Selection DBSCAN)**, a density-based clustering approach that adaptively estimates the neighborhood radius during the clustering process.

The goal of ALEES-DBSCAN is to provide a more flexible approach to clustering datasets with varying density, while retaining the ability to identify arbitrarily shaped clusters and distinguish noise from clustered points.

## Motivation

The motivation behind ALEES-DBSCAN is to reduce the reliance on a single global neighborhood radius when dealing with datasets containing clusters with different density characteristics.

By adapting the neighborhood radius locally, the method aims to better accommodate density variations and improve the flexibility of density-based clustering.

## Method

ALEES-DBSCAN introduces an adaptive strategy for estimating the neighborhood radius during the clustering process.

Rather than relying entirely on a fixed global value of $\varepsilon$, the method uses local information to guide radius selection.

## Repository Contents

This repository contains the implementation of ALEES-DBSCAN and the materials used to explore and evaluate its clustering performance.

## Getting Started

The implementation and usage examples will be provided in this repository.

## Acknowledgements

We welcome feedback, suggestions, and contributions related to ALEES-DBSCAN.
