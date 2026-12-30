# Towards 6G-Enabled Smart Cities: Stochastic Multi-Service Traffic Synthesis and Complexity Characterization

<!-- After the Zenodo release, replace the next line with:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX) -->
![Zenodo DOI: to be added](https://img.shields.io/badge/Zenodo%20DOI-to%20be%20added-lightgrey)
![Python 3.9](https://img.shields.io/badge/Python-3.9-blue)
![Code license: MIT](https://img.shields.io/badge/code-MIT-green)
![Data license: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-green)

Code and results for the manuscript `smartcities-4734322`, submitted to *Smart Cities* (MDPI), by Abdullah Umar, Rosdiadee Nordin, Saad Aslam and Ngu War Hlaing.

## Summary

Openly available multi-service 6G traffic traces are scarce. This repository contains a synthetic traffic generator for five service profiles informed by the IMT-2030 usage scenarios of ITU-R M.2160, and a three-tier engine that characterizes the generated traffic.

| Profile |                                  Model |
                                                       |---|---|
| mMTC |                     Non-homogeneous Poisson process with diurnal modulation |
| URLLC |                    Two-state Markov-modulated Poisson process |
| eMBB |                     Pareto volume process |
| Tactile Internet |         Gamma renewal process |
| V2X |                      Weibull renewal process with diurnal modulation |

- **Tier 1** verifies the implementation against the analytic laws of the models.
- **Tier 2** characterizes stationarity and temporal memory, with two estimators, shuffled surrogates and deseasonalization.
- **Tier 3** reports entropy, permutation entropy and Lempel-Ziv complexity.

Across 30 seeds, the high scaling exponents of the raw mMTC, V2X and eMBB series (0.60 to 1.03) are explained by the daily cycle and fall to 0.50 once it is removed. URLLC keeps finite-scale state persistence (0.63). Measured 5G traces show temporal persistence that the eMBB model does not reproduce. The generator provides reproducible scenarios. It does not replace measured 6G traffic.

## Repository structure

```
smartcities-4734322-github-release/
├── README.md
├── LICENSE                      MIT for the code, CC BY 4.0 for the generated data
├── CITATION.cff
├── requirements.txt
├── src/
│   ├── traffic6g.py             the five generators and all metrics
│   ├── evaluate.py              window-based evaluation protocol
│   ├── tier1_analytic.py        tests against the analytic laws
│   ├── run_extra.py             window-length sweep and removal of the largest values
│   └── paths.py                 repository folders used by every script
├── scripts/
│   ├── generate_dataset.py      365-day dataset, seed 42
│   ├── run_final.py             all three tiers for seed 42
│   ├── run_robustness.py        30 seeds (42 to 71) and parameter sweeps
│   ├── external_check.py        comparison with measured 5G traces
│   ├── external_check_5Gshare.py
│   ├── make_figures.py          figures and tables
│   ├── verify_R1c.py            check against the manuscript values and theory
│   └── reference_values.json    manuscript values used by the check
├── notebooks/
│   └── Full_Pipeline_R1c.ipynb  the whole pipeline, with outputs
├── figures/                     Figures 5 to 11, S1 and S2 (PNG, 300 dpi)
├── results/                     result tables (CSV)
├── excel/                       the same results, and a dataset summary, in Excel format
├── data/                        node coordinates; the dataset is written here
└── external_data/               place for the measured 5G traces (not included)
```

## Setup

The reference environment is Python 3.9.25 with the versions in `requirements.txt`.

With conda:

```
conda create -n traffic6g python=3.9
conda activate traffic6g
pip install -r requirements.txt
```

## 1. Reproduce the 365-day dataset (seed 42)

```
python scripts/generate_dataset.py
```

This takes a few minutes, needs a few GB of memory, and writes `data/dataset_seed42.npz` (about 178 MB): 31,536,000 seconds for each of the five profiles. Add `--csv` to write a compressed CSV file as well.

The dataset is over GitHub's 100 MB file limit, so it is not stored here. If a copy is archived on Zenodo, the link will be given in the [Zenodo section](#zenodo-archive).

To read it:

```python
import numpy as np
data = np.load("data/dataset_seed42.npz")
data["mMTC"]    # also "URLLC", "Tactile", "V2X" (packets per second) and "eMBB" (payload units per second)
```

## 2. Reproduce the tables and figures

**With the notebook.** Open `notebooks/Full_Pipeline_R1c.ipynb` in Jupyter and choose *Run All*. It runs every step, in about 20 to 45 minutes on a 4-core computer. If a parallel step fails, set `N_JOBS = 1` in the setup cell.

**With the scripts.** Run these in order, after step 1. The third and fourth commands need the measured traces (see [Measured 5G traces](#measured-5g-traces)); skip them to keep the saved Table 9 results.

```
python scripts/run_final.py
python scripts/run_robustness.py
python scripts/external_check.py
python scripts/external_check_5Gshare.py
python scripts/make_figures.py
python scripts/verify_R1c.py --check
```

Both ways overwrite the saved files. `run_final.py` keeps an existing `results/tier1_verification.csv`, so delete that file first if you want to recompute it.

| Item |                   Tier |                       Written by |                              File |
                                                                                                        |---|---|---|---|
| Table 7 (seed 42) |             1 to 3 |       `run_final.py`, `make_figures.py` |          `results/table7_revised.csv` |
| Table 7a (analytic laws) |      1 |            `run_final.py` |                             `results/tier1_analytic.csv` |
| Table 8 (30 seeds) |            2 and 3 |      `run_robustness.py`, `make_figures.py` |     `results/table_robustness.csv` |
| Table 9 (measured traces) |     - |            `external_check.py` |                        `results/external_5G_vs_eMBB.csv` |
| Table S1 (sensitivity) |        2 and 3 |     `run_robustness.py`, `make_figures.py` |      `results/table_sensitivity.csv` |
| Table S2 (window length) |      2 and 3 |      notebook |                                   `results/table_window_sweep.csv` |
| Table S3 (extreme values) |     1 |           `run_final.py` |                              `results/tier1_embb_w1_trimmed.csv` |
| Figures 5 to 11, S1, S2 |       1 to 3 |       `make_figures.py` |                           `figures/` |

For Table S2, `run_final.py` writes the values for each window to `results/window_sweep_seed42.csv`; the notebook also writes the summary table.

## 3. Verify

With the dataset from step 1 in place, this command compares the files in `results/` with the manuscript values (Tables 7, 7a, 8, 9 and S1 to S3) and tests the generators against theory:

```
python scripts/verify_R1c.py --check
```

## Reproducibility

- The master seed is 42. The robustness study uses seeds 42 to 71.
- Other library versions can change the last printed digit.
- The largest DFA box size is the integer part of a floating-point value, so processors with AVX-512 instructions can use N/4 - 1 instead of N/4 for some lengths. This changes single DFA exponents by up to about 0.004, and the median of the video traces in Table 9 from 0.633 to 0.630. The verification script allows for this.

## Measured 5G traces

Table 9 uses the public dataset of D. Raca, D. Leahy, C. J. Sreenan and J. J. Quinlan, *Beyond Throughput, The Next Generation: A 5G Dataset with Channel and Context Metrics*, ACM MMSys 2020. It is not redistributed here. Download `5G-production-dataset.zip` from https://github.com/uccmisl/5Gdataset and unzip it into `external_data/`. The notebook tries to do this by itself.

## Zenodo archive

DOI: *to be added after the first release* (`10.5281/zenodo.XXXXXXX`).

## Citation

Please cite the article. GitHub's *Cite this repository* button uses `CITATION.cff`.

> Umar, A.; Nordin, R.; Aslam, S.; Hlaing, N.W. Towards 6G-Enabled Smart Cities: Stochastic Multi-Service Traffic Synthesis and Complexity Characterization. *Smart Cities* 2026, submitted.

## License

The code is under the MIT License. The generated data are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.
