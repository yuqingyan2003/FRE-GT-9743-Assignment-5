# PCA Yield-Curve Risk Hedging

A NumPy-based principal-component analysis of swap-rate changes, followed by factor-space hedging of an interest-rate risk portfolio.

## Project Overview

The project compresses correlated movements across 1Y–30Y swap-rate tenors into a small set of orthogonal risk factors. It then compares direct key-rate hedging with a lower-dimensional hedge constructed from the leading principal components.

## My Contributions

- Cleaned and transformed historical swap-rate observations into daily tenor changes.
- Implemented PCA from first principles with NumPy covariance and eigendecomposition routines.
- Ranked eigenvectors, normalized factor loadings, and measured cumulative explained variance.
- Retained the first three principal components, which capture the dominant level, slope, and curvature behavior of the sample.
- Solved hedge notionals with least-squares optimization and compared residual risk in key-rate and PCA factor space.
- Extended the product display visitor used by the supporting fixed-income library.

## Repository Structure

- [`Assignment/Assignment5.ipynb`](Assignment/Assignment5.ipynb): PCA analysis and hedge construction
- [`grid1_wbpgglft.xlsx`](grid1_wbpgglft.xlsx): swap-rate history used by the notebook
- [`risk_agg.csv`](risk_agg.csv): portfolio risk inputs
- [`hedging_instruments.csv`](hedging_instruments.csv): candidate hedge instruments
- [`fixedincomelib`](fixedincomelib): supporting fixed-income product framework

## Technology

Python, NumPy, pandas, linear algebra, covariance analysis, eigendecomposition, least-squares optimization, and Jupyter.

## Run

Open [`Assignment/Assignment5.ipynb`](Assignment/Assignment5.ipynb) from the repository root so the relative data paths resolve, then run the notebook from top to bottom.

## Attribution

This repository contains coursework developed from the NYU FRE-GY 9743 Quantitative Finance course framework. The PCA, hedging analysis, and supporting extensions summarized under **My Contributions** represent my implementation work.
