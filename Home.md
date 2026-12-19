# CosmoForge Studio (`crvscience-cosmo-forge` v1.0.0)

> Graduate-level safe-Rust multi-messenger astrophysics, observational cosmology, X-ray/IR telescope imaging, and planetary science analysis workstation.

## Quick Links & Mirrors
- **CRV Science Portal**: https://crvscience.com/apps
- **GitHub**: https://github.com/bpwhite/crvscience-cosmo-forge
- **Codeberg Mirror**: https://codeberg.org/crvscience/crvscience-cosmo-forge
- **GitLab Mirror**: https://gitlab.com/bpcwhite/crvscience-cosmo-forge
- **SourceForge Mirror**: https://sourceforge.net/p/crv-science-apps/code/ci/crvscience-cosmo-forge/tree/
- **SourceForge Releases (Files)**: https://sourceforge.net/projects/crv-science-apps/files/

## Documentation Guides
- [[Architecture & Validation|Architecture-and-Validation]]
- [[Scientific Methods|Scientific-Methods]] (`docs/SCIENTIFIC_METHODS.md`)
- [[User Guide|User-Guide]] (`docs/USER_GUIDE.md`)

## Clone Commands
```bash
# GitHub
git clone https://github.com/bpwhite/crvscience-cosmo-forge.git

# Codeberg
git clone https://codeberg.org/crvscience/crvscience-cosmo-forge.git

# GitLab
git clone https://gitlab.com/bpcwhite/crvscience-cosmo-forge.git

# SourceForge
git clone https://git.code.sf.net/p/crv-science-apps/code -b crvscience-cosmo-forge
```

## Documentation Overview

