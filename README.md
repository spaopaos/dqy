
This package provides a minimal reproducible example for Dong et al. (2026). It reproduces one representative example point (`115,29`) with both `GRU-PSO` and `disba-PSO`.

This release is intentionally limited to one representative point to provide a compact, review-friendly code package.

## Contents

- `src/run_gru_pso.py`: GRU-accelerated inversion workflow
- `src/run_disba_pso.py`: direct `disba` inversion workflow
- `src/common_inversion.py`: shared scientific utilities used by both workflows
- `data/test_point_115_29/`: minimum input files for the representative point
- `data/VsRef/`: four reference Vs models used to define inversion bounds
- `models/191_genfwd_gru_ph.pth.tar`: trained GRU forward surrogate used by `GRU-PSO`
- `forward/generator_model_us.py`: model definition needed when loading the GRU checkpoint
- `manuscript/`: manuscript and supplementary PDFs
- `results/`: output directory for figures and text files

## Manuscript files

- `manuscript/Dong_etal_2026_clean_0420.pdf`
- `manuscript/Dong_etal_2026-Supplementary-clean_0420.pdf`

## Environment

Python 3.10 or newer is recommended.

```bash
pip install -r requirements.txt
```

## Run GRU-PSO

```bash
python3 src/run_gru_pso.py
```

## Run disba-PSO

```bash
python3 src/run_disba_pso.py
```

## Outputs

All figures and text outputs are written to `results/`. The main outputs are:

- `gru_pso_cost_history.png`
- `gru_pso_example_115_29.png`
- `gru_pso_mean_vs_115_29.txt`
- `disba_pso_cost_history.png`
- `disba_pso_example_115_29.png`
- `disba_pso_mean_vs_115_29.txt`

Additional bound-check figures are also written to `results/`.

## Runtime note

The default PSO settings match the manuscript workflow:

- `100` runs
- `100` particles
- `100` iterations

These settings may require substantial runtime, especially for `disba-PSO`.

## Notes

- The two workflows use the same representative point and the same bound definition.
- `GRU-PSO` uses the trained GRU surrogate model to predict phase velocities.
- `disba-PSO` computes the forward dispersion response directly with `disba`.
