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

Hi! I'm Mark, an exoplanet astronomer at Macquarie University in Sydney. I study the atmospheres of transiting exoplanets, with a particular interest in identifying and characterising atmospheres on rocky planets with the latest telescopes, including the James Webb Space Telescope!

Over the last ~25 years, we have been able to learn an enormous amount about the atmospheres of gas giants outside of our Solar System, especially from close orbiting "hot Jupiters". We are even beginning to characterise the atmospheres of planets analogous to smaller, hotter versions of Neptune (so-called mini-Neptunes). **However, while surveys such as Kepler and TESS have discovered many "habitable" or "Earth-like" rocky planets, we still have limited information about what these planets are actually like, beyond their mass and orbit. In fact, we still aren't certain whether any of these rocky planets actually host atmospheres at all!**

This is largely due to the enormous challenge in disentangling the tiny atmospheric signal of light filtering through their atmospheres, from their significantly brighter host stars. The recent 2021 launch of the James Webb Space Telescope (JWST) has opened the door to rocky exoplanet characterisation, combining this with novel data analysis techniques will help to make the next few years revolutionary in our understanding of the first atmospheric signals of rocky worlds outside our Solar System!

## My focus

I develop statistical techniques to reliably model the exoplanet, its host star, and the instrument observing it simultaneously! Since stars vary in brightness across many different timescales, and in a wavelength-dependent way, it becomes difficult to isolate this from the signal of a planetary atmosphere. In addition, while the performance of JWST has been phenomenal, each of its instruments comes with their own quirks which we must understand and account for. The solution I have been developing is to accurately model both the star, planet, and instrument simultaneously using my package [**luas**](https://github.com/markfortune/luas), an open-source JAX library for fast, exact Gaussian processes on two-dimensional data, such as spectroscopic time-series. Developing these tools within the first few years of JWST's lifetime will allow us to make the most out of its finite lifespan, and push it towards our most ambitious science goals!

## Research interests

- Transmission and emission spectroscopy of exoplanet atmospheres with JWST
- Identifying and characterising rocky exoplanet atmospheres
- Developing exact, scalable Gaussian process inference methods for astronomy research
- Modelling instrumental and stellar systematics in wavelength *and* time using 2D GPs
- Bayesian inference and differentiable programming (JAX, HMC/NUTS) combined with GPU hardware acceleration

More detail is on the [Research]({{ '/research/' | relative_url }}) page.

## News

- **Nov 2026**: Was selected as a Top Performer for the Rocky Worlds DDT Data Challenge! Presented a talk at the Rocky Worlds DDT Workshop at STScI in Baltimore on my analysis approach [uploaded here](https://www.youtube.com/watch?v=PEVpo1rb88k&list=PLIUv0zbrZyXE&index=4) (talk starts at 54 minutes in)
- **Nov 2026**: Submitted my third first-author paper to PASA: ["New optimisations for exact, scalable 2D Gaussian process inference, with applications to astronomical time-series"](https://arxiv.org/abs/2611.09198)
- **July 2026**: Presented a talk at Exoplanets 6 "New, scalable extensions of celerite to 2D data and their applications to exoplanet science" ([slides](https://zenodo.org/records/21271079))
- **Dec 2025**: Started my postdoc position at Macquarie University working in Ben Pope's astrostatistics group
- **Nov 2025**: Defended my PhD thesis! External examiner: Jean-Michel Désert
- **Sep 2025**: My second first-author paper ["Hot Rocks Survey III: A deep eclipse for LHS 1140c and a new Gaussian process method to account for correlated noise in individual pixels"](https://doi.org/10.1051/0004-6361/202554198), was published in A&A
- **July 2025**: Presented a talk at Exoclimes VII in Montreal: "Constraining the atmosphere of the rocky exoplanet LHS-1140c and lessons for the Rocky Worlds DDT from analysing JWST/MIRI data at the pixel-level"
- **June 2025**: Presented two talks at EAS 2025 in Cork: "The Hot Rocks Survey: Is LHS 1140c another bare rock?" and "Accounting for wavelength-correlated systematics in transiting exoplanet spectra"
- **July 2024**: Presented a poster at Exoplanets 5 in Leiden "luas: A 2D Gaussian process package applied to transiting exoplanet astronomy"
- **June 2024**: My first paper ["How do wavelength correlations affect transmission spectra? Application of a new fast and flexible 2D Gaussian process framework to transiting exoplanet spectroscopy"](https://doi.org/10.1051/0004-6361/202347613) was published in A&A
- **June 2023**: Presented a poster at Exoclimes VI in Exeter "Hazy or Noisy: How Reliable are Ground-Based Detections of Hazes?"
- **Sep 2021**: Began PhD supervised by Prof. Neale Gibson at Trinity College Dublin