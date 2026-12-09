# Kansuke Nunota (布田 寛介)

**PhD student in astrophysics at Osaka University | Gravitational Microlensing · Exoplanets · Bayesian Inference · Roman**

I work on gravitational microlensing, exoplanets, and statistical inference, with a particular focus on developing computational methods for large-scale microlensing analysis.

My current research spans the full analysis chain from event and anomaly detection to binary-lens modeling and physical parameter inference, particularly for the **Nancy Grace Roman Space Telescope**.

## Research focus

- **Gravitational microlensing** — planetary systems, finite-source effects, higher-order effects, and physical lens characterization
- **Exoplanets** — planet populations and low-mass / distant planetary systems
- **Bayesian inference** — Galactic population priors, HMC/NUTS, variational inference, and hierarchical modeling
- **Scientific computing** — differentiable modeling, automatic differentiation, fast binary-lens calculations, and survey-scale pipelines
- **Roman Space Telescope** — scalable detection, modeling, and inference for the Galactic Bulge Time Domain Survey

## Research software

### [moasarc](https://github.com/NunotaKansuke/moasarc)

`moasarc` is a differentiable inference framework for microlensing. It connects fast light-curve modeling from [`lcbinint`](https://github.com/NunotaKansuke/lcbinint) with Galactic population priors from [`gapmoe`](https://github.com/NunotaKansuke/gapmoe), enabling joint inference of light-curve and physical lens parameters.

It supports **Hamiltonian Monte Carlo / NUTS, optimization, Fisher–Laplace approximation, and stochastic variational inference** through NumPyro.

### [lcbinint](https://github.com/NunotaKansuke/lcbinint)

Fast Python/C++ microlensing magnification and light-curve calculations with a differentiable JAX backend.

It supports binary and triple lenses, finite-source effects, limb darkening, parallax, orbital motion, and gradient-based inference.

### [gapmoe](https://github.com/NunotaKansuke/gapmoe)

A Bayesian framework for incorporating Galactic population models directly into microlensing inference.

`gapmoe` provides event-rate-weighted priors for lens mass, distance, source properties, and other physical parameters.

[Documentation](https://nunotakansuke.github.io/gapmoe/) · [Paper](https://doi.org/10.3847/1538-3881/aeacc7)

### [hamagri](https://github.com/NunotaKansuke/hamagri)

A fast binary-lens solution search pipeline based on precomputed Fourier atlases.

It combines global candidate searches with local refinement and is designed for large-scale microlensing datasets such as those expected from Roman.

### [jacscanomaly](https://github.com/NunotaKansuke/jacscanomaly)

Automated detection and characterization of short anomalies in microlensing light curves.

It searches residuals from single-lens fits and identifies candidate planetary bumps, dips, and caustic features.

[Documentation](https://jacscanomaly.readthedocs.io/)

## Other projects

- **[genulens](https://github.com/NunotaKansuke/genulens)** — Galactic-model microlensing event simulation and event-rate calculations
- **[pyAethra](https://github.com/NunotaKansuke/pyAethra)** — automated microlensing event detection and characterization for Roman light curves
- **[microeden](https://github.com/NunotaKansuke/microeden)** — reproducible machine-learning classification for irregular microlensing light curves and image cutouts

## Toward Roman-scale microlensing analysis

Much of my current software development is aimed at connecting the individual stages of microlensing analysis into a common ecosystem:

**survey photometry → event detection → anomaly detection → binary-lens search → differentiable light-curve inference → Galactic physical inference**

The goal is to make detailed microlensing analysis scalable to the volume and complexity of the **Roman Galactic Bulge Time Domain Survey**.

## Selected publication

**Nunota, K. & Masuda, K. (2026)**  
[*A Bayesian Inference Framework for Binary Lens Events Fully Incorporating Higher-Order Effects*](https://doi.org/10.3847/1538-3881/aeacc7)  
*The Astronomical Journal*
