---
layout: default
title: Home
---

<div class="intro">
  {% if site.author.portrait != "" %}
  <img class="portrait" src="{{ site.author.portrait | relative_url }}" alt="Photo of {{ site.author.name }}">
  {% endif %}
  <div>
    <h1>{{ site.author.name }}</h1>
    <p class="role">{{ site.author.role }} · {{ site.author.affiliation }}</p>
  </div>
</div>

I'm an exoplanet astronomer at Macquarie University in Sydney. I study the atmospheres of transiting planets using JWST transit and eclipse observations. Most of my work is about noise. I build statistical models, mainly Gaussian processes, that separate a planet's faint signal from correlated noise coming from the star and the detector. The aim is to do this without discarding information or underestimating the uncertainties.

I develop [**luas**]({{ '/luas/' | relative_url }}), an open-source JAX library for fast, exact Gaussian processes on two-dimensional data such as spectroscopic time series. I did my PhD at Trinity College Dublin with Neale Gibson.

<p class="todo">Rewrite these two paragraphs in your own voice. Aim for what a visiting astronomer should take away in 20 seconds.</p>

## Research interests

- Transmission and emission spectroscopy of exoplanet atmospheres with JWST
- Correlated noise in wavelength *and* time: 2D Gaussian processes
- Exact, scalable GP inference using Kronecker and quasiseparable structure
- Bayesian inference and differentiable programming (JAX, HMC/NUTS)

More detail is on the [Research]({{ '/research/' | relative_url }}) page.

## News

- **Nov 2026**: New paper on exact, scalable 2D Gaussian processes, with Neale Gibson and Benjamin Pope: [arXiv:2611.09198](https://arxiv.org/abs/2611.09198)
- **Sep 2025**: *Hot Rocks Survey III*, a deep eclipse of LHS 1140c with JWST/MIRI, published in A&A: [paper](https://doi.org/10.1051/0004-6361/202554198)
- **Jun 2024**: The first luas paper, on how wavelength correlations affect transmission spectra, published in A&A: [paper](https://doi.org/10.1051/0004-6361/202347613)

<p class="todo">Add talks, workshops and new papers here as they happen. Delete the oldest items once the list gets long.</p>
