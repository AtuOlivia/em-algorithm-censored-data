# EM Algorithm for Censored Data

A statistical computing project implementing the Expectation-Maximization (EM) algorithm for regression with censored/missing data.

## Overview

This project demonstrates:
- EM algorithm implementation for handling censored observations
- Linear regression with truncated data
- E-step: computing expected values of missing data
- M-step: maximizing the expected log-likelihood

## Features

- Complete EM algorithm derivation for censored regression
- Implementation using truncated normal distributions
- Handling observations above a threshold (right-censoring)
- Iterative parameter estimation

## Key Concepts

### Problem Setup
- Linear regression: $Y_i = \beta_0 + \beta_1 b_i + \epsilon_i$
- Some observations are censored (only know $Y_i > \tau$)
- Need to estimate $\beta_0$, $\beta_1$, and $\sigma^2$

### EM Algorithm Steps

**E-step**: Compute expected values of censored observations
- $E[Z_i | Z_i > \tau, \theta^t]$ using truncated normal distribution
- $E[Z_i^2 | Z_i > \tau, \theta^t]$ for variance estimation

**M-step**: Maximize expected log-likelihood
- Update regression coefficients
- Update variance parameter

## Implementation

The algorithm iterates between:
1. Computing expected values for censored observations
2. Updating parameters using the "complete" data

## Files

- `ps8.qmd` - Complete algorithm derivation and implementation
- `ps8.html` - Interactive HTML version of the analysis

## Author

AtuOlivia

## License

This project was created for STAT243 Statistical Computing course.

