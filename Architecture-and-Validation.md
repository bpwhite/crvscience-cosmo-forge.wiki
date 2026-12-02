# CosmoForge Studio — Architecture, Modules & Validation

**Version**: `1.0.0`  
**Repository**: `crvscience-cosmo-forge`

## Source Modules (`src/`)
- `src/agency_harvester.rs`
- `src/cosmology.rs`
- `src/digest.rs`
- `src/fits_io.rs`
- `src/gpu_pipeline.rs`
- `src/gui.rs`
- `src/icon.rs`
- `src/infrared_jwst.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/models.rs`
- `src/multimessenger_gaia.rs`
- `src/planetary_exo.rs`
- `src/storage.rs`
- `src/tests.rs`
- `src/xray_heasarc.rs`

## Test Suites (`tests/`)
- `tests/headless_algorithm_validation.rs`
- `tests/integration_suite.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/cosmoforge-studio-astrophysics-cosmology.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