# CosmoForge Studio

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Rust Safe](https://img.shields.io/badge/Rust-%23![forbid(unsafe__code)]-orange.svg)](#safety--verification)
[![Zenodo Concept DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24757741-informational.svg)](https://doi.org/10.5281/zenodo.24757741)
[![CRV Science Apps Hub](https://img.shields.io/badge/CRV%20Science-Apps%20Hub-0ea5e9.svg)](https://crvscience.com/apps)

**CosmoForge Studio** (`cosmoforge-studio` v1.0.0) is a standalone, native desktop (`eframe`/`egui` 0.31 + `wgpu` 24.0) and headless CLI (`clap` 4.5) workstation for graduate-level multi-messenger astrophysics, observational cosmology, X-ray and infrared space-telescope imaging, exoplanet spectroscopy, and planetary geophysics in pure safe Rust (`#![forbid(unsafe_code)]`).

![CosmoForge Studio Desktop Workbench](validation/headless_screenshot.png)

---

## Six Research Domains & Twelve Modules (`C1`–`A2`)

| Code | Domain | Analytical Module & Physics Kernel |
| :---: | :--- | :--- |
| **`C1`** | Precision Cosmology & Expansion Tensions | Hubble Tension & DESI 2024 DR1 BAO (`w0`–`wa` CPL Friedmann quadrature, `chi2`/`AIC`/`BIC`) |
| **`C2`** | Precision Cosmology & Expansion Tensions | `S8` Weak-Lensing Growth, Massive-Neutrino `P(k)` Suppression & Affine-Invariant Ensemble MCMC |
| **`I1`** | JWST Infrared Deep Fields & Lensing | `JADES-GS-z14-0` Cosmic Dawn Lyman-alpha Break SED & Miralda–Escudé IGM Damping Wing |
| **`I2`** | JWST Infrared Deep Fields & Lensing | `SMACS J0723.3-7327` SIE Strong Lensing Ray-Shooting & Kaiser–Squires 2D FFT Reconstruction |
| **`X1`** | High-Energy X-Ray Clusters & Dark Matter | `1E 0657-56` Bullet Cluster Rankine–Hugoniot Bow Shock & SIDM `sigma_DM / m_DM` Upper Bound |
| **`X2`** | High-Energy X-Ray Clusters & Dark Matter | X-Ray Plasma Continuum (`Fe Kalpha`) & Poisson Cash-Statistic `3.55 keV` Line Scanner |
| **`P1`** | Planetary Altimetry, Radar & Exoplanets | Mars Global Surveyor MOLA Altimetry & MRO SHARAD Dielectric Subsurface Water-Ice Inversion |
| **`P2`** | Planetary Altimetry, Radar & Exoplanets | JWST NIRSpec/MIRI `WASP-39b` Transmission Spectroscopy (`CO2`, `SO2`, `H2O`, Cloud Deck) |
| **`G1`** | Gravitational Sirens & Gaia 6D Dynamics | `GW170817` + `NGC 4993` Multi-Messenger Standard Siren Marginalized `H0` Posterior |
| **`G2`** | Gravitational Sirens & Gaia 6D Dynamics | ESA Gaia DR3 6D Astrometric Transform & Milky Way Dark Halo Rotation Curves (`NFW` vs. `Burkert`) |
| **`A1`** | Live Space Agency TAP & FITS/WCS Lab | Live IVOA TAP / ADQL & REST Archive Harvester (GWOSC, Gaia, DESI, HEASARC, MAST, Exoplanets) |
| **`A2`** | Live Space Agency TAP & FITS/WCS Lab | `2880`-Byte Primary HDU FITS Parser/Writer, TAN Gnomonic WCS & Aperture Photometry |

---

## Quick Start & Headless CLI

```bash
# Launch the desktop workstation (Campaign Hub or direct Workstation via --skip-hub)
cargo run --release
cargo run --release -- --skip-hub

# List all 12 computational modules and open astrophysics problems
cargo run --release -- list

# Run Rayon affine-invariant ensemble MCMC on DESI 2024 + CMB + Pantheon+ (with split-R_hat, ESS, 68% CI & DETF pivot z_p/w_p)
cargo run --release -- mcmc --walkers 64 --steps 500 --dataset desi-cmb-pantheon --export-csv mcmc_posterior.csv

# Compare flat LCDM vs CPL w0waCDM across all 5 canonical cosmological datasets (Delta chi2/AIC/BIC & Wilks sigma)
cargo run --release -- cosmo-compare --format json --out cosmo_compare.json

# Run GW170817 standard siren Hubble-tension Bayesian evidence (B_{SH0ES/Planck}, Hellinger, KL) & N-event VLBI/GW forecast
cargo run --release -- siren-audit --format json --out siren_audit.json

# Run JWST NIRSpec/MIRI WASP-39b leave-one-molecule-out Bayesian evidence (CO2, H2O, SO2, CO) & photochemical disequilibrium audit
cargo run --release -- exo-audit --format json --out exo_audit.json

# Generate deterministic cross-domain SHA-256 verification digest across all 12 modules
cargo run --release -- digest --format json --out validation/cosmoforge_studio_validation_summary.json
cargo run --release -- digest --format csv --out validation/cosmoforge_digest.csv
```

See the full CLI reference and interactive hotkeys (`Ctrl+K`, `H`, `B`, `Z`, `F1`, `F5/F9`) in [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md).

---

## Documentation, Methods & Validation

- **User Guide & Hotkeys**: [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md)
- **Scientific & Numerical Methods**: [`docs/SCIENTIFIC_METHODS.md`](docs/SCIENTIFIC_METHODS.md)
- **Headless Validation Report**: [`validation/README.md`](validation/README.md) (`36 passed; 0 failed` under `cargo test --release` — 11 unit + 13 module validation + 12 integration tests; `#![forbid(unsafe_code)]`; `0` production `.unwrap()` calls)
- **Software Preprint Archive**: [`Preprints/README.md`](Preprints/README.md) (`APP-PREPRINT-26`)
- **CRV Science Apps Hub**: [https://crvscience.com/apps](https://crvscience.com/apps)

---

## Citation

If you use CosmoForge Studio in academic work, please cite the Zenodo Concept DOI (`10.5281/zenodo.24757741`):

```bibtex
@software{white_2026_cosmoforge_studio,
  author       = {White, Bryan P.},
  title        = {{CosmoForge Studio}: Multithreaded Safe-Rust Computational Astrophysics, Cosmology, and Multi-Messenger Observatory Workbench},
  month        = dec,
  year         = 2026,
  publisher    = {CRV Science Labs / Zenodo},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.24757741},
  url          = {https://doi.org/10.5281/zenodo.24757741}
}
```

## License

Copyright (C) 2026 CRV Science Network ([https://crvscience.com](https://crvscience.com)). Distributed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). See [`LICENSE`](LICENSE).

## Citation (`CITATION.cff`)
```yaml
cff-version: 1.2.0
message: "If you use CosmoForge Studio in academic research, please cite the Zenodo Concept DOI below."
type: software
title: "CosmoForge Studio: Multithreaded Safe-Rust Computational Astrophysics, Cosmology, and Multi-Messenger Observatory Workbench"
version: 1.0.0
date-released: "2026-12-02"
license: GPL-3.0-or-later
repository-code: "https://github.com/bpwhite/crvscience-cosmo-forge"
url: "https://crvscience.com/apps"
doi: 10.5281/zenodo.24757741
identifiers:
  - type: doi
    value: 10.5281/zenodo.24757741
    description: "Zenodo Concept DOI (resolves to all versions)"
authors:
  - family-names: "White"
    given-names: "Bryan P."
    orcid: "https://orcid.org/0000-0003-4191-3511"
    affiliation: "CRV Science Labs"
keywords:
  - computational-astrophysics
  - observational-cosmology
  - desi-bao
  - gravitational-lensing
  - multi-messenger-astronomy
  - fits-wcs
  - rust
```
