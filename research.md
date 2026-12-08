---
layout: page
title: Reliable Inference of Exoplanet Atmospheres
# subtitle: Modelling correlated noise to get more reliable exoplanet spectra.
permalink: /research/
---

<img class="side-photo" src="{{ '/assets/img/GP_separated.png' | relative_url }}" alt="GP systematics visual">

The era of JWST presents an amazing opportunity to learn about all kinds of exoplanets, from gas giants down to Earth-sized rocky planets. As we push JWST to increasingly ambitious science goals, we must be able to account for any contaminating signals in our data as accurately as possible, otherwise our inferred atmospheres could be incorrect. Nowhere is this more relevant than when studying rocky exoplanets, where the expected atmospheric signals are so small that they typically require stacking multiple JWST observations together to even detect, let alone characterise them. I am involved in a number of projects which develop methods to mitigate these contaminating signals, and I focus on testing these methods on simulated observations to ensure these methods are reliable.

 **My main goal is to ensure the results we present about exoplanet atmospheres are robust, while extracting as much out of each observation as we can.**

<!-- 
## Searching for Rocky Exoplanets with 15 µm Eclipse Photometry

There are currently two main pathways we are searching for rocky planet atmospheres. The first is to push to observe planets *further* from their host stars, as they are less affected by the radiation from their stars stripping them of atmospheres. Even with JWST, this technique is currently limited to M dwarf host stars, which are notorious for emitting flares which complicate our observations, and can have active stellar surfaces which can be a real challenge for transit observations when the planet passes in front of their host stars. By observing when the planet passes behind its host star, we avoid some of these issues by directly measuring the light emitted from these planets that gets blocked when the planet disappears behind its star. This is the approach taken by both the [Hot Rocks Survey](https://hot-rocks.vercel.app) and now the [Rocky Worlds DDT Survey](https://rockyworlds.stsci.edu/). I've already led an analysis of LHS 1140 c from the Hot Rocks Survey using JWST's MIRI instrument, and in that paper I developed a novel analysis technique to help understand and mitigate some of the complex behaviour of the MIRI detector. -->


## Accounting for wavelength-correlated noise in transit observations

Standard analyses of exoplanet transit observations assume that the noise at each wavelength is independent, and recover exoplanet spectra with independent errorbars for each wavelength. In reality, there are many known sources of wavelength-correlated noise in our observations, both instrumental and astrophysical in origin. Since the beginning of my PhD, I have been working on how we can reliably account for wavelength-correlated noise using my package [luas](https://github.com/markfortune/luas), to ensure our inferences about exoplanet atmospheres are robust. This also allows us to analyse our spectra at higher spectroscopic resolution while maintaining robust results, as wavelength-correlations can become most problematic at higher spectroscopic resolution.

<div class="project" markdown="1">
<span class="tag">Ground-based observations from the Very Large Telescope · Fortune et al. (2024)</span>

### Scaling Gaussian processes to spectroscopic transit time-series

<ul class="pills">
  <li><a href="https://doi.org/10.1051/0004-6361/202347613">A&amp;A paper</a></li>
  <li><a href="https://arxiv.org/abs/2402.15204">arXiv</a></li>
</ul>

I led the development of a new 2D Gaussian process framework that models noise correlated in wavelength and time simultaneously, using an algorithm adapted from a [computational biology paper](https://proceedings.neurips.cc/paper/2013/hash/59c33016884a62116be975a9bb8257e3-Abstract.html). This was implemented into the initial version of [luas](https://github.com/markfortune/luas), and was efficient enough to fit full spectroscopic time-series from the Very Large Telescope's FORS2 instrument, which is used for observing exoplanet spectra at optical wavelengths and has been used to identify cloudy and hazy exoplanets by measuring the slope of their spectra towards shorter wavelengths. These data were an excellent test for understanding and implementing these methods, before scaling to much larger JWST datasets.

### How do wavelength correlations affect transmission spectra?

To ensure this new approach was reliable, and to understand the limitations of the standard approach which assumes each light curve has independent noise, we simulated spectroscopic time-series with a known exoplanet spectrum and injected wavelength-correlated noise. These light curves were fit using standard methods which fit each light curve individually, and also our new method which joint-fit the light curves with a 2D GP. Our 2D GP approach recovered significantly more reliable constraints on the slope and offset of the simulated exoplanet spectra, and even measured tighter, robust constraints on sharp features in the exoplanet spectra (e.g. a potassium signal). Ignoring wavelength-correlations with standard methods frequently recovered inaccurate slopes and offsets of exoplanet spectra, which could have led to incorrect claims of hazy atmospheres (e.g. a tholin-rich hazy atmosphere like Saturn's moon Titan).

<img class="wide-photo" src="{{ '/assets/img/example_simulated_recovery.png' | relative_url }}" alt="Simulated recoveries with wavelength-correlated noise">

### Are ground-based claims of atmospheric hazes reliable?

<img class="side-photo" src="{{ '/assets/img/FORS2_spectra.png' | relative_url }}" alt="VLT/FORS2 observations of WASP-31 b">

We then applied this approach to real observations of the hot Jupiter WASP-31 b from VLT/FORS2 to examine whether wavelength-correlated systematics were actually present and what impact they could have had on the initial analysis from [Gibson et al. (2017)](https://academic.oup.com/mnras/article/467/4/4591/2982877). Our biggest finding was that both observations had wavelength-correlated noise, and one of them had strong enough wavelength-correlated systematics that the uncertainty in the exoplanet's spectral slope was increased by a factor of four, making it highly uncertain whether the spectrum could be hazy or not, although the other transit recovered an almost identical slope to the previous analysis. Accounting for wavelength-correlated systematics with luas helps to determine how reliable the slope of the exoplanet spectrum is, and this work suggests some previous claims of atmospheric hazes could have been due to unaccounted for systematics. We recommend using luas to understand this increased uncertainty and whether systematics could be introducing a fake atmospheric haze signal.

<img class="wide-photo" src="{{ '/assets/img/WASP-31b 2D GP transmission red.png' | relative_url }}" alt="WASP-31 b recovered spectra with 2D GPs">

</div>

<div class="project" markdown="1">
<span class="tag">Scaling to JWST datasets · Fortune et al. (*submitted*)</span>

### Exact, scalable 2D Gaussian processes for astronomy and beyond

<ul class="pills">
  <li><a href="https://arxiv.org/abs/2611.09198">arXiv</a></li>
  <li><a href="https://github.com/markfortune/luas">luas</a></li>
</ul>

<img class="side-photo" src="{{ '/assets/img/MultiLowRankKernel_Nalpha1_cost.png' | relative_url }}" alt="MultiLowRankKernel runtime cost">

In this paper, I extended the GP optimisation I used in [Fortune et al. (2024)](https://doi.org/10.1051/0004-6361/202347613) to a much more flexible range of models. I also combined it with popular GP optimisations which are not easily extended to 2D datasets. For example, modelling stellar variability is typically performed using *celerite* Gaussian process kernels, which are fast to apply and are a realistic, physically-motivated model of stellar granulation and oscillations. Scaling these methods to large spectroscopic time-series from JWST is non-trivial - I led the development of multiple novel approaches to do exactly this. Many of these optimisations are fast enough that a transit analysis would still be bottlenecked by the time to generate transit light curves, so the increased cost of using a 2D GP can be negligible. I also adapted these methods to be able to efficiently handle instrumental readout noise, which is a known issue for particular instruments, including JWST/NIRCam. These tools enable us to simultaneously model the star, the instrument, and the planetary signal, helping to most reliably extract the true planetary signal free from bias and with realistic uncertainties.

The paper also discusses applications beyond transmission/emission spectroscopy, including high-resolution spectroscopy, extreme-precision radial velocities and high-contrast imaging. It also gives new optimisations for machine learning applications including the popular Linear Mixing Model and the Linear Model of Coregionalisation.

</div>

<div class="project" markdown="1">
<span class="tag">55 CNC e re-analysis · in prep</span>

### Instrumental and stellar systematics and their impact on 55 CNC e

One approach to search for exoplanet atmospheres is to observe planets which orbit so close to their host star that their surface could be vapourised into a gas. These are known as lava planets, and they are a very active area of research e.g. [GO 8864](https://www.stsci.edu/jwst-program-info/program/?program=8864) (PI: Lisa Dang). Currently there is evidence from many lava planet targets that they are inconsistent with a dark, bare surface and seem likely candidates to host some form of atmosphere. However, we still have very little idea about what their atmospheres could be composed of, and the evidence in favour of them having atmospheres is indirect.

I'm currently working on a novel analysis method to understand the enigmatic lava world 55 CNC e, which aims to tackle many challenges with these data, including stellar granulation and detector readout noise. NIRCam spectroscopy is unique amongst the JWST instruments in how the detector is read out parallel to the spectral trace on the detector (visualised below). This introduces a complex degeneracy between our exoplanet spectra and the detector's readout noise, which is challenging to disentangle. In addition, bright targets like 55 CNC can exhibit stellar granulation at a similar scale to any potential atmospheric signal we are trying to measure. I'm leading an analysis to joint-model both the instrumental and stellar correlated noise and understand how this impacts our constraints on 55 CNC e's atmosphere, re-analysing archival data from [Hu et al. (2024)](https://www.nature.com/articles/s41586-024-07432-x) and [Patel et al. (2024)](https://www.aanda.org/articles/aa/full_html/2024/10/aa50748-24/aa50748-24.html).

<img class="wide-photo" src="{{ '/assets/img/trace_visual.png' | relative_url }}" alt="NIRCam detector readout pattern">

</div>

## Searching for Rocky Planet Atmospheres with JWST/MIRI

<img class="side-photo" src="{{ '/assets/img/phase_folded.png' | relative_url }}" alt="MIRI eclipse photometry technique">

This technique works on the principle that by observing when (tidally-locked) planets pass behind their star, we directly measure thermally emitted flux from the planet's dayside being blocked by its host star, and this allows us to measure the dayside temperature of the planet. By measuring at 15 µm, we are very sensitive to CO<sub>2</sub> absorption as it would result in a much colder temperature being measured (i.e. produce a shallow eclipse depth). CO<sub>2</sub> is an important gas to look for as it is common across many planets in our own Solar System, and is a likely gas to be retained by rocky planets in general. We are also sensitive to non-CO<sub>2</sub> atmospheres which exhibit significant heat redistribution, as this will cool the dayside temperature that we measure by redistributing energy to its nightside. Bare rocky planets without an atmosphere are expected to appear very hot as we believe space weathering will darken their surface and without an atmosphere this permanently illuminated dayside will reach high temperatures and be unable to redistribute this heat to its nightside.


<div class="project" markdown="1">
<span class="tag">Hot Rocks Survey · 2023 - ongoing</span>

<ul class="pills">
  <li><a href="https://hot-rocks.vercel.app/">Hot Rocks Survey Website</a></li>
</ul>

<img class="side-photo" src="{{ '/assets/img/hotrocks_logo.webp' | relative_url }}" alt="Hot Rocks Logo">

I am part of the Hot Rocks Team, led by Hannah Diamond-Lowe, and with João Mendonça as co-PI, which has been analysing JWST/MIRI observations of 9 rocky exoplanets to examine whether they host an atmosphere. I led the observations of LHS 1140 c, but you can also check out the other papers in the survey, including [August et al. (2025)](https://scixplorer.org/abs/2025A%26A...695A.171A/abstract) which shows a shallow eclipse we are following up in [GO 7675](https://www.stsci.edu/jwst-program-info/program/?program=7675) (PI: August) as possible evidence of an atmosphere! See also [Meier Valdés et al. (2025)](https://scixplorer.org/abs/2025A%26A...698A..68M/abstract), [Allen et al. (2025)](https://scixplorer.org/abs/2025AJ....170..240A/abstract), [Holmberg et al. (2026)](https://scixplorer.org/abs/2026AJ....171..251H/abstract) and [Zgraggen et al. (*under review*)](https://scixplorer.org/abs/2026arXiv260930552Z/abstract), which all appear to be either consistent with bare rocks, or potentially are even hotter than expected for a bare rock (still an open question to explain!).

</div>

<div class="project" markdown="1">
<span class="tag">Hot Rocks observations of LHS 1140 · Fortune et al. (2025)</span>

<ul class="pills">
  <li><a href="https://doi.org/10.1051/0004-6361/202554198">A&amp;A paper</a></li>
  <li><a href="https://arxiv.org/abs/2505.22186">arXiv</a></li>
</ul>
<!-- Our own Solar System contains multiple examples of rocky bodies with substantial atmospheres, each of which is very distinct and fascinating. Earth's own atmosphere is highly complex with its own water cycle, carbon cycle, and technosignatures due to human activity. Venus' CO$$_2$$0-dominated runaway greenhouse atmosphere has clouds of sulphuric acid and a surface temperature hot enough to melt lead. Mars' tenuous atmosphere has likely suffered substantial atmospheric escape and is believed to have previously hosted oceans of surface water. Saturn's exotic moon Titan has a surface pressure greater than Earth's, features its own methane cycle with clouds and lakes analogous to Earth's water cycle, and has a hazy atmosphere which exhibits strong enough forward scattering that the planet actually appears brightest to an observer when the planet is illuminated from behind!

Given the complexity and diversity of rocky body atmospheres in our own Solar System, it raises all kinds of interesting questions about atmospheres outside our Solar System. Why are some rocky bodies like Mercury, and Jupiter's moon Ganymede bare rocks, while a less massive body like Titan hosts an atmosphere? Do these atmospheres typically consist of gases retained since formation, or are they predominately formed from later outgassing from their interiors? Are CO<sub>2</sub>-dominated atmospheres the norm? How common are surface water oceans? How might an atmosphere form on a planet hot enough for its rocky surface to vapourise into a gas?

We are now in the early stages of tackling these questions. The problem is that most rocky planets we have studied either appear consist with not hosting a substantial atmosphere (at least to the limits of our detection capabilities), or they have disputed claims which disagree with other observations. There are a number of reasons for this, but one of the biggest issues is that our observation methods typically favour hotter planets close to their stars, and also favour planets orbiting small stars which are likely to be more active. The former is a problem because we believe planets exposed to higher levels of radiation from their host stars are more likely to lose their atmospheres, the latter is a problem because small, active M-dwarfs are expected to be particularly effective at emitting high levels of extreme UV radiation, which can strip planets of their atmospheres.
 -->
As part of the *Hot Rocks Survey*, we observed three eclipses of the super-Earth LHS 1140 c with MIRI at 15 µm. I led the analysis of these eclipses, developed a novel analysis technique for MIRI/Imaging data, and identified a potential trend in the way the MIRI detector settles at the beginning of each observation.

### Constraints on LHS 1140 c

We measured a dayside brightness temperature for LHS 1140 c of 561 ± 44 K, consistent with a low-albedo bare rock. We rule out pure CO<sub>2</sub> atmospheres thicker than 10 millibar to greater than three sigma - making even tenuous Mars-like atmospheres highly unlikely for this planet. Dense 1 bar H<sub>2</sub>O atmospheres are also ruled out at 3 sigma as we expect significant heat redistribution for this type of atmosphere. Optically thin atmospheres including dense >1 bar O<sub>2</sub> or N<sub>2</sub> atmospheres are still permitted, but adding 1000 ppm of CO<sub>2</sub> to these background atmospheres is also ruled out at greater than 3 sigma. 

<img class="wide-photo" src="{{ '/assets/img/pure_atmo_models_w_SO2.png' | relative_url }}" alt="LHS 1140 c atmospheric comparison">

### Fitting MIRI/Imaging time-series at the pixel-level

<img class="side-photo" src="{{ '/assets/img/real_px_light_curves_LHS-1140_2024-07-07T16.png' | relative_url }}" alt="MIRI pixel light curves LHS 1140 c">

I developed a Gaussian process method that joint-fits the light curves of individual pixels, accounting for persistence effects and charge transfer between neighbouring pixels. One example use case of this is to handle the impact of strong cosmic ray hits which sometimes leave persistence effects which can affect our eclipse depth measurements. In the future, I hope to use it to investigate and model the settling of individual pixels, which could be a more realistic way of modelling detector settling in both MIRI/Imaging and MIRI/LRS observations.

### MIRI Detector Settling

<img class="side-photo" src="{{ '/assets/img/previous_filter_settling_corr_with_back_corrected.png' | relative_url }}" alt="MIRI settling trend">

One important highlight of this work was identifying a potential trend in the detector settling between observations across the Hot Rocks Survey, as each observation could show an initial settling slope which could be up, down, or flat. JWST uses a filter wheel which limits what wavelengths the detector observes, and this filter wheel will be left in a previous position based on the last observation which used it. Since JWST typically arrives early to observations, it can often spend ~10-60 minutes sitting on the target star with the last wavelength filter used, which could be resulting in different persistence trends depending on how bright the target star is in that filter. This trend is visualised in the above figure for all of the observations in the Hot Rocks Survey which used the SUB256 subarray.

This plot motivated a [pre-slewing experiment within the Rocky Worlds DDT program](https://rockyworlds.stsci.edu/rw-website-schedule.html#strategy), where observations of GJ 3929 b were preceded by a filter swap to the LRS P750L prism before slewing towards the target, as observations with this prism appeared to show more consistent settling. This experiment may have helped reduce the variations in detector settling for some of the eclipses, although the results were mixed potentially due to JWST not arriving early for every observation (see [Connors et al. 2026](https://iopscience.iop.org/article/10.3847/2041-8213/ae8018)).

</div>

<div class="project" markdown="1">
<span class="tag">Rocky Worlds DDT Survey · 2025 - ongoing</span>

<ul class="pills">
  <li><a href="https://rockyworlds.stsci.edu/">Rocky Worlds DDT Website</a></li>
</ul>

500 hours of Director's Discretionary Time for JWST has been assigned to extending this 15 µm photometry technique to more targets, with the main goal of pushing towards the planets most likely to have retained their atmospheres, including LHS 1140 b, the outer planet in the same system as LHS 1140 c. While I do not have involvement in the scheduling or implementation of the observations, the [Rocky Worlds DDT Survey](https://rockyworlds.stsci.edu/) is a community survey where data products are made public for anyone to analyse with their own methods. I've already contributed a secondary analysis of the LTT-1445A system in Ih et al. (*submitted*) which appeared consistent with both planets in the system being bare rocks. I also found that the detector settling in these new observations is consistent with my expectations from my Hot Rocks paper. I was also a Top Performer of the Rocky Worlds DDT Data Challenge and presented a talk on my approach at STScI in Baltimore in November 2026. I've joined the Rocky Worlds DDT Community Involvement Initiative and am eager to collaborate on upcoming projects and datasets from the survey!

<img class="wide-photo" src="{{ '/assets/img/RW_targets.png' | relative_url }}" alt="Rocky Worlds DDT target selection">

</div>

## Tackling other challenges in exoplanet observations

<div class="project" markdown="1">
<span class="tag">Spot crossing modelling · in prep</span>

### Modelling starspot crossings at multiple wavelengths in transit light curves

A lot of the rocky planets we observe orbit active M dwarfs with lots of starspots, and so naturally many of our observations feature planets crossing in front of these spots. Spot crossings are typically modelled in a "white" light curve, after averaging all of the wavelengths together. So far there hasn't been much work modelling spot crossings simultaneously at multiple wavelengths, but doing this can provide better constraints on the spot locations, and allows us to directly recover a spot spectrum along with the transit spectrum! Currently our limitations in modelling spot spectra is *the limiting factor* to studying rocky planets orbiting M dwarfs when they pass in front of their stars, so methods which can recover spot spectra from real observations can help with this challenge.

</div>

<div class="project" markdown="1">
<span class="tag">High-resolution data cleaning · in prep</span>

### 2D GPs for cleaning ground-based high-resolution transit observations

[My recent paper](https://arxiv.org/abs/2611.09198) identifies 2D Gaussian process optimisations which are efficient enough to scale to ground-based high-resolution transit observations. These observations observe the Doppler shift of exoplanet spectra as the planet moves in its orbit and uses it to disentangle the planetary signal from effects from the planet's host star, and the Earth's own atmosphere (tellurics). Removal of stellar and telluric absorption lines is typically performed before fitting the exoplanet signal, but joint-fitting these signals simultaneously could help mitigate loss of the exoplanet signal, and could help push to studying slower orbiting planets which is a major goal before the Extremely Large Telescope (ELT) begins science observations.

</div>
