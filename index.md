---
layout: default
title: Home
---

<div class="intro">
  <div>
    <h1>{{ site.author.name }}</h1>
    <p class="role">{{ site.author.role }} · {{ site.author.affiliation }}</p>
  </div>
</div>

{% if site.author.portrait != "" %}
<img class="hero-photo" src="{{ site.author.portrait | relative_url }}" alt="{{ site.author.name }} on the Great Wall of China">
{% endif %}

Hi! I'm Mark, an exoplanet astronomer at Macquarie University in Sydney. I study the atmospheres of transiting exoplanets, with a particular interest in finding and characterising rocky planet atmospheres with the latest telescopes, including the James Webb Space Telescope!

Over the last ~25 years, we have been able to learn an enormous amount about the atmospheres of gas giants outside of our Solar System, especially from planets which are close orbiting "hot Jupiters". We are even beginning to characterise the atmospheres of planets analogous to smaller, hotter versions of Neptune (so-called mini-Neptunes). **However, while surveys such as Kepler and TESS have discovered many "habitable" or "Earth-like" rocky planets, we still have limited information about what these planets are actually like beyond their mass and orbit. In fact, we still aren't certain whether any of these rocky planets actually host atmospheres at all!**

This is largely due to the enormous challenge in disentangling the tiny atmospheric signal from light filtering through their atmospheres, from the significantly brighter signals of their host stars. The recent 2021 launch of the James Webb Space Telescope (JWST) has opened the door to rocky exoplanet characterisation, and the next few years will be revolutionary in our understanding of the first atmospheric signals of rocky worlds outside our Solar System!

## My focus

I develop statistical techniques to reliably model the exoplanet, its host star, and the instrument observing it simultaneously! Since stars vary in brightness across many different timescales, and in a wavelength-dependent way, it becomes difficult to isolate this from the signal of a planetary atmosphere. In addition, while the performance of JWST has been phenomenal, each of its instruments comes with their own quirks which we must understand and account for. The solution I have been developing is to accurately model both the star, planet, and instrument simultaneously using my package [**luas**]({{ '/luas/' | relative_url }}), an open-source JAX library for fast, exact Gaussian processes on two-dimensional data such as spectroscopic time series. Developing these tools within the first few years of JWST's lifetime we allow us to make the most out of its finite lifespan, and push it towards our most ambitious science goals!

## Research interests

- Transmission and emission spectroscopy of exoplanet atmospheres with JWST
- Modelling correlated noise in wavelength *and* time using 2D Gaussian processes
- Exact, scalable GP inference using methods adapted from machine learning research
- Bayesian inference and differentiable programming (JAX, HMC/NUTS) combined with GPU hardware acceleration

More detail is on the [Research]({{ '/research/' | relative_url }}) page.

## News

- **Nov 2026**: New paper on exact, scalable 2D Gaussian processes, with Neale Gibson and Benjamin Pope: [arXiv:2611.09198](https://arxiv.org/abs/2611.09198)
- **Sep 2025**: *Hot Rocks Survey III*, a deep eclipse of LHS 1140c with JWST/MIRI, published in A&A: [paper](https://doi.org/10.1051/0004-6361/202554198)
- **Jun 2024**: The first luas paper, on how wavelength correlations affect transmission spectra, published in A&A: [paper](https://doi.org/10.1051/0004-6361/202347613)

<p class="todo">Add talks, workshops and new papers here as they happen. Delete the oldest items once the list gets long.</p>
