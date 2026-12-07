---
layout: page
title: luas
subtitle: Fast, exact Gaussian processes for two-dimensional data, in JAX.
permalink: /luas/
math: true
---

<ul class="pills">
  <li><a href="https://github.com/markfortune/luas">GitHub</a></li>
  <li><a href="https://luas.readthedocs.io/">Documentation</a></li>
  <li><a href="https://arxiv.org/abs/2611.09198">Latest paper</a></li>
</ul>

**luas** (from the Irish word for *speed*) is an open-source Python library for building Gaussian processes on two-dimensional rectangular datasets. A typical example is a spectroscopic time series, with flux measured on a grid of wavelengths × times.

## The problem

A JWST spectroscopic light curve can have hundreds of wavelength channels and thousands of time steps. Noise in these datasets is often correlated in both dimensions. A general Gaussian process on all $$N = N_\lambda N_t$$ points costs $$\mathcal{O}(N_\lambda^3 N_t^3)$$, which is far too slow, so analyses usually fit each channel separately and ignore the wavelength correlations.

## The idea

If the covariance is built from kernels that each act along a single dimension, the full covariance matrix has Kronecker product structure:

$$
\mathbf{K} = \mathbf{K}_\lambda \otimes \mathbf{K}_t + \mathbf{\Sigma}_\lambda \otimes \mathbf{\Sigma}_t
$$

The log-likelihood can then be computed **exactly** in $$\mathcal{O}(N_\lambda^3 + N_t^3 + N_\lambda N_t (N_\lambda + N_t))$$ time, rather than $$\mathcal{O}(N_\lambda^3 N_t^3)$$. The latest version adds further Kronecker-based optimisations (described in [Fortune et al. 2026](https://arxiv.org/abs/2611.09198)), which make datasets with millions of points practical.

## Features

- Built on **JAX**: automatic differentiation, JIT compilation, and GPU support
- Exact log-likelihoods and predictions, with no approximations
- Works with gradient-based samplers. The optional `[exoplanet]` install adds jaxoplanet, PyMC and NumPyro.
- Tutorials for exoplanet transmission spectroscopy

## Quick start

```bash
pip install git+https://github.com/dfm/tinygp.git   # luas needs the latest tinygp
pip install luas-gp[exoplanet]
```

See the [installation guide](https://luas.readthedocs.io/en/latest/installation_info.html) for GPU setup and recommended JAX versions.

<p class="todo">Add a short code example or a figure here, e.g. a 2D GP fit to a JWST spectroscopic light curve, or a runtime-scaling plot from the paper.</p>

## Citing luas

If you use luas, please cite [Fortune et al. (2024)](https://doi.org/10.1051/0004-6361/202347613) and [Fortune et al. (2026)](https://arxiv.org/abs/2611.09198). BibTeX is in the [documentation](https://luas.readthedocs.io/).
