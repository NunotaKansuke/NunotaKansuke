# Kansuke Nunota

PhD student in the **Department of Astrophysics, Osaka University**, working on **gravitational microlensing, exoplanets, and Galactic populations**.

I develop open-source tools for microlensing inference and large-scale survey analysis, with a particular focus on **differentiable modeling, Bayesian inference, fast binary-lens searches, and analysis pipelines for the Nancy Grace Roman Space Telescope**.

## Research software

| Project | What it does |
| --- | --- |
| **[moasarc](https://github.com/NunotaKansuke/moasarc)** | End-to-end differentiable microlensing inference combining light-curve modeling and Galactic priors, with HMC/NUTS, optimization, Laplace approximation, and SVI. |
| **[lcbinint](https://github.com/NunotaKansuke/lcbinint)** | Fast Python/C++ microlensing magnification and light-curve modeling with differentiable JAX support for binary and triple lenses. |
| **[gapmoe](https://github.com/NunotaKansuke/gapmoe)** | Galactic microlensing priors and Bayesian inference of lens mass, distance, and other physical parameters. |
| **[hamagri](https://github.com/NunotaKansuke/hamagri)** | Fourier-atlas search and refinement pipeline for finding binary-lens microlensing solutions. |
| **[jacscanomaly](https://github.com/NunotaKansuke/jacscanomaly)** | Automated search and characterization of short anomalies in microlensing light curves. |
| **[genulens](https://github.com/NunotaKansuke/genulens)** | Galactic-model-based microlensing event simulator, including event-rate calculations and population-model interfaces. |
| **[pyAethra](https://github.com/NunotaKansuke/pyAethra)** | Automated event detection and characterization pipeline for Roman microlensing light curves. |
| **[microeden](https://github.com/NunotaKansuke/microeden)** | Machine-learning toolkit for reproducible classification of irregular microlensing light curves and image cutouts. |

## Current focus

My current work is aimed at building a scalable analysis ecosystem for the upcoming **Roman Galactic Bulge Time Domain Survey**:

**survey data → event detection → anomaly detection → binary-lens search → differentiable light-curve inference → Galactic physical inference**

In particular, **moasarc** connects `lcbinint` and `gapmoe` to jointly infer microlensing light-curve parameters and physical lens properties within a unified Bayesian model.

## Research interests

Gravitational microlensing · Exoplanets · Galactic structure · Bayesian inference · Hamiltonian Monte Carlo · Differentiable scientific computing · Time-domain astronomy · Roman Space Telescope
