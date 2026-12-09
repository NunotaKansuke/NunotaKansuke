# Kansuke Nunota

**PhD student in astrophysics at Osaka University**

I work on **gravitational microlensing, exoplanets, and Bayesian inference**, with a focus on computational methods for large-scale microlensing analysis and the **Nancy Grace Roman Space Telescope**.

## Research software

### [moasarc](https://github.com/NunotaKansuke/moasarc)

Differentiable microlensing inference combining fast light-curve modeling from [`lcbinint`](https://github.com/NunotaKansuke/lcbinint) with Galactic population priors from [`gapmoe`](https://github.com/NunotaKansuke/gapmoe).

Supports **HMC/NUTS, optimization, Fisher–Laplace approximation, and stochastic variational inference** through NumPyro.

**[lcbinint](https://github.com/NunotaKansuke/lcbinint)** — Fast Python/C++ binary- and triple-lens microlensing modeling with a differentiable JAX backend.

**[gapmoe](https://github.com/NunotaKansuke/gapmoe)** — Galactic microlensing priors and Bayesian inference of physical lens parameters. · [Documentation](https://nunotakansuke.github.io/gapmoe/) · [Paper](https://doi.org/10.3847/1538-3881/aeacc7)

**[hamagri](https://github.com/NunotaKansuke/hamagri)** — Fourier-atlas search and local refinement for finding binary-lens microlensing solutions. · [Paper](https://arxiv.org/abs/2611.02326)

**[jacscanomaly](https://github.com/NunotaKansuke/jacscanomaly)** — Automated detection and characterization of short anomalies in microlensing light curves. · [Documentation](https://jacscanomaly.readthedocs.io/)

**[genulens](https://github.com/NunotaKansuke/genulens)** — Galactic-model microlensing event simulation, event-rate calculations, and population studies.

## Current focus

I am building tools that connect the main stages of microlensing analysis into a common workflow:

**survey photometry → event/anomaly search → binary-lens search → differentiable light-curve inference → Galactic physical inference**

The goal is to make detailed microlensing analysis scalable to the volume and complexity of the **Roman Galactic Bulge Time Domain Survey**.

## Selected publications

- **Nunota, K. (2026)** — [*Harmonic Angular Mapping Method for Binary Microlensing Grid Search*](https://arxiv.org/abs/2611.02326)
- **Nunota, K. & Masuda, K. (2026)** — [*A Bayesian Inference Framework for Binary Lens Events Fully Incorporating Higher-Order Effects*](https://doi.org/10.3847/1538-3881/aeacc7), *The Astronomical Journal*

---

*This profile README was drafted with assistance from OpenAI ChatGPT.*
