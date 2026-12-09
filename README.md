# Kansuke Nunota

**PhD student in astrophysics at Osaka University | Gravitational Microlensing · Exoplanets · Bayesian Inference · Roman**

I work on gravitational microlensing, exoplanets, and statistical inference, with a particular focus on computational methods for large-scale microlensing analysis.

My current research spans binary-lens modeling, Galactic population inference, anomaly searches, and scalable analysis methods for the **Nancy Grace Roman Space Telescope**.

## Research focus

- **Gravitational microlensing** — planetary systems, finite-source effects, higher-order effects, and physical lens characterization
- **Bayesian inference** — Galactic population priors, HMC/NUTS, variational inference, and hierarchical modeling
- **Scientific computing** — differentiable modeling, automatic differentiation, and fast binary-lens calculations
- **Roman Space Telescope** — scalable search, modeling, and inference for the Galactic Bulge Time Domain Survey

## Research software

### [moasarc](https://github.com/NunotaKansuke/moasarc)

`moasarc` is a differentiable inference framework for microlensing. It connects fast light-curve modeling from [`lcbinint`](https://github.com/NunotaKansuke/lcbinint) with Galactic population priors from [`gapmoe`](https://github.com/NunotaKansuke/gapmoe), enabling joint inference of light-curve and physical lens parameters.

It supports **Hamiltonian Monte Carlo / NUTS, optimization, Fisher–Laplace approximation, and stochastic variational inference** through NumPyro.

### [lcbinint](https://github.com/NunotaKansuke/lcbinint)

Fast Python/C++ microlensing magnification and light-curve calculations with a differentiable JAX backend.

It supports binary and triple lenses, finite-source effects, limb darkening, parallax, orbital motion, and gradient-based inference.

### [gapmoe](https://github.com/NunotaKansuke/gapmoe)
<sub>[Documentation](https://nunotakansuke.github.io/gapmoe/) · [Paper](https://doi.org/10.3847/1538-3881/aeacc7)</sub>

A Bayesian framework for incorporating Galactic population models directly into microlensing inference.

`gapmoe` provides event-rate-weighted priors for lens mass, distance, source properties, and other physical parameters.

### [hamagri](https://github.com/NunotaKansuke/hamagri)
<sub>[Paper](https://arxiv.org/abs/2611.02326)</sub>

A fast binary-lens solution search pipeline based on precomputed Fourier atlases, combining global candidate searches with local refinement for large microlensing datasets.

### [jacscanomaly](https://github.com/NunotaKansuke/jacscanomaly)
<sub>[Documentation](https://jacscanomaly.readthedocs.io/)</sub>

Automated detection and characterization of short anomalies in microlensing light curves from residuals of single-lens fits.

### [genulens](https://github.com/NunotaKansuke/genulens)

A Galactic-model-based microlensing event simulator for event-rate calculations, population studies, and physical inference. I currently maintain and develop the package.

## Toward Roman-scale microlensing analysis

Much of my current software development is aimed at connecting the individual stages of microlensing analysis into a common ecosystem:

**survey photometry → event/anomaly search → binary-lens search → differentiable light-curve inference → Galactic physical inference**

The goal is to make detailed microlensing analysis scalable to the volume and complexity of the **Roman Galactic Bulge Time Domain Survey**.

## Selected publications

**Nunota, K. (2026)**  
[*Harmonic Angular Mapping Method for Binary Microlensing Grid Search*](https://arxiv.org/abs/2611.02326)  
*arXiv:2611.02326*

**Nunota, K. & Masuda, K. (2026)**  
[*A Bayesian Inference Framework for Binary Lens Events Fully Incorporating Higher-Order Effects*](https://doi.org/10.3847/1538-3881/aeacc7)  
*The Astronomical Journal*

---

*This profile README was drafted with assistance from OpenAI ChatGPT.*
