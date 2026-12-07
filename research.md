---
layout: page
title: Research
subtitle: Modelling correlated noise to get more reliable exoplanet spectra.
permalink: /research/
---

JWST can measure the spectra of exoplanet atmospheres at very high precision. At that precision, the main limit is often noise that is correlated in time, in wavelength, or both. That noise comes from stellar variability, from detector systematics, and from the way the data are reduced. Standard analyses usually fit each wavelength channel on its own, which ignores these correlations. That can make spectral features look more (or less) significant than they really are.

My research builds methods that model this noise directly and stay fast enough to use on real JWST datasets. The projects below are roughly in order from newest to oldest.

<p class="todo">Edit the framing paragraph above. Add a figure for each project if you can: put images in <code>assets/img/</code>.</p>

<div class="project" markdown="1">
<span class="tag">Methods · 2026</span>

### Exact, scalable 2D Gaussian processes

Fast 1D GP methods (like *celerite*) are commonly used for light curves. This work extends them to two-dimensional gridded data, such as wavelength × time, using Kronecker product algebra. The resulting methods are exact and handle datasets with millions of points, often more cheaply than evaluating the transit model itself. The paper also discusses applications beyond transmission spectroscopy, including high-resolution spectroscopy, extreme-precision radial velocities and high-contrast imaging. It also gives new optimisations for the Linear Mixing Model and the Linear Model of Coregionalisation.

<ul class="pills">
  <li><a href="https://arxiv.org/abs/2611.09198">arXiv</a></li>
  <li><a href="{{ '/luas/' | relative_url }}">luas</a></li>
</ul>
</div>

<div class="project" markdown="1">
<span class="tag">JWST/MIRI · 2025</span>

### Pixel-level noise models for JWST eclipse photometry

As part of the *Hot Rocks Survey*, we observed three eclipses of the super-Earth LHS 1140c with MIRI at 15 µm. I developed a Gaussian process method that fits the light curves of individual pixels jointly, so that correlated noise in each pixel is accounted for. The measured dayside temperature is consistent with a low-albedo bare rock.

<ul class="pills">
  <li><a href="https://doi.org/10.1051/0004-6361/202554198">A&amp;A paper</a></li>
</ul>
</div>

<div class="project" markdown="1">
<span class="tag">Transmission spectroscopy · 2024</span>

### How do wavelength correlations affect transmission spectra?

Most transmission spectrum analyses assume the noise in each wavelength channel is independent. In this paper I introduced a 2D GP framework that models correlations in wavelength and time together, and is efficient enough to fit full spectroscopic light-curve datasets. Ignoring these correlations can bias the recovered spectrum and lead to overconfident features. This framework became the first version of luas.

<ul class="pills">
  <li><a href="https://doi.org/10.1051/0004-6361/202347613">A&amp;A paper</a></li>
  <li><a href="https://arxiv.org/abs/2402.15204">arXiv</a></li>
</ul>
</div>

## Ongoing work

<div class="project" markdown="1">
<span class="tag">JWST/NIRCam · in progress</span>

### Detector noise in NIRCam grism time series

I'm testing how detector readout noise affects JWST spectra. The test injects simulated planet signals into real NIRCam data of 55 Cancri, then analyses both real and simulated visits with standard methods and with luas.

<p class="todo">Only keep this if you're happy to talk about it publicly before it's published. Otherwise delete this block.</p>
</div>

## Earlier projects

<div class="project" markdown="1">
### Starspot crossings in transit light curves

A Bayesian mixture-likelihood model for transit light curves affected by the planet crossing starspots.

<p class="todo">Add a sentence or two and a link if this was published, or remove it.</p>
</div>
