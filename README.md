# Code for: "Modeling What Surveillance Misses: A Physics-Informed SEIAR Framework for Asymptomatic Mpox Transmission, Forecasting, and Control"

This repository contains the full code through which we got all the results explained in the manuscript. All the other details can be found in the paper. 

1. **Methods**: the SEIAR model with demography, the scaling to population fractions, the incidence observation model, and the least-squares and PINN estimators.
2. **Results and Discussion**: the validation, bootstrap, forecast test, rolling-origin evaluation, identifiability, PRCC sensitivity and optimal-control analyses.

The sections inside the notebook cell are labelled in the same order as the paper

## What is in this repository

| File | Content |
|---|---|
| `mpox_seiar_pinn.ipynb` | The whole analysis in a single cell (model, observation model, least-squares and PINN estimators, all analyses) |
| `owid_monkeypox-data.csv` | Our World in Data (OWID) mpox file used for estimation (data to 28 Sep 2025) |
| `owid-monkeypox-data-2026.csv` | A later OWID release (data to 26 Apr 2026), used only to test the forecasts |
| `requirements.txt` | Python packages |

OWID revises past values, so the exact files used in the paper are provided. The current version is available from https://ourworldindata.org/monkeypox.

## How to run

1. Install Python 3.10 or later and the packages: `pip install -r requirements.txt` (CPU-only PyTorch is sufficient).
2. Keep the notebook and the two `.csv` files in the same folder.
3. Open `mpox_seiar_pinn.ipynb` in Jupyter, JupyterLab or Google Colab (upload the three files to the Colab session).
4. Read the paper, set `I_HAVE_READ_THE_PAPER = True` in the first lines of the cell, and run the cell.

**Run time.** About 30-40 minutes on a laptop CPU for the full run, mostly PINN training (5 seeds for the full data, 5 for the validation split, 8 runs for the loss-weight check). For a quick check that everything runs, set `QUICK = True` in the cell (about 5 minutes; these results are not for reporting).

## Outputs

All outputs are written to `results/`: tables (`.csv`), figures (`.png`) and `results_summary.json`. Random seeds are fixed, so the full run should reproduce the numbers in the paper up to small numerical differences between PyTorch versions and hardware.
